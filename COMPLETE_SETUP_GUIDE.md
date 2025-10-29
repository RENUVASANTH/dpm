# 🎯 Complete Real-Time Setup Guide

**Zero Mock Data | Real-Time WebSocket | Full Backend Integration**

Follow this step-by-step guide to run your complete privacy monitoring system with all features working in real-time.

---

## 📋 Prerequisites

- **Node.js** v16 or higher
- **PostgreSQL** 12 or higher
- **Chrome/Edge** browser for extension
- **Git** (optional)

---

## 🚀 Setup Steps

### **Step 1: PostgreSQL Database Setup**

#### **Install PostgreSQL**
- Download from: https://www.postgresql.org/download/
- Install and note your username/password

#### **Create Database**
```bash
# Open psql or use GUI tool (pgAdmin)
createdb privacyriskdb

# Or in psql:
psql -U postgres
CREATE DATABASE privacyriskdb;
\q
```

#### **Verify Connection**
```bash
psql -U postgres -d privacyriskdb -c "SELECT version();"
```

---

### **Step 2: Backend Configuration**

#### **Navigate to Backend Directory**
```bash
cd backend
```

#### **Install Dependencies**
```bash
npm install
```

This installs:
- express, cors, body-parser
- pg (PostgreSQL client)
- socket.io (WebSocket)
- bcrypt, jsonwebtoken (Auth)
- firebase-admin (Push notifications - optional)
- And more...

#### **Configure Environment**
```bash
# Copy example env file
cp .env.example .env

# Edit .env with your settings
```

Update `.env` with your values:
```env
# Required
PORT=3000
NODE_ENV=development

# Database (UPDATE THIS)
DATABASE_URL=postgres://YOUR_USERNAME:YOUR_PASSWORD@localhost:5432/privacyriskdb

# Security (CHANGE THESE)
JWT_SECRET=your-super-secret-jwt-key-here
SESSION_SECRET=your-super-secret-session-key-here

# CORS
FRONTEND_URL=http://localhost:5173

# Optional - Firebase Push Notifications
# FIREBASE_SERVICE_ACCOUNT_PATH=./firebase-service-account.json
```

#### **Initialize Database Tables**
```bash
npm run db:setup
```

Expected output:
```
🔄 Setting up Privacy Risk Database...
✅ Database connected successfully
✅ Users table created
✅ Privacy scores table created
✅ History table created
✅ WebAuthn credentials table created
✅ Reports table created
✅ Threat detections table created
✅ Tracker database table created
✅ Sessions table created
✅ Device tokens table created
🎉 Database setup complete!
```

#### **Verify Tables Created**
```bash
psql -U postgres -d privacyriskdb -c "\dt"
```

Should show:
- users
- privacy_scores
- history
- webauthn_credentials
- reports
- threat_detections
- tracker_database
- sessions
- device_tokens

---

### **Step 3: Start Backend Server**

```bash
npm run dev
```

Expected output:
```
✅ Database connected successfully
✅ Privacy Risk Backend listening at http://localhost:3000
✅ WebSocket server running
📊 Environment: development
```

#### **Test Backend Health**
```bash
# In a new terminal
curl http://localhost:3000/api/health
```

Expected response:
```json
{
  "status": "ok",
  "timestamp": "2025-10-29T...",
  "uptime": 5.123
}
```

✅ **Backend is ready!**

---

### **Step 4: Frontend Configuration**

#### **Navigate to Project Root**
```bash
# From backend/ directory
cd ..
```

#### **Install Frontend Dependencies**
```bash
npm install
```

This installs:
- React, React Router
- Vite (build tool)
- socket.io-client (WebSocket)
- Radix UI components
- TailwindCSS
- And more...

#### **Configure Environment**
```bash
# Copy example env file
cp .env.example .env.local
```

Content of `.env.local`:
```env
VITE_API_URL=http://localhost:3000
```

---

### **Step 5: Start Frontend Dev Server**

```bash
npm run dev
```

Expected output:
```
VITE v5.4.19  ready in 1234 ms

➜  Local:   http://localhost:5173/
➜  Network: use --host to expose
➜  press h + enter to show help
```

✅ **Frontend is ready!**

