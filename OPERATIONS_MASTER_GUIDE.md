# 🎯 Operations Master Guide

**Professional Operations Manual for Privacy Monitoring System**

*30 Years of Software Engineering Experience Distilled into Production Operations*

---

## 📚 Documentation Index

Your complete documentation suite:

| Document | Purpose |
|----------|---------|
| **README.md** | Project overview & quick start |
| **COMPLETE_SETUP_GUIDE.md** | Step-by-step local setup |
| **FRONTEND_INTEGRATION_COMPLETE.md** | Frontend-backend integration |
| **PRODUCTION_DEPLOYMENT_GUIDE.md** | Production deployment strategies |
| **DOCKER_DEPLOYMENT.md** | Containerized deployment |
| **TESTING_GUIDE.md** | Complete testing strategy |
| **OPERATIONS_MASTER_GUIDE.md** | This file - operations reference |
| **backend/README.md** | Backend API documentation |
| **REALTIME_FEATURES.md** | WebSocket & real-time features |

---

## 🚀 Quick Operations Commands

### **Local Development**

```bash
# Start development environment
npm run dev:all          # Start backend + frontend simultaneously

# Individual services
cd backend && npm run dev          # Backend only
npm run dev                        # Frontend only

# Database operations
cd backend
npm run db:setup                   # Initialize database
npm run db:reset                   # Reset database
npm run db:migrate                 # Run migrations
npm run db:seed                    # Seed test data
npm run db:backup                  # Backup database
```

### **Testing**

```bash
# Run all tests
npm run test:all                   # All tests (unit + integration + e2e)

# Specific test suites
npm run test:unit                  # Unit tests only
npm run test:integration           # Integration tests
npm run test:e2e                   # End-to-end tests
npm run test:load                  # Load testing

# Coverage
npm run test:coverage              # Generate coverage report
```

### **Production**

```bash
# Build for production
npm run build                      # Frontend production build
cd backend && npm run build        # Backend if needed

# Deploy
npm run deploy:backend             # Deploy backend
npm run deploy:frontend            # Deploy frontend
npm run deploy:all                 # Deploy everything

# Docker
docker-compose up -d               # Start all services
docker-compose down                # Stop all services
docker-compose logs -f             # View logs
```

---

## 🎭 Environment Management

### **Environment Setup**

**Three environments:**
1. **Development** - Local development
2. **Staging** - Pre-production testing
3. **Production** - Live system

**Backend Environment Files:**
```bash
backend/
├── .env.development    # Local development
├── .env.staging        # Staging environment
├── .env.production     # Production (never commit)
└── .env.example        # Template
```

**Frontend Environment Files:**
```bash
├── .env.local          # Local development
├── .env.staging        # Staging environment
├── .env.production     # Production (never commit)
└── .env.example        # Template
```

### **Environment Variables Reference**

**Backend:**
```env
# Server
NODE_ENV=production|development|staging
PORT=3000
HOST=0.0.0.0

# Database
DATABASE_URL=postgres://user:pass@host:5432/dbname
DATABASE_POOL_MIN=2
DATABASE_POOL_MAX=20

# Security
JWT_SECRET=your-256-bit-secret-here
SESSION_SECRET=your-session-secret-here
BCRYPT_ROUNDS=12

# CORS
FRONTEND_URL=https://your-frontend-domain.com

# Features
ENABLE_PUSH_NOTIFICATIONS=true
FIREBASE_SERVICE_ACCOUNT_PATH=./firebase-service-account.json

# Monitoring
SENTRY_DSN=https://your-sentry-dsn
NEW_RELIC_LICENSE_KEY=your-new-relic-key
LOG_LEVEL=info

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX=100
```

**Frontend:**
```env
# API
VITE_API_URL=https://api.yourdomain.com

# Features
VITE_ENABLE_ANALYTICS=true
VITE_SENTRY_DSN=https://your-sentry-dsn

# Environment
VITE_ENV=production
```

---

## 📊 Monitoring & Observability

### **Health Checks**

**Backend:**
```bash
# Health endpoint
curl https://api.yourdomain.com/api/health

# Response:
{
  "status": "ok",
  "timestamp": "2025-10-29T04:32:27Z",
  "uptime": 1234.567,
  "database": "connected",
  "websocket": "running"
}
```

