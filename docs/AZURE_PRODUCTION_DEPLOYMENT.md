# Azure Production Deployment Guide

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Azure Cloud                              │
│                                                               │
│  ┌──────────────────┐      ┌────────────────────────────┐   │
│  │ Azure App Service│      │ Azure Container Instances   │   │
│  │                  │      │                             │   │
│  │  FastAPI API     │◄────►│  Celery Worker (1-N)       │   │
│  │  (Web Server)    │      │  Celery Beat (1)           │   │
│  └────────┬─────────┘      └────────────┬───────────────┘   │
│           │                             │                    │
│           │         ┌───────────────────┘                    │
│           │         │                                        │
│           └─────────▼──────────┐                            │
│                                 │                            │
│           ┌────────────────────▼──────────┐                 │
│           │  Azure Redis Cache            │                 │
│           │  (Managed Redis)              │                 │
│           └───────────────────────────────┘                 │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## Prerequisites

1. Azure account with subscription
2. Azure CLI installed: `az login`
3. Docker images built and pushed to Azure Container Registry (ACR)

---

## Step 1: Create Azure Redis Cache

```bash
# Create resource group
az group create --name delivery-prod --location eastus

# Create Redis instance
az redis create \
  --name delivery-redis \
  --resource-group delivery-prod \
  --location eastus \
  --sku Basic \
  --vm-size c0 \
  --enable-non-ssl-port false

# Get connection details
az redis show --name delivery-redis --resource-group delivery-prod

# Get access keys
az redis list-keys --name delivery-redis --resource-group delivery-prod
```

Save these values:
- **Host**: `delivery-redis.redis.cache.windows.net`
- **Port**: `6380` (SSL)
- **Primary Key**: `<your-redis-key>`

---

## Step 2: Push Docker Images to ACR

```bash
# Create Azure Container Registry
az acr create \
  --name deliveryregistry \
  --resource-group delivery-prod \
  --sku Basic \
  --admin-enabled true

# Login to ACR
az acr login --name deliveryregistry

# Build and push FastAPI image
cd server
docker build -t deliveryregistry.azurecr.io/delivery-api:latest -f Dockerfile .
docker push deliveryregistry.azurecr.io/delivery-api:latest

# Build and push Celery worker image (same image, different command)
docker tag deliveryregistry.azurecr.io/delivery-api:latest \
  deliveryregistry.azurecr.io/celery-worker:latest
docker push deliveryregistry.azurecr.io/celery-worker:latest

# Build and push Celery beat image
docker tag deliveryregistry.azurecr.io/delivery-api:latest \
  deliveryregistry.azurecr.io/celery-beat:latest
docker push deliveryregistry.azurecr.io/celery-beat:latest
```

---

## Step 3: Deploy FastAPI to Azure App Service

```bash
# Create App Service Plan
az appservice plan create \
  --name delivery-plan \
  --resource-group delivery-prod \
  --is-linux \
  --sku B2  # Basic tier, scale as needed

# Create Web App with Docker
az webapp create \
  --name delivery-api \
  --resource-group delivery-prod \
  --plan delivery-plan \
  --deployment-container-image-name deliveryregistry.azurecr.io/delivery-api:latest

# Configure environment variables
az webapp config appsettings set \
  --name delivery-api \
  --resource-group delivery-prod \
  --settings \
    CELERY_BROKER_URL="rediss://:YOUR_REDIS_KEY@delivery-redis.redis.cache.windows.net:6380/0?ssl_cert_reqs=required" \
    REDIS_HOST="delivery-redis.redis.cache.windows.net" \
    REDIS_PORT="6380" \
    REDIS_PASSWORD="YOUR_REDIS_KEY" \
    DATABASE_URL="YOUR_DATABASE_CONNECTION_STRING" \
    # Add other env vars from your .env file

# Enable continuous deployment
az webapp deployment container config \
  --name delivery-api \
  --resource-group delivery-prod \
  --enable-cd true
```

---

## Step 4: Deploy Celery Workers (Azure Container Instances)

### Option A: Deploy via Azure CLI

