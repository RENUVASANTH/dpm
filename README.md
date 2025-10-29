# Shielded Browsing AI - Privacy Risk Monitor

A comprehensive privacy protection solution featuring:
- 🔒 **Real-time Privacy Risk Engine** browser extension
- 🎨 **Modern React dashboard** for privacy analytics
- 🛡️ **Intelligent threat detection** and risk scoring

## Project info

**URL**: https://lovable.dev/projects/8bc735df-2ac9-4d7d-b678-1a19dace9e6b

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/8bc735df-2ac9-4d7d-b678-1a19dace9e6b) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## 🧩 Components

### 1. Backend API (Optional but Recommended)
**Node.js + Express + PostgreSQL + Socket.IO**

Real-time backend with ML-enhanced risk scoring:
- 🤖 **Machine Learning** risk algorithms
- 🔍 **Advanced PII** detection (SSN, credit cards, etc.)
- 📊 **Tracker database** with known tracking domains
- 📈 **Privacy history** tracking and analytics
- 🔥 **Real-time WebSocket** updates
- 🔐 **JWT + WebAuthn** authentication

**[➡️ Backend Setup Guide](BACKEND_SETUP.md)**

### 2. Browser Extension
**Chrome/Edge Extension with Privacy Monitoring**

Real-time privacy analysis on every page:
- 🔍 Detects third-party trackers (scripts, iframes, images)
- 🍪 Monitors cookies and storage
- 🔐 Identifies PII in forms (email, phone, SSN)
- ⚠️ Checks for insecure HTTP resources
- 📊 Calculates privacy risk score (0-100)
- 🎯 Works with Single Page Applications (SPAs)
- 🔗 Optional backend integration for ML scoring

**[➡️ Extension Documentation](extension/README.md)**

### 3. Web Dashboard
**React + TypeScript + Vite + shadcn/ui**

Modern privacy monitoring dashboard:
- 📊 Privacy score visualization
- 📈 Historical tracking data
- 🚨 Threat detection alerts
- 🤖 AI chat assistant
- 🌓 Dark/Light theme

---

## 🚀 Quick Start

### Option 1: Extension Only (Standalone)

#### Installation

1. **Navigate to the extension directory:**
   ```bash
   cd extension
   ```

2. **Generate icons (optional, for better appearance):**
   ```bash
   node generate-icons.js
   ```
   Or manually create 16.png, 48.png, and 128.png in the `icons/` folder.

3. **Load the extension in your browser:**
   - Open `chrome://extensions/` (Chrome) or `edge://extensions/` (Edge)
   - Enable "Developer mode"
   - Click "Load unpacked"
   - Select the `extension` directory

4. **Start browsing:** The extension icon will show privacy risk scores for each site you visit.

### Option 2: Full Stack (Backend + Extension + Dashboard)

For ML-enhanced scoring and real-time monitoring:

```bash
# 1. Setup Backend (requires PostgreSQL)
cd backend
npm install
cp .env.example .env
# Edit .env with your database credentials
npm run db:setup
npm run dev
# Backend runs at http://localhost:3000

# 2. Update extension to use backend
# In extension/manifest.json, change:
# "js": ["content_script_backend.js"]

# 3. Load extension and test
# Backend ML scores will be used automatically
```

**[➡️ Complete Backend Setup Guide](BACKEND_SETUP.md)**  
**[➡️ Integration Guide](backend/INTEGRATION.md)**

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [SETUP_COMPLETE.md](SETUP_COMPLETE.md) | Complete setup overview |
| [BACKEND_SETUP.md](BACKEND_SETUP.md) | Backend installation guide |
| [backend/README.md](backend/README.md) | Backend API documentation |
| [backend/INTEGRATION.md](backend/INTEGRATION.md) | Integration guide |
| [extension/README.md](extension/README.md) | Extension documentation |
| [extension/INSTALL.md](extension/INSTALL.md) | Extension installation |

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────┐
│         Browser Extension                    │
│  ┌────────────────┐   ┌──────────────┐      │
│  │ Content Script │──▶│  Background  │      │
│  │  (Analyzer)    │   │   Worker     │      │
│  └────────────────┘   └──────────────┘      │
└──────────┬───────────────────────────────────┘
           │
           │ HTTP/WebSocket (optional)
           ▼
┌──────────────────────────────────────────────┐
│         Backend API (Optional)               │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐      │
│  │  ML     │─▶│Database │  │Socket.IO│      │
│  │ Scoring │  │(Postgres)│  │(Real-time)│   │
│  └─────────┘  └─────────┘  └─────────┘      │
└──────────┬───────────────────────────────────┘
           │
           │ WebSocket
           ▼
┌──────────────────────────────────────────────┐
│       React Dashboard                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │Dashboard │  │ History  │  │ Reports  │   │
│  └──────────┘  └──────────┘  └──────────┘   │
└──────────────────────────────────────────────┘
```

---

## 🔥 Features Comparison

| Feature | Extension Only | With Backend |
|---------|---------------|--------------|
| Privacy scoring | ✅ Local heuristics | ✅ ML-enhanced |
| Tracker detection | ✅ Basic | ✅ Database lookup |
| PII detection | ✅ Simple patterns | ✅ Advanced algorithms |
| History tracking | ❌ | ✅ Time-series DB |
| Real-time updates | ❌ | ✅ WebSocket |
| User accounts | ❌ | ✅ JWT + WebAuthn |
| Reporting system | ❌ | ✅ Full CRUD |
| API access | ❌ | ✅ RESTful API |

For detailed documentation, see [extension/README.md](extension/README.md).

## How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/8bc735df-2ac9-4d7d-b678-1a19dace9e6b) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/features/custom-domain#custom-domain)
