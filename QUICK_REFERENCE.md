# ⚡ Quick Reference Guide

**Fast access to common commands and configurations**

---

## 🚀 Getting Started (30 Seconds)

```bash
# Automated setup (recommended)
npm run setup

# Start both servers
npm run dev:all

# Open browser
# http://localhost:5173
```

---

## 📋 Common Commands

### **Development**
```bash
# Start backend only
cd backend && npm run dev

# Start frontend only
npm run dev

# Start both servers
npm run dev:all

# Install all dependencies
npm install && cd backend && npm install
```

### **Database**
```bash
cd backend

# Setup database (first time)
npm run db:setup

# Reset database
npm run db:reset

# Run migrations
npm run db:migrate

# Backup database
npm run db:backup

# Connect to database
psql $DATABASE_URL
```

### **Testing**
```bash
# Frontend tests
npm test
npm run test:coverage
npm run test:ui

# Backend tests
cd backend
npm test
npm run test:coverage

# E2E tests
npm run test:e2e

# Load testing
npm run test:load
```

### **Docker**
```bash
# Build images
docker-compose build

# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# View logs
docker-compose logs -f

# Restart service
docker-compose restart backend

# Remove everything (including data)
docker-compose down -v
```

### **Deployment**
```bash
# Build for production
npm run build

# Preview production build
npm run preview

# Deploy to Heroku
git push heroku main

# Deploy to Vercel
vercel --prod

# PM2 (on VPS)
pm2 start backend/ecosystem.config.js
pm2 status
pm2 logs
pm2 restart all
```

---

## 🔧 Configuration Files

### **Backend Environment**
```env
# backend/.env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgres://user:pass@localhost:5432/privacyriskdb
JWT_SECRET=your-secret-here
SESSION_SECRET=your-session-secret-here
FRONTEND_URL=http://localhost:5173
```

### **Frontend Environment**
```env
# .env.local
VITE_API_URL=http://localhost:3000
```

### **Docker Environment**
```env
# .env.docker (for docker-compose)
DB_USER=privacyuser
DB_PASSWORD=SecurePassword123!
DB_NAME=privacyriskdb
JWT_SECRET=your-secret-here
SESSION_SECRET=your-session-secret-here
VITE_API_URL=http://localhost:3000
```

---

## 🐛 Troubleshooting

### **Backend won't start**
```bash
# Check if port is in use
netstat -ano | findstr :3000

# Check PostgreSQL is running
psql --version
pg_isready

# Verify environment variables
cd backend && cat .env

# Clear and reinstall
cd backend
rm -rf node_modules package-lock.json
npm install
```

### **Frontend won't start**
```bash
# Clear cache
rm -rf node_modules package-lock.json dist
npm install

# Check TypeScript errors
npx tsc --noEmit

# Check environment
cat .env.local
```

### **WebSocket not connecting**
```bash
# Check backend is running
curl http://localhost:3000/api/health

# Check CORS settings in backend/.env
# FRONTEND_URL should match frontend URL

# Check browser console for errors
# Open DevTools (F12) → Console
```

### **Database connection error**
```bash
# Test connection
psql $DATABASE_URL -c "SELECT 1;"

# Create database manually
psql -U postgres
CREATE DATABASE privacyriskdb;
\q

# Run setup again
cd backend && npm run db:setup
```

---

## 🔌 API Endpoints

### **Health Check**
```bash
GET http://localhost:3000/api/health
```

### **Authentication**
```bash
# Register
POST /api/auth/register
{
  "email": "user@example.com",
  "username": "username",
  "password": "password123"
}

# Login
POST /api/auth/login
{
  "email": "user@example.com",
  "password": "password123"
}

# Logout
POST /api/auth/logout
Headers: Authorization: Bearer {token}
```

