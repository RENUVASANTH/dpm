# 🐳 Docker Deployment Guide

**Containerized Deployment for Privacy Monitoring System**

---

## 📦 Quick Start with Docker Compose

### **Prerequisites**
- Docker Engine 20.10+
- Docker Compose 2.0+

### **One-Command Deploy**

```bash
# Clone repository
git clone https://github.com/your-username/privacy-risk-monitor.git
cd privacy-risk-monitor

# Create environment file
cp .env.example .env.docker

# Edit .env.docker with your values
# Then start all services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f
```

---

## 🔧 Environment Configuration

### **Create `.env.docker` file:**

```env
# Database
DB_USER=privacyuser
DB_PASSWORD=SecurePassword123!
DB_NAME=privacyriskdb

# Backend
NODE_ENV=production
JWT_SECRET=your-256-bit-secret-key-here
SESSION_SECRET=your-session-secret-key-here
FRONTEND_URL=http://localhost

# Frontend
VITE_API_URL=http://localhost:3000
```

**Generate secure secrets:**
```bash
# Linux/Mac
openssl rand -hex 32

# Windows PowerShell
[Convert]::ToBase64String([System.Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
```

---

## 🚀 Deployment Steps

### **Step 1: Build Images**

```bash
# Build all images
docker-compose build

# Or build individually
docker build -t privacy-frontend:latest .
docker build -t privacy-backend:latest ./backend
```

### **Step 2: Start Services**

```bash
# Start in detached mode
docker-compose up -d

# Or start with logs visible
docker-compose up
```

**Expected output:**
```
Creating privacy-db        ... done
Creating privacy-backend   ... done
Creating privacy-frontend  ... done
Creating privacy-redis     ... done
```

### **Step 3: Initialize Database**

```bash
# Run database setup
docker-compose exec backend npm run db:setup

# Or manually connect to PostgreSQL
docker-compose exec postgres psql -U privacyuser -d privacyriskdb
```

### **Step 4: Verify Deployment**

```bash
# Check all containers are running
docker-compose ps

# Expected output:
# NAME                STATUS       PORTS
# privacy-db          Up (healthy) 0.0.0.0:5432->5432/tcp
# privacy-backend     Up (healthy) 0.0.0.0:3000->3000/tcp
# privacy-frontend    Up (healthy) 0.0.0.0:80->80/tcp
# privacy-redis       Up (healthy) 0.0.0.0:6379->6379/tcp
```

**Test endpoints:**
```bash
# Backend health check
curl http://localhost:3000/api/health

# Frontend
curl http://localhost/

# Database connection
docker-compose exec postgres pg_isready -U privacyuser
```

### **Step 5: Access Application**

- **Frontend:** http://localhost/
- **Backend API:** http://localhost:3000/api
- **PostgreSQL:** localhost:5432
- **Redis:** localhost:6379

---

## 📊 Container Management

### **View Logs**

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f postgres

# Last 100 lines
docker-compose logs --tail=100
```

### **Restart Services**

```bash
# Restart all
docker-compose restart

# Restart specific service
docker-compose restart backend
docker-compose restart frontend
```

### **Stop Services**

```bash
# Stop all (keep data)
docker-compose stop

# Stop and remove containers (keep data)
docker-compose down

# Stop and remove everything including volumes (⚠️ DATA LOSS)
docker-compose down -v
```

### **Update Application**

```bash
# Pull latest code
git pull origin main

# Rebuild and restart
docker-compose down
docker-compose build
docker-compose up -d

# Or use:
docker-compose up -d --build
```

---

## 🔍 Health Checks

All containers include health checks:

### **Check Health Status**

```bash
# View health status
docker-compose ps

# Detailed health check
docker inspect privacy-backend | grep -A 10 Health
```

### **Custom Health Checks**

**Backend:**
```bash
docker-compose exec backend wget --no-verbose --tries=1 --spider http://localhost:3000/api/health
```

**Frontend:**
```bash
docker-compose exec frontend wget --no-verbose --tries=1 --spider http://localhost/
```

**Database:**
```bash
docker-compose exec postgres pg_isready -U privacyuser
```

---

## 💾 Data Persistence

### **Volume Management**

```bash
# List volumes
docker volume ls

# Inspect volume
docker volume inspect privacy-risk-monitor_postgres_data

# Backup database volume
docker run --rm \
  -v privacy-risk-monitor_postgres_data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/postgres-backup-$(date +%Y%m%d).tar.gz /data

# Restore database volume
docker run --rm \
  -v privacy-risk-monitor_postgres_data:/data \
  -v $(pwd):/backup \
  alpine tar xzf /backup/postgres-backup-20250129.tar.gz -C /
```

### **Database Backup**

```bash
# Backup database
docker-compose exec postgres pg_dump -U privacyuser privacyriskdb > backup.sql

# Restore database
docker-compose exec -T postgres psql -U privacyuser privacyriskdb < backup.sql

# Automated backup script
cat > backup-db.sh << 'EOF'
#!/bin/bash
BACKUP_DIR="./backups"
mkdir -p $BACKUP_DIR
docker-compose exec -T postgres pg_dump -U privacyuser privacyriskdb | \
  gzip > "$BACKUP_DIR/backup-$(date +%Y%m%d-%H%M%S).sql.gz"
echo "Backup completed: $BACKUP_DIR/backup-$(date +%Y%m%d-%H%M%S).sql.gz"
EOF

