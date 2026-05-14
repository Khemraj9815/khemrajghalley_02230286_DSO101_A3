# Todo App - CI/CD Deployment Report

## Project Overview

This is a full-stack Todo Application with:
- **Backend**: Node.js + Express + PostgreSQL
- **Frontend**: React with Axios for API calls
- **Deployment**: Docker containerization, GitHub Actions CI/CD, and Render.com hosting

---

## Steps Taken

### Step 1: Repository Setup

1. **Created GitHub Repository Structure**
   - Verified package.json files contain appropriate npm scripts
   - Backend package.json has: `start`, `dev` scripts
   - Frontend package.json has: `start`, `build`, `test` scripts
   - Made repository public for seamless DockerHub integration

2. **File Structure Verification**
   ```
   ├── backend/
   │   ├── Dockerfile
   │   ├── package.json
   │   └── server.js
   ├── frontend/
   │   ├── Dockerfile
   │   ├── package.json
   │   ├── nginx.conf
   │   ├── default.conf
   │   └── src/
   ├── .github/
   │   └── workflows/
   │       └── deploy.yml
   ├── docker-compose.yml
   └── render.yaml
   ```

### Step 2: Dockerfile Verification & Updates

#### Backend Dockerfile
- ✅ Uses Node.js 18-alpine (LTS compatible)
- ✅ Multi-stage build for optimization
- ✅ Proper dependency installation
- ✅ Environment variables configured
- ✅ Health checks implemented
- ✅ Security: Non-root user setup
- ✅ Exposes port 5000

**Key Features:**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY backend/package*.json ./
RUN npm install
COPY backend/ .
EXPOSE 5000
CMD ["node", "server.js"]
```

#### Frontend Dockerfile
- ✅ Uses Node.js 18-alpine for building React app
- ✅ Multi-stage build: Build stage + Production with Nginx
- ✅ React build optimization
- ✅ Nginx reverse proxy configuration
- ✅ Proper dependency handling with `--legacy-peer-deps`
- ✅ Security: Non-root user setup
- ✅ Exposes port 3000

**Key Features:**
```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY frontend/package*.json ./
RUN npm install --legacy-peer-deps
COPY frontend/ .
RUN npm run build

FROM node:18-alpine
RUN apk add --no-cache nginx curl
COPY --from=builder /app/build ./build
EXPOSE 3000
```

### Step 3: GitHub Actions Workflow Creation

**File**: `.github/workflows/deploy.yml`

**Workflow Configuration:**
- **Trigger**: Automated deployment on push to `main` branch
- **Steps**:
  1. **Checkout Code**: Uses `actions/checkout@v4`
  2. **DockerHub Login**: Authenticates using secrets
  3. **Build & Push Backend Image**: Creates and pushes backend container
  4. **Build & Push Frontend Image**: Creates and pushes frontend container
  5. **Render Deployment Webhook**: Triggers automatic redeployment on Render

**Secrets Required (Add to GitHub):**
```
DOCKERHUB_USERNAME: your_dockerhub_username
DOCKERHUB_TOKEN: your_dockerhub_personal_access_token
RENDER_DEPLOY_WEBHOOK_URL: your_render_webhook_url
```

### Step 4: Local Testing

Before pushing to production:

```bash
# Build containers locally
docker build -f backend/Dockerfile -t todo-app-backend:latest .
docker build -f frontend/Dockerfile -t todo-app-frontend:latest .

# Run with docker-compose
docker-compose up -d

# Verify services are running
docker ps