**Frontend:**
```bash
# Simple check
curl https://yourdomain.com

# Detailed check
curl -I https://yourdomain.com
```

### **Metrics to Monitor**

**Application Metrics:**
- Request rate (req/s)
- Response time (avg, p95, p99)
- Error rate (%)
- Database query time
- WebSocket connections (active)
- Cache hit rate (%)

**Infrastructure Metrics:**
- CPU usage (%)
- Memory usage (MB)
- Disk I/O (MB/s)
- Network I/O (MB/s)
- Database connections (active)

**Business Metrics:**
- Active users (current, daily, monthly)
- Privacy scores submitted (per hour)
- Reports submitted (per day)
- Extension installations
- API usage per customer

### **Alerting Rules**

**Critical Alerts (Page immediately):**
- API response time > 5s (p95)
- Error rate > 5%
- Database connection failures
- WebSocket server down
- SSL certificate expiring < 7 days

**Warning Alerts (Investigate during business hours):**
- API response time > 2s (p95)
- Error rate > 1%
- Disk usage > 80%
- Memory usage > 85%
- Abnormal traffic patterns

### **Logging Strategy**

**Log Levels:**
```javascript
logger.error('Critical error', { error: err });     // Critical issues
logger.warn('High memory usage', { usage: 85 });    // Warnings
logger.info('User logged in', { userId: 123 });     // Info
logger.debug('Query executed', { query: sql });     // Debug (dev only)
```

**Log Aggregation:**
```bash
# Using Winston + Elasticsearch + Kibana

# View logs
tail -f backend/logs/application.log

# Search logs
grep "ERROR" backend/logs/application-2025-10-29.log

# Follow logs in real-time
docker-compose logs -f backend | grep -i error
```

---

## 🔐 Security Operations

### **Security Checklist**

**Daily:**
- [ ] Review error logs for suspicious activity
- [ ] Check failed login attempts
- [ ] Monitor API rate limiting triggers

**Weekly:**
- [ ] Review access logs
- [ ] Check for dependency vulnerabilities
- [ ] Verify SSL certificates are valid
- [ ] Review user report submissions

**Monthly:**
- [ ] Security audit of codebase
- [ ] Penetration testing
- [ ] Review and rotate API keys
- [ ] Update security patches
- [ ] Review GDPR compliance

### **Incident Response**

**Security Incident Playbook:**

1. **Detection**
   - Monitor alerts
   - Review logs
   - User reports

2. **Containment**
   ```bash
   # Immediately block suspicious IP
   iptables -A INPUT -s SUSPICIOUS_IP -j DROP
   
   # Revoke compromised tokens
   psql -c "DELETE FROM sessions WHERE user_id = COMPROMISED_USER"
   
   # Enable enhanced logging
   export LOG_LEVEL=debug
   pm2 restart privacy-backend
   ```

3. **Investigation**
   - Review logs
   - Identify attack vector
   - Assess damage

4. **Recovery**
   - Fix vulnerability
   - Deploy patch
   - Restore from backup if needed

5. **Post-Incident**
   - Document incident
   - Update runbook
   - Improve monitoring

### **Backup & Recovery**

**Automated Backups:**
```bash
#!/bin/bash
# /etc/cron.daily/backup-privacy-db

TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups/privacy-db"
S3_BUCKET="s3://your-backups-bucket"

# Database backup
pg_dump $DATABASE_URL | gzip > "$BACKUP_DIR/db-$TIMESTAMP.sql.gz"

# Upload to S3
aws s3 cp "$BACKUP_DIR/db-$TIMESTAMP.sql.gz" "$S3_BUCKET/"

# Keep only last 30 days locally
find $BACKUP_DIR -name "db-*.sql.gz" -mtime +30 -delete

echo "✅ Backup completed: db-$TIMESTAMP.sql.gz"
```

**Recovery Procedure:**
```bash
# List available backups
aws s3 ls s3://your-backups-bucket/

# Download backup
aws s3 cp s3://your-backups-bucket/db-20251029_020000.sql.gz .

# Restore
gunzip db-20251029_020000.sql.gz
psql $DATABASE_URL < db-20251029_020000.sql

# Verify
psql $DATABASE_URL -c "SELECT COUNT(*) FROM users;"
```