### **Privacy Scores**
```bash
# Submit score
POST /api/score
Headers: Authorization: Bearer {token}
{
  "userId": 1,
  "domain": "example.com",
  "thirdPartyScripts": 10,
  "piiDetected": 2
}

# Get latest score
GET /api/score/latest?userId=1
Headers: Authorization: Bearer {token}
```

### **History**
```bash
# Get history
GET /api/history?userId=1&limit=50
Headers: Authorization: Bearer {token}

# Get domain history
GET /api/history?userId=1&domain=example.com
Headers: Authorization: Bearer {token}
```

### **Reports**
```bash
# Get reports
GET /api/report?userId=1
Headers: Authorization: Bearer {token}

# Submit report
POST /api/report
Headers: Authorization: Bearer {token}
{
  "userId": 1,
  "siteDomain": "suspicious-site.com",
  "evidence": { "reason": "phishing" },
  "notes": "Suspected phishing attempt"
}
```

---

## 🔍 Database Queries

### **Check data**
```sql
-- Count records
SELECT COUNT(*) FROM privacy_scores;
SELECT COUNT(*) FROM users;
SELECT COUNT(*) FROM history;
SELECT COUNT(*) FROM reports;

-- View recent scores
SELECT * FROM privacy_scores 
ORDER BY timestamp DESC 
LIMIT 10;

-- View users
SELECT id, email, username, created_at 
FROM users;

-- View reports
SELECT * FROM reports 
WHERE user_id = 1 
ORDER BY created_at DESC;
```

### **Clean data**
```sql
-- Delete old data (older than 90 days)
DELETE FROM privacy_scores 
WHERE timestamp < NOW() - INTERVAL '90 days';

DELETE FROM history 
WHERE timestamp < NOW() - INTERVAL '90 days';

-- Delete test data
DELETE FROM users WHERE email LIKE '%test%';
DELETE FROM privacy_scores WHERE domain LIKE '%test%';
```

---

## 📊 Monitoring

### **Check Health**
```bash
# Backend health
curl http://localhost:3000/api/health

# Database health
psql $DATABASE_URL -c "SELECT 1;"

# Frontend health
curl http://localhost:5173
```

### **View Logs**
```bash
# Backend logs
cd backend
tail -f logs/application.log
tail -f logs/error.log

# Docker logs
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f postgres

# PM2 logs
pm2 logs
pm2 logs backend --lines 100
```

### **Resource Usage**
```bash
# Docker stats
docker stats

# System resources
top
htop

# Disk usage
df -h

# Memory usage
free -m
```

---

## 🎯 Performance Testing

### **Load Test**
```bash
# Install Artillery
npm install -g artillery

# Run load test
artillery run load-test.yml

# Quick test
artillery quick --count 100 --num 10 http://localhost:3000/api/health
```

### **Database Performance**
```sql
-- Show slow queries
SELECT query, calls, total_time, mean_time
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;

-- Show table sizes
SELECT 
  table_name,
  pg_size_pretty(pg_total_relation_size(table_name::regclass)) as size
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY pg_total_relation_size(table_name::regclass) DESC;

-- Show index usage
SELECT 
  schemaname,
  tablename,
  indexname,
  idx_scan as index_scans
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;
```

---

## 🔐 Security

### **Generate Secrets**
```bash
# Linux/Mac
openssl rand -hex 32

# Windows PowerShell
[Convert]::ToBase64String([System.Security.Cryptography.RandomNumberGenerator]::GetBytes(32))

# Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### **SSL Certificate (Let's Encrypt)**
```bash
# Install certbot
sudo apt-get install certbot

# Generate certificate
sudo certbot certonly --standalone -d yourdomain.com

# Auto-renewal
sudo certbot renew --dry-run
```

### **Firewall Rules**
```bash
# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow PostgreSQL (from localhost only)
sudo ufw allow from 127.0.0.1 to any port 5432

