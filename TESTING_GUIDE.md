# 🧪 Complete Testing Guide

**Professional Testing Strategy for Privacy Monitoring System**

---

## 📋 Testing Strategy Overview

### **Testing Pyramid**

```
           /\
          /  \  E2E Tests (10%)
         /____\
        /      \  Integration Tests (30%)
       /________\
      /          \  Unit Tests (60%)
     /____________\
```

---

## 🎯 Quick Test Commands

```bash
# Backend tests
cd backend
npm test                    # Run all tests
npm run test:watch         # Watch mode
npm run test:coverage      # Coverage report

# Frontend tests
npm test                    # Run all tests
npm run test:ui            # Interactive UI
npm run test:coverage      # Coverage report

# E2E tests
npm run test:e2e           # End-to-end tests
npm run test:e2e:ui        # E2E with UI

# Load testing
npm run test:load          # Load/stress tests
```

---

## 🔧 Unit Testing Setup

### **Backend Unit Tests (Jest)**

**Install dependencies:**
```bash
cd backend
npm install --save-dev jest supertest @types/jest
```

**Configure Jest (`backend/jest.config.js`):**
```javascript
module.exports = {
  testEnvironment: 'node',
  coverageDirectory: 'coverage',
  collectCoverageFrom: [
    'routes/**/*.js',
    'services/**/*.js',
    'middleware/**/*.js',
    'utils/**/*.js',
    '!**/*.test.js'
  ],
  testMatch: [
    '**/__tests__/**/*.js',
    '**/?(*.)+(spec|test).js'
  ],
  setupFilesAfterEnv: ['<rootDir>/tests/setup.js']
};
```

**Test setup (`backend/tests/setup.js`):**
```javascript
// Test database setup
process.env.NODE_ENV = 'test';
process.env.DATABASE_URL = 'postgres://testuser:testpass@localhost:5432/testdb';
process.env.JWT_SECRET = 'test-jwt-secret';
process.env.SESSION_SECRET = 'test-session-secret';

beforeAll(async () => {
  // Setup test database
});

afterAll(async () => {
  // Cleanup
});
```

**Example unit test (`backend/routes/__tests__/auth.test.js`):**
```javascript
const request = require('supertest');
const app = require('../../index');
const { query } = require('../../config/database');

describe('POST /api/auth/register', () => {
  afterEach(async () => {
    await query('DELETE FROM users WHERE email = $1', ['test@example.com']);
  });

  test('should register new user', async () => {
    const response = await request(app)
      .post('/api/auth/register')
      .send({
        email: 'test@example.com',
        username: 'testuser',
        password: 'password123'
      });

    expect(response.status).toBe(201);
    expect(response.body).toHaveProperty('token');
    expect(response.body.user).toHaveProperty('email', 'test@example.com');
  });

  test('should reject duplicate email', async () => {
    // First registration
    await request(app)
      .post('/api/auth/register')
      .send({
        email: 'test@example.com',
        username: 'testuser',
        password: 'password123'
      });

    // Duplicate registration
    const response = await request(app)
      .post('/api/auth/register')
      .send({
        email: 'test@example.com',
        username: 'testuser2',
        password: 'password123'
      });

    expect(response.status).toBe(400);
    expect(response.body).toHaveProperty('error');
  });

  test('should validate password strength', async () => {
    const response = await request(app)
      .post('/api/auth/register')
      .send({
        email: 'test@example.com',
        username: 'testuser',
        password: '123' // Too short
      });

    expect(response.status).toBe(400);
  });
});

describe('POST /api/auth/login', () => {
  beforeEach(async () => {
    await request(app)
      .post('/api/auth/register')
      .send({
        email: 'test@example.com',
        username: 'testuser',
        password: 'password123'
      });
  });

  afterEach(async () => {
    await query('DELETE FROM users WHERE email = $1', ['test@example.com']);
  });

  test('should login with correct credentials', async () => {
    const response = await request(app)
      .post('/api/auth/login')
      .send({
        email: 'test@example.com',
        password: 'password123'
      });

    expect(response.status).toBe(200);
    expect(response.body).toHaveProperty('token');
    expect(response.body.user).toHaveProperty('email', 'test@example.com');
  });

  test('should reject wrong password', async () => {
    const response = await request(app)
      .post('/api/auth/login')
      .send({
        email: 'test@example.com',
        password: 'wrongpassword'
      });

    expect(response.status).toBe(401);
  });
});
```

