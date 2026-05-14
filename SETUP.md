# GitHub Actions & Render.com Configuration Guide

## 📋 Quick Setup Checklist

This guide helps you configure the CI/CD pipeline for automatic deployment.

---

## Step 1: Prepare Your GitHub Repository

### 1.1 Ensure Repository is Public
- [ ] Go to GitHub repository Settings
- [ ] Scroll to "Danger Zone"
- [ ] Verify repository visibility is set to "Public"

### 1.2 Verify Required Files Exist
- [ ] `.github/workflows/deploy.yml` ✅ Created
- [ ] `backend/Dockerfile` ✅ Verified
- [ ] `frontend/Dockerfile` ✅ Verified
- [ ] `package.json` files with `start` scripts ✅ Verified

### 1.3 Push All Changes to Main Branch
```bash
git add .
git commit -m "Add GitHub Actions workflow and documentation"
git push origin main
```

---

## Step 2: Create DockerHub Account & Token

### 2.1 Create DockerHub Account (if needed)
1. Go to [DockerHub](https://hub.docker.com)
2. Click "Sign Up"
3. Complete registration

### 2.2 Create Personal Access Token
1. Log in to [DockerHub](https://hub.docker.com)
2. Click your username (top right) → "Account Settings"
3. Go to "Security" → "Personal Access Tokens"
4. Click "New Access Token"
5. Set description: `GitHub Actions`
6. Click "Generate"
7. **Copy the token** (you won't see it again!)
8. Create **two repositories** (make them public):
   - `todo-app-backend`
   - `todo-app-frontend`

---

## Step 3: Add GitHub Secrets

### 3.1 Access Repository Secrets
1. Go to your GitHub repository
2. Click "Settings" (top right menu)
3. Left sidebar → "Secrets and variables" → "Actions"

### 3.2 Add Secret #1: DockerHub Username
- Click "New repository secret"
- **Name**: `DOCKERHUB_USERNAME`
- **Value**: Your DockerHub username
- Click "Add secret"

### 3.3 Add Secret #2: DockerHub Token
- Click "New repository secret"
- **Name**: `DOCKERHUB_TOKEN`
- **Value**: The token you copied from DockerHub
- Click "Add secret"

### 3.4 Add Secret #3: Render Webhook URL (After Step 4)
- Will be added after configuring Render
- **Name**: `RENDER_DEPLOY_WEBHOOK_URL`
- **Value**: Webhook URL from Render dashboard

---

## Step 4: Configure Render.com

### 4.1 Create Render Account (if needed)
1. Go to [Render.com](https://render.com)
2. Click "Sign up"
3. Connect with GitHub account
4. Authorize Render to access your repositories

### 4.2 Create Backend Service
1. Click "New +" → "Web Service"
2. **Connect Repository**: Select your repository
3. **Configuration**:
   - Name: `be-todo`
   - Environment: Docker
   - Plan: Free
   - Dockerfile path: `./backend/Dockerfile`
4. **Environment Variables**:
   ```
   DB_HOST=dpg-d6r5omvdiees73c2nhk0-a.singapore-postgres.render.com
   DB_USER=todouser
   DB_PASSWORD=[your_password]
   DB_NAME=tododb_oefi
   DB_PORT=5432
   PORT=10000
   NODE_ENV=production
   ```
5. Click "Create Web Service"
6. Wait for deployment to complete

### 4.3 Create Frontend Service
1. Click "New +" → "Web Service"
2. **Connect Repository**: Select your repository
3. **Configuration**:
   - Name: `fe-todo`
   - Environment: Docker
   - Plan: Free
   - Dockerfile path: `./frontend/Dockerfile`
4. **Environment Variables**:
   ```
   REACT_APP_API_URL=https://be-todo-02230286.onrender.com
   NODE_ENV=production
   ```
5. Click "Create Web Service"
6. Wait for deployment to complete

### 4.4 Get Deployment Webhook URL
1. Go to your Render dashboard
2. Select a service → Settings
3. Scroll down to "Deploy Hook"
4. Copy the webhook URL
5. Add it to GitHub Secrets as `RENDER_DEPLOY_WEBHOOK_URL`

---

## Step 5: Verify Everything Works

### 5.1 Test GitHub Actions
1. Go to GitHub repository → "Actions" tab
2. You should see the workflow in the list
3. Make a small change and push to main:
   ```bash
   echo "# Updated" >> README.md
   git add .
   git commit -m "Test CI/CD pipeline"
   git push origin main
   ```
4. Watch the workflow execute in real-time
5. Check DockerHub for newly pushed images

### 5.2 Monitor Render Deployment
1. Go to Render dashboard
2. Select each service
3. Check "Logs" for deployment progress
4. Verify services are running (green status)

### 5.3 Test Your Application
1. Visit frontend URL: `https://fe-todo-02230286.onrender.com`
2. Test creating a new task
3. Verify backend is responding

---

## Troubleshooting

### Issue: GitHub Actions fails to build
**Solution**: 
- Check workflow logs: Actions tab → workflow run → logs
- Verify Dockerfile paths are correct
- Ensure all dependencies are in package.json

### Issue: DockerHub images not being pushed
**Solution**:
- Verify `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets are correct
- Check DockerHub repositories are public
- Ensure token has push permissions

### Issue: Render deployment fails
**Solution**:
- Check Render service logs
- Verify environment variables are set correctly
- Ensure database connection details are accurate
- Check Dockerfile paths in render.yaml

### Issue: Frontend can't connect to backend
**Solution**:
- Verify `REACT_APP_API_URL` environment variable in frontend service
- Check backend service is running and responding
- Verify CORS is enabled in backend

---

## File Reference

### GitHub Actions Workflow
**Location**: `.github/workflows/deploy.yml`
- Triggers on push to main
- Builds and pushes both images to DockerHub
- Triggers Render webhook for redeployment

### Backend Dockerfile
**Location**: `backend/Dockerfile`
- Multi-stage build
- Node.js 18-alpine
- Exposes port 5000

### Frontend Dockerfile
**Location**: `frontend/Dockerfile`
- Multi-stage build
- React build + Nginx
- Exposes port 3000

### Render Configuration
**Location**: `render.yaml`
- Backend service config
- Frontend service config
- Environment variables

---

## Command Reference

### Build Images Locally
```bash
# Backend
docker build -f backend/Dockerfile -t todo-app-backend:latest .

# Frontend
docker build -f frontend/Dockerfile -t todo-app-frontend:latest .
```

### Run Locally
```bash
docker-compose up -d
```

### Push to DockerHub
```bash
# Tag and push backend
docker tag todo-app-backend:latest [USERNAME]/todo-app-backend:latest
docker push [USERNAME]/todo-app-backend:latest

# Tag and push frontend
docker tag todo-app-frontend:latest [USERNAME]/todo-app-frontend:latest
docker push [USERNAME]/todo-app-frontend:latest
```

### View Logs
```bash
# GitHub Actions: Go to Actions tab in GitHub

# Docker containers
docker logs [container_name]

# Render: Go to Service → Logs in Render dashboard
```

---

## Security Reminders

✅ **DO:**
- Store secrets in GitHub Secrets
- Use environment variables in Docker
- Keep repository public (for free tier)
- Rotate tokens periodically

❌ **DON'T:**
- Commit `.env` files
- Hardcode credentials in code
- Share webhook URLs
- Use weak passwords

---

## Support Links

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Render Documentation](https://render.com/docs)
- [DockerHub Documentation](https://docs.docker.com/docker-hub/)
- [Docker Documentation](https://docs.docker.com/)

---

**Last Updated**: May 6, 2026
**Assignment**: DSO101 - Assignment 3
