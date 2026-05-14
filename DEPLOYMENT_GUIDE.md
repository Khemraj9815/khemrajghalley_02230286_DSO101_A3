# DSO101 Assignment 3: Complete Deployment Guide

## Overview

This guide provides step-by-step instructions to deploy your Todo App CI/CD pipeline using Docker, GitHub Actions, DockerHub, and Render.com.

---

## Phase 1: Repository & Code Setup ✅

### 1.1 Verify Repository Structure

```bash
# Ensure your repository is public and contains these files:
ls -la                    # Root directory
ls -la backend/           # Backend files
ls -la frontend/          # Frontend files
ls -la .github/workflows/ # GitHub Actions workflows
```

### 1.2 Verify Key Files Exist

✅ **Required Files:**
- `backend/package.json` - Backend dependencies
- `backend/server.js` - Express server with PostgreSQL connection
- `backend/.env` - Local development database config
- `backend/.env.production` - Production database credentials
- `backend/Dockerfile` - Backend container definition
- `frontend/package.json` - React frontend dependencies
- `frontend/Dockerfile` - Frontend container definition
- `.github/workflows/deploy.yml` - GitHub Actions CI/CD workflow
- `render.yaml` - Render.com deployment configuration
- `docker-compose.yml` - Local development orchestration

### 1.3 Verify Package.json Scripts

**Backend (`backend/package.json`):**
```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "node server.js"
  }
}
```

**Frontend (`frontend/package.json`):**
```json
{
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test"
  }
}
```

---

## Phase 2: Docker Setup & Testing

### 2.1 Build Docker Images Locally

```bash
# Build backend image
docker build -f backend/Dockerfile -t todo-app-backend:latest .

# Build frontend image
docker build -f frontend/Dockerfile -t todo-app-frontend:latest .

# Verify images were created
docker images | grep todo-app
```

### 2.2 Test Backend with Local PostgreSQL

```bash
# Start local PostgreSQL (if using docker-compose)
docker-compose up -d postgres

# Wait 10 seconds for database to initialize
sleep 10

# Run backend container
docker run -p 5000:5000 \
  -e DB_HOST=host.docker.internal \
  -e DB_USER=postgres \
  -e DB_PASSWORD=your_password \
  -e DB_NAME=todo_db \
  -e DB_PORT=5432 \
  -e NODE_ENV=development \
  todo-app-backend:latest

# Test health endpoint
curl http://localhost:5000/health
# Expected response: {"status":"OK","message":"Server is running"}
```

### 2.3 Test Frontend

```bash
# Run frontend container
docker run -p 3000:3000 \
  -e REACT_APP_API_URL=http://localhost:5000 \
  -e NODE_ENV=development \
  todo-app-frontend:latest

# Visit http://localhost:3000 in your browser
```

### 2.4 Tag Images for DockerHub

```bash
# Get your DockerHub username (replace khemraj9815 with yours)
DOCKER_USERNAME="khemraj9815"

# Tag backend image
docker tag todo-app-backend:latest ${DOCKER_USERNAME}/todo-app-backend:latest

# Tag frontend image
docker tag todo-app-frontend:latest ${DOCKER_USERNAME}/todo-app-frontend:latest

# Verify tags
docker images | grep todo-app
```

---

## Phase 3: DockerHub Push

### 3.1 Login to DockerHub

```bash
# Login to DockerHub from command line
docker login

# When prompted, enter your DockerHub credentials:
# - Username: khemraj9815 (or your username)
# - Password: <your-dockerhub-token-or-password>
```

### 3.2 Push Images to DockerHub

```bash
# Push backend image
docker push khemraj9815/todo-app-backend:latest

# Push frontend image
docker push khemraj9815/todo-app-frontend:latest

# Monitor push progress (watch for 100% completion)
```

### 3.3 Verify on DockerHub

```bash
# Visit https://hub.docker.com/r/khemraj9815/todo-app-backend
# Visit https://hub.docker.com/r/khemraj9815/todo-app-frontend
# Confirm both repositories exist and show your pushed images
```