```bash
# Get ACR credentials
ACR_USERNAME=$(az acr credential show --name deliveryregistry --query username -o tsv)
ACR_PASSWORD=$(az acr credential show --name deliveryregistry --query passwords[0].value -o tsv)

# Deploy Celery Worker
az container create \
  --name celery-worker-1 \
  --resource-group delivery-prod \
  --image deliveryregistry.azurecr.io/celery-worker:latest \
  --registry-login-server deliveryregistry.azurecr.io \
  --registry-username $ACR_USERNAME \
  --registry-password $ACR_PASSWORD \
  --command-line "celery -A core.services.celery_worker:celery_app worker --loglevel=info --concurrency=4" \
  --cpu 1 \
  --memory 1.5 \
  --restart-policy Always \
  --environment-variables \
    CELERY_BROKER_URL="rediss://:YOUR_REDIS_KEY@delivery-redis.redis.cache.windows.net:6380/0?ssl_cert_reqs=required" \
    REDIS_HOST="delivery-redis.redis.cache.windows.net" \
    REDIS_PORT="6380" \
    REDIS_PASSWORD="YOUR_REDIS_KEY" \
    DATABASE_URL="YOUR_DATABASE_CONNECTION_STRING" \
    SMTP_HOST="smtp.gmail.com"

# Deploy Celery Beat (only 1 instance!)
az container create \
  --name celery-beat \
  --resource-group delivery-prod \
  --image deliveryregistry.azurecr.io/celery-beat:latest \
  --registry-login-server deliveryregistry.azurecr.io \
  --registry-username $ACR_USERNAME \
  --registry-password $ACR_PASSWORD \
  --command-line "celery -A core.services.celery_worker:celery_app beat --loglevel=info" \
  --cpu 0.5 \
  --memory 0.5 \
  --restart-policy Always \
  --environment-variables \
    CELERY_BROKER_URL="rediss://:YOUR_REDIS_KEY@delivery-redis.redis.cache.windows.net:6380/0?ssl_cert_reqs=required" \
    REDIS_HOST="delivery-redis.redis.cache.windows.net" \
    REDIS_PORT="6380" \
    REDIS_PASSWORD="YOUR_REDIS_KEY"
```

### Option B: Deploy via Azure Portal

1. Go to **Container Instances** → **Create**
2. **Basics**:
   - Container name: `celery-worker-1`
   - Image source: Azure Container Registry
   - Registry: `deliveryregistry`
   - Image: `celery-worker`
   - Tag: `latest`
3. **Advanced**:
   - Command override: `celery -A core.services.celery_worker:celery_app worker --loglevel=info`
   - Environment variables: Add all from `.env`
   - Restart policy: Always
4. Repeat for `celery-beat`

---

## Step 5: Scale Celery Workers (Optional)

```bash
# Deploy multiple workers for high throughput
az container create --name celery-worker-2 ...
az container create --name celery-worker-3 ...

# OR use Azure Container Apps for auto-scaling
az containerapp create \
  --name celery-worker \
  --resource-group delivery-prod \
  --image deliveryregistry.azurecr.io/celery-worker:latest \
  --min-replicas 1 \
  --max-replicas 5 \
  --scale-rule-type http \
  --scale-rule-http-concurrency 50
```

---

## Step 6: Monitor Celery (Deploy Flower)

```bash
# Deploy Flower for monitoring
az container create \
  --name celery-flower \
  --resource-group delivery-prod \
  --image mher/flower \
  --ports 5555 \
  --dns-name-label delivery-flower \
  --restart-policy Always \
  --environment-variables \
    CELERY_BROKER_URL="rediss://:YOUR_REDIS_KEY@delivery-redis.redis.cache.windows.net:6380/0?ssl_cert_reqs=required"

# Access Flower at: http://delivery-flower.eastus.azurecontainer.io:5555
```

**Security Note**: Protect Flower with basic auth or Azure VNet

---

## Alternative: All-in-One Dockerfile (Not Recommended)

If you want to run everything in one App Service:

```dockerfile
# Dockerfile.allinone
FROM python:3.11-slim

WORKDIR /app
COPY . .
RUN pip install -r requirements.txt

# Install supervisor for managing multiple processes
RUN apt-get update && apt-get install -y supervisor

# Supervisor config
COPY supervisord.conf /etc/supervisor/conf.d/supervisord.conf

CMD ["/usr/bin/supervisord", "-c", "/etc/supervisor/conf.d/supervisord.conf"]
```

```ini
# supervisord.conf
[supervisord]
nodaemon=true

[program:fastapi]
command=uvicorn core.main:app --host 0.0.0.0 --port 8000
autostart=true
autorestart=true
stdout_logfile=/dev/stdout
stderr_logfile=/dev/stderr

[program:celery_worker]
command=celery -A core.services.celery_worker:celery_app worker --loglevel=info
autostart=true
autorestart=true
stdout_logfile=/dev/stdout
stderr_logfile=/dev/stderr

[program:celery_beat]
command=celery -A core.services.celery_worker:celery_app beat --loglevel=info
autostart=true
autorestart=true
stdout_logfile=/dev/stdout
stderr_logfile=/dev/stderr
```

**Cons**: Workers restart during API deployments, can't scale independently.

---

## Cost Estimation (Monthly - USD)

### Recommended Setup:
| Service | Configuration | Cost |
|---------|--------------|------|
| Azure Redis Cache | Basic C0 (250MB) | $16 |
| App Service (FastAPI) | B2 (2 cores, 3.5GB) | $70 |
| Container Instance (Worker) | 1 CPU, 1.5GB | $35 |
| Container Instance (Beat) | 0.5 CPU, 0.5GB | $18 |
| Azure Container Registry | Basic | $5 |
| **Total** | | **~$144/month** |