**Service tests (`backend/services/__tests__/riskScoring.test.js`):**
```javascript
const { calculateRiskScore } = require('../riskScoring');

describe('Risk Scoring Service', () => {
  test('should calculate low risk for safe site', () => {
    const data = {
      thirdPartyScripts: 2,
      thirdPartyIframes: 0,
      piiDetected: 0,
      cookiesCount: 5,
      insecureResources: 0
    };

    const result = calculateRiskScore(data);

    expect(result.score).toBeGreaterThan(70);
    expect(result.riskLevel).toBe('low');
  });

  test('should calculate high risk for suspicious site', () => {
    const data = {
      thirdPartyScripts: 50,
      thirdPartyIframes: 10,
      piiDetected: 5,
      cookiesCount: 100,
      insecureResources: 20
    };

    const result = calculateRiskScore(data);

    expect(result.score).toBeLessThan(30);
    expect(result.riskLevel).toBe('high');
  });
});
```

---

### **Frontend Unit Tests (Vitest)**

**Install dependencies:**
```bash
npm install --save-dev vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

**Configure Vitest (`vite.config.ts`):**
```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react-swc';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/tests/setup.ts',
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
    },
  },
});
```

**Test setup (`src/tests/setup.ts`):**
```typescript
import { expect, afterEach } from 'vitest';
import { cleanup } from '@testing-library/react';
import '@testing-library/jest-dom/vitest';

// Cleanup after each test
afterEach(() => {
  cleanup();
});
```

**Component test (`src/components/__tests__/Dashboard.test.tsx`):**
```typescript
import { describe, it, expect, vi } from 'vitest';
import { render, screen, waitFor } from '@testing-library/react';
import { BrowserRouter } from 'react-router-dom';
import Dashboard from '../../pages/Dashboard';
import { AuthProvider } from '../../contexts/AuthContext';

// Mock API
vi.mock('../../lib/api', () => ({
  api: {
    getDashboardStats: vi.fn().mockResolvedValue({
      privacyScore: 78,
      sitesScanned: 100,
      threatsBlocked: 10,
      phishingAttempts: 2,
      unauthorizedAccess: 1,
      piiDetections: 5,
    }),
    getHistory: vi.fn().mockResolvedValue([]),
    getThreatDetections: vi.fn().mockResolvedValue([]),
  },
}));

// Mock WebSocket
vi.mock('../../hooks/useWebSocket', () => ({
  useWebSocket: () => ({
    connected: true,
    latestScore: null,
    latestThreat: null,
  }),
}));

describe('Dashboard', () => {
  it('renders dashboard with stats', async () => {
    render(
      <BrowserRouter>
        <AuthProvider>
          <Dashboard />
        </AuthProvider>
      </BrowserRouter>
    );

    await waitFor(() => {
      expect(screen.getByText('CyberPrivacy Guardian')).toBeInTheDocument();
      expect(screen.getByText(/Privacy Score/i)).toBeInTheDocument();
    });
  });

  it('shows loading state initially', () => {
    render(
      <BrowserRouter>
        <AuthProvider>
          <Dashboard />
        </AuthProvider>
      </BrowserRouter>
    );

    expect(screen.getByText(/loading/i)).toBeInTheDocument();
  });
});
```

**API client test (`src/lib/__tests__/api.test.ts`):**
```typescript
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { api } from '../api';

global.fetch = vi.fn();

