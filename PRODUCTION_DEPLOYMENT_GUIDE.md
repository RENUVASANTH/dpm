# 🚀 Production Deployment Guide

**Professional-Grade Deployment for Real-Time Privacy Monitoring System**

---

## 📋 Table of Contents

1. [Pre-Deployment Checklist](#pre-deployment-checklist)
2. [Local Production Testing](#local-production-testing)
3. [Database Migration Strategy](#database-migration-strategy)
4. [Backend Deployment](#backend-deployment)
5. [Frontend Deployment](#frontend-deployment)
6. [Browser Extension Publishing](#browser-extension-publishing)
7. [Monitoring & Logging](#monitoring--logging)
8. [Security Hardening](#security-hardening)
9. [Performance Optimization](#performance-optimization)
10. [CI/CD Pipeline](#cicd-pipeline)

---

## 🎯 Pre-Deployment Checklist

### **Environment Variables**

- [ ] All secrets moved to environment variables (no hardcoded values)
- [ ] `.env.example` files created for both frontend and backend
- [ ] Production database credentials secured
- [ ] JWT secrets are strong (256-bit minimum)
- [ ] CORS origins limited to production domains
- [ ] API rate limits configured appropriately

### **Code Quality**

- [ ] All TypeScript/ESLint errors resolved
- [ ] No console.log statements in production code (use proper logging)
- [ ] Error handling implemented for all API endpoints
- [ ] Input validation on all user inputs
- [ ] SQL injection protection (parameterized queries)
- [ ] XSS protection enabled

### **Testing**

- [ ] Unit tests written and passing
- [ ] Integration tests completed
- [ ] End-to-end tests successful
- [ ] Load testing performed
- [ ] WebSocket connection stress tested
- [ ] Database performance optimized

### **Security**

- [ ] HTTPS enabled (SSL/TLS certificates)
- [ ] Helmet.js security headers configured
- [ ] Rate limiting implemented
- [ ] CSRF protection enabled
- [ ] Content Security Policy configured
- [ ] Database backups automated

---

## 🧪 Local Production Testing

### **Step 1: Build for Production**

**Backend:**
```bash
cd backend

# Set NODE_ENV
export NODE_ENV=production  # Linux/Mac
set NODE_ENV=production     # Windows

# Install production dependencies only
npm ci --production

# Run in production mode
npm start
```

**Frontend:**
```bash
# Build optimized production bundle
npm run build

# Preview production build
npm run preview
```

### **Step 2: Test Production Build Locally**

```bash
# Serve frontend production build
npx serve -s dist -p 5173

# Test with production API
curl https://localhost:3000/api/health
```

### **Step 3: Load Testing**

```bash
# Install Apache Bench or use Artillery
npm install -g artillery

# Create load test config
cat > load-test.yml << EOF
config:
  target: "http://localhost:3000"
  phases:
    - duration: 60
      arrivalRate: 10
scenarios:
  - flow:
      - post:
          url: "/api/score"
          json:
            userId: 1
            domain: "test.com"
            score: 75
EOF

# Run load test
artillery run load-test.yml
```

---

## 💾 Database Migration Strategy

### **Version Control for Schema**

Create migration files in `backend/migrations/`:

```javascript
// backend/migrations/001_initial_schema.sql
-- Initial schema creation
CREATE TABLE IF NOT EXISTS users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  username VARCHAR(100) NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Add all other tables...
```

### **Migration Script**

```javascript
// backend/scripts/migrate.js
const fs = require('fs');
const path = require('path');
const { Pool } = require('pg');

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

async function runMigrations() {
  const migrationsDir = path.join(__dirname, '../migrations');
  const files = fs.readdirSync(migrationsDir).sort();
  
  for (const file of files) {
    console.log(`Running migration: ${file}`);
    const sql = fs.readFileSync(path.join(migrationsDir, file), 'utf8');
    await pool.query(sql);
  }
  
  console.log('✅ All migrations completed');
  await pool.end();
}

runMigrations().catch(console.error);
```

### **Backup Strategy**

```bash
# Automated daily backups
#!/bin/bash
# backup-db.sh

TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups/privacydb"
BACKUP_FILE="$BACKUP_DIR/backup_$TIMESTAMP.sql"

mkdir -p $BACKUP_DIR

pg_dump $DATABASE_URL > $BACKUP_FILE
gzip $BACKUP_FILE

# Keep only last 30 days
find $BACKUP_DIR -name "backup_*.sql.gz" -mtime +30 -delete

echo "✅ Backup completed: $BACKUP_FILE.gz"
```

---

## 🌐 Backend Deployment

### **Option 1: Heroku**

```bash
# Install Heroku CLI
npm install -g heroku

# Login
heroku login

# Create app
heroku create privacy-risk-backend

# Add PostgreSQL
heroku addons:create heroku-postgresql:hobby-dev

# Set environment variables
heroku config:set NODE_ENV=production
heroku config:set JWT_SECRET=$(openssl rand -hex 32)
heroku config:set SESSION_SECRET=$(openssl rand -hex 32)
heroku config:set FRONTEND_URL=https://your-frontend.vercel.app

# Deploy
git subtree push --prefix backend heroku main

# Or if using Procfile:
# echo "web: node index.js" > backend/Procfile
git push heroku main

# Run migrations
heroku run npm run db:setup

# Check logs
heroku logs --tail
```

**Heroku Config (`backend/Procfile`):**
```
web: node index.js
release: npm run db:migrate
```

### **Option 2: DigitalOcean App Platform**

```yaml
# .do/app.yaml
name: privacy-risk-backend
services:
  - name: api
    github:
      repo: your-username/privacy-risk-monitor
      branch: main
      deploy_on_push: true
    source_dir: /backend
    build_command: npm install
    run_command: npm start
    envs:
      - key: NODE_ENV
        value: production
      - key: DATABASE_URL
        value: ${db.DATABASE_URL}
      - key: JWT_SECRET
        value: ${JWT_SECRET}
        type: SECRET
    http_port: 3000
    
databases:
  - name: db
    engine: PG
    version: "14"
```

### **Option 3: AWS EC2 with PM2**

```bash
# SSH into EC2 instance
ssh -i your-key.pem ubuntu@your-ec2-ip

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install PostgreSQL
sudo apt-get install postgresql postgresql-contrib

# Install PM2
sudo npm install -g pm2

# Clone your repo
git clone https://github.com/your-username/privacy-risk-monitor.git
cd privacy-risk-monitor/backend

# Install dependencies
npm ci --production

# Create ecosystem.config.js
cat > ecosystem.config.js << EOF
module.exports = {
  apps: [{
    name: 'privacy-backend',
    script: 'index.js',
    instances: 'max',
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    }
  }]
};
EOF

# Start with PM2
pm2 start ecosystem.config.js

# Save PM2 config
pm2 save

# Setup auto-restart on reboot
pm2 startup
sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u ubuntu --hp /home/ubuntu

# Monitor
pm2 monit
```

### **Option 4: Docker Deployment**

See `docker-compose.yml` and `Dockerfile` sections below.

---

## 🎨 Frontend Deployment

### **Option 1: Vercel (Recommended for React/Vite)**

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy from project root
vercel

# Set environment variables in Vercel dashboard:
# VITE_API_URL = https://your-backend.herokuapp.com

# Deploy to production
vercel --prod
```

**Vercel Config (`vercel.json`):**
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "framework": "vite",
  "env": {
    "VITE_API_URL": "https://your-backend-api.com"
  },
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        }
      ]
    }
  ]
}
```

### **Option 2: Netlify**

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login
netlify login

# Deploy
netlify deploy --prod

# Or use netlify.toml config
```

**Netlify Config (`netlify.toml`):**
```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[build.environment]
  VITE_API_URL = "https://your-backend-api.com"
```

### **Option 3: AWS S3 + CloudFront**

```bash
# Build production
npm run build

# Install AWS CLI
aws configure

# Create S3 bucket
aws s3 mb s3://privacy-risk-frontend

# Enable static website hosting
aws s3 website s3://privacy-risk-frontend --index-document index.html

# Upload build
aws s3 sync dist/ s3://privacy-risk-frontend --delete

# Create CloudFront distribution for CDN + HTTPS
aws cloudfront create-distribution \
  --origin-domain-name privacy-risk-frontend.s3.amazonaws.com
```

---

## 🔌 Browser Extension Publishing

### **Chrome Web Store**

1. **Prepare Extension**
```bash
cd extension

# Create production manifest
# Update manifest.json with production API URLs
# Remove console.log statements
# Minify code if needed
```

2. **Create Developer Account**
- Go to: https://chrome.google.com/webstore/devconsole
- Pay one-time $5 registration fee

3. **Package Extension**
```bash
# Zip extension folder
zip -r extension.zip extension/
```

4. **Upload to Chrome Web Store**
- Click "New Item"
- Upload ZIP file
- Fill in store listing details
- Upload screenshots
- Submit for review (1-3 days)

### **Microsoft Edge Add-ons**

Similar process to Chrome:
- https://partner.microsoft.com/dashboard/microsoftedge/overview

### **Firefox Add-ons**

- https://addons.mozilla.org/developers/
- Use web-ext tool for packaging

---

## 📊 Monitoring & Logging

### **Backend Logging with Winston**

```bash
cd backend
npm install winston winston-daily-rotate-file
```

**Create `backend/config/logger.js`:**
```javascript
const winston = require('winston');
require('winston-daily-rotate-file');

const fileRotateTransport = new winston.transports.DailyRotateFile({
  filename: 'logs/application-%DATE%.log',
  datePattern: 'YYYY-MM-DD',
  maxSize: '20m',
  maxFiles: '14d'
});

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    fileRotateTransport,
    new winston.transports.Console({
      format: winston.format.combine(
        winston.format.colorize(),
        winston.format.simple()
      )
    })
  ]
});

module.exports = logger;
```

**Replace console.log with logger:**
```javascript
const logger = require('./config/logger');

// Instead of console.log
logger.info('Server started', { port: 3000 });
logger.error('Database error', { error: err.message });
logger.warn('High memory usage', { usage: process.memoryUsage() });
```

### **Error Monitoring with Sentry**

```bash
npm install @sentry/node @sentry/tracing
```

**Backend (`backend/index.js`):**
```javascript
const Sentry = require('@sentry/node');
const Tracing = require('@sentry/tracing');

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 1.0,
});

app.use(Sentry.Handlers.requestHandler());
app.use(Sentry.Handlers.tracingHandler());

// Your routes...

// Error handler (before other error middleware)
app.use(Sentry.Handlers.errorHandler());
```

**Frontend:**
```bash
npm install @sentry/react @sentry/tracing
```

```typescript
// src/main.tsx
import * as Sentry from '@sentry/react';
import { BrowserTracing } from '@sentry/tracing';

Sentry.init({
  dsn: import.meta.env.VITE_SENTRY_DSN,
  integrations: [new BrowserTracing()],
  tracesSampleRate: 1.0,
});
```

### **Application Performance Monitoring**

```bash
# Install New Relic
npm install newrelic
```

**Backend (`backend/newrelic.js`):**
```javascript
exports.config = {
  app_name: ['Privacy Risk Backend'],
  license_key: process.env.NEW_RELIC_LICENSE_KEY,
  logging: {
    level: 'info'
  }
};
```

**Load at app start:**
```javascript
// First line of backend/index.js
require('newrelic');
```

---

## 🔒 Security Hardening

### **1. Environment-Specific Security**

**Production-only middleware (`backend/middleware/security.js`):**
```javascript
const helmet = require('helmet');
const rateLimit = require('express-rate-limit');

function productionSecurity(app) {
  if (process.env.NODE_ENV === 'production') {
    // Helmet security headers
    app.use(helmet({
      contentSecurityPolicy: {
        directives: {
          defaultSrc: ["'self'"],
          styleSrc: ["'self'", "'unsafe-inline'"],
          scriptSrc: ["'self'"],
          imgSrc: ["'self'", "data:", "https:"],
        },
      },
      hsts: {
        maxAge: 31536000,
        includeSubDomains: true,
        preload: true
      }
    }));

    // Strict CORS
    app.use(cors({
      origin: process.env.FRONTEND_URL,
      credentials: true,
      methods: ['GET', 'POST', 'PUT', 'DELETE'],
      allowedHeaders: ['Content-Type', 'Authorization']
    }));

    // Aggressive rate limiting
    app.use('/api/', rateLimit({
      windowMs: 15 * 60 * 1000, // 15 minutes
      max: 100, // limit each IP to 100 requests per windowMs
      message: 'Too many requests from this IP'
    }));

    // Force HTTPS
    app.use((req, res, next) => {
      if (req.header('x-forwarded-proto') !== 'https') {
        res.redirect(`https://${req.header('host')}${req.url}`);
      } else {
        next();
      }
    });
  }
}

module.exports = { productionSecurity };
```

### **2. Secrets Management**

**Use AWS Secrets Manager or similar:**
```javascript
const AWS = require('aws-sdk');
const secretsManager = new AWS.SecretsManager({ region: 'us-east-1' });

async function getSecret(secretName) {
  try {
    const data = await secretsManager.getSecretValue({ SecretId: secretName }).promise();
    return JSON.parse(data.SecretString);
  } catch (err) {
    throw err;
  }
}

// Usage
const secrets = await getSecret('privacy-risk-backend-secrets');
process.env.JWT_SECRET = secrets.JWT_SECRET;
```

### **3. Database Connection Pooling**

```javascript
// backend/config/database.js
const { Pool } = require('pg');

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: process.env.NODE_ENV === 'production' ? {
    rejectUnauthorized: false
  } : false,
  max: 20, // Maximum pool size
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

// Handle pool errors
pool.on('error', (err) => {
  console.error('Unexpected error on idle client', err);
  process.exit(-1);
});

module.exports = { pool };
```

---

## ⚡ Performance Optimization

### **1. Compression**

```javascript
const compression = require('compression');
app.use(compression());
```

### **2. Caching Strategy**

```bash
npm install node-cache
```

```javascript
const NodeCache = require('node-cache');
const cache = new NodeCache({ stdTTL: 600 }); // 10 minutes

app.get('/api/score/latest', async (req, res) => {
  const cacheKey = `latest-score-${req.query.userId}`;
  
  // Check cache first
  const cached = cache.get(cacheKey);
  if (cached) {
    return res.json(cached);
  }
  
  // Fetch from database
  const data = await getLatestScore(req.query.userId);
  
  // Store in cache
  cache.set(cacheKey, data);
  
  res.json(data);
});
```

### **3. Database Indexing**

```sql
-- Add indexes for frequently queried columns
CREATE INDEX idx_privacy_scores_user_id ON privacy_scores(user_id);
CREATE INDEX idx_privacy_scores_domain ON privacy_scores(domain);
CREATE INDEX idx_privacy_scores_timestamp ON privacy_scores(timestamp DESC);
CREATE INDEX idx_history_user_timestamp ON history(user_id, timestamp DESC);
CREATE INDEX idx_reports_user_status ON reports(user_id, status);

-- Composite indexes for common queries
CREATE INDEX idx_scores_user_domain_time ON privacy_scores(user_id, domain, timestamp DESC);
```

### **4. Frontend Optimization**

```javascript
// Code splitting
const Dashboard = lazy(() => import('./pages/Dashboard'));
const History = lazy(() => import('./pages/History'));

// Suspense wrapper
<Suspense fallback={<LoadingSpinner />}>
  <Routes>
    <Route path="/" element={<Dashboard />} />
    <Route path="/history" element={<History />} />
  </Routes>
</Suspense>
```

---

## 🔄 CI/CD Pipeline

### **GitHub Actions**

**`.github/workflows/deploy.yml`:**
```yaml
name: Deploy

on:
  push:
    branches: [ main ]

jobs:
  test-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: cd backend && npm ci
      - name: Run tests
        run: cd backend && npm test
        
  test-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm ci
      - name: Build
        run: npm run build
        
  deploy-backend:
    needs: [test-backend]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Heroku
        uses: akhileshns/heroku-deploy@v3.12.12
        with:
          heroku_api_key: ${{secrets.HEROKU_API_KEY}}
          heroku_app_name: "privacy-risk-backend"
          heroku_email: "your-email@example.com"
          appdir: "backend"
          
  deploy-frontend:
    needs: [test-frontend]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID}}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID}}
          vercel-args: '--prod'
```

---

## 📦 Final Deployment Checklist

### **Pre-Launch**

- [ ] Load testing completed (1000+ concurrent users)
- [ ] Security audit performed
- [ ] SSL certificates installed
- [ ] Database backups automated
- [ ] Monitoring dashboards configured
- [ ] Error tracking enabled (Sentry)
- [ ] Performance baselines established
- [ ] CDN configured for static assets
- [ ] Rate limiting tested
- [ ] GDPR compliance reviewed

### **Launch Day**

- [ ] Deploy backend to production
- [ ] Run database migrations
- [ ] Deploy frontend
- [ ] Publish browser extension
- [ ] Update DNS records
- [ ] Enable monitoring alerts
- [ ] Test all critical paths
- [ ] Monitor logs for errors
- [ ] Check WebSocket connections
- [ ] Verify real-time updates

### **Post-Launch**

- [ ] Monitor performance metrics
- [ ] Review error logs daily
- [ ] Track user adoption
- [ ] Collect feedback
- [ ] Plan feature iterations
- [ ] Schedule security updates
- [ ] Review and optimize costs

---

## 🎉 Your System is Production-Ready!

Follow this guide to deploy your real-time privacy monitoring system with confidence. Each section provides production-grade configurations and best practices refined over 30 years of development experience.

**Questions? Review the specific sections above or check the other documentation files!**