# Enable firewall
sudo ufw enable
```

---

## 📦 Browser Extension

### **Load Extension**
```
1. Open chrome://extensions/
2. Enable "Developer mode"
3. Click "Load unpacked"
4. Select extension/ directory
5. Extension icon appears in toolbar
```

### **Update Extension**
```
1. Make changes to extension files
2. Go to chrome://extensions/
3. Click reload icon on your extension
4. Test changes
```

### **Package for Distribution**
```bash
# Zip extension
cd extension
zip -r ../extension.zip .

# Upload to Chrome Web Store
# https://chrome.google.com/webstore/devconsole
```

---

## 🎨 Frontend Development

### **Add New Page**
```typescript
// 1. Create page component
// src/pages/NewPage.tsx
export default function NewPage() {
  return <div>New Page</div>;
}

// 2. Add route in App.tsx
import NewPage from "./pages/NewPage";
<Route path="/new-page" element={<NewPage />} />

// 3. Add navigation link
<a href="/new-page">New Page</a>
```

### **Add API Endpoint**
```typescript
// In src/lib/api.ts
async getNewData(userId: number): Promise<any> {
  const response = await fetch(
    `${this.baseUrl}/api/new-endpoint?userId=${userId}`,
    { headers: this.getHeaders() }
  );
  return await response.json();
}
```

---

## 🔄 Git Workflow

### **Start New Feature**
```bash
git checkout -b feature/your-feature
# Make changes
git add .
git commit -m "Add feature description"
git push origin feature/your-feature
# Create pull request on GitHub
```

### **Update from Main**
```bash
git checkout main
git pull origin main
git checkout feature/your-feature
git merge main
```

### **Deploy**
```bash
git checkout main
git merge feature/your-feature
git push origin main
# CI/CD pipeline deploys automatically
```

---

## 📚 Documentation Links

| Document | Purpose |
|----------|---------|
| [COMPLETE_SETUP_GUIDE.md](COMPLETE_SETUP_GUIDE.md) | Full setup walkthrough |
| [PRODUCTION_DEPLOYMENT_GUIDE.md](PRODUCTION_DEPLOYMENT_GUIDE.md) | Production deployment |
| [DOCKER_DEPLOYMENT.md](DOCKER_DEPLOYMENT.md) | Docker guide |
| [TESTING_GUIDE.md](TESTING_GUIDE.md) | Testing strategies |
| [OPERATIONS_MASTER_GUIDE.md](OPERATIONS_MASTER_GUIDE.md) | Operations manual |
| [FRONTEND_INTEGRATION_COMPLETE.md](FRONTEND_INTEGRATION_COMPLETE.md) | Frontend details |

---

## 🆘 Getting Help

### **Check Documentation**
1. Read COMPLETE_SETUP_GUIDE.md
2. Check relevant topic guide
3. Review troubleshooting section

### **Debug Steps**
1. Check logs (backend/logs/)
2. Check browser console (F12)
3. Test health endpoints
4. Verify environment variables
5. Check database connection

### **Common Issues**
- Port already in use → Change port or kill process
- Database error → Check credentials and PostgreSQL running
- WebSocket not connecting → Check CORS and backend running
- Tests failing → Check environment and dependencies

---

## ⚡ Keyboard Shortcuts

### **Development**
- **Ctrl+C** - Stop server
- **Ctrl+Shift+R** - Hard refresh browser
- **F12** - Open DevTools
- **Ctrl+Shift+I** - Open DevTools

### **VS Code**
- **Ctrl+`** - Toggle terminal
- **Ctrl+P** - Quick file open
- **Ctrl+Shift+F** - Search in files
- **F5** - Start debugging

---

## 🎯 Next Steps

1. ✅ Run setup: `npm run setup`
2. ✅ Start servers: `npm run dev:all`
3. ✅ Test integration: Send test score
4. ✅ Load extension: chrome://extensions/
5. ✅ Read docs: COMPLETE_SETUP_GUIDE.md
6. ✅ Deploy: Choose deployment option

---

**Keep this guide handy for quick reference!** 🚀

**Bookmark in browser or pin to desktop for easy access.**
