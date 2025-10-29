# 🚀 Backend Setup Complete Guide

Complete setup guide for the Privacy Risk Monitor backend with real-time ML-enhanced scoring.

## 📋 What's Included

✅ **Node.js + Express** backend server  
✅ **PostgreSQL** database with complete schema  
✅ **Socket.IO** for real-time WebSocket updates  
✅ **ML-enhanced** risk scoring algorithms  
✅ **Advanced PII** detection (SSN, credit cards, emails, etc.)  
✅ **Tracker database** with known tracking domains  
✅ **JWT authentication** with WebAuthn support  
✅ **Rate limiting** and security headers  
✅ **RESTful API** with comprehensive endpoints  

---

## 🎯 Quick Start (5 Minutes)

### 1. Install PostgreSQL

**Windows:**
```bash
# Download from: https://www.postgresql.org/download/windows/
# Or use Chocolatey:
choco install postgresql
```

**Mac:**
```bash
brew install postgresql
brew services start postgresql
```

**Linux:**
```bash
sudo apt-get install postgresql postgresql-contrib
sudo systemctl start postgresql
```

### 2. Create Database

```bash
# Access PostgreSQL
psql -U postgres

# Create database
CREATE DATABASE privacyriskdb;

# Create user (optional)
CREATE USER privacyuser WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE privacyriskdb TO privacyuser;

# Exit
\q
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure Environment

```bash
# Copy example env file
cp .env.example .env
```

Edit `.env` file:
```env
PORT=3000
NODE_ENV=development

# Update with your PostgreSQL credentials
DATABASE_URL=postgres://postgres:your_password@localhost:5432/privacyriskdb

# Generate secure secrets
JWT_SECRET=your_random_secret_key_here
SESSION_SECRET=another_random_secret_key

FRONTEND_URL=http://localhost:8080
```

### 5. Setup Database Tables

```bash
npm run db:setup
```

You should see:
```
✅ Users table created
✅ Privacy scores table created
✅ History table created
✅ Reports table created
✅ Threat detections table created
✅ Tracker database table created
✅ Sample tracker data inserted
🎉 Database setup completed successfully!
```

### 6. Start Backend Server

```bash
npm run dev
```

You should see:
```
✅ Database connected successfully
✅ Privacy Risk Backend listening at http://localhost:3000
✅ WebSocket server running
📊 Environment: development
```

### 7. Test Backend

Open a new terminal:
```bash
curl http://localhost:3000/api/health
```

Should return:
```json
{
  "status": "ok",
  "timestamp": "2025-10-29T03:45:51Z",
  "uptime": 12.345
}
```

🎉 **Backend is running!**

---

## 📁 Backend Structure

```
backend/
├── config/
│   └── database.js          # PostgreSQL connection pool
├── middleware/
│   └── auth.js              # JWT authentication middleware
├── routes/
│   ├── auth.js              # Authentication endpoints
│   ├── score.js             # Risk scoring endpoints
│   ├── report.js            # User reports endpoints
│   ├── history.js           # Privacy history endpoints
│   └── detection.js         # PII/tracker detection endpoints
├── scripts/
│   └── setup-db.js          # Database setup script
├── utils/
│   ├── ml-scoring.js        # ML-enhanced scoring logic
│   └── detection.js         # Advanced PII/tracker detection
├── index.js                 # Main server file
├── package.json             # Dependencies
├── .env.example             # Environment template
├── .env                     # Your configuration (create this)
└── README.md                # API documentation
```

---

## 🔧 Configuration Options

### Database Configuration

**Option 1: Connection String**
```env
DATABASE_URL=postgres://username:password@host:port/database
```

**Option 2: Individual Parameters**
```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=privacyriskdb
DB_USER=postgres
DB_PASSWORD=your_password
```

### Security Configuration

```env
# JWT token expiration
JWT_SECRET=your_very_secret_key

# Session management
SESSION_SECRET=another_secret_key

# Rate limiting (milliseconds)
RATE_LIMIT_WINDOW_MS=900000    # 15 minutes
RATE_LIMIT_MAX_REQUESTS=100     # 100 requests per window
```

### CORS Configuration

```env
# Frontend URL for CORS
FRONTEND_URL=http://localhost:8080

# Extension ID (optional, for production)
EXTENSION_ID=your-chrome-extension-id
```

---

## 🧪 Testing the API

### 1. Create a Test User

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "username": "testuser",
    "password": "password123"
  }'
```

Response:
```json
{
  "success": true,
  "message": "User registered successfully",
  "user": {
    "id": 1,
    "email": "test@example.com",
    "username": "testuser"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 2. Calculate a Privacy Score

```bash
curl -X POST http://localhost:3000/api/score \
  -H "Content-Type: application/json" \
  -d '{
    "userId": 1,
    "domain": "example.com",
    "thirdPartyScripts": 15,
    "thirdPartyIframes": 2,
    "thirdPartyImages": 8,
    "insecureResources": 0,
    "piiDetected": 3,
    "cookiesCount": 12,
    "formInputsWithPII": 1
  }'
```

Response:
```json
{
  "success": true,
  "score": 72,
  "analysis": {
    "score": 72,
    "riskLevel": "high",
    "factors": [...],
    "recommendations": [...]
  },
  "riskLevel": "high"
}
```

### 3. Get Privacy History

```bash
curl "http://localhost:3000/api/history?userId=1&days=7"
```

### 4. Submit a Report

```bash
curl -X POST http://localhost:3000/api/report \
  -H "Content-Type: application/json" \
  -d '{
    "userId": 1,
    "siteDomain": "suspicious-site.com",
    "evidence": "Site tracks location without consent",
    "notes": "Detected unauthorized tracking"
  }'
