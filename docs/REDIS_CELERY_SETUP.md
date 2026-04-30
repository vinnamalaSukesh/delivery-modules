# Redis & Celery Setup Guide

This guide explains how to configure Redis and Celery for your delivery platform. You can choose between **Localhost** (easy setup for development) or **Docker** (production-ready, containerized).

---

## 🎯 Quick Overview

Your platform uses:
- **Redis**: In-memory cache for storing temporary data and task queues
- **Celery**: Distributed task queue for background jobs (emails, notifications, scheduled tasks)
- **Celery Beat**: Scheduler for periodic tasks (e.g., updating user segments every 2 minutes)
- **Flower**: Web-based monitoring tool for Celery workers

---

## 📋 Table of Contents

1. [Default Setup (Localhost)](#default-setup-localhost)
2. [Docker Setup](#docker-setup)
3. [External Server Setup](#external-server-setup)
4. [Configuration via Super Admin Panel](#configuration-via-super-admin-panel)
5. [Troubleshooting](#troubleshooting)

---

## 🏠 Default Setup (Localhost)

**Best for:** Development, quick setup, CodeCanyon buyers getting started

**Advantages:**
- ✅ Easy debugging
- ✅ Fast code changes (no container rebuild)
- ✅ Direct log visibility
- ✅ Minimal resource usage

### Prerequisites

1. **Redis installed locally**
   ```bash
   # macOS (using Homebrew)
   brew install redis
   brew services start redis
   
   # Ubuntu/Debian
   sudo apt-get install redis-server
   sudo systemctl start redis-server
   
   # Windows
   # Download from: https://github.com/microsoftarchive/redis/releases
   ```

2. **Verify Redis is running**
   ```bash
   redis-cli ping
   # Should return: PONG
   ```

### Setup Steps

1. **Start Redis in Docker** (if you prefer Docker for Redis only)
   ```bash
   cd server
   docker-compose up -d redis mailhog flower
   ```

2. **Configure Super Admin Settings**
   - Login to Admin Panel
   - Go to **Super Admin → Settings**
   - Under **Server Configuration**:
     - Set **Redis Location**: `Localhost`
     - Set **Redis Host**: `localhost`
     - Set **Redis Port**: `6379`
     - Set **Celery Location**: `Localhost (Manual)`

3. **Set Environment Variables**
   
   Update your `server/.env` file:
   ```env
   REDIS_HOST=localhost
   REDIS_PORT=6379
   REDIS_PASSWORD=
   ```

4. **Start Celery Worker** (in a new terminal)
   ```bash
   cd server
   
   # Activate your Python environment
   source .venv/bin/activate  # macOS/Linux
   # OR
   .venv\Scripts\activate     # Windows
   
   # Start Celery worker
   celery -A core.services.celery_worker:celery_app worker --loglevel=info
   ```

5. **Start Celery Beat** (in another terminal for scheduled tasks)
   ```bash
   cd server
   source .venv/bin/activate
   
   celery -A core.services.celery_worker:celery_app beat --loglevel=info
   ```

6. **Monitor with Flower**
   - Open browser: http://localhost:5555
   - View worker status, active tasks, and task history

### ✅ Verification

Test if everything works:
```bash
# Python shell
python
>>> from core.services.celery_worker import send_gmail_task
>>> result = send_gmail_task.delay("test@example.com", "Test Subject", "<h1>Test Email</h1>")
>>> print(result.id)
```

Check Flower UI to see the task execution.

---

## 🐳 Docker Setup

**Best for:** Production, staging, team environments, deployment

**Advantages:**
- ✅ Consistent environment across team
- ✅ Single command to start everything
- ✅ Auto-restart on failure
- ✅ Production-ready configuration

### Setup Steps

1. **Uncomment Celery Services in docker-compose.yml**
   
   Edit `server/docker-compose.yml`:
   ```yaml
   # Remove the comments (#) from celery and celery_beat services
   celery:
     build: .
     command: celery -A core.services.celery_worker:celery_app worker --loglevel=info
     # ... rest of config
   
   celery_beat:
     build: .
     command: celery -A core.services.celery_worker:celery_app beat --loglevel=info
     # ... rest of config
   ```

2. **Update Super Admin Settings**
   - Login to Admin Panel
   - Go to **Super Admin → Settings**
   - Under **Server Configuration**:
     - Set **Redis Location**: `Docker`
     - Set **Redis Host**: `redis` (Docker service name)
     - Set **Redis Port**: `6379`
     - Set **Celery Location**: `Docker Container`

3. **Build and Start Containers**
   ```bash
   cd server
   docker-compose up -d --build
   ```

4. **Verify All Services Running**
   ```bash
   docker-compose ps
   
   # Should show:
   # - redis (running)
   # - mailhog (running)
   # - celery (running)
   # - celery_beat (running)
   # - flower (running)
   ```

5. **View Logs**
   ```bash
   # All services
   docker-compose logs -f
   
   # Specific service
   docker-compose logs -f celery
   docker-compose logs -f celery_beat
   ```

6. **Monitor with Flower**
   - Open browser: http://localhost:5555

### 🔄 Managing Docker Services

```bash
# Stop all services
docker-compose down

# Restart specific service
docker-compose restart celery

# Rebuild after code changes
docker-compose up -d --build celery celery_beat

# View real-time logs
docker-compose logs -f celery
```

---

## 🌐 External Server Setup

**Best for:** Using managed Redis services (AWS ElastiCache, Redis Cloud, etc.)

### Setup Steps

1. **Get External Redis Credentials**
   - Example: Redis Cloud, AWS ElastiCache, DigitalOcean Managed Redis
   - Note down: host, port, password

2. **Configure Super Admin Settings**
   - Login to Admin Panel
   - Go to **Super Admin → Settings**
   - Under **Server Configuration**:
     - Set **Redis Location**: `External Server`
     - Set **Redis Host**: `your-redis-host.cloud.redislabs.com`
     - Set **Redis Port**: `16379` (or your custom port)
     - Set **Redis Password**: `your-redis-password`
     - Set **Celery Location**: `External Server`
     - Set **Custom Broker URL**: `redis://:password@host:port/0`

3. **Update Environment Variables**
   
   Update `server/.env`:
   ```env
   REDIS_HOST=your-redis-host.cloud.redislabs.com
   REDIS_PORT=16379
   REDIS_PASSWORD=your-secure-password
   
   # OR use full broker URL
   CELERY_BROKER_URL=redis://:your-secure-password@your-redis-host.cloud.redislabs.com:16379/0
   ```

4. **Start Celery Workers**
   - For localhost Celery: Follow [Localhost Setup](#default-setup-localhost) steps 4-5
   - For Docker Celery: Follow [Docker Setup](#docker-setup)

---

## ⚙️ Configuration via Super Admin Panel

The Super Admin Settings page provides a user-friendly interface to configure Redis and Celery without manually editing files.

### Redis Configuration

| Field | Description | Example |
|-------|-------------|---------|
| **Redis Location** | Where Redis is running | `localhost`, `docker`, `external` |
| **Redis Host** | Hostname or IP address | `localhost`, `redis`, `cache.example.com` |
| **Redis Port** | Port number | `6379` (default) |
| **Redis Password** | Optional authentication | Leave empty if no password |

### Celery Configuration

| Field | Description | Example |
|-------|-------------|---------|
| **Celery Location** | How Celery workers run | `localhost`, `docker`, `external` |
| **Custom Broker URL** | Full Redis URL (for external) | `redis://:pass@host:6379/0` |

### Important Notes

⚠️ **After changing settings:**
1. If using **Localhost Celery**: Restart your Celery worker and beat processes manually
2. If using **Docker Celery**: Restart containers with `docker-compose restart celery celery_beat`
3. Changes take effect only after restart

---

## 🐛 Troubleshooting

### ❌ Redis Connection Error

**Error:** `redis.exceptions.ConnectionError: Error connecting to Redis`

**Solution:**
1. Check if Redis is running:
   ```bash
   redis-cli ping
   # OR
   docker-compose ps redis
   ```

2. Verify host/port in Super Admin Settings match your Redis instance

3. For Docker: Ensure services are on the same network

### ❌ Celery Can't Find Tasks

**Error:** `Received unregistered task`

**Solution:**
1. Verify `PYTHONPATH` is set correctly
2. Restart Celery worker
3. Check import paths in tasks

### ❌ Flower Not Showing Workers

**Symptoms:** Flower UI shows "No workers online"

**Solution:**
1. Verify Celery worker is running:
   ```bash
   # Localhost
   ps aux | grep celery
   
   # Docker
   docker-compose ps celery
   ```

2. Check broker URL matches in both Celery and Flower configurations

3. Restart all services:
   ```bash
   docker-compose restart celery flower
   ```

### ❌ Tasks Not Executing

**Symptoms:** Tasks sent but never processed

**Solution:**
1. Check Celery worker logs:
   ```bash
   # Docker
   docker-compose logs celery
   ```

2. Verify Redis is accessible from Celery worker

3. Ensure no firewall blocking connections

4. Test Redis connection manually:
   ```python
   import redis
   r = redis.Redis(host='localhost', port=6379, db=0)
   r.ping()  # Should return True
   ```

### ❌ Celery Beat Not Running Scheduled Tasks

**Symptoms:** Periodic tasks (like user segment sync) not executing

**Solution:**
1. Verify Celery Beat is running:
   ```bash
   docker-compose ps celery_beat
   # OR
   ps aux | grep "celery beat"
   ```

2. Check beat schedule file permissions:
   ```bash
   ls -la server/celerybeat-schedule
   ```

3. Delete and recreate schedule file:
   ```bash
   rm celerybeat-schedule
   # Restart celery beat
   ```

---

## 📊 Monitoring & Logs

### Flower Dashboard

Access: http://localhost:5555

**Features:**
- Real-time worker status
- Task history and results
- Task execution time graphs
- Worker resource usage
- Retry and revoke tasks

### Log Locations

**Localhost:**
- Celery Worker: Terminal output
- Celery Beat: Terminal output

**Docker:**
```bash
# View logs
docker-compose logs celery
docker-compose logs celery_beat

# Follow logs in real-time
docker-compose logs -f celery
```

---

## 🚀 Production Recommendations

For production deployments:

1. **Use Docker** for consistency and reliability
2. **Enable restart policies** in docker-compose (already configured)
3. **Use external managed Redis** (AWS ElastiCache, Redis Cloud) for high availability
4. **Monitor with Flower** and set up alerts
5. **Scale workers** horizontally:
   ```bash
   docker-compose up -d --scale celery=3
   ```
6. **Use environment-specific `.env` files**
7. **Set up proper logging** with log aggregation (e.g., ELK stack)
8. **Configure Celery worker concurrency**:
   ```bash
   celery -A core.services.celery_worker:celery_app worker --concurrency=4
   ```

---

## 📞 Support

For issues or questions:
- Check [GitHub Issues](your-repo-url)
- Contact support: your-support-email@example.com
- Documentation: your-docs-url

---

## 📝 Quick Reference Commands

```bash
# Start everything (Docker)
docker-compose up -d

# Start only Redis + supporting services (Localhost Celery)
docker-compose up -d redis mailhog flower

# Start Celery Worker (Localhost)
celery -A core.services.celery_worker:celery_app worker --loglevel=info

# Start Celery Beat (Localhost)
celery -A core.services.celery_worker:celery_app beat --loglevel=info

# View logs (Docker)
docker-compose logs -f celery

# Restart services (Docker)
docker-compose restart celery celery_beat

# Stop all services
docker-compose down

# View Flower monitoring
open http://localhost:5555
```

---

**Default Configuration (for CodeCanyon buyers):**
- ✅ Redis: Localhost (Docker container)
- ✅ Celery: Localhost (Manual start)
- ✅ Easy to get started
- ✅ Switch to full Docker mode anytime via Super Admin Settings

**Happy Coding! 🎉**