### Scale to handle more load:
- Add 2 more workers: +$70/month
- Upgrade Redis to Standard C1: +$39/month
- Upgrade App Service to S1: +$30/month

---

## Environment Variables Checklist

Make sure to set these in **all services** (API, Worker, Beat):

```bash
# Database
DATABASE_URL=postgresql://user:pass@host:5432/dbname

# Redis
REDIS_HOST=delivery-redis.redis.cache.windows.net
REDIS_PORT=6380
REDIS_PASSWORD=your-redis-key
CELERY_BROKER_URL=rediss://:your-redis-key@delivery-redis.redis.cache.windows.net:6380/0?ssl_cert_reqs=required

# Email (Gmail/SMTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
MAIL_USERNAME=your-email@gmail.com
MAIL_PASSWORD=your-app-password

# Storage (Azure Blob)
AZURE_STORAGE_CONNECTION_STRING=your-connection-string
AZURE_STORAGE_CONTAINER_NAME=delivery-uploads

# Firebase
FIREBASE_CONFIG_PATH=/app/core/firebase_key.json

# Security
SECRET_KEY=your-secret-key
```

---

## Deployment Workflow (CI/CD)

### GitHub Actions Example

```yaml
# .github/workflows/deploy.yml
name: Deploy to Azure

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Login to Azure
        uses: azure/login@v1
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}
      
      - name: Build and push Docker images
        run: |
          az acr login --name deliveryregistry
          docker build -t deliveryregistry.azurecr.io/delivery-api:${{ github.sha }} ./server
          docker push deliveryregistry.azurecr.io/delivery-api:${{ github.sha }}
      
      - name: Update App Service
        run: |
          az webapp config container set \
            --name delivery-api \
            --resource-group delivery-prod \
            --docker-custom-image-name deliveryregistry.azurecr.io/delivery-api:${{ github.sha }}
      
      - name: Update Container Instances
        run: |
          az container delete --name celery-worker-1 --resource-group delivery-prod --yes
          az container create \
            --name celery-worker-1 \
            --resource-group delivery-prod \
            --image deliveryregistry.azurecr.io/delivery-api:${{ github.sha }} \
            # ... rest of config
```

---

## Monitoring & Logs

```bash
# View API logs
az webapp log tail --name delivery-api --resource-group delivery-prod

# View Celery worker logs
az container logs --name celery-worker-1 --resource-group delivery-prod --follow

# View Celery beat logs
az container logs --name celery-beat --resource-group delivery-prod --follow

# Check container status
az container show --name celery-worker-1 --resource-group delivery-prod

# View Flower UI
open http://delivery-flower.eastus.azurecontainer.io:5555
```

---

## Troubleshooting

### Workers not picking up tasks

1. **Check Redis connection**:
   ```bash
   # Test from local machine
   redis-cli -h delivery-redis.redis.cache.windows.net -p 6380 -a YOUR_KEY --tls ping
   ```

2. **Verify broker URL format**:
   - SSL: `rediss://` (not `redis://`)
   - Port: `6380` (not `6379`)
   - Query param: `?ssl_cert_reqs=required`

3. **Check worker logs**:
   ```bash
   az container logs --name celery-worker-1 --resource-group delivery-prod
   ```

### Tasks timing out

- Increase container memory
- Scale workers horizontally
- Optimize task code

### Beat scheduling not working

- Ensure only **1 beat instance** is running
- Check `celerybeat-schedule` file permissions in container

---

## Best Practices

1. ✅ **Separate concerns**: API, workers, and beat in different services
2. ✅ **Use managed Redis**: Azure Redis Cache with persistence enabled
3. ✅ **Monitor with Flower**: Set up alerts for task failures
4. ✅ **Scale workers horizontally**: Add more container instances as load increases
5. ✅ **Use Azure Key Vault**: Store secrets securely
6. ✅ **Enable logging**: Use Azure Monitor/Application Insights
7. ✅ **Set resource limits**: CPU and memory constraints
8. ✅ **Implement health checks**: For container auto-restart
9. ✅ **Use CI/CD**: Automate deployments with GitHub Actions
10. ✅ **Version Docker images**: Tag with git commit SHA

---

## Summary

**Your Celery Understanding**: ✅ Correct!
- FastAPI → Redis (message broker)
- Celery Worker → reads from Redis → executes tasks

**For Azure Production**:
1. Use **Azure Redis Cache** (managed)
2. Deploy **FastAPI** to App Service
3. Deploy **Celery Worker** to Container Instances (1-N instances)
4. Deploy **Celery Beat** to Container Instances (exactly 1 instance)
5. Monitor with **Flower** (optional Container Instance)

This gives you independent scaling, auto-restart, and proper separation of concerns.
