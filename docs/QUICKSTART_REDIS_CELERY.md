# Quick Start Guide - CodeCanyon Edition

Welcome! This guide will help you get Redis and Celery running in just a few minutes.

---

## 🚀 Fastest Setup (Recommended for Beginners)

This is the **default configuration** - perfect for getting started quickly.

### Step 1: Start Docker Services (Redis, MailHog, Flower)

```bash
cd server
docker-compose up -d redis mailhog flower
```

**What this does:**
- Starts Redis on `localhost:6379` (cache & task queue)
- Starts MailHog on `localhost:8025` (email testing)
- Starts Flower on `localhost:5555` (Celery monitoring)

### Step 2: Start Celery Worker (Background Tasks)

Open a **new terminal** window:

```bash
cd server

# Activate Python environment
source .venv/bin/activate         # macOS/Linux
# OR
.venv\Scripts\activate            # Windows

# Start Celery worker
celery -A core.services.celery_worker:celery_app worker --loglevel=info
```

**Keep this terminal running!** This processes background tasks like sending emails.

### Step 3: Start Celery Beat (Scheduled Tasks) - Optional

Open **another terminal** window:

```bash
cd server
source .venv/bin/activate

celery -A core.services.celery_worker:celery_app beat --loglevel=info
```

**What this does:** Runs scheduled tasks like updating user segments every 2 minutes.

### Step 4: Verify Everything Works

1. **Check Flower Dashboard:** 
   - Open http://localhost:5555
   - You should see your Celery worker listed as "Online"

2. **Check MailHog (Email Testing):**
   - Open http://localhost:8025
   - Any emails sent by your app will appear here

3. **Test Redis Connection:**
   ```bash
   redis-cli ping
   # Should return: PONG
   ```

---

## ✅ You're Done!

Your setup is now complete with:
- ✅ Redis running in Docker
- ✅ Celery worker processing tasks
- ✅ Celery beat handling scheduled tasks
- ✅ Flower monitoring everything

---

## 🎯 Daily Development Workflow

**Every time you start development:**

1. Start Docker services (if not already running):
   ```bash
   docker-compose up -d
   ```

2. Start Celery worker in a terminal:
   ```bash
   celery -A core.services.celery_worker:celery_app worker --loglevel=info
   ```

3. (Optional) Start Celery beat in another terminal:
   ```bash
   celery -A core.services.celery_worker:celery_app beat --loglevel=info
   ```

4. Start your FastAPI server (in another terminal):
   ```bash
   python -m uvicorn core.main:app --reload
   ```

**That's it!** You can now develop with full background task support.

---

## 🐳 Want Everything in Docker? (Advanced)

If you prefer to have Celery also run in Docker containers:

### Step 1: Edit docker-compose.yml

In `server/docker-compose.yml`, **uncomment** (remove the `#`) from the `celery` and `celery_beat` services:

```yaml
  celery:
    build: .
    command: celery -A core.services.celery_worker:celery_app worker --loglevel=info
    # ... rest of config

  celery_beat:
    build: .
    command: celery -A core.services.celery_worker:celery_app beat --loglevel=info
    # ... rest of config
```

### Step 2: Update Super Admin Settings

1. Login to Admin Panel
2. Go to **Super Admin → Settings**
3. Scroll to **Server Configuration** section
4. Change:
   - **Redis Location**: `Docker`
   - **Celery Location**: `Docker Container`
5. Click Save

### Step 3: Start Everything

```bash
cd server
docker-compose up -d --build
```

### Step 4: Verify

```bash
# Check all services are running
docker-compose ps

# View Celery worker logs
docker-compose logs -f celery
```

Now **everything runs in Docker** - no need to manually start Celery workers!

---

## 🔧 Configuration via Admin Panel

You can change Redis and Celery settings without editing code:

1. Login as **Super Admin**
2. Navigate to **Settings** page
3. Scroll to **Server Configuration** section
4. Choose your preferred setup:

**Option A: Localhost (Current Default)**
- Redis Location: `Localhost`
- Celery Location: `Localhost (Manual)`
- Best for: Development and debugging

**Option B: Docker (Production-Ready)**
- Redis Location: `Docker`
- Celery Location: `Docker Container`
- Best for: Production and team environments

**Option C: External Server**
- Redis Location: `External Server`
- Provide your Redis host/port/password
- Best for: Using managed Redis services (AWS, Redis Cloud)

---

## 🐛 Common Issues & Solutions

### Issue: "ConnectionRefusedError" when starting Celery

**Solution:**
```bash
# Make sure Redis is running
docker-compose ps redis

# If not running, start it
docker-compose up -d redis
```

### Issue: Celery worker not processing tasks

**Solution:**
1. Check if worker is running (look at the terminal where you started it)
2. Check Flower dashboard: http://localhost:5555
3. Restart the worker:
   - Press `Ctrl+C` to stop
   - Run the celery command again

### Issue: Tasks work but scheduled tasks don't run

**Solution:** You need to start Celery Beat (the scheduler):
```bash
celery -A core.services.celery_worker:celery_app beat --loglevel=info
```

### Issue: Docker containers keep restarting

**Solution:**
```bash
# Check logs to see the error
docker-compose logs celery

# Common fix: rebuild containers
docker-compose down
docker-compose up -d --build
```

---

## 📊 Monitoring Tools

### Flower (Celery Monitoring)
- **URL:** http://localhost:5555
- **Features:**
  - See active workers
  - View task history
  - Monitor task execution times
  - Cancel/retry tasks

### MailHog (Email Testing)
- **URL:** http://localhost:8025
- **Features:**
  - View all sent emails
  - Test email delivery
  - No emails sent to real addresses during development

---

## 📚 Need More Help?

For detailed information, see: [docs/REDIS_CELERY_SETUP.md](./REDIS_CELERY_SETUP.md)

### Topics Covered:
- ✅ Localhost setup (current guide)
- ✅ Docker setup (production-ready)
- ✅ External server setup (cloud Redis)
- ✅ Troubleshooting guide
- ✅ Production deployment tips
- ✅ Scaling workers
- ✅ Performance optimization

---

## 🎉 Quick Command Reference

```bash
# Docker Services
docker-compose up -d                    # Start all services
docker-compose ps                       # Check service status
docker-compose logs -f celery          # View Celery logs
docker-compose restart celery          # Restart Celery service
docker-compose down                    # Stop all services

# Localhost Celery
celery -A core.services.celery_worker:celery_app worker --loglevel=info    # Start worker
celery -A core.services.celery_worker:celery_app beat --loglevel=info      # Start beat

# Redis
redis-cli ping                         # Test Redis connection
redis-cli                              # Open Redis CLI

# Monitoring
http://localhost:5555                  # Flower (Celery monitoring)
http://localhost:8025                  # MailHog (Email testing)
```

---

**🌟 Tip for CodeCanyon Buyers:**

The default setup (Localhost Celery + Docker Redis) is **intentionally simple** to help you get started fast. Once you're comfortable, you can switch to full Docker mode via the Super Admin Settings panel - no code changes needed!

**Happy Building! 🚀**