---

### **Step 6: Test the Integration**

#### **1. Open Dashboard**
- Navigate to: http://localhost:5173/
- Dashboard should load with data from backend

#### **2. Check Browser Console**
Open DevTools (F12) and look for:
```
✅ WebSocket connected: AbC123XyZ
📡 Joined room for user 1
```

#### **3. Test Real-Time Score Update**

In a new terminal:
```bash
curl -X POST http://localhost:3000/api/score \
  -H "Content-Type: application/json" \
  -d '{
    "userId": 1,
    "domain": "test-website.com",
    "thirdPartyScripts": 20,
    "thirdPartyIframes": 5,
    "piiDetected": 3,
    "cookiesCount": 15
  }'
```

**Expected:**
- ✅ Dashboard updates instantly
- ✅ Toast notification appears: "Score Updated"
- ✅ Stats refresh automatically
- ✅ Backend logs show: `📡 Real-time score update sent to user 1`

#### **4. Check Database**
```bash
psql -U postgres -d privacyriskdb -c "SELECT * FROM privacy_scores ORDER BY timestamp DESC LIMIT 5;"
```

Should show your test score.

---

### **Step 7: Install Browser Extension**

#### **Load Extension in Browser**
1. Open Chrome/Edge
2. Navigate to: `chrome://extensions/`
3. Enable "Developer mode" (top right)
4. Click "Load unpacked"
5. Select the `extension/` directory
6. Extension should appear in toolbar

#### **Verify Extension Loaded**
- Click extension icon
- Popup should open showing privacy score
- Should say "SECURE" or show risk level

#### **Test Extension Integration**
1. Visit any website (e.g., google.com)
2. Open extension popup
3. Should show privacy analysis
4. Check dashboard - new entry should appear
5. Backend should log the score calculation

---

### **Step 8: Test All Pages**

#### **Dashboard (http://localhost:5173/)**
- ✅ Shows privacy score from backend
- ✅ Displays threat counts
- ✅ Shows PII detections
- ✅ "LIVE" indicator is green
- ✅ Stats update automatically

#### **History (http://localhost:5173/history)**
- ✅ Shows browsing history from database
- ✅ Click "Export" downloads CSV
- ✅ Displays real timestamps
- ✅ No mock data

#### **Reports (http://localhost:5173/reports)**
- ✅ Shows submitted reports
- ✅ Submit new report updates list
- ✅ Real-time status updates
- ✅ Toast notifications work

#### **Settings (http://localhost:5173/settings)**
- ✅ Page loads correctly
- ✅ Theme toggle works

---

## 🧪 Testing Checklist

### **Backend Tests**

- [ ] Health check responds: `curl http://localhost:3000/api/health`
- [ ] Database connected (check console logs)
- [ ] WebSocket server running (check console logs)
- [ ] Can post score: `POST /api/score`
- [ ] Can fetch history: `GET /api/history?userId=1`
- [ ] Can submit report: `POST /api/report`

### **Frontend Tests**

- [ ] Dashboard loads without errors
- [ ] WebSocket connects (check console)
- [ ] Data comes from backend (not mock)
- [ ] Toast notifications appear
- [ ] Live indicator shows "LIVE"
- [ ] All navigation links work

### **Integration Tests**

- [ ] Extension detects page elements
- [ ] Score sent to backend
- [ ] Dashboard updates instantly
- [ ] WebSocket events received
- [ ] Database stores scores
- [ ] History shows new entries

### **Real-Time Tests**

- [ ] Score update triggers notification
- [ ] Multiple tabs update simultaneously
- [ ] Reconnects after disconnect
- [ ] Events reach correct user room
- [ ] No mock data anywhere

---

## 📊 System Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     Browser Extension                     │
│                    (Privacy Scanner)                      │
└────────────────────┬─────────────────────────────────────┘
                     │
                     │ POST /api/score
                     │ (Real privacy data)
                     ▼
┌──────────────────────────────────────────────────────────┐
│                  Backend API (Port 3000)                  │
├──────────────────────────────────────────────────────────┤
│  • Express.js REST API                                   │
│  • Socket.IO WebSocket Server                            │
│  • PostgreSQL Database                                   │
│  • ML Risk Scoring                                       │
│  • JWT Authentication                                    │
│  • Real-time Event Broadcasting                          │
└────────────┬────────────────────┬────────────────────────┘
             │                    │
             │ Store in DB        │ Emit WebSocket
             ▼                    ▼