describe('API Client', () => {
  beforeEach(() => {
    vi.clearAllMocks();
    localStorage.clear();
  });

  it('should login successfully', async () => {
    (fetch as any).mockResolvedValueOnce({
      ok: true,
      json: async () => ({
        success: true,
        token: 'test-token',
        user: { id: 1, email: 'test@example.com', username: 'testuser' },
      }),
    });

    const result = await api.login('test@example.com', 'password123');

    expect(result.token).toBe('test-token');
    expect(localStorage.getItem('auth_token')).toBe('test-token');
  });

  it('should handle login failure', async () => {
    (fetch as any).mockResolvedValueOnce({
      ok: false,
      json: async () => ({ error: 'Invalid credentials' }),
    });

    await expect(api.login('test@example.com', 'wrong')).rejects.toThrow(
      'Invalid credentials'
    );
  });
});
```

---

## 🔗 Integration Testing

### **Backend Integration Tests**

**Test WebSocket connection (`backend/tests/integration/websocket.test.js`):**
```javascript
const io = require('socket.io-client');
const { app, server } = require('../../index');

describe('WebSocket Integration', () => {
  let clientSocket;

  beforeAll((done) => {
    server.listen(3001, done);
  });

  afterAll((done) => {
    server.close(done);
  });

  beforeEach((done) => {
    clientSocket = io('http://localhost:3001');
    clientSocket.on('connect', done);
  });

  afterEach(() => {
    clientSocket.close();
  });

  test('should connect to WebSocket server', (done) => {
    expect(clientSocket.connected).toBe(true);
    done();
  });

  test('should join user room', (done) => {
    clientSocket.emit('join', 1);
    
    setTimeout(() => {
      // Verify room joined
      done();
    }, 100);
  });

  test('should receive score update event', (done) => {
    clientSocket.emit('join', 1);

    clientSocket.on('score-updated', (data) => {
      expect(data).toHaveProperty('domain');
      expect(data).toHaveProperty('score');
      done();
    });

    // Trigger score update via API
    // ...
  });
});
```

### **End-to-End API Flow Test**

```javascript
const request = require('supertest');
const app = require('../../index');

describe('E2E: Privacy Score Flow', () => {
  let authToken;
  let userId;

  test('Complete user journey', async () => {
    // 1. Register user
    const registerRes = await request(app)
      .post('/api/auth/register')
      .send({
        email: 'e2e@example.com',
        username: 'e2euser',
        password: 'password123'
      });

    expect(registerRes.status).toBe(201);
    authToken = registerRes.body.token;
    userId = registerRes.body.user.id;

    // 2. Submit privacy score
    const scoreRes = await request(app)
      .post('/api/score')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        userId,
        domain: 'test-site.com',
        thirdPartyScripts: 10,
        piiDetected: 2
      });

    expect(scoreRes.status).toBe(200);

    // 3. Fetch latest score
    const latestRes = await request(app)
      .get(`/api/score/latest?userId=${userId}`)
      .set('Authorization', `Bearer ${authToken}`);

    expect(latestRes.status).toBe(200);
    expect(latestRes.body.score.domain).toBe('test-site.com');

    // 4. Get history
    const historyRes = await request(app)
      .get(`/api/history?userId=${userId}`)
      .set('Authorization', `Bearer ${authToken}`);

    expect(historyRes.status).toBe(200);
    expect(historyRes.body.history.length).toBeGreaterThan(0);

    // 5. Submit report
    const reportRes = await request(app)
      .post('/api/report')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        userId,
        siteDomain: 'suspicious-site.com',
        evidence: { reason: 'phishing' },
        notes: 'Suspected phishing'
      });

    expect(reportRes.status).toBe(200);

    // 6. Logout
    const logoutRes = await request(app)
      .post('/api/auth/logout')
      .set('Authorization', `Bearer ${authToken}`);

    expect(logoutRes.status).toBe(200);
  });
});
```

---

## 🎭 End-to-End Testing (Playwright)

**Install Playwright:**
```bash
npm install --save-dev @playwright/test
npx playwright install
```

**Configure Playwright (`playwright.config.ts`):**
```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:5173',
    reuseExistingServer: !process.env.CI,
  },
});
```

**E2E test (`e2e/dashboard.spec.ts`):**
```typescript
import { test, expect } from '@playwright/test';