---

## 🔄 Deployment Procedures

### **Pre-Deployment Checklist**

- [ ] All tests passing
- [ ] Code reviewed and approved
- [ ] Changelog updated
- [ ] Database migrations tested
- [ ] Backup created
- [ ] Rollback plan documented
- [ ] Monitoring in place
- [ ] Stakeholders notified

### **Deployment Steps**

**Backend Deployment:**
```bash
# 1. Run tests
npm test

# 2. Build (if applicable)
npm run build

# 3. Backup database
npm run db:backup

# 4. Deploy to staging
git push staging main

# 5. Run migrations
heroku run npm run db:migrate -a staging-app

# 6. Smoke test staging
curl https://staging-api.yourdomain.com/api/health

# 7. Deploy to production
git push production main

# 8. Run migrations
heroku run npm run db:migrate -a production-app

# 9. Monitor logs
heroku logs --tail -a production-app

# 10. Verify production
curl https://api.yourdomain.com/api/health
```

**Frontend Deployment:**
```bash
# 1. Run tests
npm test

# 2. Build for production
npm run build

# 3. Preview build locally
npx serve -s dist

# 4. Deploy to Vercel
vercel --prod

# 5. Verify deployment
curl https://yourdomain.com

# 6. Check for errors
# Review Vercel logs
```

### **Rollback Procedure**

**If deployment fails:**
```bash
# Backend (Heroku)
heroku releases:rollback -a production-app

# Frontend (Vercel)
vercel rollback

# Database (if migrations were applied)
# Apply down migration or restore from backup
psql $DATABASE_URL < backup-before-deploy.sql

# Verify
curl https://api.yourdomain.com/api/health
```

---

## 📈 Performance Optimization

### **Database Optimization**

**Check slow queries:**
```sql
-- Enable slow query logging
ALTER DATABASE privacyriskdb SET log_min_duration_statement = 1000;

-- View slow queries
SELECT query, calls, total_time, mean_time
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;

-- Add missing indexes
CREATE INDEX CONCURRENTLY idx_name ON table_name(column_name);

-- Analyze tables
ANALYZE privacy_scores;
VACUUM ANALYZE privacy_scores;
```

**Connection pooling optimization:**
```javascript
// backend/config/database.js
const pool = new Pool({
  max: 20,                    // Maximum pool size
  min: 5,                     // Minimum pool size
  idleTimeoutMillis: 30000,   // Close idle connections after 30s
  connectionTimeoutMillis: 2000,
  statement_timeout: 10000,   // Query timeout 10s
});
```

### **API Response Caching**

```javascript
const NodeCache = require('node-cache');
const cache = new NodeCache({ 
  stdTTL: 600,              // Default 10 min TTL
  checkperiod: 120,          // Check for expired keys every 2 min
  useClones: false           // Performance optimization
});

// Cached endpoint
app.get('/api/popular-domains', async (req, res) => {
  const cacheKey = 'popular-domains';
  
  // Try cache first
  const cached = cache.get(cacheKey);
  if (cached) {
    return res.json(cached);
  }
  
  // Fetch from database
  const data = await query('SELECT domain, COUNT(*) as count FROM privacy_scores GROUP BY domain ORDER BY count DESC LIMIT 10');
  
  // Store in cache
  cache.set(cacheKey, data.rows, 300); // 5 min TTL
  
  res.json(data.rows);
});
```

### **Frontend Optimization**

```typescript
// Code splitting
const Dashboard = lazy(() => import('./pages/Dashboard'));
const History = lazy(() => import('./pages/History'));

// Image optimization
<img 
  src="/images/logo.png" 
  loading="lazy" 
  width="200" 
  height="200"
  alt="Logo"
/>

// Bundle analysis
npm run build -- --analyze

// Enable compression in nginx
gzip on;
gzip_types text/plain text/css application/json application/javascript;
```

---

## 🔧 Maintenance Procedures

### **Weekly Maintenance**

