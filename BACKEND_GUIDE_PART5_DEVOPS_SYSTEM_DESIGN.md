# Part 5: DevOps, Deployment & System Design Guide

## Table of Contents
1. [Docker Fundamentals](#1-docker-fundamentals)
2. [Docker Compose](#2-docker-compose)
3. [Deployment Strategies](#3-deployment-strategies)
4. [Environment Management](#4-environment-management)
5. [CI/CD Pipelines](#5-cicd-pipelines)
6. [Monitoring & Logging](#6-monitoring--logging)
7. [System Design Basics](#7-system-design-basics)
8. [Scalability Patterns](#8-scalability-patterns)
9. [Common System Design Questions](#9-common-system-design-questions)
10. [Interview Questions](#10-interview-questions)

---

# 🎓 Core Concepts Explained Simply

Before diving into DevOps and System Design, let's understand these concepts in simple, easy-to-understand terms.

---

## 🐳 What is Docker? (The Simple Explanation)

### The Problem Docker Solves:

**"It works on my machine!"** - Every developer, at some point.

```
Developer's Machine:
- Node.js 18.0.0
- npm 9.0.0
- PostgreSQL 14
- Redis 7
- macOS

Production Server:
- Node.js 16.0.0    ← Different!
- npm 8.0.0         ← Different!
- PostgreSQL 13     ← Different!
- No Redis!         ← Missing!
- Ubuntu Linux      ← Different OS!

Result: Code that worked perfectly → CRASHES in production! 😱
```

### The Solution - Docker Containers:

Think of Docker containers like **shipping containers** for software:

- A physical shipping container can hold **anything**: furniture, food, electronics
- It works on **any transport**: ship, train, truck
- It's **sealed** - the contents are isolated and protected

A Docker container:
- Contains **your app + all dependencies** bundled together
- Runs on **any machine** with Docker installed
- Is **isolated** - doesn't conflict with other apps

### Visual Explanation:

```
Traditional Deployment:
Server [OS] ← Install Node ← Install npm ← Install deps ← Deploy code
                   👆 Each step can fail or differ!

Docker Deployment:
Server [OS] [Docker] ← Run container (everything included!)
                   👆 One step, always identical!
```

### Docker Terminology:

| Term | Meaning | Real-World Analogy |
|------|---------|-------------------|
| **Image** | A blueprint/recipe for a container | A class (not an instance) |
| **Container** | A running instance of an image | An object (instance of a class) |
| **Dockerfile** | Instructions to build an image | A recipe |
| **Registry** | Where images are stored (Docker Hub) | An app store for containers |
| **Volume** | Persistent storage outside container | A USB drive for the container |

### The Flow:

```
Dockerfile (recipe)
     ↓ docker build
Image (blueprint)
     ↓ docker run
Container (running app)
```

---

## 🏗️ What is DevOps? (The Culture + Tools)

### The Old Way:

```
Development Team       →   "Here's the code!"   →   Operations Team
  (writes code)        ↑                        ↓    (deploys code)
                       │      Conflict!         │
                       └────────────────────────┘
        "Add more features!"    vs    "Keep things stable!"
```

### The DevOps Way:

```
DevOps Team (Development + Operations working together)
     ↓
Write code → Test automatically → Deploy automatically → Monitor
     ↑                                                      ↓
     └──── Fix issues quickly ←────────────────────────────┘
     
Continuous loop! No handoffs! Everyone is responsible!
```

### DevOps Practices:

| Practice | What It Means |
|----------|--------------|
| **CI (Continuous Integration)** | Automatically test code when pushed |
| **CD (Continuous Deployment)** | Automatically deploy when tests pass |
| **IaC (Infrastructure as Code)** | Manage servers with code, not manual clicks |
| **Monitoring** | Watch your app's health in real-time |
| **GitOps** | Use git as the source of truth for everything |

---

## 🔄 CI/CD Pipelines (Automation)

### What is a Pipeline?

A **pipeline** is an automated workflow that runs whenever you push code.

### Example Pipeline:

```
Push to GitHub
     ↓
┌─────────────────────────────────────────────────────┐
│                    CI/CD PIPELINE                   │
├─────────────────────────────────────────────────────┤
│ 1. INSTALL                                          │
│    - npm install (get dependencies)                 │
│                         ↓                           │
│ 2. LINT                                             │
│    - npm run lint (check code style)                │
│    - If fails → Stop! Fix your code!               │
│                         ↓                           │
│ 3. TEST                                             │
│    - npm test (run all tests)                       │
│    - If fails → Stop! Fix your tests!              │
│                         ↓                           │
│ 4. BUILD                                            │
│    - npm run build (create production bundle)       │
│    - docker build (create container image)          │
│                         ↓                           │
│ 5. DEPLOY (only if all above pass)                  │
│    - Push image to registry                         │
│    - Update production servers                      │
│                         ↓                           │
│ 6. NOTIFY                                           │
│    - Slack message: "Deployed version 1.2.3!"       │
└─────────────────────────────────────────────────────┘
```

### Why Automate?

| Manual Process | Automated Pipeline |
|---------------|-------------------|
| "Forgot to run tests" | Tests ALWAYS run |
| "Deployed wrong version" | Exact version tracked |
| "It's Friday, don't deploy" | Deploy anytime, safely |
| Deploy takes 1 hour | Deploy takes 2 minutes |

---

## 📊 System Design (The Big Picture)

### What is System Design?

**System design** is the art of building large-scale applications that:
- Handle millions of users
- Stay fast under heavy load
- Don't crash when parts fail

### The Framework for System Design Interviews:

```
1. UNDERSTAND REQUIREMENTS (5 minutes)
   - What features do we need?
   - How many users? How much data?
   - What's more important: speed or consistency?

2. ESTIMATE SCALE (5 minutes)
   - Users per day? Requests per second?
   - Data storage needed?
   - Bandwidth required?

3. DESIGN HIGH-LEVEL (10 minutes)
   - Draw the main components
   - Show how they connect
   - Identify data flow

4. DIVE DEEP (15 minutes)
   - Database schema
   - API design
   - Key algorithms

5. IDENTIFY BOTTLENECKS (5 minutes)
   - What breaks first under load?
   - How do we scale it?
```

---

## ⚖️ Scalability (Growing Your System)

### Vertical vs Horizontal Scaling:

**Vertical Scaling (Scale UP):**
```
Before: [Server: 2GB RAM, 2 CPU]
After:  [Server: 32GB RAM, 16 CPU]

Analogy: Buy a bigger truck
Pros: Simple, no code changes
Cons: Very expensive, has limits (can only get so big!)
```

**Horizontal Scaling (Scale OUT):**
```
Before: [Server]
After:  [Server] [Server] [Server] [Server]

Analogy: Buy more trucks
Pros: Infinitely scalable, cheaper
Cons: Complex, need load balancer, state management
```

### When to Use Each:

| Scenario | Recommendation |
|----------|---------------|
| Small app, low traffic | Stay small, scale up later |
| Database | Often scale UP first |
| Stateless API servers | Scale OUT (easy!) |
| Millions of users | Must scale OUT |

---

## 🔀 Load Balancing (Distributing Traffic)

### The Problem:

```
1 million requests/second hitting 1 server → 💥 Server explodes!
```

### The Solution:

```
1 million requests/second
          ↓
    [Load Balancer]
     ↙    ↓    ↘
[Server] [Server] [Server]
  333K     333K     333K
  each!    each!    each!
```

### Load Balancing Strategies:

| Strategy | How It Works | When to Use |
|----------|-------------|-------------|
| **Round Robin** | 1→A, 2→B, 3→C, 4→A... | All servers are equal |
| **Least Connections** | Send to server with fewest active requests | Variable request times |
| **IP Hash** | Same user always goes to same server | Session stickiness needed |
| **Weighted** | Server A gets 70%, B gets 30% | Servers have different power |

---

## 💾 Caching (Speed Boost)

### The 3-Level Cache Strategy:

```
Request: "Get user profile"
         ↓
Level 1: Browser Cache (fastest, but user-side)
         ↓ MISS
Level 2: CDN Cache (fast, for static content)
         ↓ MISS
Level 3: Application Cache / Redis (fast)
         ↓ MISS
Level 4: Database (slowest, but source of truth)
         ↑
    Store result in cache for next time!
```

### What to Cache:

| Cache This | Don't Cache This |
|-----------|-----------------|
| Static files (images, CSS, JS) | User-specific data |
| Frequently read data | Data that changes every second |
| Expensive computations | Real-time stock prices |
| API responses | Session tokens |

---

## 🗄️ Database Scaling (The Hard Part)

### Why Databases Are Hard to Scale:

Unlike stateless API servers (which you can just add more of), databases have **state** - they hold your data!

### Scaling Strategies:

**1. Read Replicas:**
```
Write requests → Primary Database
                      ↓ (replicate)
Read requests  → Replica 1, Replica 2, Replica 3

Works because: Most apps read WAY more than they write
```

**2. Database Sharding:**
```
All users data:
├── Users A-H  → Database 1
├── Users I-P  → Database 2
└── Users Q-Z  → Database 3

Each database is smaller and faster!
But: Complex to implement, hard to query across shards
```

**3. Caching Layer:**
```
Request → Check Redis Cache → If hit, return immediately
                            → If miss, query database, cache result
```

---

## 🛡️ High Availability (Don't Go Down!)

### The Goal:

**99.99% uptime** = Only 52 minutes downtime per YEAR!

### How to Achieve It:

**1. No Single Point of Failure:**
```
BAD:  [All traffic] → [1 Server] → [1 Database]
      If anything fails, everything dies!

GOOD: [All traffic] → [Load Balancer] → [Server 1]  → [DB Primary]
                    → [LB Backup]     → [Server 2]  → [DB Replica]
                                      → [Server 3]
```

**2. Health Checks:**
```
Load balancer constantly pings servers:
"Are you alive?" → Server: "Yes!" → Keep sending traffic
"Are you alive?" → Server: *silence* → Remove from rotation
```

**3. Auto-Scaling:**
```
Normal:   2 servers  (handles 1000 req/s)
Spike:    +3 servers (handles 2500 req/s)
Back to normal: -3 servers (save money!)
```

---

## 🔔 Monitoring & Alerting (Know When Things Break)

### The Three Pillars of Observability:

**1. Logs** (What happened?)
```
[2024-01-15 10:23:45] INFO  User 123 logged in
[2024-01-15 10:23:46] ERROR Database connection failed: timeout
[2024-01-15 10:23:47] WARN  Retry attempt 1/3
```

**2. Metrics** (How are we doing?)
```
- CPU Usage: 45%
- Memory: 2.1GB / 4GB
- Requests/second: 1,234
- Error rate: 0.5%
- Response time p99: 250ms
```

**3. Traces** (How did this request flow?)
```
Request: GET /user/123
  → API Gateway: 2ms
    → Auth Service: 15ms
      → Redis Cache: 1ms (HIT)
    → User Service: 45ms
      → Database Query: 30ms
  Total: 93ms
```

### Alert Rules (Example):

```yaml
alerts:
  - name: "High Error Rate"
    condition: error_rate > 5%
    for: 5 minutes
    notify: pagerduty, slack
    
  - name: "Database Slow"
    condition: db_response_time > 500ms
    for: 2 minutes
    notify: slack
    
  - name: "Server Down"
    condition: health_check_failed
    for: 30 seconds
    notify: pagerduty  # Wake someone up!
```

---

## 🎯 CAP Theorem (The Trade-off Triangle)

### You Can Only Pick 2 Out of 3:

**C - Consistency:** Every read gets the most recent write
**A - Availability:** Every request gets a response (even if not latest data)
**P - Partition Tolerance:** System works even if network fails between nodes

### Real-World Examples:

| System | Choice | Behavior |
|--------|--------|----------|
| **Bank** | CP | Might reject requests during outage, but never shows wrong balance |
| **Social Media** | AP | Might show slightly stale likes count, but always responds |
| **Single Database** | CA | Not partition-tolerant (can't distribute) |

### Simple Explanation:

```
Scenario: Two database servers, network breaks between them

User writes "Balance = $100" to Server A
User reads from Server B (still has "Balance = $50")

Choose Consistency (CP):
  Server B: "Sorry, I can't answer right now" (rejects request)
  
Choose Availability (AP):
  Server B: "Balance = $50" (stale, but at least responds!)
```

---

## 🔵 Microservices vs Monolith

### Monolith (All-in-One):

```
┌────────────────────────────────────┐
│           ONE APPLICATION          │
├────────────────────────────────────┤
│ User Auth │ Products │ Orders     │
│ Payments  │ Reviews  │ Shipping   │
│ Notifications │ Analytics │ ...   │
└────────────────────────────────────┘
           ONE DATABASE
```

**Pros:** Simple, easy to develop, one deployment
**Cons:** One change = redeploy everything, can't scale pieces independently

### Microservices (Separate Services):

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Auth Svc │  │ Product  │  │ Order    │
│    DB    │  │    DB    │  │    DB    │
└──────────┘  └──────────┘  └──────────┘
      ↑             ↑             ↑
      └─────────────┼─────────────┘
              API Gateway
```

**Pros:** Scale independently, deploy independently, different tech stacks OK
**Cons:** Complex! Network calls, distributed debugging, eventual consistency

### When to Use Each:

| Situation | Recommendation |
|-----------|---------------|
| New startup, small team | Start with monolith! |
| Mature app, clear boundaries | Consider microservices |
| Need to scale one feature a lot | Extract that as service |
| Different teams own different features | Microservices make sense |

---

Now let's dive into the detailed technical content with code examples!

---

# 1. Docker Fundamentals



## 1.1 Dockerfile Basics

```dockerfile
# Node.js Backend Dockerfile
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Install dependencies first (for caching)
COPY package*.json ./
RUN npm ci --only=production

# Copy source code
COPY . .

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1

# Run application
CMD ["node", "src/server.js"]
```

```dockerfile
# Python FastAPI Dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy source code
COPY . .

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## 1.2 Multi-Stage Builds

```dockerfile
# Production-optimized multi-stage build
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:20-alpine AS production

WORKDIR /app

# Copy only necessary files
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001
USER nodejs

EXPOSE 3000
CMD ["node", "dist/server.js"]
```

## 1.3 Docker Commands

```bash
# Build image
docker build -t myapp:latest .
docker build -t myapp:v1.0.0 --no-cache .

# Run container
docker run -d --name myapp -p 3000:3000 myapp:latest
docker run -d --name myapp -p 3000:3000 \
  -e DATABASE_URL=postgres://... \
  -v ./logs:/app/logs \
  myapp:latest

# Container management
docker ps                    # List running containers
docker ps -a                 # List all containers
docker stop myapp            # Stop container
docker start myapp           # Start container
docker restart myapp         # Restart container
docker rm myapp              # Remove container
docker rm -f myapp           # Force remove

# Logs and debugging
docker logs myapp            # View logs
docker logs -f myapp         # Follow logs
docker exec -it myapp sh     # Shell into container

# Images
docker images                # List images
docker rmi myapp:latest      # Remove image
docker image prune -a        # Remove unused images

# Cleanup
docker system prune -a       # Remove all unused data
```

---

# 2. Docker Compose

## 2.1 Development Setup

```yaml
# docker-compose.yml
version: '3.8'

services:
  # Node.js Backend
  backend:
    build: ./backend
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgres://postgres:password@db:5432/myapp
      - REDIS_URL=redis://redis:6379
    volumes:
      - ./backend:/app
      - /app/node_modules
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    restart: unless-stopped

  # Python Server
  python-server:
    build: ./python-server
    ports:
      - "8000:8000"
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    volumes:
      - ./python-server:/app
    restart: unless-stopped

  # Worker
  worker:
    build: ./backend
    command: node src/worker.js
    environment:
      - WORKER=true
      - DATABASE_URL=postgres://postgres:password@db:5432/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      - backend
      - redis
    restart: unless-stopped

  # PostgreSQL
  db:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=myapp
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  # Redis
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes

volumes:
  postgres_data:
  redis_data:
```

## 2.2 Docker Compose Commands

```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f backend

# Stop services
docker-compose down

# Rebuild and start
docker-compose up -d --build

# Scale service
docker-compose up -d --scale worker=3

# Execute command in service
docker-compose exec backend npm run migrate
```

---

# 3. Deployment Strategies

## 3.1 Heroku Deployment

```yaml
# Procfile for Heroku
web: node src/server.js
worker: WORKER=true node src/server.js
```

```bash
# Heroku CLI commands
heroku login
heroku create myapp
heroku addons:create heroku-postgresql:hobby-dev
heroku addons:create heroku-redis:hobby-dev
heroku config:set NODE_ENV=production
heroku config:set JWT_SECRET=your-secret

# Deploy
git push heroku main

# Scale
heroku ps:scale web=1 worker=1

# Logs
heroku logs --tail
```

## 3.2 Vercel Deployment (Frontend)

```json
// vercel.json
{
  "buildCommand": "npm run build",
  "outputDirectory": ".next",
  "framework": "nextjs",
  "env": {
    "NEXT_PUBLIC_API_URL": "@api_url"
  },
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "X-Frame-Options", "value": "DENY" },
        { "key": "X-Content-Type-Options", "value": "nosniff" }
      ]
    }
  ]
}
```

## 3.3 Render Deployment

```yaml
# render.yaml
services:
  - type: web
    name: backend
    env: node
    buildCommand: npm ci
    startCommand: node src/server.js
    healthCheckPath: /health
    envVars:
      - key: DATABASE_URL
        fromDatabase:
          name: myapp-db
          property: connectionString
      - key: REDIS_URL
        fromService:
          type: redis
          name: myapp-redis
          property: connectionString

  - type: worker
    name: worker
    env: node
    buildCommand: npm ci
    startCommand: WORKER=true node src/server.js

databases:
  - name: myapp-db
    plan: free

redis:
  - name: myapp-redis
    plan: free
```

---

# 4. Environment Management

## 4.1 Environment Variables

```javascript
// config/env.js
import dotenv from 'dotenv';

dotenv.config();

const requiredEnvVars = [
  'DATABASE_URL',
  'REDIS_URL',
  'JWT_SECRET',
];

for (const envVar of requiredEnvVars) {
  if (!process.env[envVar]) {
    throw new Error(`Missing required environment variable: ${envVar}`);
  }
}

export const config = {
  nodeEnv: process.env.NODE_ENV || 'development',
  port: parseInt(process.env.PORT || '3000', 10),
  
  // Database
  databaseUrl: process.env.DATABASE_URL,
  
  // Redis
  redisUrl: process.env.REDIS_URL,
  
  // Auth
  jwtSecret: process.env.JWT_SECRET,
  jwtExpiresIn: process.env.JWT_EXPIRES_IN || '7d',
  
  // External APIs
  openaiApiKey: process.env.OPENAI_API_KEY,
  githubAppId: process.env.GITHUB_APP_ID,
  
  // Features
  isProduction: process.env.NODE_ENV === 'production',
  isWorker: process.env.WORKER === 'true',
};
```

## 4.2 Secrets Management

```bash
# Never commit secrets to git
# .gitignore
.env
.env.local
.env.production

# Use CI/CD secrets
# GitHub Actions: Settings > Secrets
# Heroku: heroku config:set KEY=value
# Vercel: Environment Variables in dashboard
```

---

# 5. CI/CD Pipelines

## 5.1 GitHub Actions

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  NODE_VERSION: '20'

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports:
          - 5432:5432
        options: --health-cmd pg_isready
      
      redis:
        image: redis:7
        ports:
          - 6379:6379
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linting
        run: npm run lint
      
      - name: Run tests
        run: npm test
        env:
          DATABASE_URL: postgres://test:test@localhost:5432/test
          REDIS_URL: redis://localhost:6379

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to Heroku
        uses: akhileshns/heroku-deploy@v3.12.14
        with:
          heroku_api_key: ${{ secrets.HEROKU_API_KEY }}
          heroku_app_name: ${{ secrets.HEROKU_APP_NAME }}
          heroku_email: ${{ secrets.HEROKU_EMAIL }}
```

## 5.2 Database Migrations in CI

```yaml
# Run migrations after deploy
- name: Run migrations
  run: |
    heroku run npm run migrate --app $HEROKU_APP_NAME
  env:
    HEROKU_API_KEY: ${{ secrets.HEROKU_API_KEY }}
```

---

# 6. Monitoring & Logging

## 6.1 Application Logging

```javascript
// utils/logger.js
const LOG_LEVELS = {
  error: 0,
  warn: 1,
  info: 2,
  debug: 3,
};

class Logger {
  constructor(level = 'info') {
    this.level = LOG_LEVELS[level];
  }
  
  log(level, message, meta = {}) {
    if (LOG_LEVELS[level] > this.level) return;
    
    const logEntry = {
      timestamp: new Date().toISOString(),
      level,
      message,
      ...meta,
    };
    
    console.log(JSON.stringify(logEntry));
  }
  
  error(message, meta) { this.log('error', message, meta); }
  warn(message, meta) { this.log('warn', message, meta); }
  info(message, meta) { this.log('info', message, meta); }
  debug(message, meta) { this.log('debug', message, meta); }
}

export const logger = new Logger(process.env.LOG_LEVEL || 'info');

// Usage
logger.info('Server started', { port: 3000 });
logger.error('Database connection failed', { error: err.message });
```

## 6.2 Request Logging Middleware

```javascript
// middleware/requestLogger.js
export const requestLogger = (req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    
    logger.info('HTTP Request', {
      method: req.method,
      path: req.path,
      statusCode: res.statusCode,
      duration: `${duration}ms`,
      userAgent: req.get('user-agent'),
      ip: req.ip,
      userId: req.user?.id,
    });
  });
  
  next();
};
```

## 6.3 Health Check Endpoint

```javascript
// routes/health.js
app.get('/health', async (req, res) => {
  const health = {
    status: 'healthy',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    checks: {},
  };
  
  try {
    // Check database
    await sequelize.authenticate();
    health.checks.database = 'healthy';
  } catch (error) {
    health.checks.database = 'unhealthy';
    health.status = 'unhealthy';
  }
  
  try {
    // Check Redis
    await redis.ping();
    health.checks.redis = 'healthy';
  } catch (error) {
    health.checks.redis = 'unhealthy';
    health.status = 'unhealthy';
  }
  
  const statusCode = health.status === 'healthy' ? 200 : 503;
  res.status(statusCode).json(health);
});
```

---

# 7. System Design Basics

## 7.1 Key Concepts

```javascript
const SYSTEM_DESIGN_CONCEPTS = {
  scalability: {
    horizontal: 'Add more machines (scale out)',
    vertical: 'Add more power to existing machine (scale up)',
  },
  
  availability: {
    definition: 'System uptime percentage',
    nines: {
      '99%': '3.65 days downtime/year',
      '99.9%': '8.76 hours downtime/year',
      '99.99%': '52.56 minutes downtime/year',
    },
  },
  
  consistency: {
    strong: 'All reads return most recent write',
    eventual: 'Reads may return stale data temporarily',
  },
  
  partition_tolerance: {
    definition: 'System continues despite network failures',
  },
  
  cap_theorem: 'Can only have 2 of 3: Consistency, Availability, Partition Tolerance',
};
```

## 7.2 Load Balancing

```javascript
const LOAD_BALANCING = {
  algorithms: {
    round_robin: 'Requests distributed sequentially',
    least_connections: 'Send to server with fewest connections',
    ip_hash: 'Same client always goes to same server',
    weighted: 'Distribute based on server capacity',
  },
  
  types: {
    layer4: 'Balance at TCP/UDP level (faster)',
    layer7: 'Balance at HTTP level (smarter routing)',
  },
  
  tools: ['Nginx', 'HAProxy', 'AWS ALB', 'Cloudflare'],
};
```

## 7.3 Caching Layers

```javascript
const CACHING_LAYERS = {
  client: {
    examples: ['Browser cache', 'Service Worker'],
    headers: ['Cache-Control', 'ETag', 'Last-Modified'],
  },
  
  cdn: {
    examples: ['Cloudflare', 'AWS CloudFront', 'Vercel Edge'],
    use: 'Static assets, API responses',
  },
  
  application: {
    examples: ['Redis', 'Memcached'],
    use: 'Database query results, session data',
  },
  
  database: {
    examples: ['Query cache', 'Buffer pool'],
    use: 'Frequently accessed data',
  },
};
```

---

# 8. Scalability Patterns

## 8.1 Database Scaling

```javascript
const DATABASE_SCALING = {
  read_replicas: {
    how: 'Copy data to read-only replicas',
    use: 'Read-heavy workloads',
    tradeoff: 'Eventual consistency for reads',
  },
  
  sharding: {
    how: 'Split data across multiple databases',
    strategies: ['Range', 'Hash', 'Geographic'],
    tradeoff: 'Complex queries across shards',
  },
  
  connection_pooling: {
    how: 'Reuse database connections',
    tools: ['PgBouncer', 'Sequelize pool'],
  },
};
```

## 8.2 Microservices

```javascript
const MICROSERVICES = {
  benefits: [
    'Independent deployment',
    'Technology flexibility',
    'Fault isolation',
    'Scalability per service',
  ],
  
  challenges: [
    'Distributed system complexity',
    'Data consistency',
    'Service discovery',
    'Network latency',
  ],
  
  communication: {
    sync: ['REST', 'gRPC'],
    async: ['Message queues', 'Event streaming'],
  },
};
```

---

# 9. Common System Design Questions

## 9.1 Design a URL Shortener

```javascript
const URL_SHORTENER_DESIGN = {
  requirements: {
    functional: [
      'Shorten long URL to short URL',
      'Redirect short URL to original',
      'Custom short URLs (optional)',
      'Analytics (optional)',
    ],
    non_functional: [
      'Low latency redirects',
      'High availability',
      'Handle millions of URLs',
    ],
  },
  
  approach: {
    shortening: 'Base62 encode auto-increment ID or hash',
    storage: 'Key-value store (Redis) + persistent DB',
    caching: 'Cache popular URLs in Redis',
  },
  
  api: {
    'POST /shorten': { longUrl: 'string' },
    'GET /:shortCode': 'Redirect to long URL',
  },
  
  scale: {
    reads: 'Much higher than writes (100:1)',
    caching: 'Cache 80% of traffic (Pareto)',
  },
};
```

## 9.2 Design a Rate Limiter

```javascript
const RATE_LIMITER_DESIGN = {
  algorithms: {
    fixed_window: {
      how: 'Count requests in time window',
      pros: 'Simple to implement',
      cons: 'Burst at window boundaries',
    },
    sliding_window: {
      how: 'Count requests in sliding time window',
      pros: 'No burst issue',
      cons: 'More memory for timestamps',
    },
    token_bucket: {
      how: 'Tokens added at fixed rate, requests consume tokens',
      pros: 'Allows short bursts',
      cons: 'Token refill complexity',
    },
  },
  
  storage: 'Redis (INCR with EXPIRE, or sorted sets)',
  
  headers: {
    'X-RateLimit-Limit': 'Max requests allowed',
    'X-RateLimit-Remaining': 'Remaining requests',
    'X-RateLimit-Reset': 'When limit resets',
  },
};
```

## 9.3 Design a Notification System

```javascript
const NOTIFICATION_SYSTEM = {
  channels: ['Email', 'Push', 'SMS', 'In-app'],
  
  architecture: {
    api: 'Receives notification requests',
    queue: 'Buffer notifications (Redis/SQS)',
    workers: 'Process queue, send via channels',
    database: 'Store notification history',
  },
  
  features: {
    preferences: 'User channel preferences',
    batching: 'Group notifications',
    deduplication: 'Prevent duplicates',
    retry: 'Retry failed sends',
  },
  
  scale: {
    challenge: 'Millions of notifications',
    solution: 'Multiple workers, partitioned queues',
  },
};
```

---

# 10. Interview Questions

## Q1: What is horizontal vs vertical scaling?

```javascript
const SCALING = {
  horizontal: {
    definition: 'Add more machines',
    pros: ['No single point of failure', 'Theoretically unlimited'],
    cons: ['Complexity', 'Data consistency'],
  },
  vertical: {
    definition: 'Add more power to existing machine',
    pros: ['Simple', 'No code changes'],
    cons: ['Hardware limits', 'Single point of failure'],
  },
};
```

## Q2: What is the CAP theorem?

```javascript
const CAP_THEOREM = {
  C: 'Consistency - All nodes see same data',
  A: 'Availability - Every request gets response',
  P: 'Partition Tolerance - System works despite network failures',
  
  reality: 'Network partitions happen, so choose CP or AP',
  
  examples: {
    CP: 'MongoDB, HBase - Consistent but may be unavailable',
    AP: 'Cassandra, DynamoDB - Available but eventually consistent',
  },
};
```

## Q3: How do you ensure zero-downtime deployments?

```javascript
const ZERO_DOWNTIME = {
  strategies: {
    rolling: 'Replace instances one at a time',
    blue_green: 'Switch traffic to new environment',
    canary: 'Gradually shift traffic to new version',
  },
  
  requirements: [
    'Health checks',
    'Backward compatible database changes',
    'Feature flags for gradual rollout',
    'Quick rollback capability',
  ],
};
```

## Q4: What is database sharding?

```javascript
const SHARDING = {
  definition: 'Splitting data across multiple databases',
  
  strategies: {
    range: 'Shard by ID range (1-1000, 1001-2000)',
    hash: 'Hash key to determine shard',
    geographic: 'Shard by user location',
  },
  
  challenges: [
    'Cross-shard queries',
    'Rebalancing shards',
    'Maintaining transactions',
  ],
};
```

---

**🎉 Part 5 Complete: DevOps, Deployment & System Design**

**Topics Covered:**
- Docker & Dockerfile Best Practices
- Docker Compose for Development
- Deployment to Heroku, Vercel, Render
- Environment & Secrets Management
- CI/CD with GitHub Actions
- Monitoring & Logging Patterns
- System Design Fundamentals
- Scalability Patterns
- Common Design Interview Questions
- CAP Theorem, Load Balancing, Caching

---

# 📚 Backend Interview Guide Complete!

## Summary

| Part | Topic | Key Sections |
|------|-------|--------------|
| 1 | Node.js & Express | Event Loop, V8, Middleware, Auth, API Design |
| 2 | Database & ORM | PostgreSQL, Sequelize, Migrations, Transactions |
| 3 | Redis & Workers | Caching, BullMQ, Socket.io, Pub/Sub |
| 4 | Python & FastAPI | Async, Pydantic, OpenAI, Testing |
| 5 | DevOps & Design | Docker, CI/CD, System Design Patterns |

## Quick Reference

```javascript
// Most Important Topics for Interviews

const BACKEND_ESSENTIALS = {
  nodejs: [
    'Event loop and phases',
    'Blocking vs non-blocking',
    'Streams and buffers',
    'Cluster and worker threads',
  ],
  
  express: [
    'Middleware execution order',
    'Error handling patterns',
    'Authentication (JWT vs sessions)',
  ],
  
  database: [
    'SQL vs NoSQL',
    'ACID properties',
    'N+1 query problem',
    'Indexes and optimization',
  ],
  
  redis: [
    'Data structures',
    'Caching strategies',
    'Pub/Sub patterns',
  ],
  
  systemDesign: [
    'CAP theorem',
    'Scaling strategies',
    'Load balancing',
    'Caching layers',
  ],
};
```

---

# 11. System Design Deep Dive (Beginner Friendly)

## 11.1 How to Approach System Design

```javascript
/*
🏗️ SYSTEM DESIGN INTERVIEW FRAMEWORK:

1. UNDERSTAND THE REQUIREMENTS (5 min)
   - What is the system supposed to do?
   - Who are the users?
   - What are the core features?
   - What are the constraints?

2. ESTIMATE SCALE (5 min)
   - How many users? (DAU/MAU)
   - How many requests per second?
   - How much data storage needed?
   - Read-heavy or write-heavy?

3. DEFINE THE API (5 min)
   - What endpoints are needed?
   - What data does each endpoint accept/return?

4. HIGH-LEVEL DESIGN (10 min)
   - Draw the major components
   - Show how they connect
   - Identify bottlenecks

5. DEEP DIVE (15 min)
   - Database schema
   - Scaling strategies
   - Caching
   - Handle failures

6. WRAP UP (5 min)
   - Summarize the design
   - Discuss trade-offs
   - Mention what could be improved
*/
```

## 11.2 Estimation Cheat Sheet

```javascript
const ESTIMATION_CHEAT_SHEET = {
  timeUnits: {
    day: 86400,       // seconds
    month: 2.5e6,     // ~2.5 million seconds
    year: 31.5e6,     // ~31.5 million seconds
  },
  
  storage: {
    KB: 1000,
    MB: 1e6,
    GB: 1e9,
    TB: 1e12,
    PB: 1e15,
  },
  
  commonEstimates: {
    avgTweet: '280 bytes',
    avgPhoto: '2 MB',
    avgVideo: '50 MB per minute',
    avgHTTPRequest: '0.5 KB headers',
    averageWebPage: '2-3 MB',
  },
  
  latencyNumbers: {
    L1CacheRef: '0.5 ns',
    L2CacheRef: '7 ns',
    ramRef: '100 ns',
    ssdRead: '150 µs',
    hddSeek: '10 ms',
    sameDataCenter: '0.5 ms',
    crossContinent: '150 ms',
  },
  
  // Quick math examples:
  example: {
    question: '100M users, 10 requests/day each, how many QPS?',
    calculation: '100M * 10 / 86400 ≈ 12,000 QPS',
  },
};
```

## 11.3 Common Architecture Patterns

```javascript
/*
🏗️ MONOLITHIC ARCHITECTURE

┌─────────────────────────────────────┐
│           Monolithic App            │
│  ┌─────────┬─────────┬─────────┐   │
│  │  Users  │  Posts  │  Orders │   │
│  └─────────┴─────────┴─────────┘   │
│           Single Codebase           │
└─────────────────────────────────────┘
              │
        ┌─────┴─────┐
        │ Database  │
        └───────────┘

Pros:
- Simple to develop and deploy
- Easy debugging
- Single codebase

Cons:
- Hard to scale individual components
- Single failure takes down everything
- Hard to adopt new technologies
*/

/*
🏗️ MICROSERVICES ARCHITECTURE

┌───────┐   ┌───────┐   ┌───────┐
│ User  │   │ Post  │   │ Order │
│Service│   │Service│   │Service│
└───┬───┘   └───┬───┘   └───┬───┘
    │           │           │
┌───┴───┐   ┌───┴───┐   ┌───┴───┐
│User DB│   │Post DB│   │OrderDB│
└───────┘   └───────┘   └───────┘

Communication:
- REST APIs between services
- Message queues for async operations
- Service discovery for finding services

Pros:
- Scale individual services
- Technology flexibility
- Isolated failures
- Easier to understand each service

Cons:
- Network complexity
- Distributed transactions
- Deployment complexity
- Debugging across services
*/
```

## 11.4 API Gateway Pattern

```javascript
/*
┌──────────────────────────────────────────────────┐
│                    Clients                        │
│   (Web App)    (Mobile App)    (Third Party)     │
└───────────────────┬──────────────────────────────┘
                    │
                    ▼
           ┌────────────────┐
           │   API Gateway  │
           │  - Auth        │
           │  - Rate Limit  │
           │  - Routing     │
           │  - Logging     │
           └────────┬───────┘
        ┌───────────┼───────────┐
        ▼           ▼           ▼
   ┌────────┐  ┌────────┐  ┌────────┐
   │ User   │  │ Order  │  │Product │
   │Service │  │Service │  │Service │
   └────────┘  └────────┘  └────────┘
*/

// API Gateway implementation concepts
const API_GATEWAY = {
  responsibilities: [
    'Authentication/Authorization',
    'Rate limiting',
    'Request routing',
    'Load balancing',
    'Caching',
    'Request/Response transformation',
    'SSL termination',
    'Logging and monitoring',
  ],
  
  examples: [
    'Kong',
    'AWS API Gateway',
    'Nginx',
    'Express Gateway',
    'Traefik',
  ],
  
  benefits: [
    'Single entry point',
    'Clients don\'t need to know about microservices',
    'Centralized security',
    'Simplified client code',
  ],
};
```

## 11.5 Message Queues & Event-Driven Architecture

```javascript
/*
📨 MESSAGE QUEUE PATTERN

Producer → [Queue] → Consumer

Example: Order Processing

User Places Order
      │
      ▼
┌──────────────┐
│ Order Service│
└──────┬───────┘
       │ Publish "order.created"
       ▼
   ┌───────┐
   │ Queue │  (RabbitMQ, SQS, Redis)
   └───┬───┘
       │
   ┌───┴───────────┬────────────────┐
   ▼               ▼                ▼
┌──────────┐  ┌──────────┐   ┌──────────┐
│Inventory │  │  Email   │   │ Analytics│
│ Service  │  │ Service  │   │ Service  │
│(Reserve) │  │(Confirm) │   │ (Track)  │
└──────────┘  └──────────┘   └──────────┘
*/

const MESSAGE_QUEUE_CONCEPTS = {
  useCases: [
    'Asynchronous processing',
    'Decoupling services',
    'Load leveling',
    'Event broadcasting',
    'Retry failed operations',
  ],
  
  patterns: {
    pointToPoint: 'One producer, one consumer',
    pubSub: 'One producer, many consumers',
    requestReply: 'Producer expects response',
  },
  
  guarantees: {
    atMostOnce: 'Message may be lost, never duplicated',
    atLeastOnce: 'Message never lost, may duplicate',
    exactlyOnce: 'Message delivered exactly once (hardest)',
  },
  
  tools: [
    'RabbitMQ - Feature-rich, many protocols',
    'Redis - Simple, in-memory',
    'Apache Kafka - High throughput, event streaming',
    'AWS SQS - Managed, serverless',
  ],
};
```

## 11.6 Database Partitioning & Sharding

```javascript
/*
🗄️ DATABASE SHARDING

Before (Single DB - Bottleneck):
┌─────────────────────────────┐
│      All User Data          │
│  (100 million records)      │
└─────────────────────────────┘

After (Sharded):
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ Shard 1  │ │ Shard 2  │ │ Shard 3  │ │ Shard 4  │
│ Users    │ │ Users    │ │ Users    │ │ Users    │
│ A-F      │ │ G-L      │ │ M-R      │ │ S-Z      │
└──────────┘ └──────────┘ └──────────┘ └──────────┘
*/

const SHARDING_STRATEGIES = {
  range: {
    description: 'Shard by value range',
    example: 'Users 1-1M → Shard1, 1M-2M → Shard2',
    pros: 'Simple to implement, range queries easy',
    cons: 'Uneven distribution (hotspots)',
  },
  
  hash: {
    description: 'Hash key to determine shard',
    example: 'hash(user_id) % num_shards → shard_number',
    pros: 'Even distribution',
    cons: 'Range queries need all shards',
  },
  
  geographic: {
    description: 'Shard by user location',
    example: 'US users → US DB, EU users → EU DB',
    pros: 'Data locality, compliance',
    cons: 'Cross-region queries complex',
  },
  
  challenges: [
    'Cross-shard queries',
    'Joining data across shards',
    'Transactions across shards',
    'Rebalancing when adding shards',
  ],
};
```

---

# 12. More System Design Questions

## Design: Chat Application (WhatsApp-like)

```javascript
const CHAT_APP_DESIGN = {
  requirements: {
    functional: [
      'Send/receive messages in real-time',
      'Group chats',
      'Message delivery status (sent, delivered, read)',
      'Online/offline status',
      'Media sharing',
    ],
    nonFunctional: [
      'Low latency (< 500ms)',
      'High availability',
      'Message ordering',
      'Data persistence',
    ],
  },
  
  estimations: {
    users: '500 million daily active',
    messagesPerDay: '50 billion',
    peakQPS: '~ 500,000 messages/second',
  },
  
  architecture: `
    ┌─────────┐
    │ Clients │
    └────┬────┘
         │ WebSocket
         ▼
    ┌─────────────┐
    │ Gateway     │ (Connection handling, routing)
    └──────┬──────┘
           │
    ┌──────┴──────┐
    │   Message   │
    │   Service   │
    └──────┬──────┘
           │
    ┌──────┴──────┐
    │   Message   │
    │   Queue     │
    └──────┬──────┘
           │
    ┌──────┴──────┐
    │  Database   │ (Cassandra - write optimized)
    └─────────────┘
  `,
  
  keyDecisions: {
    protocol: 'WebSocket for real-time bidirectional communication',
    database: 'Cassandra for write-heavy, partitioned by user_id',
    messageDelivery: 'Push to online users, store for offline',
    groupMessaging: 'Fan-out on read (fetch on demand) or fan-out on write',
  },
};
```

## Design: Twitter/X Feed

```javascript
const TWITTER_DESIGN = {
  requirements: {
    functional: [
      'Post tweets (280 chars)',
      'Follow users',
      'View home timeline',
      'Like/Retweet',
      'Search tweets',
    ],
    nonFunctional: [
      'Timeline loads in < 300ms',
      'Eventually consistent (OK for feeds)',
      'Handle celebrity followers (millions)',
    ],
  },
  
  estimations: {
    dailyActiveUsers: '200 million',
    tweetsPerDay: '500 million',
    avgFollowers: '200',
    avgTimelineSize: '500 tweets',
  },
  
  feedGeneration: {
    fanOutOnWrite: {
      how: 'When user tweets, push to all followers\' feeds',
      pros: 'Fast reads',
      cons: 'Slow writes for celebrities (millions of followers)',
      useFor: 'Regular users',
    },
    fanOutOnRead: {
      how: 'When viewing feed, fetch from followed users',
      pros: 'Fast writes',
      cons: 'Slower reads, more queries',
      useFor: 'Celebrities',
    },
    hybrid: 'Use fan-out-on-write for most, fan-out-on-read for celebrities',
  },
  
  cachingStrategy: `
    Timeline Request
          │
          ▼
    ┌───────────────┐
    │  Redis Cache  │ ←── Pre-computed timelines
    │  (Timeline)   │
    └───────┬───────┘
            │ Cache Miss
            ▼
    ┌───────────────┐
    │  Timeline     │ ←── Merge tweets from followed users
    │  Generator    │
    └───────────────┘
  `,
};
```

## Design: Distributed Cache (Redis-like)

```javascript
const CACHE_DESIGN = {
  requirements: {
    functional: [
      'GET(key) → value',
      'SET(key, value, TTL)',
      'DELETE(key)',
      'Eviction when full',
    ],
    nonFunctional: [
      'Sub-millisecond latency',
      'High throughput',
      'Fault tolerance',
      'Data partitioning',
    ],
  },
  
  evictionPolicies: {
    LRU: 'Least Recently Used - evict oldest access',
    LFU: 'Least Frequently Used - evict lowest access count',
    FIFO: 'First In First Out - evict by insertion order',
    TTL: 'Time To Live - evict when expired',
  },
  
  dataPartitioning: {
    consistentHashing: {
      how: 'Hash keys and servers to same ring',
      benefit: 'Adding/removing servers moves minimal data',
    },
    example: `
      Ring: 0 ─────── 100 ─────── 200 ─────── 0
      
      Server A at position 50
      Server B at position 150
      Server C at position 250
      
      Key "user:123" hashes to 120 → stored on Server B
    `,
  },
  
  replication: {
    leaderFollower: 'One primary, replicas for reads',
    multiLeader: 'Multiple primaries for writes',
    leaderless: 'Any node can accept writes (like Cassandra)',
  },
};
```

---

# 13. More Interview Questions (System Design)

## Q5: How would you design a service to handle 1 million concurrent connections?

```javascript
const HIGH_CONCURRENCY_DESIGN = {
  approach: {
    eventDrivenIO: 'Use non-blocking I/O (Node.js, Nginx, Go)',
    connectionPooling: 'Reuse database connections',
    horizontalScaling: 'Add more servers behind load balancer',
    websockets: 'Long-lived connections are more efficient',
  },
  
  keyNumbers: {
    connectionsPerServer: '10,000 - 50,000 (with proper tuning)',
    serversNeeded: '1M / 50K = 20 servers minimum',
    memoryPerConnection: '~1-2 KB (for lightweight WebSocket)',
  },
  
  optimizations: [
    'Increase file descriptor limits',
    'Use epoll/kqueue for event notification',
    'Tune TCP settings (keepalive, buffers)',
    'Use connection compression',
    'Implement heartbeats for dead connections',
  ],
};
```

## Q6: Explain how you would implement eventual consistency

```javascript
const EVENTUAL_CONSISTENCY = {
  definition: 'All replicas will eventually have the same data',
  
  techniques: {
    lastWriteWins: 'Keep the most recent write (by timestamp)',
    versionVectors: 'Track versions per replica',
    conflictResolution: 'Application-level merge logic',
    CRDTs: 'Conflict-free Replicated Data Types',
  },
  
  example: {
    scenario: 'User updates profile on two devices offline',
    resolution: `
      Device A: name = "John Doe"   (timestamp: 10:00)
      Device B: name = "Johnny Doe" (timestamp: 10:05)
      
      With Last-Write-Wins:
      Final value: "Johnny Doe" (10:05 is later)
    `,
  },
  
  useCases: [
    'Shopping cart items',
    'Social media likes',
    'View counters',
    'User preferences',
  ],
  
  notSuitableFor: [
    'Bank account balance',
    'Inventory counts',
    'Anything needing ACID',
  ],
};
```

## Q7: What is the difference between synchronous and asynchronous replication?

```javascript
const REPLICATION_TYPES = {
  synchronous: {
    how: 'Primary waits for replica confirmation before acknowledging write',
    pros: 'Data is always consistent across replicas',
    cons: 'Slower writes, higher latency',
    useCase: 'Financial transactions, critical data',
    example: `
      Client → Primary → Replica1 → Replica2 → ACK → Client
      (All replicas must confirm)
    `,
  },
  
  asynchronous: {
    how: 'Primary acknowledges immediately, replicates in background',
    pros: 'Fast writes, low latency',
    cons: 'Data loss if primary fails before replication',
    useCase: 'Social media, logging, analytics',
    example: `
      Client → Primary → ACK → Client
                ↓ (background)
              Replica1, Replica2
    `,
  },
  
  semiSynchronous: {
    how: 'Wait for at least one replica, others async',
    pros: 'Balance of speed and durability',
    useCase: 'Most production databases',
  },
};
```

## Q8: How do you handle distributed transactions?

```javascript
const DISTRIBUTED_TRANSACTIONS = {
  problem: 'Ensuring atomicity across multiple services/databases',
  
  solutions: {
    twoPhaseCommit: {
      phases: ['Prepare (all vote)', 'Commit (if all yes) or Abort'],
      pros: 'Strong consistency',
      cons: 'Blocking, slow, coordinator failure issues',
    },
    
    saga: {
      how: 'Sequence of local transactions with compensating actions',
      example: `
        Book Flight → Book Hotel → Charge Card
        
        If "Charge Card" fails:
        → Compensate: Cancel Hotel → Cancel Flight
      `,
      pros: 'Non-blocking, scalable',
      cons: 'Complex compensation logic, eventual consistency',
    },
    
    eventSourcing: {
      how: 'Store events, rebuild state from events',
      pros: 'Full audit trail, time travel',
      cons: 'Complex, storage overhead',
    },
  },
  
  recommendation: 'Prefer Saga pattern for microservices',
};
```

---

# 14. Kubernetes & Container Orchestration

## 14.1 Kubernetes Basics

```yaml
# pod.yaml - Basic unit in Kubernetes
apiVersion: v1
kind: Pod
metadata:
  name: backend-pod
  labels:
    app: backend
spec:
  containers:
  - name: backend
    image: myapp/backend:latest
    ports:
    - containerPort: 3000
    env:
    - name: NODE_ENV
      value: "production"
    resources:
      limits:
        cpu: "1"
        memory: "512Mi"
      requests:
        cpu: "500m"
        memory: "256Mi"
---
# deployment.yaml - Manages replica sets
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: myapp/backend:latest
        ports:
        - containerPort: 3000
---
# service.yaml - Exposes pods
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 3000
  type: LoadBalancer
```

## 14.2 Kubernetes Concepts

```javascript
const KUBERNETES_CONCEPTS = {
  pod: 'Smallest deployable unit, one or more containers',
  deployment: 'Manages pods, handles rolling updates',
  service: 'Stable network endpoint for pods',
  ingress: 'HTTP routing, SSL termination',
  configMap: 'Configuration data (non-sensitive)',
  secret: 'Sensitive configuration (passwords, keys)',
  namespace: 'Virtual clusters within a cluster',
  
  commands: {
    'kubectl get pods': 'List all pods',
    'kubectl get deployments': 'List deployments',
    'kubectl logs <pod>': 'View pod logs',
    'kubectl exec -it <pod> -- sh': 'Shell into pod',
    'kubectl apply -f <file>': 'Apply configuration',
    'kubectl scale deployment <name> --replicas=5': 'Scale up',
  },
};
```

---

# 15. Final Summary

## System Design Checklist

```javascript
const SYSTEM_DESIGN_CHECKLIST = {
  '1_requirements': [
    '☐ Clarify functional requirements',
    '☐ Clarify non-functional (scale, latency)',
    '☐ Identify key features to focus on',
  ],
  
  '2_estimation': [
    '☐ Users (DAU/MAU)',
    '☐ QPS (queries per second)',
    '☐ Storage needs',
    '☐ Bandwidth',
  ],
  
  '3_highLevelDesign': [
    '☐ Draw core components',
    '☐ Show data flow',
    '☐ Identify APIs',
  ],
  
  '4_database': [
    '☐ SQL vs NoSQL decision',
    '☐ Schema design',
    '☐ Indexing strategy',
    '☐ Sharding if needed',
  ],
  
  '5_scaling': [
    '☐ Caching layer',
    '☐ Load balancing',
    '☐ CDN for static content',
    '☐ Database replication',
  ],
  
  '6_reliability': [
    '☐ Handle failures',
    '☐ Data backup',
    '☐ Monitoring/alerting',
    '☐ Rate limiting',
  ],
};
```

## Quick Reference - All Topics

| Category | Key Topics |
|----------|------------|
| **Scaling** | Horizontal vs Vertical, Auto-scaling, Load Balancing |
| **Databases** | Sharding, Replication, Indexing, Caching |
| **Consistency** | CAP Theorem, ACID, Eventual Consistency |
| **Communication** | REST, gRPC, Message Queues, WebSockets |
| **Caching** | Redis, CDN, Cache Invalidation, Eviction |
| **Reliability** | Redundancy, Failover, Circuit Breaker |
| **Security** | Auth, Rate Limiting, Encryption |

---

**🎉 Part 5 Complete: DevOps, Deployment & System Design (Extended)**

**Topics Covered:**
- Docker & Dockerfile Best Practices
- Docker Compose for Development
- Deployment to Heroku, Vercel, Render
- Environment & Secrets Management
- CI/CD with GitHub Actions
- Monitoring & Logging Patterns
- System Design Fundamentals (Beginner Friendly)
- Estimation Cheat Sheet
- Architecture Patterns (Monolith vs Microservices)
- API Gateway Pattern
- Message Queues & Event-Driven Architecture
- Database Sharding & Partitioning
- Design: Chat App, Twitter, Cache System
- Distributed Transactions (Saga Pattern)
- Kubernetes Basics
- 10+ System Design Interview Questions
- Complete System Design Checklist

---

# 📚 Backend Interview Guide Complete!

## Summary

| Part | Topic | Key Sections |
|------|-------|--------------|
| 1 | Node.js & Express | Event Loop, V8, Middleware, Auth, Security, Testing |
| 2 | Database & ORM | PostgreSQL, Sequelize, Indexing, Normalization |
| 3 | Redis & Workers | Caching, BullMQ, Socket.io, Pub/Sub |
| 4 | Python & FastAPI | Async, Pydantic, OpenAI, Testing |
| 5 | DevOps & Design | Docker, CI/CD, System Design Patterns |

## Quick Reference

```javascript
// Most Important Topics for Interviews

const BACKEND_ESSENTIALS = {
  nodejs: [
    'Event loop and phases',
    'Blocking vs non-blocking',
    'Streams and buffers',
    'Cluster and worker threads',
  ],
  
  express: [
    'Middleware execution order',
    'Error handling patterns',
    'Authentication (JWT vs sessions)',
  ],
  
  database: [
    'SQL vs NoSQL',
    'ACID properties',
    'N+1 query problem',
    'Indexes and optimization',
  ],
  
  redis: [
    'Data structures',
    'Caching strategies',
    'Pub/Sub patterns',
  ],
  
  systemDesign: [
    'CAP theorem',
    'Scaling strategies',
    'Load balancing',
    'Caching layers',
  ],
  
  security: [
    'OWASP Top 10',
    'SQL Injection prevention',
    'XSS prevention',
    'Authentication vs Authorization',
  ],
};
```

---

# 20. AWS Fundamentals for Backend

## 20.1 Core AWS Services

```javascript
const AWS_SERVICES = {
  compute: {
    EC2: {
      what: 'Virtual servers in the cloud',
      useCase: 'Custom server configurations, legacy apps',
      pricing: 'On-demand, Reserved, Spot instances',
    },
    Lambda: {
      what: 'Serverless functions',
      useCase: 'Event-driven, short-running tasks',
      limits: '15 min timeout, 10GB memory',
    },
    ECS: {
      what: 'Container orchestration (Docker)',
      useCase: 'Containerized applications',
      modes: 'EC2 launch type, Fargate (serverless)',
    },
    EKS: {
      what: 'Managed Kubernetes',
      useCase: 'Complex container orchestration',
    },
  },
  
  database: {
    RDS: {
      what: 'Managed relational databases',
      engines: 'PostgreSQL, MySQL, MariaDB, Oracle, SQL Server',
      features: 'Automated backups, read replicas, Multi-AZ',
    },
    DynamoDB: {
      what: 'Serverless NoSQL database',
      features: 'Single-digit millisecond latency, auto-scaling',
      useCase: 'High-scale, key-value/document data',
    },
    ElastiCache: {
      what: 'Managed Redis/Memcached',
      useCase: 'Session storage, caching, real-time analytics',
    },
  },
  
  storage: {
    S3: {
      what: 'Object storage',
      features: '99.999999999% durability, versioning, lifecycle',
      useCase: 'Static files, backups, data lakes',
    },
    EBS: {
      what: 'Block storage for EC2',
      types: 'gp3 (SSD), io2 (high IOPS), st1 (HDD)',
    },
  },
  
  networking: {
    VPC: 'Virtual private network',
    ALB: 'Application load balancer (HTTP/HTTPS)',
    NLB: 'Network load balancer (TCP/UDP)',
    Route53: 'DNS service',
    CloudFront: 'CDN',
  },
  
  messaging: {
    SQS: 'Message queue',
    SNS: 'Pub/sub notifications',
    EventBridge: 'Event bus',
  },
};
```

## 20.2 AWS SDK Usage (Node.js)

```javascript
import { 
  S3Client, 
  PutObjectCommand, 
  GetObjectCommand,
  DeleteObjectCommand 
} from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

// Initialize S3 client
const s3Client = new S3Client({
  region: process.env.AWS_REGION,
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  },
});

// Upload file
async function uploadFile(key, body, contentType) {
  const command = new PutObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: key,
    Body: body,
    ContentType: contentType,
  });
  
  await s3Client.send(command);
  return `https://${process.env.S3_BUCKET}.s3.amazonaws.com/${key}`;
}

// Generate presigned URL for upload
async function getUploadUrl(key, contentType, expiresIn = 3600) {
  const command = new PutObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: key,
    ContentType: contentType,
  });
  
  return getSignedUrl(s3Client, command, { expiresIn });
}

// Generate presigned URL for download
async function getDownloadUrl(key, expiresIn = 3600) {
  const command = new GetObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: key,
  });
  
  return getSignedUrl(s3Client, command, { expiresIn });
}

// Delete file
async function deleteFile(key) {
  const command = new DeleteObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: key,
  });
  
  await s3Client.send(command);
}
```

## 20.3 SQS Queue Processing

```javascript
import { 
  SQSClient, 
  SendMessageCommand,
  ReceiveMessageCommand,
  DeleteMessageCommand 
} from '@aws-sdk/client-sqs';