---

## Phase 4: GitHub Actions Setup

### 4.1 Add GitHub Secrets

Go to your GitHub repository → Settings → Secrets and variables → Actions

**Required Secrets:**

1. **DOCKERHUB_USERNAME**
   - Value: `khemraj9815` (your DockerHub username)

2. **DOCKERHUB_TOKEN**
   - Create at: https://hub.docker.com/settings/security
   - Value: Your personal access token from DockerHub

3. **RENDER_DEPLOY_WEBHOOK_URL**
   - Get from Render.com (see Phase 5)
   - Format: `https://api.render.com/deploy/srv-xxxxx?key=xxxxx`

### 4.2 Verify Workflow File

```bash
cat .github/workflows/deploy.yml
```

Should contain:
- ✅ Triggers on `push` to `main` branch
- ✅ Checkout step
- ✅ DockerHub login step using secrets
- ✅ Backend build and push step
- ✅ Frontend build and push step
- ✅ Render webhook trigger step

### 4.3 Test GitHub Actions (Optional)

To test without deploying:
```bash
# View workflow runs
# Navigate to GitHub repo → Actions tab
# Make a test commit and push
# Watch workflow execute in real-time
```

---

## Phase 5: Render.com Setup

### 5.1 Create PostgreSQL Database on Render

1. Visit https://dashboard.render.com
2. Click "New" → "PostgreSQL"
3. Configure:
   - **Name**: `tododb`
   - **Region**: Choose closest to your location
   - **Database**: `tododb_oefi`
   - **User**: `tododb_48je`
4. Copy credentials immediately:
   - **Hostname**: `dpg-d82jrcfavr4c73dunmfg-a.c123.render.com`
   - **Port**: `5432`
   - **User**: `tododb_48je`
   - **Password**: `dss9YRnphxUmWOwklK6lp7mjWaP4lPgj` ⚠️ **Save this!**
   - **Database**: `tododb_oefi`

### 5.2 Update Environment Variables

Update `/backend/.env.production`:

```bash
DB_HOST=dpg-d82jrcfavr4c73dunmfg-a.c123.render.com
DB_USER=tododb_48je
DB_PASSWORD=dss9YRnphxUmWOwklK6lp7mjWaP4lPgj
DB_NAME=tododb_oefi
DB_PORT=5432
PORT=10000
NODE_ENV=production
```

Update `render.yaml`:

```yaml
services:
  - type: web
    name: be-todo
    env: docker
    plan: free
    dockerfilePath: ./backend/Dockerfile
    envVars:
      - key: DB_HOST
        value: dpg-d82jrcfavr4c73dunmfg-a.c123.render.com
      - key: DB_USER
        value: tododb_48je
      - key: DB_PASSWORD
        value: dss9YRnphxUmWOwklK6lp7mjWaP4lPgj
      - key: DB_NAME
        value: tododb_oefi
      - key: DB_PORT
        value: "5432"
      - key: PORT
        value: "10000"
      - key: NODE_ENV
        value: production
```

### 5.3 Create Backend Service on Render

1. Visit https://dashboard.render.com
2. Click "New" → "Web Service"
3. Connect your GitHub repository
4. Configure:
   - **Name**: `be-todo`
   - **Region**: Same as database
   - **Runtime**: `Docker`
   - **Branch**: `main`
   - **Dockerfile Path**: `backend/Dockerfile`
   - **Plan**: Free
5. Add environment variables (from `render.yaml` or `.env.production`)
6. Deploy!

**Expected URL**: `https://be-todo-02230286.onrender.com`

### 5.4 Create Frontend Service on Render

1. Click "New" → "Web Service"
2. Configure:
   - **Name**: `fe-todo`
   - **Runtime**: `Docker`
   - **Dockerfile Path**: `frontend/Dockerfile`
   - **Plan**: Free