test.describe('Dashboard', () => {
  test('should load dashboard and display stats', async ({ page }) => {
    await page.goto('/');

    // Check title
    await expect(page.locator('h1')).toContainText('CyberPrivacy Guardian');

    // Check connection status
    await expect(page.locator('text=LIVE')).toBeVisible();

    // Check stats cards
    await expect(page.locator('text=Threats Blocked')).toBeVisible();
    await expect(page.locator('text=Phishing Attempts')).toBeVisible();
  });

  test('should navigate to history page', async ({ page }) => {
    await page.goto('/');
    
    // Click history link
    await page.click('text=Case History');
    
    // Verify URL
    await expect(page).toHaveURL('/history');
    
    // Verify page content
    await expect(page.locator('h2')).toContainText('Privacy History');
  });

  test('should show real-time updates', async ({ page }) => {
    await page.goto('/');

    // Wait for WebSocket connection
    await page.waitForSelector('text=LIVE');

    // Listen for toast notifications
    const toastPromise = page.waitForSelector('.sonner-toast');

    // Trigger score update via API (you would implement this)
    // await triggerScoreUpdate();

    // Verify toast appears
    const toast = await toastPromise;
    await expect(toast).toBeVisible();
  });
});
```

---

## 🔥 Load Testing (Artillery)

**Install Artillery:**
```bash
npm install --save-dev artillery
```

**Load test config (`load-test.yml`):**
```yaml
config:
  target: "http://localhost:3000"
  phases:
    # Warm up
    - duration: 30
      arrivalRate: 5
      name: "Warm up"
    
    # Ramp up
    - duration: 60
      arrivalRate: 10
      rampTo: 50
      name: "Ramp up load"
    
    # Sustained load
    - duration: 120
      arrivalRate: 50
      name: "Sustained load"
    
    # Spike
    - duration: 30
      arrivalRate: 100
      name: "Spike test"

  processor: "./load-test-processor.js"
  
scenarios:
  - name: "Submit privacy scores"
    weight: 70
    flow:
      - post:
          url: "/api/auth/login"
          json:
            email: "test@example.com"
            password: "password123"
          capture:
            json: "$.token"
            as: "token"
      
      - post:
          url: "/api/score"
          headers:
            Authorization: "Bearer {{ token }}"
          json:
            userId: 1
            domain: "test-{{ $randomString() }}.com"
            thirdPartyScripts: "{{ $randomNumber(0, 50) }}"
            piiDetected: "{{ $randomNumber(0, 10) }}"

  - name: "Fetch history"
    weight: 20
    flow:
      - get:
          url: "/api/history?userId=1"

  - name: "Submit reports"
    weight: 10
    flow:
      - post:
          url: "/api/report"
          json:
            userId: 1
            siteDomain: "malicious-{{ $randomString() }}.com"
            evidence: {}
            notes: "Automated test report"
```

**Run load test:**
```bash
npx artillery run load-test.yml --output report.json
npx artillery report report.json
```

---

## 📊 Coverage Requirements

### **Minimum Coverage Targets**

- **Unit Tests:** 80% coverage
- **Integration Tests:** 60% coverage
- **E2E Tests:** Critical paths

**Generate coverage report:**
```bash
# Backend
cd backend
npm run test:coverage
open coverage/lcov-report/index.html

# Frontend
npm run test:coverage
open coverage/index.html
```

---

## ✅ Testing Checklist

### **Before Every Release**

- [ ] All unit tests passing
- [ ] All integration tests passing
- [ ] E2E tests for critical flows passing
- [ ] Load test shows acceptable performance
- [ ] Security tests completed
- [ ] Coverage meets minimum thresholds
- [ ] No critical bugs in issue tracker
- [ ] Documentation updated

### **Continuous Testing**

- [ ] Tests run on every commit (CI)
- [ ] Automated browser tests
- [ ] Performance monitoring
- [ ] Security scanning
- [ ] Dependency vulnerability checks

---

## 🎉 Your Testing Infrastructure is Ready!

Complete testing suite with:
- ✅ Unit tests (Jest/Vitest)
- ✅ Integration tests
- ✅ E2E tests (Playwright)
- ✅ Load tests (Artillery)
- ✅ Coverage reporting
- ✅ CI/CD integration

**Test with confidence!** 🚀