const sqsClient = new SQSClient({ region: process.env.AWS_REGION });
const QUEUE_URL = process.env.SQS_QUEUE_URL;

// Send message to queue
async function sendToQueue(message) {
  const command = new SendMessageCommand({
    QueueUrl: QUEUE_URL,
    MessageBody: JSON.stringify(message),
    MessageAttributes: {
      'Type': {
        DataType: 'String',
        StringValue: message.type,
      },
    },
  });
  
  const response = await sqsClient.send(command);
  return response.MessageId;
}

// Process messages from queue
async function processQueue(handler) {
  while (true) {
    const command = new ReceiveMessageCommand({
      QueueUrl: QUEUE_URL,
      MaxNumberOfMessages: 10,
      WaitTimeSeconds: 20, // Long polling
      MessageAttributeNames: ['All'],
    });
    
    const response = await sqsClient.send(command);
    
    if (response.Messages) {
      for (const message of response.Messages) {
        try {
          const body = JSON.parse(message.Body);
          await handler(body);
          
          // Delete message after successful processing
          await sqsClient.send(new DeleteMessageCommand({
            QueueUrl: QUEUE_URL,
            ReceiptHandle: message.ReceiptHandle,
          }));
        } catch (error) {
          console.error('Failed to process message:', error);
          // Message will return to queue after visibility timeout
        }
      }
    }
  }
}
```

---

# 21. Infrastructure as Code with Terraform

## 21.1 Terraform Basics

```hcl
# main.tf - Basic AWS infrastructure

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
  }
}