3. Add environment variable:
   - **Key**: `REACT_APP_API_URL`
   - **Value**: `https://be-todo-02230286.onrender.com`
4. Deploy!

**Expected URL**: `https://fe-todo-02230286.onrender.com`

### 5.5 Create Deploy Webhook (for GitHub Actions)

1. On Render backend service page
2. Settings → Deploy Hook
3. Copy the webhook URL
4. Add to GitHub Secrets as `RENDER_DEPLOY_WEBHOOK_URL`

---

## Phase 6: Verification & Testing

### 6.1 Backend Health Check

```bash
# Test your backend is running
curl https://be-todo-02230286.onrender.com/health

# Expected response:
# {"status":"OK","message":"Server is running"}
```

### 6.2 Database Connection Test

```bash
# Check backend logs on Render for any database errors
# Should show: "Database initialized successfully"
```

### 6.3 Frontend Accessibility

```bash
# Visit frontend URL
# https://fe-todo-02230286.onrender.com

# Should load React app without errors
# Check browser console for any API connection issues
```

### 6.4 API Integration Test

```bash
# Create a todo item
curl -X POST https://be-todo-02230286.onrender.com/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Task","description":"This is a test"}'

# Get all tasks
curl https://be-todo-02230286.onrender.com/api/tasks

# Update a task
curl -X PUT https://be-todo-02230286.onrender.com/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"completed":true}'

# Delete a task
curl -X DELETE https://be-todo-02230286.onrender.com/api/tasks/1
```

### 6.5 Full UI Test

1. Visit `https://fe-todo-02230286.onrender.com`
2. Test adding a new task
3. Test marking task as complete
4. Test deleting a task
5. Refresh page to verify persistence

---

## Phase 7: CI/CD Pipeline Testing

### 7.1 Trigger GitHub Actions

```bash
# Make a small commit to main branch
echo "# Test commit" >> README.md
git add README.md
git commit -m "Test GitHub Actions workflow"
git push origin main

# Watch the workflow execute:
# GitHub Repo → Actions → Latest workflow run
```

### 7.2 Monitor Workflow Steps

1. **Checkout** - Retrieve code ✅
2. **DockerHub Login** - Authenticate ✅
3. **Build Backend** - `docker build` ✅
4. **Push Backend** - Push to `khemraj9815/todo-app-backend:latest` ✅
5. **Build Frontend** - `docker build` ✅
6. **Push Frontend** - Push to `khemraj9815/todo-app-frontend:latest` ✅
7. **Trigger Render Webhook** - Auto-deploy ✅

### 7.3 Verify Automatic Deployment

After workflow completes:

1. Check Render dashboard
2. Both services should show "Live" status
3. New deployment should be visible in deployment history
4. Test application again to confirm new version

---

## Phase 8: Troubleshooting

### Issue: Database Connection Failed

**Error**: `ENOTFOUND dpg-d82jrcfavr4c73dunmfg-a.c123.render.com`

**Solutions**:

```bash
# 1. Verify database credentials in render.yaml
cat render.yaml | grep DB_

# 2. Test connection from Render PostgreSQL settings
# Check database is running in Render dashboard

# 3. Check environment variables on Render service
# Backend service → Environment → Verify all DB_* variables

# 4. Restart the backend service
# Settings → Restart → Force Deploy

# 5. Check backend logs
# Logs tab should show "Database initialized successfully"
```

### Issue: Frontend Can't Connect to Backend

**Error**: CORS error or API 404

**Solutions**:

```bash
# 1. Verify REACT_APP_API_URL is set correctly
# Frontend service → Environment → REACT_APP_API_URL
# Should be: https://be-todo-02230286.onrender.com

# 2. Check backend CORS settings
cat backend/server.js | grep -A 5 "cors"

# 3. Verify backend health
curl https://be-todo-02230286.onrender.com/health

# 4. Check frontend logs in browser
# Open DevTools → Console → Look for error messages
```

### Issue: Docker Build Fails