```bash
# 1. Update dependencies
npm outdated
npm update

# 2. Check security vulnerabilities
npm audit
npm audit fix

# 3. Clean up old logs
find logs/ -name "*.log" -mtime +7 -delete

# 4. Vacuum database
psql $DATABASE_URL -c "VACUUM ANALYZE;"

# 5. Review monitoring dashboards

# 6. Check disk space
df -h

# 7. Review error logs
tail -n 100 logs/error.log
```

### **Monthly Maintenance**

```bash
# 1. Security patches
sudo apt update && sudo apt upgrade

# 2. Renew SSL certificates (if manual)
certbot renew

# 3. Review and archive old data
psql $DATABASE_URL -c "DELETE FROM privacy_scores WHERE timestamp < NOW() - INTERVAL '1 year';"

# 4. Performance review
# Analyze metrics and optimize

# 5. Dependency major updates
npm outdated
# Review and update major versions carefully

# 6. Backup verification
# Test restoring from a backup
```

---

## 🎯 SLA & Targets

### **Service Level Objectives (SLOs)**

- **Availability:** 99.9% uptime (< 43 minutes downtime/month)
- **Response Time:** 95% of requests < 500ms
- **Error Rate:** < 0.1% of all requests
- **WebSocket:** 99.5% connection success rate

### **Performance Targets**

| Metric | Target | Acceptable | Action Required |
|--------|--------|------------|-----------------|
| API p50 | < 100ms | < 200ms | > 500ms |
| API p95 | < 500ms | < 1s | > 2s |
| API p99 | < 1s | < 2s | > 5s |
| Database queries | < 50ms | < 100ms | > 200ms |
| WebSocket latency | < 50ms | < 100ms | > 500ms |

---

## 🆘 Troubleshooting Guide

### **Common Issues**

**Issue: High CPU Usage**
```bash
# Check processes
top
htop

# Check Node.js processes
ps aux | grep node

# Profile application
node --prof index.js
node --prof-process isolate-*.log

# Solution: Scale horizontally or optimize code
```

**Issue: Memory Leak**
```bash
# Monitor memory
free -m
ps aux --sort=-%mem | head

# Generate heap snapshot
kill -USR2 PID

# Analyze with Chrome DevTools
# Or use clinic.js
npm install -g clinic
clinic doctor -- node index.js
```

**Issue: Database Connection Pool Exhausted**
```bash
# Check active connections
SELECT count(*) FROM pg_stat_activity;

# Increase pool size or find long-running queries
SELECT pid, now() - pg_stat_activity.query_start AS duration, query
FROM pg_stat_activity
WHERE state = 'active'
ORDER BY duration DESC;
```

**Issue: WebSocket Disconnections**
```bash
# Check WebSocket server logs
tail -f logs/websocket.log

# Monitor connections
# Check for:
# - Load balancer timeouts
# - Reverse proxy configuration
# - Client-side reconnection logic
```

---

## 📞 On-Call Runbook

### **Escalation Path**

1. **Level 1:** Automated monitoring alerts
2. **Level 2:** On-call engineer (response within 15 min)
3. **Level 3:** Engineering lead (critical issues)
4. **Level 4:** CTO/VP Engineering (major outages)

### **Quick Response Commands**

```bash
# Check service status
systemctl status privacy-backend
pm2 status

# Restart services
pm2 restart privacy-backend
docker-compose restart backend

# Check recent errors
tail -n 100 logs/error.log | grep ERROR

# Check database
psql $DATABASE_URL -c "SELECT 1;"

# Scale up (if using cloud)
heroku ps:scale web=3 -a production-app

# Emergency: Stop all traffic
# (implement circuit breaker)
```

---

## 🎉 You're Ready for Production!

This operations manual provides everything you need to run a professional, production-grade privacy monitoring system. With:

✅ **Complete documentation suite**  
✅ **Environment management**  
✅ **Monitoring & alerting**  
✅ **Security procedures**  
✅ **Deployment automation**  
✅ **Performance optimization**  
✅ **Incident response**  
✅ **Maintenance schedules**  

**Operate with confidence!** 🚀

---

**Remember:** Good operations isn't just about preventing problems—it's about detecting them early, responding quickly, and learning from every incident.