provider "aws" {
  region = var.aws_region
}

# Variables
variable "aws_region" {
  default = "us-east-1"
}

variable "environment" {
  default = "production"
}

variable "app_name" {
  default = "myapp"
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name        = "${var.app_name}-vpc"
    Environment = var.environment
  }
}

# Public Subnets
resource "aws_subnet" "public" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.${count.index}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]
  
  map_public_ip_on_launch = true
  
  tags = {
    Name = "${var.app_name}-public-${count.index}"
  }
}

# Private Subnets
resource "aws_subnet" "private" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.${count.index + 10}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]
  
  tags = {
    Name = "${var.app_name}-private-${count.index}"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
}

# Route Table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
}
```

## 21.2 RDS Database

```hcl
# RDS PostgreSQL
resource "aws_db_instance" "main" {
  identifier = "${var.app_name}-db"
  
  engine         = "postgres"
  engine_version = "15.4"
  instance_class = "db.t3.micro"
  
  allocated_storage     = 20
  max_allocated_storage = 100
  storage_type          = "gp3"
  
  db_name  = var.db_name
  username = var.db_username
  password = var.db_password
  
  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
  
  multi_az               = var.environment == "production"
  publicly_accessible    = false
  
  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "Mon:04:00-Mon:05:00"
  
  skip_final_snapshot    = var.environment != "production"
  deletion_protection    = var.environment == "production"
  
  tags = {
    Name        = "${var.app_name}-db"
    Environment = var.environment
  }
}