┌─────────────────────┐  ┌──────────────────────────────┐
│  PostgreSQL         │  │   React Dashboard            │
│  Database           │  │   (Port 5173)                │
├─────────────────────┤  ├──────────────────────────────┤
│ • privacy_scores    │  │ • Real-time Updates          │
│ • history           │  │ • Toast Notifications        │
│ • reports           │  │ • Live Connection Status     │
│ • users             │  │ • Zero Mock Data             │
│ • sessions          │  │ • Socket.IO Client           │
│ • threat_detections │  │ • TypeScript API Client      │
└─────────────────────┘  └──────────────────────────────┘
```

---

## 🔧 Advanced Configuration

### **Firebase Push Notifications (Optional)**

#### **1. Setup Firebase Project**
- Go to: https://console.firebase.google.com/
- Create new project
- Enable Cloud Messaging
- Download service account JSON

#### **2. Configure Backend**
```bash
# Place firebase-service-account.json in backend/
mv ~/Downloads/firebase-service-account.json backend/

# Update backend/.env
echo "FIREBASE_SERVICE_ACCOUNT_PATH=./firebase-service-account.json" >> backend/.env
```

#### **3. Restart Backend**
```bash
cd backend
npm run dev
```

Should see:
```
✅ Firebase Admin initialized for push notifications
```

#### **4. Register Device Token**
```bash
curl -X POST http://localhost:3000/api/auth/device-token \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{"deviceToken":"YOUR_FCM_TOKEN","platform":"web"}'
```

---

### **WebAuthn Biometric Authentication**

Already implemented in backend! To use:

#### **1. Register Credential**
```javascript
// In browser console
const credential = await navigator.credentials.create({
  publicKey: {
    challenge: new Uint8Array([/* challenge */]),
    rp: { name: "CyberPrivacy Guardian" },
    user: { id: new Uint8Array([1]), name: "user@example.com", displayName: "User" },
    pubKeyCredParams: [{ alg: -7, type: "public-key" }]
  }
});
```

#### **2. Send to Backend**
```bash
curl -X POST http://localhost:3000/api/auth/webauthn/verify \
  -H "Content-Type: application/json" \
  -d '{"credential":{"id":"...","publicKey":"..."},"transports":["usb"]}'
```

---

### **Multiple Users**

#### **Create New User**
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email":"newuser@example.com",
    "username":"newuser",
    "password":"securepass123"
  }'
```

#### **Login**
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email":"newuser@example.com",
    "password":"securepass123"
  }'
```

Returns JWT token - use in Authorization header.

---

## 🐛 Troubleshooting

### **Backend won't start**

**Error:** `Database connection failed`
```bash
# Check PostgreSQL is running
pg_isready

# Check credentials in .env
# Verify DATABASE_URL format:
# postgres://username:password@localhost:5432/privacyriskdb
```

**Error:** `Port 3000 already in use`
```bash
# Find process using port
lsof -ti:3000   # Mac/Linux
netstat -ano | findstr :3000   # Windows

# Kill process or change port in .env
```

---

### **Frontend won't start**

**Error:** `Cannot find module 'socket.io-client'`
```bash
# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

**Error:** `CORS error in console`
```bash
# Update backend/.env
FRONTEND_URL=http://localhost:5173

# Restart backend
```

---

### **WebSocket not connecting**

1. **Check backend logs** - should show "WebSocket server running"
2. **Check browser console** - look for connection errors
3. **Verify ports** - backend on 3000, frontend on 5173
4. **Try polling transport**:
   ```typescript
   // In src/hooks/useWebSocket.ts
   transports: ['polling', 'websocket']
   ```

---

### **No data showing**

1. **Check database has data**:
   ```sql
   SELECT COUNT(*) FROM privacy_scores;
   SELECT COUNT(*) FROM history;
   ```