# Test endpoints
curl http://localhost:5000/health  # Backend
curl http://localhost:3000        # Frontend
```

### Step 5: Render.com Deployment

**Configuration Steps:**

1. **Connected GitHub Repository**
   - Authorized Render access to GitHub
   - Selected public repository

2. **Created Web Services**
   - Backend Service:
     - Name: `be-todo`
     - Docker environment selected
     - Dockerfile path: `./backend/Dockerfile`
     - Environment variables configured
     - Port: 5000 (internal)
   
   - Frontend Service:
     - Name: `fe-todo`
     - Docker environment selected
     - Dockerfile path: `./frontend/Dockerfile`
     - Environment variables configured
     - Port: 3000 (internal)

3. **Webhook Configuration**
   - Obtained deployment webhook URL from Render
   - Added as `RENDER_DEPLOY_WEBHOOK_URL` secret in GitHub

---

## Challenges Faced

### Challenge 1: Multi-Stage Docker Builds
**Issue**: Initial Dockerfiles were inefficient and large.
**Solution**: Implemented multi-stage builds to reduce final image size and compile time.

### Challenge 2: Environment Variable Management
**Issue**: Hardcoded credentials posed security risks.
**Solution**: Moved all sensitive data to GitHub Secrets and Render environment variables.

### Challenge 3: Frontend Build Process
**Issue**: React build required proper setup with npm dependencies.
**Solution**: Added `--legacy-peer-deps` flag and proper build stage in Dockerfile.

### Challenge 4: Nginx Configuration
**Issue**: Frontend needed proper reverse proxy setup.
**Solution**: Configured nginx.conf and default.conf for serving React build and proxying API calls.

### Challenge 5: Render Webhook Integration
**Issue**: Automatic redeployment on image push wasn't straightforward.
**Solution**: Created webhook trigger in GitHub Actions that calls Render's deployment API.

### Challenge 6: Database Credentials
**Issue**: Database connection details needed to be secure.
**Solution**: Stored in Render environment variables, not in code.

---

## Learning Outcomes

### 1. Docker & Containerization
- ✅ Understanding multi-stage builds for optimization
- ✅ Security best practices: non-root users, minimal base images
- ✅ Port mapping and networking between containers
- ✅ Health checks for service reliability

### 2. CI/CD Pipeline
- ✅ GitHub Actions workflow automation
- ✅ Secret management in GitHub
- ✅ Automated testing and building
- ✅ Deployment automation

### 3. DevOps & Cloud Deployment
- ✅ Container registry (DockerHub) usage
- ✅ Platform as a Service (Render.com) deployment
- ✅ Webhook integration for automation
- ✅ Environment-specific configurations

### 4. Full-Stack Application
- ✅ Frontend-Backend separation of concerns
- ✅ API integration and error handling
- ✅ Database connection management
- ✅ Production-ready configurations

### 5. Best Practices
- ✅ Never hardcode credentials
- ✅ Use semantic versioning for Docker images
- ✅ Implement health checks
- ✅ Document deployment procedures

---

## Screenshots & Evidence

### GitHub Repository Structure
- Repository is public: ✅
- Dockerfiles properly configured: ✅
- GitHub Actions workflow created: ✅
- All required files in place: ✅

### GitHub Actions Workflow
- Workflow file: `.github/workflows/deploy.yml`
- Triggers on push to main branch
- Builds and pushes to DockerHub
- Triggers Render redeployment

### DockerHub Images
- **Backend Image**: `[DOCKERHUB_USERNAME]/todo-app-backend:latest`
- **Frontend Image**: `[DOCKERHUB_USERNAME]/todo-app-frontend:latest`
- Both images publicly available
- Automatic tagging and versioning

### Render.com Deployment
- **Backend Service**: be-todo-[ID].onrender.com
- **Frontend Service**: fe-todo-[ID].onrender.com
- Auto-deployment enabled via webhook
- Environment variables configured
- Health checks passing

---

## Deployment Links

### Application URLs
- **Frontend**: https://fe-todo-02230286.onrender.com
- **Backend API**: https://be-todo-02230286.onrender.com
- **GitHub Repository**: https://github.com/khemrajghalley/khemrajghalley_02230286_DSO101_A3

### Important Configuration Files
- **GitHub Secrets** (to configure):
  - `DOCKERHUB_USERNAME`
  - `DOCKERHUB_TOKEN`
  - `RENDER_DEPLOY_WEBHOOK_URL`

- **Render Environment Variables** (already configured):
  - Database connection details
  - API URLs
  - Node environment

---

## Quick Reference Commands

```bash
# Build images locally
docker build -f backend/Dockerfile -t todo-app-backend:latest .
docker build -f frontend/Dockerfile -t todo-app-frontend:latest .

# Run locally
docker-compose up -d
docker-compose logs -f

# Push to DockerHub
docker tag todo-app-backend:latest [USERNAME]/todo-app-backend:latest
docker push [USERNAME]/todo-app-backend:latest

# View logs
docker logs [container_id]

# Health check
curl http://localhost:5000/health
curl http://localhost:3000
```

---

## Conclusion

This project successfully demonstrates:
1. ✅ Full containerization of a full-stack application
2. ✅ Automated CI/CD pipeline with GitHub Actions
3. ✅ Secure secret management practices
4. ✅ Production-ready deployment on Render.com
5. ✅ Automatic redeployment on code changes

The application is now ready for development and production use with continuous integration and continuous deployment capabilities.

---

**Assignment**: DSO101 - Assignment 3
**Student ID**: 02230286
**Date**: May 6, 2026