```

---

## 🔌 WebSocket Testing

### Using Browser Console

```javascript
// Connect to WebSocket
const socket = io('http://localhost:3000');

// Listen for connection
socket.on('connect', () => {
  console.log('✅ Connected to WebSocket');
  
  // Join user room
  socket.emit('join', 1); // userId
});

// Listen for score updates
socket.on('score-updated', (data) => {
  console.log('📊 New score received:', data);
});

// Listen for report confirmations
socket.on('report-submitted', (data) => {
  console.log('📝 Report submitted:', data);
});
```

---

## 🔗 Integration with Extension

### Step 1: Update Extension Manifest

Use the enhanced content script:

```json
{
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["content_script_backend.js"],
      "run_at": "document_start"
    }
  ]
}
```

### Step 2: Configure Backend URL

In `content_script_backend.js`:
```javascript
const BACKEND_URL = 'http://localhost:3000';
```

### Step 3: Reload Extension

1. Go to `chrome://extensions/`
2. Click reload icon on your extension
3. Visit any website
4. Check console for: `✅ Backend ML score: ...`

---

## 📊 Database Schema

### Users
```sql
id, email, username, password_hash, created_at, last_login, is_active
```

### Privacy Scores
```sql
id, user_id, domain, score, third_party_scripts, third_party_iframes,
third_party_images, insecure_resources, pii_detected, cookies_count,
form_inputs_with_pii, metadata, timestamp
```

### History (Time-Series)
```sql
id, user_id, domain, score, timestamp
```

### Reports
```sql
id, user_id, site_domain, evidence, notes, status, admin_notes,
created_at, updated_at
```

### Threat Detections
```sql
id, user_id, domain, threat_type, severity, description, details, timestamp
```

### Tracker Database
```sql
id, domain, tracker_type, company, privacy_policy_url, risk_level, last_updated
```

---

## 🛠️ Common Issues & Solutions

### Issue: "Database connection failed"

**Solution:**
```bash
# Check if PostgreSQL is running
pg_isready

# Restart PostgreSQL
# Windows: Services → PostgreSQL → Restart
# Mac: brew services restart postgresql
# Linux: sudo systemctl restart postgresql

# Verify connection string in .env
psql -U postgres -d privacyriskdb
```

### Issue: "Port 3000 already in use"

**Solution:**
```bash
# Find process using port 3000
# Windows:
netstat -ano | findstr :3000

# Mac/Linux:
lsof -i :3000

# Kill the process or change PORT in .env
PORT=3001
```

### Issue: "Cannot find module"

**Solution:**
```bash
# Clean install
rm -rf node_modules package-lock.json
npm install
```

### Issue: "JWT secret not set"

**Solution:**
```env
# Add to .env file
JWT_SECRET=any_random_string_at_least_32_characters_long
SESSION_SECRET=another_random_string_for_sessions
```

### Issue: "CORS error from extension"

**Solution:**
```javascript
// In backend/index.js, add your extension ID:
app.use(cors({
  origin: [
    'http://localhost:8080',
    'chrome-extension://YOUR_EXTENSION_ID_HERE'
  ],
  credentials: true
}));
```

---

## 🚀 Production Deployment

### Heroku Deployment

```bash
# Install Heroku CLI
# Login
heroku login

# Create app
heroku create privacy-risk-api

# Add PostgreSQL addon
heroku addons:create heroku-postgresql:hobby-dev

# Set environment variables
heroku config:set JWT_SECRET=$(openssl rand -hex 32)
heroku config:set SESSION_SECRET=$(openssl rand -hex 32)
heroku config:set NODE_ENV=production

# Deploy
git push heroku main

# Setup database
heroku run npm run db:setup

# View logs
heroku logs --tail
```

### Environment Variables for Production

```env
NODE_ENV=production
PORT=3000
DATABASE_URL=<heroku provides this>
JWT_SECRET=<use strong random key>
SESSION_SECRET=<use strong random key>
FRONTEND_URL=https://your-frontend-domain.com
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

---

## 📈 Monitoring

### Health Check

```bash
curl http://localhost:3000/api/health
```

### Database Stats

```bash
psql -U postgres -d privacyriskdb -c "SELECT COUNT(*) FROM privacy_scores;"
psql -U postgres -d privacyriskdb -c "SELECT COUNT(*) FROM users;"
```

### Server Logs

Development mode shows detailed logs:
```
✅ Database connected successfully
Executed query { text: 'INSERT INTO...', duration: 12, rows: 1 }
Client connected: socket-id-123
```

---

## 📚 API Documentation

See [backend/README.md](backend/README.md) for complete API documentation.

### Key Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/health` | GET | Server health check |
| `/api/auth/register` | POST | Register new user |
| `/api/auth/login` | POST | Login user |
| `/api/score` | POST | Calculate privacy score |
| `/api/score/stats` | GET | Get user statistics |
| `/api/history` | GET | Get privacy history |
| `/api/report` | POST | Submit report |
| `/api/detect/advanced` | POST | Advanced PII detection |

---

## 🎓 Next Steps

1. ✅ **Backend is running** - You've completed setup!
2. 📱 **Integrate with Extension** - See [INTEGRATION.md](backend/INTEGRATION.md)
3. 🎨 **Connect to Dashboard** - Update React app with API calls
4. 🧪 **Test End-to-End** - Verify full data flow
5. 🚀 **Deploy to Production** - Use Heroku/AWS/DigitalOcean

---

## 🆘 Need Help?

1. Check [backend/README.md](backend/README.md) for API docs
2. Review [INTEGRATION.md](backend/INTEGRATION.md) for integration guide
3. Check server logs for errors
4. Test endpoints with cURL
5. Verify database connection

---

**🎉 Congratulations! Your backend is fully operational with real-time ML-enhanced privacy monitoring!**