chmod +x backup-db.sh
```

---

## 🔐 Production Security

### **Secure Environment Variables**

```bash
# Use Docker secrets in swarm mode
echo "your-jwt-secret" | docker secret create jwt_secret -
echo "your-session-secret" | docker secret create session_secret -

# Update docker-compose.yml to use secrets
```

**docker-compose.prod.yml:**
```yaml
version: '3.8'

services:
  backend:
    secrets:
      - jwt_secret
      - session_secret
    environment:
      JWT_SECRET_FILE: /run/secrets/jwt_secret
      SESSION_SECRET_FILE: /run/secrets/session_secret

secrets:
  jwt_secret:
    external: true
  session_secret:
    external: true
```

### **SSL/TLS with HTTPS**

**Add nginx-proxy and Let's Encrypt:**

```yaml
# docker-compose.prod.yml
services:
  nginx-proxy:
    image: nginxproxy/nginx-proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/tmp/docker.sock:ro
      - ./certs:/etc/nginx/certs
      - ./vhost:/etc/nginx/vhost.d
      - html:/usr/share/nginx/html
    labels:
      - "com.github.jrcs.letsencrypt_nginx_proxy_companion.nginx_proxy"

  letsencrypt:
    image: nginxproxy/acme-companion
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./certs:/etc/nginx/certs
      - acme:/etc/acme.sh
    environment:
      - DEFAULT_EMAIL=your-email@example.com

  backend:
    environment:
      - VIRTUAL_HOST=api.yourdomain.com
      - LETSENCRYPT_HOST=api.yourdomain.com
      - LETSENCRYPT_EMAIL=your-email@example.com

  frontend:
    environment:
      - VIRTUAL_HOST=yourdomain.com
      - LETSENCRYPT_HOST=yourdomain.com
      - LETSENCRYPT_EMAIL=your-email@example.com

volumes:
  html:
  acme:
```

---

## 📈 Scaling

### **Horizontal Scaling**

```bash
# Scale backend to 3 instances
docker-compose up -d --scale backend=3

# Scale with load balancer
```

**Add nginx load balancer:**
```yaml
services:
  nginx-lb:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx-lb.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - backend

  backend:
    deploy:
      replicas: 3
```

**nginx-lb.conf:**
```nginx
upstream backend {
    least_conn;
    server backend_1:3000;
    server backend_2:3000;
    server backend_3:3000;
}

server {
    listen 80;
    location / {
        proxy_pass http://backend;
    }
}
```

---

## 🐛 Troubleshooting

### **Container Won't Start**

```bash
# Check logs
docker-compose logs backend

# Check container status
docker-compose ps

# Inspect container
docker inspect privacy-backend

# Enter container for debugging
docker-compose exec backend sh
```

### **Database Connection Issues**

```bash
# Check PostgreSQL is running
docker-compose ps postgres

# Check database logs
docker-compose logs postgres

# Test connection
docker-compose exec backend psql $DATABASE_URL -c "SELECT 1"

# Check network
docker network inspect privacy-risk-monitor_default
```

### **Performance Issues**

```bash
# Check resource usage
docker stats

# Limit resources in docker-compose.yml
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 1G
        reservations:
          cpus: '1'
          memory: 512M
```

---

## 🚀 Production Deployment

### **Docker Swarm**

```bash
# Initialize swarm
docker swarm init

# Deploy stack
docker stack deploy -c docker-compose.prod.yml privacy

# List services
docker service ls

# Scale service
docker service scale privacy_backend=3

# Update service
docker service update --image privacy-backend:v2 privacy_backend

# Remove stack
docker stack rm privacy
```

### **Kubernetes**

**Generate Kubernetes manifests:**
```bash
# Install kompose
curl -L https://github.com/kubernetes/kompose/releases/download/v1.28.0/kompose-linux-amd64 -o kompose
chmod +x kompose
sudo mv kompose /usr/local/bin/

# Convert docker-compose to kubernetes
kompose convert -f docker-compose.yml

# Deploy to kubernetes
kubectl apply -f .

# Check status
kubectl get pods
kubectl get services
```

---

## 📦 Image Registry

### **Push to Docker Hub**

```bash
# Login
docker login

# Tag images
docker tag privacy-frontend:latest username/privacy-frontend:latest
docker tag privacy-backend:latest username/privacy-backend:latest

# Push
docker push username/privacy-frontend:latest
docker push username/privacy-backend:latest
```

### **Private Registry**

```bash
# Run private registry
docker run -d -p 5000:5000 --name registry registry:2

# Tag and push
docker tag privacy-backend:latest localhost:5000/privacy-backend:latest
docker push localhost:5000/privacy-backend:latest
```

---

## ✅ Production Checklist

- [ ] Environment variables secured
- [ ] Secrets managed properly
- [ ] SSL/TLS certificates configured
- [ ] Health checks working
- [ ] Logging configured
- [ ] Monitoring setup
- [ ] Backup strategy implemented
- [ ] Resource limits set
- [ ] Auto-restart enabled
- [ ] Database migrations automated
- [ ] Volume backups scheduled
- [ ] Security scanning enabled
- [ ] Performance tested
- [ ] Documentation updated

---

## 🎉 Your Dockerized System is Ready!

You now have a production-ready containerized deployment with:
- ✅ Multi-container orchestration
- ✅ Automatic health checks
- ✅ Data persistence
- ✅ Easy scaling
- ✅ Built-in security
- ✅ Simple backup/restore

**Deploy with confidence using Docker!** 🚀