# Security Group for RDS
resource "aws_security_group" "rds" {
  name   = "${var.app_name}-rds-sg"
  vpc_id = aws_vpc.main.id
  
  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

## 21.3 ECS Fargate Service

```hcl
# ECS Cluster
resource "aws_ecs_cluster" "main" {
  name = "${var.app_name}-cluster"
  
  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

# Task Definition
resource "aws_ecs_task_definition" "app" {
  family                   = "${var.app_name}-task"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = 256
  memory                   = 512
  execution_role_arn       = aws_iam_role.ecs_execution.arn
  task_role_arn            = aws_iam_role.ecs_task.arn
  
  container_definitions = jsonencode([
    {
      name      = "app"
      image     = "${aws_ecr_repository.app.repository_url}:latest"
      essential = true
      
      portMappings = [
        {
          containerPort = 3000
          protocol      = "tcp"
        }
      ]
      
      environment = [
        { name = "NODE_ENV", value = "production" },
        { name = "PORT", value = "3000" },
      ]
      
      secrets = [
        { name = "DATABASE_URL", valueFrom = aws_secretsmanager_secret.db_url.arn },
        { name = "JWT_SECRET", valueFrom = aws_secretsmanager_secret.jwt.arn },
      ]
      
      logConfiguration = {
        logDriver = "awslogs"
        options = {
          "awslogs-group"         = aws_cloudwatch_log_group.app.name
          "awslogs-region"        = var.aws_region
          "awslogs-stream-prefix" = "app"
        }
      }
    }
  ])
}

# ECS Service
resource "aws_ecs_service" "app" {
  name            = "${var.app_name}-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = 2
  launch_type     = "FARGATE"
  
  network_configuration {
    subnets         = aws_subnet.private[*].id
    security_groups = [aws_security_group.app.id]
  }
  
  load_balancer {
    target_group_arn = aws_lb_target_group.app.arn
    container_name   = "app"
    container_port   = 3000
  }
  
  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }
}
```

---

# 22. Security Hardening

## 22.1 Server Security Checklist

```javascript
const SERVER_SECURITY_CHECKLIST = {
  network: [
    'Use VPC with private subnets',
    'Configure security groups (principle of least privilege)',
    'Enable VPC Flow Logs',
    'Use NAT Gateway for outbound traffic from private subnets',
    'Enable AWS WAF for web applications',
  ],
  
  access: [
    'Disable root login for SSH',
    'Use SSH key authentication only',
    'Use bastion host for SSH access',
    'Enable MFA for AWS accounts',
    'Use IAM roles instead of access keys',
    'Rotate credentials regularly',
  ],
  
  application: [
    'Keep dependencies updated',
    'Use secrets manager for sensitive data',
    'Enable HTTPS everywhere',
    'Implement rate limiting',
    'Validate and sanitize all inputs',
    'Use prepared statements for SQL',
  ],
  
  monitoring: [
    'Enable CloudTrail for API auditing',
    'Set up CloudWatch alarms',
    'Configure GuardDuty for threat detection',
    'Enable access logging for S3 and ALB',
    'Set up alerts for security events',
  ],
  
  data: [
    'Encrypt data at rest (RDS, S3, EBS)',
    'Encrypt data in transit (TLS 1.2+)',
    'Enable RDS encryption',
    'Use KMS for key management',
    'Implement backup encryption',
  ],
};
```

## 22.2 Application Security Headers

```javascript
import helmet from 'helmet';

app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "'unsafe-inline'", "trusted-cdn.com"],
      styleSrc: ["'self'", "'unsafe-inline'", "fonts.googleapis.com"],
      imgSrc: ["'self'", "data:", "cdn.example.com"],
      fontSrc: ["'self'", "fonts.gstatic.com"],
      objectSrc: ["'none'"],
      upgradeInsecureRequests: [],
    },
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true,
  },
  referrerPolicy: { policy: 'strict-origin-when-cross-origin' },
  crossOriginResourcePolicy: { policy: 'same-origin' },
  crossOriginOpenerPolicy: { policy: 'same-origin' },
  crossOriginEmbedderPolicy: { policy: 'require-corp' },
}));

// Prevent clickjacking
app.use((req, res, next) => {
  res.setHeader('X-Frame-Options', 'DENY');
  next();
});

// Prevent MIME type sniffing
app.use((req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  next();
});
```

---

# 23. The Observability Stack

## 23.1 Logging with ELK Stack

```yaml
# docker-compose.yml - ELK Stack
version: '3.8'

services:
  elasticsearch:
    image: elasticsearch:8.10.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    volumes:
      - elasticsearch-data:/usr/share/elasticsearch/data
    ports:
      - "9200:9200"

  logstash:
    image: logstash:8.10.0
    volumes:
      - ./logstash/pipeline:/usr/share/logstash/pipeline
    ports:
      - "5044:5044"
    depends_on:
      - elasticsearch

  kibana:
    image: kibana:8.10.0
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    depends_on:
      - elasticsearch

volumes:
  elasticsearch-data:
```

```ruby
# logstash/pipeline/logstash.conf
input {
  beats {
    port => 5044
  }
}

filter {
  json {
    source => "message"
    target => "parsed"
  }
  
  date {
    match => ["[parsed][timestamp]", "ISO8601"]
    target => "@timestamp"
  }
  
  mutate {
    add_field => {
      "service" => "%{[parsed][service]}"
      "level" => "%{[parsed][level]}"
    }
  }
}

output {
  elasticsearch {
    hosts => ["elasticsearch:9200"]
    index => "logs-%{+YYYY.MM.dd}"
  }
}
```

## 23.2 Metrics with Prometheus & Grafana

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093

rule_files:
  - "alerts/*.yml"

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
  
  - job_name: 'api-servers'
    static_configs:
      - targets: ['api-1:3000', 'api-2:3000', 'api-3:3000']
    metrics_path: /metrics
  
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']
  
  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']
  
  - job_name: 'redis'
    static_configs:
      - targets: ['redis-exporter:9121']
```

## 23.3 Distributed Tracing with Jaeger

```javascript
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { JaegerExporter } from '@opentelemetry/exporter-jaeger';
import { Resource } from '@opentelemetry/resources';
import { SemanticResourceAttributes } from '@opentelemetry/semantic-conventions';

const jaegerExporter = new JaegerExporter({
  endpoint: 'http://jaeger:14268/api/traces',
});

const sdk = new NodeSDK({
  resource: new Resource({
    [SemanticResourceAttributes.SERVICE_NAME]: 'api-service',
    [SemanticResourceAttributes.SERVICE_VERSION]: '1.0.0',
  }),
  traceExporter: jaegerExporter,
  instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();

// Graceful shutdown
process.on('SIGTERM', () => {
  sdk.shutdown()
    .then(() => console.log('Tracing terminated'))
    .catch((error) => console.log('Error terminating tracing', error))
    .finally(() => process.exit(0));
});
```

---

# 24. More System Design Case Studies

## 24.1 Design a File Storage System (like Dropbox)

```javascript
const FILE_STORAGE_DESIGN = {
  requirements: {
    functional: [
      'Upload/download files up to 10GB',
      'Sync files across devices',
      'Share files with others',
      'File versioning',
      'Search files by name',
    ],
    nonFunctional: [
      '99.99% availability',
      'Eventual consistency acceptable',
      'Low latency for metadata operations',
      'Handle 100M users',
    ],
  },
  
  components: {
    metadataService: {
      purpose: 'Store file metadata, sharing, versions',
      storage: 'PostgreSQL with read replicas',
      caching: 'Redis for hot metadata',
    },
    
    blockServer: {
      purpose: 'Handle file uploads/downloads',
      chunking: 'Split files into 4MB blocks',
      deduplication: 'Content-addressable storage (hash-based)',
      storage: 'S3 or distributed file system',
    },
    
    syncService: {
      purpose: 'Track file changes and sync',
      mechanism: 'Long polling or WebSocket for real-time',
      conflict: 'Last-writer-wins with version history',
    },
    
    notificationService: {
      purpose: 'Notify devices of changes',
      mechanism: 'Message queue (SQS) + push notifications',
    },
  },
  
  dataFlow: {
    upload: `
      1. Client chunks file into 4MB blocks
      2. Client sends metadata to API
      3. API returns presigned URLs for each block
      4. Client uploads blocks directly to S3
      5. Client confirms upload complete
      6. API updates metadata, notifies other devices
    `,
    
    download: `
      1. Client requests file metadata
      2. API returns block list with presigned URLs
      3. Client downloads blocks in parallel
      4. Client reassembles file locally
    `,
    
    sync: `
      1. Client maintains local state with versions
      2. Client polls or receives push for changes
      3. Client downloads only changed blocks
      4. Client applies changes locally
    `,
  },
  
  scalingStrategies: [
    'Shard metadata by user ID',
    'Use CDN for popular shared files',
    'Compress blocks before storage',
    'Use erasure coding for durability',
    'Geographic replication for availability',
  ],
};
```

## 24.2 Design a Payment System

```javascript
const PAYMENT_SYSTEM_DESIGN = {
  requirements: {
    functional: [
      'Process credit card payments',
      'Support multiple currencies',
      'Handle refunds',
      'Transaction history',
      'Fraud detection',
    ],
    nonFunctional: [
      'High availability (99.99%)',
      'Strong consistency for transactions',
      'PCI DSS compliance',
      'Audit trail for all operations',
    ],
  },
  
  components: {
    paymentGateway: {
      purpose: 'Interface with payment processors',
      providers: 'Stripe, PayPal, Adyen',
      pattern: 'Strategy pattern for multiple providers',
    },
    
    transactionService: {
      purpose: 'ACID transactions with idempotency',
      storage: 'PostgreSQL with strong consistency',
      pattern: 'Saga pattern for distributed transactions',
    },
    
    fraudDetection: {
      purpose =: 'Real-time risk scoring',
      features: 'IP geolocation, velocity checks, ML models',
      action: 'Block, review, or approve',
    },
    
    ledger: {
      purpose: 'Double-entry bookkeeping',
      storage: 'Append-only log (immutable)',
      reconciliation: 'Daily/hourly balance checks',
    },
    
    notificationService: {
      purpose: 'Payment confirmations, receipts',
      channels: 'Email, SMS, webhooks',
    },
  },
  
  transactionFlow: `
    1. Client submits payment request with idempotency key
    2. Fraud check (async, may block)
    3. Create pending transaction in DB
    4. Call payment processor (Stripe)
    5. Handle response:
       - Success: Update transaction, credit ledger
       - Failure: Update transaction status
       - Timeout: Retry with idempotency key
    6. Send confirmation to customer
    7. Webhook to merchant if applicable
  `,
  
  failureHandling: {
    retries: 'Exponential backoff with jitter',
    idempotency: 'Store idempotency key → result mapping',
    timeout: 'Check transaction status before retrying',
    deadLetter: 'Manual review for stuck transactions',
  },
  
  security: [
    'Never store raw card numbers (use tokens)',
    'Encrypt sensitive data at rest and transit',
    'Log all access (audit trail)',
    'Network segmentation (PCI DSS)',
    'Regular penetration testing',
  ],
};
```

## 24.3 Design a Search System (like Elasticsearch)

```javascript
const SEARCH_SYSTEM_DESIGN = {
  components: {
    indexer: {
      purpose: 'Build inverted index from documents',
      process: `
        1. Tokenize document text
        2. Apply analyzers (lowercase, stemming, stop words)
        3. Build inverted index (term → doc IDs)
        4. Store term frequencies and positions
      `,
    },
    
    queryProcessor: {
      purpose: 'Parse and execute search queries',
      features: [
        'Boolean queries (AND, OR, NOT)',
        'Phrase queries ("exact match")',
        'Fuzzy matching (typo tolerance)',
        'Faceted search (filters)',
      ],
    },
    
    ranker: {
      purpose: 'Score and rank results',
      algorithms: [
        'TF-IDF (term frequency × inverse document frequency)',
        'BM25 (improved TF-IDF)',
        'Custom scoring with boost factors',
      ],
    },
    
    storage: {
      index: 'Inverted index in memory or SSD',
      documents: 'Original documents in separate store',
      sharding: 'Partition by document ID or term',
    },
  },
  
  invertedIndex: `
    // Example inverted index structure
    {
      "hello": {
        "doc_freq": 3,
        "postings": [
          { docId: 1, positions: [0, 15], tf: 2 },
          { docId: 5, positions: [3], tf: 1 },
          { docId: 9, positions: [0, 7, 22], tf: 3 },
        ]
      },
      "world": {
        "doc_freq": 2,
        "postings": [
          { docId: 1, positions: [1], tf: 1 },
          { docId: 9, positions: [1], tf: 1 },
        ]
      }
    }
    
    // Query "hello world" finds docs 1 and 9 (both have both terms)
  `,
  
  scaling: {
    sharding: 'Distribute documents across shards',
    replication: 'Replicate each shard for availability',
    query: 'Fan-out query to all shards, merge results',
  },
};
```

---

# 25. More System Design Interview Questions

## Q10: How would you design a system that handles 1 billion write requests per day?

```javascript
const HIGH_WRITE_THROUGHPUT_DESIGN = {
  scale: {
    daily: '1 billion writes',
    perSecond: '~11,500 writes/sec (peak: 2-3x)',
  },
  
  strategies: {
    writeAheadLog: {
      idea: 'Append-only writes, batch to storage',
      implementation: 'Kafka as write buffer',
      benefit: 'Sequential writes are fast',
    },
    
    sharding: {
      idea: 'Distribute writes across multiple nodes',
      key: 'Choose shard key that distributes evenly',
      nodes: '~20-50 database nodes',
    },
    
    asyncProcessing: {
      idea: 'Accept write, process later',
      implementation: 'Queue (SQS/Kafka) + workers',
      tradeoff: 'Eventually consistent',
    },
    
    noSQL: {
      idea: 'Use Cassandra/DynamoDB for high writes',
      benefit: 'Designed for write-heavy workloads',
    },
    
    batching: {
      idea: 'Group writes together',
      implementation: 'Buffer in memory, flush periodically',
      benefit: 'Reduce I/O operations',
    },
  },
  
  architecture: `
    Client → Load Balancer → API Servers
                                ↓
                             Kafka
                                ↓
                           Consumers
                                ↓
                    Sharded Database Cluster
  `,
};
```

## Q11: Explain idempotency and how to implement it

```javascript
const IDEMPOTENCY = {
  definition: 'Operation can be applied multiple times with same result',
  
  whyNeeded: [
    'Network failures (request sent, response lost)',
    'Client retries',
    'Duplicate webhook deliveries',
  ],
  
  implementation: {
    idempotencyKey: `
      // Client sends unique key with request
      POST /payments
      Idempotency-Key: abc-123-def
      
      // Server stores key → result
      if (await redis.exists('idempotency:abc-123-def')) {
        return await redis.get('idempotency:abc-123-def');
      }
      
      const result = await processPayment(data);
      await redis.setex('idempotency:abc-123-def', 86400, result);
      return result;
    `,
    
    naturalIdempotency: `
      // Some operations are naturally idempotent
      DELETE /users/123  // Deleting same user twice = same result
      PUT /users/123 { name: "John" }  // Same update = same result
      
      // POST is NOT idempotent by default
      POST /orders  // Creates new order each time
    `,
    
    databaseLevel: `
      // Use unique constraints
      INSERT INTO payments (idempotency_key, ...) 
      VALUES ('abc-123', ...)
      ON CONFLICT (idempotency_key) DO NOTHING;
    `,
  },
  
  keyGeneration: [
    'UUID v4 (random)',
    'Hash of request body',
    'Client + timestamp + random',
    'User-provided (cart_id, order_id)',
  ],
};
```

## Q12: What is eventual consistency and when is it acceptable?

```javascript
const EVENTUAL_CONSISTENCY = {
  definition: 'System will become consistent given enough time',
  
  vsStrongConsistency: {
    strong: 'Read returns most recent write',
    eventual: 'Read may return stale data, will converge',
  },
  
  whenAcceptable: [
    'Social media feeds (seeing post few seconds late is OK)',
    'Product reviews (slight delay is fine)',
    'Analytics data (aggregates can tolerate delay)',
    'Recommendation systems',
    'Caching layers',
  ],
  
  whenNotAcceptable: [
    'Banking transactions (balance must be accurate)',
    'Inventory for limited items',
    'Booking systems (double booking)',
    'User authentication state',
  ],
  
  implementation: `
    // Write to primary, async replicate
    await primaryDb.write(data);
    messageQueue.publish('replicate', data);
    
    // Read from replica (may be stale)
    const data = await replicaDb.read(id);
    
    // Or read-your-writes consistency
    const writeId = await primaryDb.write(data);
    await waitForReplication(writeId, replicaDb);
    const data = await replicaDb.read(id);
  `,
  
  handlingStaleReads: [
    'Version numbers (reject if stale)',
    'Read-repair (update stale replica on read)',
    'Anti-entropy (background sync)',
    'Quorum reads (read from majority)',
  ],
};
```

---

# 26. Quick Reference Cheat Sheets

## 26.1 HTTP Status Codes

```javascript
const HTTP_STATUS_CODES = {
  '2xx': {
    200: 'OK - Success',
    201: 'Created - Resource created',
    202: 'Accepted - Processing (async)',
    204: 'No Content - Success, no body',
  },
  
  '3xx': {
    301: 'Moved Permanently',
    302: 'Found (temporary redirect)',
    304: 'Not Modified (cache valid)',
  },
  
  '4xx': {
    400: 'Bad Request - Invalid input',
    401: 'Unauthorized - Not authenticated',
    403: 'Forbidden - Not authorized',
    404: 'Not Found',
    409: 'Conflict - Resource conflict',
    422: 'Unprocessable Entity - Validation failed',
    429: 'Too Many Requests - Rate limited',
  },
  
  '5xx': {
    500: 'Internal Server Error',
    502: 'Bad Gateway - Upstream error',
    503: 'Service Unavailable - Maintenance/overload',
    504: 'Gateway Timeout - Upstream timeout',
  },
};
```

## 26.2 Common CLI Commands

```bash
# Docker
docker ps                  # List running containers
docker logs -f <container> # Follow logs
docker exec -it <c> sh     # Shell into container
docker system prune -a     # Clean up everything

# Kubernetes
kubectl get pods -n <ns>   # List pods
kubectl describe pod <p>   # Pod details
kubectl logs -f <pod>      # Follow logs
kubectl exec -it <p> -- sh # Shell into pod
kubectl rollout restart    # Restart deployment

# Database
psql -U user -d db         # Connect to Postgres
pg_dump db > backup.sql    # Backup database
pg_restore < backup.sql    # Restore database

# Redis
redis-cli                  # Connect to Redis
redis-cli INFO             # Server info
redis-cli MONITOR          # Watch all commands

# Git
git log --oneline -10      # Recent commits
git reflog                 # Recovery history
git stash                  # Stash changes
git cherry-pick <commit>   # Apply specific commit
```

---

# 17. Kubernetes Deep Dive

## 17.1 Pod Configuration Best Practices

```yaml
# production-ready-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
  labels:
    app: my-app
    environment: production
spec:
  # Security context for the pod
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  
  containers:
    - name: app
      image: myregistry/myapp:v1.2.3
      imagePullPolicy: Always
      
      # Security context for container
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      
      # Resource limits (required for production!)
      resources:
        requests:
          memory: "256Mi"
          cpu: "100m"
        limits:
          memory: "512Mi"
          cpu: "500m"
      
      # Port configuration
      ports:
        - containerPort: 8080
          protocol: TCP
          name: http
      
      # Probes for health checking
      livenessProbe:
        httpGet:
          path: /health
          port: 8080
        initialDelaySeconds: 30
        periodSeconds: 10
        timeoutSeconds: 5
        failureThreshold: 3
      
      readinessProbe:
        httpGet:
          path: /health/ready
          port: 8080
        initialDelaySeconds: 5
        periodSeconds: 5
        timeoutSeconds: 3
        failureThreshold: 3
      
      startupProbe:
        httpGet:
          path: /health
          port: 8080
        failureThreshold: 30
        periodSeconds: 10
      
      # Environment variables
      env:
        - name: NODE_ENV
          value: "production"
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secrets
              key: password
        - name: API_KEY
          valueFrom:
            secretKeyRef:
              name: api-secrets
              key: key
      
      # Mount volumes
      volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: config
          mountPath: /app/config
          readOnly: true
  
  # Volume definitions
  volumes:
    - name: tmp
      emptyDir: {}
    - name: config
      configMap:
        name: app-config
  
  # Affinity rules for pod scheduling
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchLabels:
                app: my-app
            topologyKey: kubernetes.io/hostname
  
  # Tolerations for node taints
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "app"
      effect: "NoSchedule"
```

## 17.2 Horizontal Pod Autoscaler

```yaml
# hpa.yaml - Auto-scale based on CPU/memory or custom metrics
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: app-deployment
  
  minReplicas: 3
  maxReplicas: 50
  
  metrics:
    # Scale on CPU
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    
    # Scale on memory
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
    
    # Scale on custom metric (requests per second)
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: 1000
  
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5 min before scaling down
      policies:
        - type: Percent
          value: 10
          periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0  # Scale up immediately
      policies:
        - type: Percent
          value: 100
          periodSeconds: 15
        - type: Pods
          value: 4
          periodSeconds: 15
      selectPolicy: Max
```

## 17.3 Service Mesh with Istio (Overview)

```yaml
# Virtual Service for traffic routing
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: my-app
spec:
  hosts:
    - my-app
  http:
    # A/B testing: 90% to v1, 10% to v2
    - route:
        - destination:
            host: my-app
            subset: v1
          weight: 90
        - destination:
            host: my-app
            subset: v2
          weight: 10
      
      # Retry policy
      retries:
        attempts: 3
        perTryTimeout: 2s
        retryOn: 5xx,reset,connect-failure
      
      # Timeout
      timeout: 30s

---
# Destination Rule for load balancing
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: my-app
spec:
  host: my-app
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: UPGRADE
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000
    
    loadBalancer:
      simple: LEAST_REQUEST
    
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 60s
      maxEjectionPercent: 50
  
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
```

---

# 18. Cloud Architecture Patterns

## 18.1 Multi-Region Architecture

```
                        ┌─────────────────┐
                        │   Global Load   │
                        │    Balancer     │
                        │  (Route53/CF)   │
                        └────────┬────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
              ▼                  ▼                  ▼
      ┌───────────────┐  ┌───────────────┐  ┌───────────────┐
      │  Region: US   │  │ Region: EU    │  │ Region: Asia  │
      │               │  │               │  │               │
      │ ┌───────────┐ │  │ ┌───────────┐ │  │ ┌───────────┐ │
      │ │    ALB    │ │  │ │    ALB    │ │  │ │    ALB    │ │
      │ └─────┬─────┘ │  │ └─────┬─────┘ │  │ └─────┬─────┘ │
      │       │       │  │       │       │  │       │       │
      │ ┌─────┴─────┐ │  │ ┌─────┴─────┐ │  │ ┌─────┴─────┐ │
      │ │  EKS/EC2  │ │  │ │  EKS/EC2  │ │  │ │  EKS/EC2  │ │
      │ └─────┬─────┘ │  │ └─────┬─────┘ │  │ └─────┬─────┘ │
      │       │       │  │       │       │  │       │       │
      │ ┌─────┴─────┐ │  │ ┌─────┴─────┐ │  │ ┌─────┴─────┐ │
      │ │  Aurora   │◄├──┼─┤  Aurora   │◄├──┼─┤  Aurora   │ │
      │ │  (Primary)│ │  │ │ (Replica) │ │  │ │ (Replica) │ │
      │ └───────────┘ │  │ └───────────┘ │  │ └───────────┘ │
      └───────────────┘  └───────────────┘  └───────────────┘

Key Components:
- Route53 with latency-based routing
- CloudFront for static content (edge caching)
- Aurora Global Database (cross-region replication)
- S3 Cross-Region Replication for assets
- ElastiCache Global Datastore
```

## 18.2 Event-Driven Architecture

```
                    ┌──────────────────────┐
                    │     API Gateway      │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │  Lambda / ECS Task   │
                    │  (Event Producer)    │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │     Amazon SNS       │
                    │   (Fan-out topic)    │
                    └──────────┬───────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         │                     │                     │
         ▼                     ▼                     ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│    SQS       │      │    SQS       │      │    SQS       │
│ Order Queue  │      │ Email Queue  │      │Analytics Queue│
└──────┬───────┘      └──────┬───────┘      └──────┬───────┘
       │                     │                     │
       ▼                     ▼                     ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   Lambda     │      │   Lambda     │      │   Lambda     │
│(Order Proc)  │      │ (Send Email) │      │ (Analytics)  │
└──────────────┘      └──────────────┘      └──────────────┘

Benefits:
- Loose coupling between services
- Independent scaling
- Fault isolation
- Event replay capability
```

## 18.3 Zero-Trust Security Architecture

```javascript
const ZERO_TRUST_PRINCIPLES = {
    neverTrust: {
        description: "Never trust, always verify",
        implementation: [
            "Authenticate every request (not just at perimeter)",
            "Use short-lived tokens (not long-lived sessions)",
            "Verify device health",
            "Check user context (location, time, behavior)",
        ],
    },
    
    leastPrivilege: {
        description: "Grant minimum permissions needed",
        implementation: [
            "Use IAM roles, not access keys",
            "Scope permissions per service, not per account",
            "Rotate credentials automatically",
            "Audit and revoke unused permissions",
        ],
    },
    
    assumeBreach: {
        description: "Design as if attacker is already inside",
        implementation: [
            "Encrypt data at rest AND in transit",
            "Segment networks (micro-segmentation)",
            "Log and monitor everything",
            "Regular security audits and penetration testing",
        ],
    },
    
    architectureExample: `
        External Request
             │
        ┌────▼────┐
        │  WAF    │  ← Web Application Firewall
        └────┬────┘
             │
        ┌────▼────┐
        │  CDN    │  ← TLS termination, DDoS protection
        └────┬────┘
             │
        ┌────▼────┐
        │  API    │  ← Rate limiting, request validation
        │ Gateway │
        └────┬────┘
             │
        ┌────▼────┐
        │  Auth   │  ← mTLS, JWT validation, scope check
        │ Service │
        └────┬────┘
             │
        ┌────▼────┐
        │ Service │  ← Service-to-service mTLS
        │  Mesh   │
        └────┬────┘
             │
        ┌────▼────┐
        │Database │  ← Row-level security, encrypted
        └─────────┘
    `,
};
```

---

# 19. Performance Tuning

## 19.1 Database Performance

```sql
-- Query optimization checklist

-- 1. Identify slow queries
SELECT 
    query,
    calls,
    total_time / 1000 as total_seconds,
    mean_time,
    rows
FROM pg_stat_statements
ORDER BY total_time DESC
LIMIT 20;

-- 2. Analyze query plan
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) 
SELECT * FROM orders 
WHERE user_id = 123 
AND created_at > '2024-01-01'
ORDER BY created_at DESC
LIMIT 10;

-- 3. Create appropriate indexes
-- Single column index
CREATE INDEX CONCURRENTLY idx_orders_user_id 
ON orders(user_id);

-- Composite index (order matters!)
CREATE INDEX CONCURRENTLY idx_orders_user_date 
ON orders(user_id, created_at DESC);

-- Partial index (for specific conditions)
CREATE INDEX CONCURRENTLY idx_orders_pending 
ON orders(created_at)
WHERE status = 'pending';

-- 4. Use covering indexes to avoid table lookups
CREATE INDEX CONCURRENTLY idx_orders_covering 
ON orders(user_id) 
INCLUDE (status, total_amount, created_at);

-- 5. Analyze and vacuum regularly
ANALYZE orders;
VACUUM (VERBOSE, ANALYZE) orders;
```

## 19.2 Application Performance

```javascript
// Performance optimization patterns

const PERFORMANCE_PATTERNS = {
    caching: {
        levels: [
            "1. CDN (static assets, 95% of requests)",
            "2. API Gateway cache (GET requests)",
            "3. Application cache (Redis)",
            "4. Database query cache",
        ],
        
        cacheInvalidation: `
            // Cache-aside pattern with TTL
            async function getUser(userId) {
                const cacheKey = \`user:\${userId}\`;
                
                // Try cache first
                const cached = await redis.get(cacheKey);
                if (cached) return JSON.parse(cached);
                
                // Cache miss - fetch from DB
                const user = await db.users.findById(userId);
                
                // Store in cache with TTL
                await redis.setex(cacheKey, 300, JSON.stringify(user));
                
                return user;
            }
            
            // Invalidate on update
            async function updateUser(userId, data) {
                await db.users.update(userId, data);
                await redis.del(\`user:\${userId}\`);
            }
        `,
    },
    
    connectionPooling: {
        database: `
            const pool = new Pool({
                min: 5,
                max: 20,
                idleTimeoutMillis: 30000,
                connectionTimeoutMillis: 5000,
            });
            
            // Always use pool.query() not pool.connect()
            // Connection is automatically returned to pool
        `,
        
        http: `
            // Reuse HTTP connections (keep-alive)
            const agent = new https.Agent({
                keepAlive: true,
                maxSockets: 50,
                maxFreeSockets: 10,
            });
            
            fetch(url, { agent });
        `,
    },
    
    batchingAndBuffering: `
        // Instead of N individual database calls
        // BAD:
        for (const id of userIds) {
            await db.users.findById(id);
        }
        
        // GOOD: Single batch query
        await db.users.findByIds(userIds);
        
        // Buffering writes
        class WriteBuffer {
            private buffer = [];
            
            add(item) {
                this.buffer.push(item);
                if (this.buffer.length >= 100) {
                    this.flush();
                }
            }
            
            async flush() {
                if (this.buffer.length === 0) return;
                await db.batchInsert(this.buffer);
                this.buffer = [];
            }
        }
    `,
    
    asyncParallelization: `
        // BAD: Sequential calls
        const user = await getUser(id);
        const orders = await getOrders(id);
        const reviews = await getReviews(id);
        // Total time: sum of all calls
        
        // GOOD: Parallel calls
        const [user, orders, reviews] = await Promise.all([
            getUser(id),
            getOrders(id),
            getReviews(id),
        ]);
        // Total time: longest call only
    `,
};
```

---

# 20. System Design Case Studies (Extended)

## Case Study 4: Design a Chat Application (WhatsApp-like)

```
Requirements:
- 1:1 and group chats
- Message delivery status (sent, delivered, read)
- Presence (online/offline/last seen)
- Push notifications
- End-to-end encryption
- 100 million DAU

Architecture:

┌─────────────────────────────────────────────────────────────────┐
│                        Mobile/Web Client                        │
└─────────────────────────────┬───────────────────────────────────┘
                              │ WebSocket
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    WebSocket Gateway Cluster                     │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │Gateway 1│ │Gateway 2│ │Gateway 3│ │Gateway 4│ │Gateway N│   │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│   Message     │    │   Presence    │    │     Push      │
│   Service     │    │   Service     │    │   Notification│
└───────┬───────┘    └───────┬───────┘    └───────┬───────┘
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│  Cassandra    │    │    Redis      │    │  Firebase/    │
│  (Messages)   │    │  (Presence)   │    │     APNs      │
└───────────────┘    └───────────────┘    └───────────────┘

Key Decisions:

1. WebSocket Connection Management:
   - Each gateway maintains ~100K connections
   - Connection state stored in Redis for cross-gateway routing
   - Horizontal scaling with consistent hashing

2. Message Flow:
   User A → Gateway → Message Service → Cassandra → Gateway → User B
                   ↓
              Redis Pub/Sub (for cross-gateway delivery)

3. Message Storage (Cassandra Schema):
   CREATE TABLE messages (
     chat_id UUID,
     message_id TIMEUUID,
     sender_id UUID,
     content TEXT,
     status TEXT,  -- sent, delivered, read
     created_at TIMESTAMP,
     PRIMARY KEY ((chat_id), message_id)
   ) WITH CLUSTERING ORDER BY (message_id DESC);

4. Presence System:
   - Heartbeat every 30 seconds
   - Redis TTL for auto-offline detection
   - Presence changes broadcast via Pub/Sub

5. Delivery Receipts:
   - 'sent' when server receives message
   - 'delivered' when recipient's device acknowledges
   - 'read' when user opens the chat

Scale Calculations:
- 100M DAU × 50 messages/day = 5B messages/day
- 5B / 86400 ≈ 58K messages/second
- Each message ~1KB = 5TB storage/day
```

## Case Study 5: Design a Ride-Sharing Service (Uber-like)

```
Requirements:
- Match riders with nearby drivers
- Real-time location tracking
- Dynamic pricing
- ETA calculation
- Payment processing
- 10+ million rides/day

Architecture:

                     ┌────────────────────┐
                     │   API Gateway      │
                     │   (Kong / AWS)     │
                     └─────────┬──────────┘
                               │
     ┌─────────────────────────┼─────────────────────────┐
     │                         │                         │
     ▼                         ▼                         ▼
┌──────────┐            ┌──────────┐            ┌──────────┐
│  Rider   │            │  Driver  │            │  Match   │
│ Service  │            │ Service  │            │ Service  │
└────┬─────┘            └────┬─────┘            └────┬─────┘
     │                       │                       │
     └───────────┬───────────┼───────────────────────┘
                 │           │
                 ▼           ▼
         ┌───────────────────────────┐
         │      Location Service     │
         │    (Geospatial Index)     │
         └───────────┬───────────────┘
                     │
         ┌───────────┴───────────┐
         ▼                       ▼
   ┌──────────┐           ┌──────────┐
   │  Redis   │           │PostgreSQL│
   │ (H3 Geo) │           │+PostGIS  │
   └──────────┘           └──────────┘

Location Service Implementation:

// Using H3 for geo-indexing (Uber's hexagonal grid)
import { geoToH3, kRing } from 'h3-js';

class LocationService {
    private redis: Redis;
    private resolution = 9; // ~174m hexagon
    
    async updateDriverLocation(
        driverId: string,
        lat: number,
        lng: number
    ) {
        const h3Index = geoToH3(lat, lng, this.resolution);
        
        // Store driver in their current hex
        await this.redis.geoadd(
            `drivers:active`,
            lng, lat, driverId
        );
        
        // Also store in H3 index for fast lookup
        await this.redis.sadd(`hex:${h3Index}`, driverId);
        
        // Set TTL to auto-remove inactive drivers
        await this.redis.setex(`driver:${driverId}:location`, 60, 
            JSON.stringify({ lat, lng, h3: h3Index })
        );
    }
    
    async findNearbyDrivers(
        lat: number,
        lng: number,
        radiusKm: number
    ): Promise<Driver[]> {
        const h3Index = geoToH3(lat, lng, this.resolution);
        
        // Get neighboring hexagons based on radius
        const rings = Math.ceil(radiusKm * 1000 / 174); // 174m per hex
        const hexagons = kRing(h3Index, rings);
        
        // Get all driver IDs from hexagons
        const driverIds = await Promise.all(
            hexagons.map(hex => this.redis.smembers(`hex:${hex}`))
        );
        
        // Get driver details and calculate distances
        const uniqueIds = [...new Set(driverIds.flat())];
        const drivers = await this.getDriversWithDistance(uniqueIds, lat, lng);
        
        return drivers
            .filter(d => d.distance <= radiusKm)
            .sort((a, b) => a.distance - b.distance);
    }
}

// Matching Algorithm
async function matchRideRequest(request: RideRequest): Promise<Driver | null> {
    const nearbyDrivers = await locationService.findNearbyDrivers(
        request.pickupLat,
        request.pickupLng,
        5 // 5km radius
    );
    
    // Apply filters
    const eligibleDrivers = nearbyDrivers.filter(driver => 
        driver.status === 'available' &&
        driver.vehicleType === request.vehicleType &&
        driver.rating >= 4.0
    );
    
    if (eligibleDrivers.length === 0) return null;
    
    // Score drivers (distance + rating + acceptance rate)
    const scoredDrivers = eligibleDrivers.map(driver => ({
        ...driver,
        score: calculateMatchScore(driver, request),
    }));
    
    // Send offer to best match
    const bestDriver = scoredDrivers.sort((a, b) => b.score - a.score)[0];
    
    return bestDriver;
}

// Dynamic Pricing (Surge)
function calculateSurgeMultiplier(
    area: string,
    currentDemand: number,
    currentSupply: number
): number {
    const demandSupplyRatio = currentDemand / Math.max(currentSupply, 1);
    
    if (demandSupplyRatio < 1.2) return 1.0;      // Normal
    if (demandSupplyRatio < 1.5) return 1.25;     // Light surge
    if (demandSupplyRatio < 2.0) return 1.5;      // Medium surge
    if (demandSupplyRatio < 3.0) return 2.0;      // High surge
    return 2.5;                                    // Max surge
}
```

---

# 21. More Interview Questions (Extended)

## Q13: How would you design a distributed rate limiter?

```javascript
const DISTRIBUTED_RATE_LIMITER = {
    requirements: [
        "Work across multiple servers",
        "Handle 100K+ requests per second",
        "Support multiple rate limit tiers",
        "Low latency impact",
        "Accurate (no over-limiting)",
    ],
    
    algorithms: {
        slidingWindowCounter: {
            description: "Combines fixed window simplicity with sliding window accuracy",
            implementation: `
                async function slidingWindowCounter(
                    key: string,
                    limit: number,
                    windowSizeMs: number
                ): Promise<{ allowed: boolean; remaining: number }> {
                    const now = Date.now();
                    const currentWindow = Math.floor(now / windowSizeMs);
                    const previousWindow = currentWindow - 1;
                    
                    const windowProgress = (now % windowSizeMs) / windowSizeMs;
                    
                    const currentKey = \`ratelimit:\${key}:\${currentWindow}\`;
                    const previousKey = \`ratelimit:\${key}:\${previousWindow}\`;
                    
                    const [previousCount, currentCount] = await redis.mget(
                        previousKey,
                        currentKey
                    );
                    
                    // Weighted count from previous window
                    const weightedPrevious = (parseInt(previousCount) || 0) * (1 - windowProgress);
                    const totalCount = weightedPrevious + (parseInt(currentCount) || 0);
                    
                    if (totalCount >= limit) {
                        return { allowed: false, remaining: 0 };
                    }
                    
                    // Increment current window
                    await redis.multi()
                        .incr(currentKey)
                        .expire(currentKey, windowSizeMs * 2 / 1000)
                        .exec();
                    
                    return { 
                        allowed: true, 
                        remaining: Math.floor(limit - totalCount - 1)
                    };
                }
            `,
            pros: ["Accurate", "Smooth rate"],
            cons: ["Slightly higher latency"],
        },
        
        tokenBucket: {
            description: "Tokens refill at a constant rate, requests consume tokens",
            implementation: `
                async function tokenBucket(
                    key: string,
                    capacity: number,     // Max tokens
                    refillRate: number,   // Tokens per second
                    tokensRequired: number = 1
                ): Promise<{ allowed: boolean; tokens: number }> {
                    const now = Date.now();
                    const bucketKey = \`bucket:\${key}\`;
                    
                    // Lua script for atomicity
                    const script = \`
                        local bucket = redis.call('HMGET', KEYS[1], 'tokens', 'lastRefill')
                        local tokens = tonumber(bucket[1]) or ARGV[1]
                        local lastRefill = tonumber(bucket[2]) or ARGV[4]
                        
                        local elapsed = (ARGV[4] - lastRefill) / 1000
                        tokens = math.min(
                            tonumber(ARGV[1]),
                            tokens + elapsed * tonumber(ARGV[2])
                        )
                        
                        local allowed = 0
                        if tokens >= tonumber(ARGV[3]) then
                            tokens = tokens - tonumber(ARGV[3])
                            allowed = 1
                        end
                        
                        redis.call('HMSET', KEYS[1], 
                            'tokens', tokens,
                            'lastRefill', ARGV[4])
                        redis.call('EXPIRE', KEYS[1], 3600)
                        
                        return {allowed, math.floor(tokens)}
                    \`;
                    
                    const [allowed, tokens] = await redis.eval(
                        script,
                        1,
                        bucketKey,
                        capacity,
                        refillRate,
                        tokensRequired,
                        now
                    );
                    
                    return { allowed: allowed === 1, tokens };
                }
            `,
            pros: ["Handles bursts", "Smooth over time"],
            cons: ["More complex"],
        },
    },
    
    scalingConsiderations: [
        "Use Redis Cluster for horizontal scaling",
        "Consider local caching with periodic sync",
        "Use hash slots for key distribution",
        "Monitor rate limiter latency",
    ],
};
```

## Q14: Explain event sourcing and when to use it

```javascript
const EVENT_SOURCING = {
    concept: {
        definition: "Store sequence of events instead of current state",
        traditionalVsEventSourcing: `
            Traditional:
            User table: { id: 1, balance: 150 }
            
            Event Sourcing:
            Events: [
                { type: 'AccountCreated', balance: 100, timestamp: T1 },
                { type: 'Deposited', amount: 100, timestamp: T2 },
                { type: 'Withdrawn', amount: 50, timestamp: T3 }
            ]
            Current state = replay(events) → balance: 150
        `,
    },
    
    benefits: [
        "Complete audit trail (know exactly what happened and when)",
        "Time travel debugging (replay to any point in time)",
        "Event replay (rebuild state, create new projections)",
        "Easier to reason about in complex domains",
        "Natural fit for distributed systems",
    ],
    
    challenges: [
        "Event schema evolution (versioning)",
        "Performance (rebuilding state from many events)",
        "Eventual consistency between event store and projections",
        "Complexity (CQRS often required)",
    ],
    
    whenToUse: [
        "Financial systems (need complete audit trail)",
        "Collaborative editing (Figma, Google Docs)",
        "Gaming (replay matches, undo/redo)",
        "Complex business domains with many state transitions",
    ],
    
    whenNotToUse: [
        "Simple CRUD applications",
        "When you don't need history",
        "Tight latency requirements for reads",
        "Small team without event sourcing experience",
    ],
    
    implementation: `
        // Event Store
        class EventStore {
            async append(streamId: string, events: Event[]) {
                // Optimistic concurrency with expected version
                await db.events.insertMany(
                    events.map((e, i) => ({
                        streamId,
                        version: expectedVersion + i + 1,
                        type: e.type,
                        data: e.data,
                        metadata: e.metadata,
                        timestamp: new Date(),
                    }))
                );
                
                // Publish to event bus
                await eventBus.publish(events);
            }
            
            async read(streamId: string, fromVersion = 0): Promise<Event[]> {
                return db.events.find({
                    streamId,
                    version: { $gt: fromVersion }
                }).sort({ version: 1 });
            }
            
            async rebuild<T>(
                streamId: string, 
                reducer: (state: T, event: Event) => T,
                initial: T
            ): Promise<T> {
                const events = await this.read(streamId);
                return events.reduce(reducer, initial);
            }
        }
        
        // Usage
        const bankAccount = await eventStore.rebuild(
            'account:123',
            (account, event) => {
                switch (event.type) {
                    case 'Deposited':
                        return { ...account, balance: account.balance + event.data.amount };
                    case 'Withdrawn':
                        return { ...account, balance: account.balance - event.data.amount };
                    default:
                        return account;
                }
            },
            { balance: 0 }
        );
    `,
};
```

---

# 22. More Coding Challenges (Extended)

## Challenge 8: Implement a Distributed Lock

```javascript
/**
 * Distributed lock using Redlock algorithm (Redis)
 * Ensures only one process can hold the lock across all nodes
 */

class DistributedLock {
    private redis: Redis;
    private lockKey: string;
    private lockValue: string;
    private ttlMs: number;
    
    constructor(
        redis: Redis,
        resourceName: string,
        ttlMs: number = 30000
    ) {
        this.redis = redis;
        this.lockKey = `lock:${resourceName}`;
        this.lockValue = crypto.randomUUID();
        this.ttlMs = ttlMs;
    }
    
    async acquire(): Promise<boolean> {
        // SET key value NX PX milliseconds
        // NX = only if not exists
        // PX = expire in milliseconds
        const result = await this.redis.set(
            this.lockKey,
            this.lockValue,
            'PX', this.ttlMs,
            'NX'
        );
        
        return result === 'OK';
    }
    
    async release(): Promise<boolean> {
        // Only release if we own the lock (compare value)
        // Must be atomic - use Lua script
        const script = `
            if redis.call('get', KEYS[1]) == ARGV[1] then
                return redis.call('del', KEYS[1])
            else
                return 0
            end
        `;
        
        const result = await this.redis.eval(
            script,
            1,
            this.lockKey,
            this.lockValue
        );
        
        return result === 1;
    }
    
    async extend(additionalMs: number): Promise<boolean> {
        // Extend TTL only if we still own the lock
        const script = `
            if redis.call('get', KEYS[1]) == ARGV[1] then
                return redis.call('pexpire', KEYS[1], ARGV[2])
            else
                return 0
            end
        `;
        
        const result = await this.redis.eval(
            script,
            1,
            this.lockKey,
            this.lockValue,
            this.ttlMs + additionalMs
        );
        
        return result === 1;
    }
    
    // Utility: acquire with retry
    async acquireWithRetry(
        maxAttempts = 10,
        retryDelayMs = 200
    ): Promise<boolean> {
        for (let attempt = 1; attempt <= maxAttempts; attempt++) {
            if (await this.acquire()) {
                return true;
            }
            
            if (attempt < maxAttempts) {
                // Random jitter to avoid thundering herd
                const jitter = Math.random() * 100;
                await new Promise(r => setTimeout(r, retryDelayMs + jitter));
            }
        }
        
        return false;
    }
}

// Usage pattern: lock with auto-extension
async function withLock<T>(
    redis: Redis,
    resourceName: string,
    fn: () => Promise<T>,
    options: { ttlMs?: number; maxWaitMs?: number } = {}
): Promise<T> {
    const { ttlMs = 30000, maxWaitMs = 60000 } = options;
    const lock = new DistributedLock(redis, resourceName, ttlMs);
    
    const maxAttempts = Math.ceil(maxWaitMs / 200);
    const acquired = await lock.acquireWithRetry(maxAttempts);
    
    if (!acquired) {
        throw new Error(`Could not acquire lock for ${resourceName}`);
    }
    
    // Auto-extend lock while processing
    let extending = true;
    const extender = async () => {
        while (extending) {
            await new Promise(r => setTimeout(r, ttlMs / 2));
            if (extending) {
                await lock.extend(ttlMs);
            }
        }
    };
    extender(); // Start extension loop
    
    try {
        return await fn();
    } finally {
        extending = false;
        await lock.release();
    }
}

// Example: Preventing double-spend
await withLock(redis, `payment:${orderId}`, async () => {
    // Only one process can process this payment at a time
    const order = await getOrder(orderId);
    if (order.paymentStatus !== 'pending') {
        throw new Error('Order already processed');
    }
    
    await processPayment(order);
    await updateOrderStatus(orderId, 'paid');
});
```

## Challenge 9: Implement a Fan-Out Worker

```javascript
/**
 * Fan-out pattern: Distribute work to multiple workers
 * then collect and aggregate results
 */

interface Task<T> {
    id: string;
    data: T;
}

interface WorkResult<R> {
    taskId: string;
    result?: R;
    error?: string;
}

class FanOutOrchestrator<T, R> {
    private taskQueue: Queue;
    private resultQueue: Queue;
    private pendingTasks: Map<string, { 
        resolve: (results: WorkResult<R>[]) => void;
        results: WorkResult<R>[];
        expectedCount: number;
        timeout: NodeJS.Timeout;
    }> = new Map();
    
    constructor(
        private redis: Redis,
        private workerCount: number = 4,
        private timeoutMs: number = 60000
    ) {
        this.taskQueue = new Queue('fan-out-tasks', { connection: redis });
        this.resultQueue = new Queue('fan-out-results', { connection: redis });
        
        this.startResultCollector();
    }
    
    async distribute(
        jobId: string,
        tasks: Task<T>[]
    ): Promise<WorkResult<R>[]> {
        return new Promise((resolve, reject) => {
            // Register pending job
            const timeout = setTimeout(() => {
                const pending = this.pendingTasks.get(jobId);
                if (pending) {
                    this.pendingTasks.delete(jobId);
                    resolve(pending.results); // Return partial results on timeout
                }
            }, this.timeoutMs);
            
            this.pendingTasks.set(jobId, {
                resolve,
                results: [],
                expectedCount: tasks.length,
                timeout,
            });
            
            // Distribute tasks to workers
            tasks.forEach(task => {
                this.taskQueue.add(jobId, {
                    ...task,
                    jobId,
                });
            });
        });
    }
    
    private startResultCollector() {
        const worker = new Worker(
            'fan-out-results',
            async (job) => {
                const result: WorkResult<R> = job.data;
                const jobId = job.name;
                
                const pending = this.pendingTasks.get(jobId);
                if (!pending) return;
                
                pending.results.push(result);
                
                // Check if all results collected
                if (pending.results.length >= pending.expectedCount) {
                    clearTimeout(pending.timeout);
                    this.pendingTasks.delete(jobId);
                    pending.resolve(pending.results);
                }
            },
            { connection: this.redis }
        );
    }
    
    // Create workers that process tasks
    createWorkers(processor: (task: Task<T>) => Promise<R>) {
        for (let i = 0; i < this.workerCount; i++) {
            new Worker(
                'fan-out-tasks',
                async (job) => {
                    const task: Task<T> & { jobId: string } = job.data;
                    
                    try {
                        const result = await processor(task);
                        
                        // Send result back
                        await this.resultQueue.add(task.jobId, {
                            taskId: task.id,
                            result,
                        });
                    } catch (error) {
                        await this.resultQueue.add(task.jobId, {
                            taskId: task.id,
                            error: error.message,
                        });
                    }
                },
                { 
                    connection: this.redis,
                    concurrency: 5,
                }
            );
        }
    }
}

// Usage: Process 1000 URLs in parallel
const orchestrator = new FanOutOrchestrator<
    { url: string },
    { status: number; size: number }
>(redis, 10);

orchestrator.createWorkers(async (task) => {
    const response = await fetch(task.data.url);
    return {
        status: response.status,
        size: parseInt(response.headers.get('content-length') || '0'),
    };
});

const urls = Array.from({ length: 1000 }, (_, i) => ({
    id: `url-${i}`,
    data: { url: `https://example.com/page/${i}` },
}));

const results = await orchestrator.distribute('batch-1', urls);
console.log(`Processed ${results.length} URLs`);
console.log(`Successful: ${results.filter(r => !r.error).length}`);
```

---

**🎉 Complete Backend Interview Guide Finished!**

This comprehensive 5-part guide covers everything you need for backend interviews:

**Part 1: Node.js & Express.js**
- Event loop, V8 engine, streams
- Express middleware, routing, authentication
- Security, testing, WebSockets, GraphQL
- Process management, clustering, debugging

**Part 2: Database & ORM**
- SQL, PostgreSQL, transactions
- Sequelize, Prisma, MongoDB
- Indexing, replication, sharding
- Stored procedures, triggers, full-text search

**Part 3: Redis & Background Jobs**
- Caching strategies, sessions
- BullMQ, Pub/Sub, Kafka
- Distributed locking, Lua scripts
- Event sourcing, CQRS, real-time analytics

**Part 4: Python & FastAPI**
- Async Python, type hints
- Pydantic, SQLAlchemy, Alembic
- WebSockets, GraphQL, security
- Production deployment, monitoring

**Part 5: DevOps & System Design**
- Docker, Kubernetes, CI/CD
- AWS services, Terraform
- Zero-trust security, performance tuning
- Comprehensive system design case studies

**Total Content:**
- 100+ code examples
- 50+ interview questions with answers
- 30+ coding challenges
- 10+ system design case studies
- Production-ready patterns and configurations

**Good luck with your backend interviews! 🚀**

---

# Appendix: Incident Response & On-Call Guide

## A.1 Incident Severity Levels

```javascript
const SEVERITY_LEVELS = {
  SEV1: {
    description: "Complete service outage or critical security breach",
    examples: [
      "Production database down",
      "Payment processing failing",
      "Security breach detected",
      "Complete API unavailability",
    ],
    responseTime: "Immediate (< 5 minutes)",
    escalation: "Page entire on-call team + leadership",
    communication: "Status page update within 10 minutes",
  },
  
  SEV2: {
    description: "Major feature failure affecting many users",
    examples: [
      "Authentication failing for subset of users",
      "Significant performance degradation",
      "Major feature completely broken",
      "High error rate (> 10%)",
    ],
    responseTime: "< 15 minutes",
    escalation: "Page primary on-call",
    communication: "Status page update within 30 minutes",
  },
  
  SEV3: {
    description: "Minor issue affecting some users",
    examples: [
      "Non-critical feature broken",
      "Slow response times (not critical)",
      "Minor UI bugs",
      "Elevated but not critical error rate",
    ],
    responseTime: "< 1 hour",
    escalation: "Slack notification to on-call",
    communication: "Internal notification only",
  },
  
  SEV4: {
    description: "Low-priority issue, no user impact",
    examples: [
      "Development environment issues",
      "Non-urgent maintenance needed",
      "Performance improvement opportunities",
    ],
    responseTime: "Next business day",
    escalation: "None",
    communication: "Ticket created",
  },
};
```

## A.2 Incident Response Runbook

```javascript
const INCIDENT_RUNBOOK = {
  step1_Detect: {
    actions: [
      "Acknowledge alert",
      "Assess severity level",
      "Start incident timer",
      "Join incident channel",
    ],
    tools: ["PagerDuty", "Slack", "Datadog"],
  },
  
  step2_Communicate: {
    actions: [
      "Create incident channel (#incident-YYYY-MM-DD-title)",
      "Post initial impact assessment",
      "Update status page if SEV1/SEV2",
      "Assign Incident Commander (IC) role",
    ],
    template: `
      **Incident Started**
      - Severity: SEV?
      - Impact: Describe user impact
      - Teams involved: @team1 @team2
      - Current status: Investigating
    `,
  },
  
  step3_Investigate: {
    actions: [
      "Check dashboards and metrics",
      "Review recent deployments",
      "Check infrastructure status",
      "Gather logs from affected services",
    ],
    quickChecks: `
      # Recent deployments
      kubectl rollout history deployment/api-server
      
      # Pod status
      kubectl get pods -l app=api-server
      
      # Recent logs
      kubectl logs -l app=api-server --since=10m
      
      # Database connections
      SHOW PROCESSLIST;
      
      # Redis memory
      redis-cli INFO memory
    `,
  },
  
  step4_Mitigate: {
    actions: [
      "Implement quick fix or rollback",
      "Scale resources if needed",
      "Enable circuit breakers",
      "Communicate changes to team",
    ],
    rollbackCommands: `
      # Rollback deployment
      kubectl rollout undo deployment/api-server
      
      # Switch to read replicas
      # (application-level, if supported)
      
      # Enable maintenance mode
      redis-cli SET maintenance_mode "true"
    `,
  },
  
  step5_Resolve: {
    actions: [
      "Verify fix across all metrics",
      "Close incident in tracking tool",
      "Update status page to resolved",
      "Communicate resolution to stakeholders",
    ],
    resolutionTemplate: `
      **Incident Resolved**
      - Duration: X minutes/hours
      - Root cause: Brief description
      - Fix applied: What was done
      - Follow-up actions: Tickets created
    `,
  },
  
  step6_PostMortem: {
    timeline: "Within 48 hours of resolution",
    template: `
      ## Incident Post-Mortem: [Title]
      
      **Date:** YYYY-MM-DD
      **Severity:** SEVX
      **Duration:** X hours Y minutes
      **Impact:** Describe user/business impact
      
      ### Timeline (all times in UTC)
      - HH:MM - Event/action
      - HH:MM - Event/action
      
      ### Root Cause
      Detailed explanation of what went wrong
      
      ### What Went Well
      - List of things that went well
      
      ### What Went Poorly
      - List of things that went poorly
      
      ### Action Items
      | Action | Owner | Deadline | Status |
      |--------|-------|----------|--------|
      | Fix X  | @name | Date     | Open   |
      
      ### Lessons Learned
      Key takeaways for the team
    `,
    blamelessPrinciples: [
      "Focus on systems, not individuals",
      "Assume everyone had good intentions",
      "Ask 'how' and 'what', not 'who'",
      "Identify systemic improvements",
    ],
  },
};
```

---

# Appendix: SRE Best Practices

## B.1 Service Level Objectives (SLOs)

```javascript
const SLO_DEFINITIONS = {
  availability: {
    definition: "Percentage of time service is operational",
    formula: "(uptime / total_time) * 100",
    common_targets: {
      "99.9%": "8.76 hours downtime/year",
      "99.95%": "4.38 hours downtime/year",
      "99.99%": "52.56 minutes downtime/year",
    },
    implementation: `
      // Track availability in Prometheus
      const availabilityQuery = \`
        (1 - (
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          / 
          sum(rate(http_requests_total[5m]))
        )) * 100
      \`;
    `,
  },
  
  latency: {
    definition: "Response time for requests",
    examples: {
      p50: "50% of requests complete in X ms",
      p95: "95% of requests complete in X ms",
      p99: "99% of requests complete in X ms",
    },
    implementation: `
      // Histogram for latency tracking
      const httpRequestDuration = new Histogram({
        name: 'http_request_duration_seconds',
        help: 'HTTP request duration in seconds',
        labelNames: ['method', 'route', 'status_code'],
        buckets: [0.01, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10],
      });
      
      // Query for p95
      const p95Query = \`
        histogram_quantile(0.95, 
          sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
        )
      \`;
    `,
  },
  
  errorRate: {
    definition: "Percentage of requests resulting in errors",
    targets: {
      low: "< 0.1% error rate",
      medium: "< 1% error rate",
      high: "< 5% error rate (degraded mode acceptable)",
    },
  },
  
  errorBudget: {
    definition: "Amount of unreliability you can afford",
    calculation: "100% - SLO target",
    example: "99.9% SLO = 0.1% error budget = 43.8 minutes/month",
    policies: {
      burnRateHigh: "Pause non-critical changes, focus on reliability",
      burnRateNormal: "Continue normal development",
      budgetExhausted: "Feature freeze, all hands on reliability",
    },
  },
};
```

## B.2 Toil Reduction

```javascript
const TOIL_REDUCTION = {
  definition: "Work that is manual, repetitive, automatable, and scales with service growth",
  
  examples: {
    toil: [
      "Manually restarting crashed services",
      "Reviewing logs for every alert",
      "Manual database schema updates",
      "Password reset requests",
      "Manual certificate renewals",
    ],
    notToil: [
      "Writing automation scripts",
      "Designing new systems",
      "Code reviews",
      "Mentoring team members",
      "Postmortem analysis",
    ],
  },
  
  automationPriority: `
    1. Tasks that happen frequently (daily/weekly)
    2. Tasks that are error-prone when done manually
    3. Tasks that are bottlenecks
    4. Tasks that can be self-service
    5. Tasks that don't require human judgment
  `,
  
  examples: {
    beforeAutomation: `
      // Manual DB migration process
      1. SSH to bastion host
      2. Connect to database
      3. Run migration SQL
      4. Verify success
      5. Update team in Slack
      // Time: 15-30 minutes, prone to errors
    `,
    
    afterAutomation: `
      // Automated migration pipeline
      await deployMigration({
        environment: 'production',
        migration: 'add_user_preferences_table',
        approvedBy: 'engineer@company.com',
      });
      // Time: 2 minutes, no manual steps
    `,
  },
  
  metrics: {
    goalToilPercentage: "< 50% of on-call time",
    tracking: [
      "Track time spent on toil vs engineering",
      "Measure automation ROI",
      "Survey team regularly on pain points",
    ],
  },
};
```

---

# Appendix: Interview Preparation Tips

## C.1 System Design Interview Framework

```javascript
const SYSTEM_DESIGN_FRAMEWORK = {
  step1_Clarify: {
    duration: "~5 minutes",
    questions: [
      "What are the core features we need to support?",
      "What scale are we designing for? (users, requests/sec)",
      "What are the consistency requirements?",
      "What latency requirements do we have?",
      "Are there any specific technologies we should use?",
    ],
    example: `
      "Let me clarify the requirements:
      - We need to design a URL shortener
      - Expected 100M URLs created per day
      - 10:1 read to write ratio
      - URLs should be as short as possible
      - Analytics on click tracking is important"
    `,
  },
  
  step2_Estimate: {
    duration: "~3 minutes",
    calculations: [
      "Daily active users",
      "Requests per second (average and peak)",
      "Storage requirements",
      "Bandwidth requirements",
    ],
    example: `
      "Let me do some back-of-envelope calculations:
      - Writes: 100M/day ≈ 1,200/second
      - Reads: 10x writes = 12,000/second
      - Storage: 100M * 200 bytes = 20GB/day
      - 5-year storage: 20GB * 365 * 5 ≈ 36TB"
    `,
  },
  
  step3_HighLevel: {
    duration: "~10 minutes",
    components: [
      "Client/API layer",
      "Application servers",
      "Database(s)",
      "Cache layer",
      "Load balancing",
    ],
    tips: [
      "Start simple, add complexity as needed",
      "Draw the architecture as you explain",
      "Explain data flow for key operations",
    ],
  },
  
  step4_DeepDive: {
    duration: "~15-20 minutes",
    topics: [
      "Database schema and choice",
      "API design",
      "Scaling strategies",
      "Handling failures",
      "Security considerations",
    ],
    example: `
      "For the database, I'd choose:
      - PostgreSQL for the URL mapping (structured data, ACID)
      - Redis for caching hot URLs
      - Cassandra for analytics (high write throughput)
      
      Let me explain the schema..."
    `,
  },
  
  step5_Identify: {
    duration: "~5 minutes",
    bottlenecks: [
      "Single points of failure",
      "Scalability limits",
      "Security vulnerabilities",
      "Cost optimization opportunities",
    ],
    solutions: [
      "Replication for availability",
      "Sharding for scalability",
      "CDN for latency reduction",
      "Circuit breakers for resilience",
    ],
  },
};
```

## C.2 Coding Interview Tips

```javascript
const CODING_INTERVIEW_TIPS = {
  beforeCoding: [
    "Restate the problem to confirm understanding",
    "Ask about edge cases (empty input, large numbers)",
    "Ask about input format and expected output",
    "Ask about time/space complexity requirements",
    "Think out loud - explain your approach",
  ],
  
  whileCoding: [
    "Start with a brute force solution",
    "Optimize step by step",
    "Write clean, readable code",
    "Use meaningful variable names",
    "Handle edge cases explicitly",
    "Add comments for complex logic",
  ],
  
  afterCoding: [
    "Walk through your solution with an example",
    "Test edge cases mentally",
    "Analyze time and space complexity",
    "Discuss potential optimizations",
    "Ask if interviewer has questions",
  ],
  
  commonPatterns: {
    twoPointers: "Arrays, linked lists, finding pairs",
    slidingWindow: "Subarray/substring problems",
    bfs_dfs: "Trees, graphs, matrices",
    dynamicProgramming: "Optimization, counting problems",
    hashMap: "Quick lookups, counting, caching",
    stack: "Matching, parsing, backtracking",
    binarySearch: "Sorted data, search space reduction",
  },
  
  backendSpecific: {
    api_design: "RESTful patterns, HTTP methods, status codes",
    database: "Schema design, query optimization, transactions",
    concurrency: "Race conditions, deadlocks, thread safety",
    caching: "Cache strategies, invalidation, consistency",
    scalability: "Load balancing, sharding, replication",
  },
};
```

## C.3 Behavioral Interview STAR Method

```javascript
const BEHAVIORAL_TIPS = {
  starMethod: {
    Situation: "Set the context for your story",
    Task: "Describe what you needed to accomplish",
    Action: "Explain specifically what you did",
    Result: "Share the outcomes (quantify if possible)",
  },
  
  commonQuestions: {
    leadership: [
      "Tell me about a time you led a challenging project",
      "Describe a situation where you had to make a difficult decision",
      "How do you handle disagreements with teammates?",
    ],
    
    problemSolving: [
      "Tell me about the most complex technical problem you solved",
      "Describe a time when something went wrong in production",
      "How do you approach learning new technologies?",
    ],
    
    collaboration: [
      "How do you work with non-technical stakeholders?",
      "Tell me about a time you had to give critical feedback",
      "Describe your experience with code reviews",
    ],
  },
  
  exampleAnswer: `
    **Question:** "Tell me about a time you improved system performance"
    
    **Situation:** "In my previous role, our API response times 
    had degraded to 2+ seconds, causing user complaints."
    
    **Task:** "I was tasked with identifying and fixing the 
    performance issues within a two-week sprint."
    
    **Action:** "I set up application-level profiling, identified 
    N+1 query patterns, implemented database connection pooling, 
    and added Redis caching for frequently accessed data."
    
    **Result:** "Response times dropped from 2+ seconds to 150ms 
    on average. User satisfaction scores improved by 25%, and we 
    saw a 10% increase in daily active users."
  `,
};
```

---

# Complete Backend Interview Guide - Summary

This comprehensive 5-part guide covers everything you need for backend engineering interviews, from junior to senior levels.

## Quick Reference Card

### Node.js Essentials
- Event loop phases: timers → pending → idle → poll → check → close
- Use `process.nextTick()` for immediate (before I/O), `setImmediate()` for next tick
- Streams for large data processing (readable, writable, duplex, transform)
- Cluster module for multi-core utilization

### Express.js Best Practices
- Middleware order matters: body parsing → auth → routes → error handling
- Use async/await with proper error handling
- Implement request validation early in the pipeline
- Rate limiting and CORS for security

### Database Optimization
- Indexes for frequently queried columns
- Connection pooling to reduce overhead
- Query explain plans for optimization
- Read replicas for read-heavy workloads

### Redis Patterns
- Cache-aside pattern for most use cases
- Distributed locks with Redlock algorithm
- Pub/Sub for real-time messaging
- Sorted sets for leaderboards and rate limiting

### System Design Checklist
- [ ] Clarify requirements and constraints
- [ ] Calculate scale (users, storage, bandwidth)
- [ ] Draw high-level architecture
- [ ] Choose appropriate database(s)
- [ ] Design API endpoints
- [ ] Plan for caching
- [ ] Consider failure modes
- [ ] Discuss trade-offs

### Security Checklist
- [ ] Input validation and sanitization
- [ ] Parameterized queries (prevent SQL injection)
- [ ] HTTPS everywhere
- [ ] Rate limiting
- [ ] Authentication and authorization
- [ ] CORS configuration
- [ ] Secrets management
- [ ] Regular dependency updates

---

**🚀 Best of luck with your backend interviews!**

Remember:
- Practice coding problems regularly
- Build side projects to demonstrate skills
- Understand the "why" behind patterns
- Stay updated with industry trends
- Communicate clearly during interviews

---

# Appendix A: Docker Explained - From Zero to Containers

## A.1 What is Docker?

```
DOCKER = Package your application and ALL its dependencies together

ANALOGY: Shipping Containers
Before containers (1950s):
- Loading cargo on ships was chaotic
- Fragile items mixed with heavy machinery
- Different shapes, sizes, handling requirements
- Moving goods between ship/truck/train was a nightmare

After standardized shipping containers:
- Everything fits in the same box
- Stack containers efficiently
- Easy to move between ship/truck/train
- Predictable, reliable shipping

Docker does the same thing for software!

PROBLEM WITHOUT DOCKER:
"Works on my machine!" 🤷
- Developer: Ubuntu 22.04, Python 3.11, PostgreSQL 15
- Production: CentOS 7, Python 3.8, PostgreSQL 12
- Result: Bugs that only happen in production

SOLUTION WITH DOCKER:
Package everything your app needs into a "container"
- Same Ubuntu version
- Same Python version
- Same libraries
- Runs identically everywhere!
```

## A.2 Docker Vocabulary

```yaml
# DOCKERFILE = Recipe to build an image
# Like a cake recipe - lists ingredients and steps

# Example Dockerfile
FROM node:18-alpine       # Start with Node.js base image
WORKDIR /app              # Set working directory
COPY package*.json ./     # Copy package files
RUN npm install           # Install dependencies
COPY . .                  # Copy source code
EXPOSE 3000               # Document the port
CMD ["npm", "start"]      # Command to run

# IMAGE = The "cake" - built from the recipe (Dockerfile)
# A snapshot of your application ready to run
# docker build -t myapp:1.0 .

# CONTAINER = A running instance of an image
# Like eating the cake - the actual running process
# docker run myapp:1.0

# DOCKER COMPOSE = Run multiple containers together
# Like a multi-course meal - appetizer, main, dessert all together
```

## A.3 Docker Commands Cheat Sheet

```bash
# IMAGES
docker build -t myapp:1.0 .          # Build image from Dockerfile
docker images                         # List all images
docker pull nginx:latest             # Download image from registry
docker push myregistry/myapp:1.0     # Upload image to registry
docker rmi myapp:1.0                 # Remove image

# CONTAINERS
docker run myapp:1.0                 # Run container
docker run -d myapp:1.0              # Run in background (detached)
docker run -p 3000:3000 myapp:1.0    # Map port host:container
docker run -v /host:/container myapp # Mount volume
docker run --name my-container myapp # Give container a name
docker run -e API_KEY=xxx myapp      # Set environment variable

docker ps                            # List running containers
docker ps -a                         # List ALL containers (including stopped)
docker exec -it container_id bash    # Get shell inside container
docker logs container_id             # View container logs
docker logs -f container_id          # Follow logs in real-time
docker stop container_id             # Stop container
docker start container_id            # Start stopped container
docker rm container_id               # Remove container

# CLEANUP
docker system prune                  # Remove unused data
docker image prune                   # Remove unused images
docker container prune               # Remove stopped containers
```

## A.4 Docker Compose Example

```yaml
# docker-compose.yml
version: '3.8'

services:
  # Your Node.js API
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    volumes:
      - ./src:/app/src  # Hot reload during development
  
  # PostgreSQL Database
  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=myapp
    volumes:
      - postgres_data:/var/lib/postgresql/data  # Persist data
    ports:
      - "5432:5432"
  
  # Redis Cache
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

# Named volumes for data persistence
volumes:
  postgres_data:
  redis_data:
```

```bash
# Docker Compose commands
docker-compose up                    # Start all services
docker-compose up -d                 # Start in background
docker-compose down                  # Stop all services
docker-compose logs                  # View all logs
docker-compose logs api              # View specific service logs
docker-compose exec api bash         # Shell into service
docker-compose build                 # Rebuild images
docker-compose restart api           # Restart a service
```

---

# Appendix B: Kubernetes Fundamentals

## B.1 What is Kubernetes?

```
KUBERNETES (K8s) = Container Orchestration Platform

Docker: "I can run ONE container on ONE machine"
Kubernetes: "I can run THOUSANDS of containers across HUNDREDS of machines"

ANALOGY: Restaurant Management
Docker = One chef in one kitchen
Kubernetes = A restaurant chain with many kitchens

Kubernetes handles:
- How many chefs (containers) do we need?
- If a chef gets sick, hire a replacement automatically
- Distribute work evenly across kitchens
- Handle rush hour (auto-scaling)
- Ensure customers always get served (high availability)

KEY PROBLEMS KUBERNETES SOLVES:
1. SCALING: Need more workers? Instantly spin up more containers
2. SELF-HEALING: Container crashes? Automatically restart it
3. LOAD BALANCING: Distribute traffic evenly across containers
4. ROLLING UPDATES: Deploy new version without downtime
5. SERVICE DISCOVERY: Containers find each other automatically
```

## B.2 Kubernetes Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    KUBERNETES CLUSTER                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    CONTROL PLANE                         │    │
│  │  (The "Brain" - makes decisions)                         │    │
│  │                                                          │    │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌───────────────┐  │    │
│  │  │API      │ │Scheduler│ │Controller│ │etcd           │  │    │
│  │  │Server   │ │         │ │Manager   │ │(database)     │  │    │
│  │  └─────────┘ └─────────┘ └─────────┘ └───────────────┘  │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────┐  ┌─────────────────────┐               │
│  │       NODE 1        │  │       NODE 2        │               │
│  │ (Worker machine)    │  │ (Worker machine)    │               │
│  │                     │  │                     │               │
│  │ ┌─────────────────┐ │  │ ┌─────────────────┐ │               │
│  │ │    POD          │ │  │ │    POD          │ │               │
│  │ │ ┌─────────────┐ │ │  │ │ ┌─────────────┐ │ │               │
│  │ │ │ Container 1 │ │ │  │ │ │ Container 1 │ │ │               │
│  │ │ └─────────────┘ │ │  │ │ └─────────────┘ │ │               │
│  │ │ ┌─────────────┐ │ │  │ └─────────────────┘ │               │
│  │ │ │ Container 2 │ │ │  │                     │               │
│  │ │ └─────────────┘ │ │  │ ┌─────────────────┐ │               │
│  │ └─────────────────┘ │  │ │    POD          │ │               │
│  │                     │  │ │ ┌─────────────┐ │ │               │
│  │ ┌─────────────────┐ │  │ │ │ Container 1 │ │ │               │
│  │ │    POD          │ │  │ │ └─────────────┘ │ │               │
│  │ │ ┌─────────────┐ │ │  │ └─────────────────┘ │               │
│  │ │ │ Container 1 │ │ │  │                     │               │
│  │ │ └─────────────┘ │ │  └─────────────────────┘               │
│  │ └─────────────────┘ │                                        │
│  └─────────────────────┘                                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## B.3 Kubernetes Vocabulary

```yaml
# POD = Smallest deployable unit (usually 1 container)
# Like a pea pod containing peas (containers)
---
apiVersion: v1
kind: Pod
metadata:
  name: my-app-pod
spec:
  containers:
  - name: my-app
    image: myapp:1.0
    ports:
    - containerPort: 3000

# DEPLOYMENT = Manages multiple pods (recommended for production)
# Like a template + auto-scaling rules
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
spec:
  replicas: 3  # Run 3 copies of this pod
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: myapp:1.0
        ports:
        - containerPort: 3000
        resources:
          limits:
            memory: "256Mi"
            cpu: "500m"

# SERVICE = Network endpoint to access pods
# Like a phone number that connects to whoever is available
---
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  selector:
    app: my-app
  ports:
  - port: 80          # Port to expose
    targetPort: 3000  # Port on the pod
  type: LoadBalancer  # External access
```

---

# Appendix C: CI/CD Pipeline Guide

## C.1 What is CI/CD?

```
CI = Continuous Integration
CD = Continuous Delivery / Continuous Deployment

ANALOGY: Publishing a Book

OLD WAY (Without CI/CD):
1. Writers work in isolation for months
2. Editors review everything at once (chaos!)
3. Printers make books by hand
4. Ship to stores once a year
5. Find typos after publication 😭

NEW WAY (With CI/CD):
1. Writers commit small changes daily (CI)
2. Automated spell-check and review (CI)
3. Automated printing (CD)
4. Ship to stores immediately (CD)
5. Fix typos in next shipment (fast feedback)

CI = Merge code frequently, catch bugs early
CD = Automate releases, ship faster
```

## C.2 CI/CD Pipeline Stages

```
┌─────────────────────────────────────────────────────────────────┐
│                     CI/CD PIPELINE                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  TRIGGER: Developer pushes code to GitHub                       │
│                    │                                             │
│                    ▼                                             │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ 1. BUILD                                                 │    │
│  │    - Install dependencies                                │    │
│  │    - Compile TypeScript                                  │    │
│  │    - Bundle assets                                       │    │
│  └───────────────────────────┬─────────────────────────────┘    │
│                              │ Pass?                             │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ 2. TEST                                                  │    │
│  │    - Run unit tests                                      │    │
│  │    - Run integration tests                               │    │
│  │    - Check code coverage                                 │    │
│  └───────────────────────────┬─────────────────────────────┘    │
│                              │ Pass?                             │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ 3. ANALYZE                                               │    │
│  │    - Lint code (ESLint, Pylint)                         │    │
│  │    - Security scan                                       │    │
│  │    - Check dependencies                                  │    │
│  └───────────────────────────┬─────────────────────────────┘    │
│                              │ Pass?                             │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ 4. BUILD ARTIFACT                                        │    │
│  │    - Create Docker image                                 │    │
│  │    - Push to container registry                          │    │
│  │    - Tag with version                                    │    │
│  └───────────────────────────┬─────────────────────────────┘    │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ 5. DEPLOY TO STAGING                                     │    │
│  │    - Deploy to test environment                          │    │
│  │    - Run smoke tests                                     │    │
│  │    - Manual testing (optional)                           │    │
│  └───────────────────────────┬─────────────────────────────┘    │
│                              │ Approved?                         │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ 6. DEPLOY TO PRODUCTION                                  │    │
│  │    - Rolling update (no downtime)                        │    │
│  │    - Database migrations                                 │    │
│  │    - Notify team                                         │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## C.3 GitHub Actions Example

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  # 1. BUILD & TEST
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
      
      - name: Run tests
        run: npm test -- --coverage
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  # 2. BUILD DOCKER IMAGE
  build:
    needs: test  # Only run if tests pass
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: myapp:${{ github.sha }}

  # 3. DEPLOY
  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'  # Only deploy from main
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        run: |
          # Update Kubernetes deployment
          kubectl set image deployment/myapp \
            myapp=myapp:${{ github.sha }}
          
          # Wait for rollout
          kubectl rollout status deployment/myapp
```

---

# Appendix D: System Design Methodology

## D.1 The RESHADE Method

```
A systematic approach to system design interviews:

R - REQUIREMENTS (5 min)
E - ESTIMATES (5 min)
S - STORAGE (10 min)
H - HIGH-LEVEL DESIGN (10 min)
A - API DESIGN (5 min)
D - DETAILED DESIGN (15 min)
E - EDGE CASES (5 min)
```

## D.2 Step-by-Step Guide

```javascript
const SYSTEM_DESIGN_METHOD = {
  
  "1_REQUIREMENTS": {
    goal: "Understand WHAT we're building",
    functional: [
      "What are the core features?",
      "Who are the users?",
      "What actions can users perform?",
    ],
    nonFunctional: [
      "What's the scale? (users, requests, data)",
      "Consistency vs Availability trade-off?",
      "Latency requirements?",
      "Geographic distribution?",
    ],
    example: `
      "So for this URL shortener:
      - Users can shorten URLs and get a unique short link
      - Users can click short links to redirect
      - We need analytics on clicks
      - Scale: 100M URLs/day, 10:1 read/write ratio
      - Latency: <100ms for redirects
      - 99.9% availability required"
    `,
  },
  
  "2_ESTIMATES": {
    goal: "Calculate scale to inform design decisions",
    calculations: [
      "QPS (Queries Per Second)",
      "Storage requirements",
      "Bandwidth",
      "Memory for caching",
    ],
    example: `
      "Back of envelope:
      - Writes: 100M/day = 1,200/second
      - Reads: 10x = 12,000/second
      - URL size: ~500 bytes
      - Storage/day: 100M × 500B = 50GB/day
      - 5 years: 50GB × 365 × 5 = 91TB
      - Cache: 20% of URLs = ~18TB"
    `,
  },
  
  "3_STORAGE": {
    goal: "Choose the right database(s)",
    considerations: [
      "Structured vs Unstructured data",
      "Read vs Write heavy",
      "Consistency requirements",
      "Query patterns",
    ],
    example: `
      "For URL shortener:
      - Primary: PostgreSQL (structured data, ACID)
      - Cache: Redis (hot URLs, fast reads)
      - Analytics: Kafka → ClickHouse (time-series data)"
    `,
  },
  
  "4_HIGH_LEVEL_DESIGN": {
    goal: "Draw the overall architecture",
    components: [
      "Clients",
      "Load Balancer",
      "Application Servers",
      "Cache Layer",
      "Database Layer",
      "Message Queues",
    ],
  },
  
  "5_API_DESIGN": {
    goal: "Define the API contract",
    example: `
      POST /api/shorten
      Request: { long_url: "https://..." }
      Response: { short_url: "https://short.ly/abc123" }

      GET /api/{short_code}
      Response: 302 Redirect to long_url
      
      GET /api/{short_code}/analytics
      Response: { clicks: 1000, last_accessed: "..." }
    `,
  },
  
  "6_DETAILED_DESIGN": {
    goal: "Deep dive into critical components",
    topics: [
      "Database schema",
      "Caching strategy",
      "ID generation (how to create unique short codes)",
      "Scaling strategies",
      "Replication and sharding",
    ],
  },
  
  "7_EDGE_CASES": {
    goal: "Identify and address failure modes",
    considerations: [
      "What if the database goes down?",
      "How to handle traffic spikes?",
      "What about duplicate URLs?",
      "Security concerns (malicious URLs)?",
    ],
  },
};
```

---

# Appendix E: Scalability Patterns

## E.1 Horizontal vs Vertical Scaling

```
VERTICAL SCALING (Scale Up)
================================
Buy a bigger machine!

Before: 4 CPU, 16GB RAM, 500GB disk
After:  32 CPU, 128GB RAM, 4TB disk

PROS:
✓ Simple (no code changes)
✓ No distributed system complexity
✓ Single point of management

CONS:
✗ Hardware limits (can't scale indefinitely)
✗ Expensive (cost increases exponentially)
✗ Single point of failure
✗ Downtime during upgrade


HORIZONTAL SCALING (Scale Out)
================================
Add more machines!

Before: 1 server
After:  10 servers (with load balancer)

PROS:
✓ Virtually unlimited scaling
✓ Better fault tolerance (one dies, others continue)
✓ Cost-effective (commodity hardware)
✓ No downtime to add servers

CONS:
✗ More complex architecture
✗ Need load balancing
✗ Distributed system challenges
✗ Data consistency issues


MODERN APPROACH: Scale horizontally as much as possible
Then scale vertically for specific bottlenecks
```

## E.2 Common Scaling Patterns

```javascript
const SCALING_PATTERNS = {
  
  LoadBalancing: {
    description: "Distribute traffic across multiple servers",
    algorithms: {
      roundRobin: "Rotate through servers in order",
      leastConnections: "Send to server with fewest active connections",
      ipHash: "Same client always goes to same server",
      weighted: "More traffic to stronger servers",
    },
  },
  
  Caching: {
    description: "Store frequently accessed data in fast storage",
    levels: {
      browser: "Client-side caching (Cache-Control headers)",
      cdn: "Edge caching (Cloudflare, CloudFront)",
      application: "Redis, Memcached",
      database: "Query cache, materialized views",
    },
  },
  
  DatabaseSharding: {
    description: "Split data across multiple databases",
    strategies: {
      horizontal: "Split by rows (user 1-1000 → DB1, 1001-2000 → DB2)",
      geographic: "US users → US database, EU users → EU database",
      hash: "hash(user_id) % num_shards",
    },
  },
  
  ReadReplicas: {
    description: "Separate read traffic from writes",
    pattern: `
      Write → Primary Database
      Read  → Read Replica 1, 2, 3, ...
    `,
  },
  
  MessageQueues: {
    description: "Decouple components, handle spikes",
    benefits: [
      "Absorb traffic spikes",
      "Retry failed operations",
      "Asynchronous processing",
    ],
  },
  
  Microservices: {
    description: "Split monolith into independent services",
    benefits: [
      "Scale each service independently",
      "Different technologies per service",
      "Smaller, focused teams",
    ],
    challenges: [
      "Network latency between services",
      "Distributed transactions",
      "Operational complexity",
    ],
  },
};
```

---

**🎉 Part 5 Complete: DevOps, Deployment & System Design (Fully Extended with Theory)**

**Topics Covered:**
- Docker Fundamentals
- Kubernetes Essentials
- Container Orchestration
- CI/CD Pipelines
- GitHub Actions
- AWS Services
- Terraform Basics
- Infrastructure as Code
- Zero-Trust Security
- Performance Tuning
- System Design Methodology
- Scalability Patterns
- Load Balancing
- Database Sharding
- Caching Strategies
- Microservices Architecture
- Monitoring & Observability
- Incident Response
- SRE Best Practices
- Docker Explained Guide
- Kubernetes Architecture
- CI/CD Pipeline Guide
- System Design Methodology
- Scalability Patterns Guide
- 20+ Interview Questions
- 15+ Coding Challenges
- 10+ System Design Case Studies

---

**🎉 Complete Backend Interview Guide - All 5 Parts Summary**

**Part 1: Node.js & Express.js** (~8,300 lines)
- Event loop, V8, streams, Express middleware
- Authentication, security, testing
- GraphQL, WebSockets, microservices

**Part 2: Database & ORM** (~5,700 lines)
- SQL, PostgreSQL, Sequelize, Prisma
- Indexing, normalization, replication
- MongoDB, stored procedures

**Part 3: Redis & Background Jobs** (~5,800 lines)
- Caching strategies, Redis data structures
- BullMQ, Pub/Sub, Kafka
- Event sourcing, real-time architecture

**Part 4: Python & FastAPI** (~7,100 lines)
- Type hints, async/await, Pydantic
- SQLAlchemy, testing, deployment
- GraphQL, WebSockets, security

**Part 5: DevOps & System Design** (~5,500+ lines)
- Docker, Kubernetes, CI/CD
- AWS, Terraform, security
- System design methodologies

**Total: 32,000+ lines of comprehensive backend knowledge**

**Good luck with your interviews! 🚀**