2. **Send test data**:
   ```bash
   curl -X POST http://localhost:3000/api/score \
     -H "Content-Type: application/json" \
     -d '{"userId":1,"domain":"test.com","score":75}'
   ```

3. **Check API calls** in browser Network tab

4. **Verify userId** - frontend uses ID 1 by default

---

## 📚 Documentation Files

| File | Purpose |
|------|---------|
| `README.md` | Main project overview |
| `BACKEND_SETUP.md` | Backend setup instructions |
| `REALTIME_SETUP_COMPLETE.md` | Backend real-time features |
| `REALTIME_FEATURES.md` | WebSocket & push notification guide |
| `FRONTEND_INTEGRATION_COMPLETE.md` | Frontend integration guide |
| `COMPLETE_SETUP_GUIDE.md` | This file - complete walkthrough |
| `backend/README.md` | Backend API documentation |
| `backend/INTEGRATION.md` | Integration examples |

---

## 🎯 What's Working

### ✅ **Backend Features**
- Real-time WebSocket with Socket.IO
- PostgreSQL database (zero mock data)
- JWT authentication & sessions
- WebAuthn biometric support
- ML-enhanced risk scoring
- Push notifications (Firebase)
- Advanced PII detection
- Threat monitoring
- Report management
- History tracking

### ✅ **Frontend Features**
- Real-time dashboard updates
- WebSocket connection
- Toast notifications
- Live connection indicator
- Authentication context
- TypeScript API client
- Loading states
- Error handling
- Export functionality

### ✅ **Integration Features**
- Browser extension → Backend
- Backend → Database
- Backend → Frontend (WebSocket)
- Frontend → Backend (REST API)
- Real-time event flow
- Automatic reconnection
- User-specific rooms

---

## 🚀 Quick Start Summary

```bash
# Terminal 1: Start PostgreSQL
# (Usually auto-starts, or: brew services start postgresql)

# Terminal 2: Backend
cd backend
npm install
npm run db:setup
npm run dev
# Wait for: ✅ Privacy Risk Backend listening at http://localhost:3000

# Terminal 3: Frontend
npm install
npm run dev
# Wait for: ➜  Local:   http://localhost:5173/

# Terminal 4: Test
curl -X POST http://localhost:3000/api/score \
  -H "Content-Type: application/json" \
  -d '{"userId":1,"domain":"test.com","score":85}'
# Check dashboard for instant update!

# Browser: Open http://localhost:5173/
# Extension: Load from chrome://extensions/
```

---

## 🎉 Success Criteria

Your system is working correctly when:

- [x] Backend starts without errors
- [x] Database tables created
- [x] Frontend loads dashboard
- [x] WebSocket shows "LIVE"
- [x] Score update triggers notification
- [x] Dashboard stats are real (not mock)
- [x] History page shows database entries
- [x] Reports can be submitted
- [x] Extension can scan pages
- [x] All data persists in PostgreSQL
- [x] Real-time events work
- [x] No mock data anywhere

---

## 📞 Final Verification

Run these commands to verify everything:

```bash
# 1. Check backend health
curl http://localhost:3000/api/health

# 2. Check WebSocket
# Open browser console at http://localhost:5173/
# Should see: ✅ WebSocket connected

# 3. Send test score
curl -X POST http://localhost:3000/api/score \
  -H "Content-Type: application/json" \
  -d '{"userId":1,"domain":"verify-test.com","thirdPartyScripts":10}'

# 4. Check database
psql -U postgres -d privacyriskdb -c "SELECT domain, score FROM privacy_scores ORDER BY timestamp DESC LIMIT 1;"

# 5. Verify dashboard updates
# Should see "verify-test.com" with score
```

**If all 5 steps work - YOU'RE DONE! 🎉**

---

## 🎊 Congratulations!

Your **real-time privacy monitoring system** is fully operational with:

✅ Zero mock data - everything from PostgreSQL  
✅ Real-time WebSocket updates  
✅ Browser extension integration  
✅ Secure authentication  
✅ ML-enhanced risk scoring  
✅ Push notifications support  
✅ Complete dashboard  
✅ History tracking  
✅ Report management  

**Start browsing and watch your privacy metrics update in real-time!** 🚀

---

**Need help?** Check the documentation files or review the troubleshooting section above.