**Error**: `npm: not found` or `node: not found`

**Solutions**:

```bash
# 1. Verify Dockerfile uses node:18-alpine
cat backend/Dockerfile | head -3

# 2. Build locally to test
docker build -f backend/Dockerfile -t test-backend .

# 3. Check package.json exists
ls backend/package.json

# 4. Check node_modules not included in COPY
# Should be: COPY backend/package*.json ./
# NOT: COPY backend/ . (before npm install)
```

### Issue: GitHub Actions Workflow Fails

**Error**: Authentication failed or push failed

**Solutions**:

```bash
# 1. Verify GitHub Secrets are set
# Repo → Settings → Secrets and variables → Actions
# Should have: DOCKERHUB_USERNAME, DOCKERHUB_TOKEN, RENDER_DEPLOY_WEBHOOK_URL

# 2. Verify DockerHub token is valid
# https://hub.docker.com/settings/security

# 3. Check workflow syntax
cat .github/workflows/deploy.yml

# 4. View workflow logs
# GitHub Repo → Actions → Failed workflow → View logs
```

---

## Phase 9: Performance & Optimization

### 9.1 Monitor Application

```bash
# Check Render dashboard for:
- CPU usage
- Memory usage
- Error rates
- Response times
```

### 9.2 Scale as Needed

On Render free tier:
- Services auto-pause after 15 minutes
- Cold start on first request (30-60 seconds)
- Limited to free resources

Upgrade to paid plan for:
- Always-on services
- Faster cold starts
- More resources

### 9.3 Database Optimization

```bash
# Monitor database connections
# Render PostgreSQL dashboard

# Expected queries:
- CREATE TABLE tasks (if not exists)
- SELECT/INSERT/UPDATE/DELETE on tasks table
```

---

## Phase 10: Final Verification Checklist

### ✅ Repository Setup
- [ ] GitHub repository is public
- [ ] All code pushed to `main` branch
- [ ] `.env.production` matches `render.yaml`

### ✅ Docker Images
- [ ] Backend image builds successfully
- [ ] Frontend image builds successfully
- [ ] Images tagged for DockerHub
- [ ] Images pushed to DockerHub

### ✅ GitHub Actions
- [ ] `deploy.yml` exists in `.github/workflows/`
- [ ] Workflow triggers on push to main
- [ ] All secrets configured in GitHub
- [ ] Workflow can build and push images

### ✅ Render.com
- [ ] PostgreSQL database created
- [ ] Backend service deployed
- [ ] Frontend service deployed
- [ ] Environment variables set correctly

### ✅ Application Testing
- [ ] Backend health check passes
- [ ] Database connection works
- [ ] Frontend loads without errors
- [ ] API endpoints work (create/read/update/delete)
- [ ] UI functionality works end-to-end

### ✅ CI/CD Pipeline
- [ ] Make a test commit
- [ ] GitHub Actions workflow runs
- [ ] Images are built and pushed
- [ ] Render webhook triggers deployment
- [ ] Application updates on Render

---

## Summary

Your Todo App CI/CD deployment includes:

1. **Docker**: Containerized backend and frontend
2. **GitHub Actions**: Automated build and push on commits
3. **DockerHub**: Centralized image registry
4. **Render.com**: Automatic deployment from Docker images
5. **PostgreSQL**: Render-hosted database for production data

The pipeline is fully automated:
```
Code Push → GitHub Actions → Docker Build → DockerHub Push → Render Webhook → Auto Deploy
```

**Deployment URLs:**
- 🚀 Backend: https://be-todo-02230286.onrender.com
- 🎨 Frontend: https://fe-todo-02230286.onrender.com

---

## Additional Resources

- [Docker Documentation](https://docs.docker.com/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [DockerHub Documentation](https://docs.docker.com/docker-hub/)
- [Render.com Documentation](https://render.com/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

---

**Last Updated**: 2024  
**Assignment**: DSO101 - Assignment 3  
**Student ID**: 02230286
