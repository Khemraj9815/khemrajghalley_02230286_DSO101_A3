# Deployment Verification Checklist

Complete this checklist to verify your deployment is working correctly.

---

## Phase 1: Local Setup & Testing

### Development Environment
- [ ] Node.js LTS installed (`node --version`)
- [ ] Docker installed (`docker --version`)
- [ ] Docker Compose installed (`docker-compose --version`)
- [ ] Git initialized and connected to GitHub

### Local Build Testing
- [ ] Backend builds: `docker build -f backend/Dockerfile -t todo-app-backend:latest .`
- [ ] Frontend builds: `docker build -f frontend/Dockerfile -t todo-app-frontend:latest .`
- [ ] docker-compose up works without errors: `docker-compose up -d`
- [ ] Containers start and remain running: `docker ps`
- [ ] Backend health check passes: `curl http://localhost:5000/health`
- [ ] Frontend loads: `curl http://localhost:3000`
- [ ] Services can communicate (check logs)

---

## Phase 2: GitHub Repository Setup

### Repository Configuration
- [ ] Repository is public (Settings → General)
- [ ] Main branch is the default branch
- [ ] All files committed and pushed to main
- [ ] `.gitignore` prevents secrets from being committed
- [ ] `.github/workflows/deploy.yml` exists and is valid

### File Structure Verification
- [ ] `.github/workflows/deploy.yml` ✅
- [ ] `backend/Dockerfile` ✅
- [ ] `frontend/Dockerfile` ✅
- [ ] `backend/package.json` has `start` script ✅
- [ ] `frontend/package.json` has `start` and `build` scripts ✅
- [ ] `docker-compose.yml` exists ✅
- [ ] `README.md` with documentation ✅

### GitHub Settings
- [ ] Actions tab shows workflow available
- [ ] Secrets are configured (Settings → Secrets and variables → Actions)
- [ ] Three secrets exist:
  - [ ] `DOCKERHUB_USERNAME`
  - [ ] `DOCKERHUB_TOKEN`
  - [ ] `RENDER_DEPLOY_WEBHOOK_URL`

---

## Phase 3: GitHub Actions Workflow

### Workflow Execution
- [ ] Triggered workflow after pushing to main
- [ ] Check Actions tab for workflow run
- [ ] All steps completed successfully:
  - [ ] Checkout Repository ✅
  - [ ] Login to DockerHub ✅
  - [ ] Build and Push Backend Image ✅
  - [ ] Build and Push Frontend Image ✅
  - [ ] Trigger Render Deployment ✅

### Logs Review
- [ ] No authentication errors
- [ ] No build errors in backend
- [ ] No build errors in frontend
- [ ] Images pushed successfully to DockerHub
- [ ] Render webhook triggered without errors

---

## Phase 4: DockerHub Verification

### Repository Setup
- [ ] DockerHub account active and logged in
- [ ] `todo-app-backend` repository exists (public)
- [ ] `todo-app-frontend` repository exists (public)
- [ ] Personal Access Token created and valid

### Image Verification
- [ ] Latest backend image pushed (with correct timestamp)
- [ ] Latest frontend image pushed (with correct timestamp)
- [ ] Images are public and accessible
- [ ] Image layers appear correctly
- [ ] Total size is reasonable (not bloated)

### Tag Verification
- [ ] Both images have `latest` tag
- [ ] (Optional) Version tags are present

---

## Phase 5: Render.com Deployment

### Service Configuration
#### Backend Service (be-todo)
- [ ] Service name: `be-todo`
- [ ] Environment: Docker
- [ ] Dockerfile path: `./backend/Dockerfile`
- [ ] Plan: Free
- [ ] Environment variables configured:
  - [ ] DB_HOST
  - [ ] DB_USER
  - [ ] DB_PASSWORD
  - [ ] DB_NAME
  - [ ] DB_PORT
  - [ ] PORT (10000)
  - [ ] NODE_ENV (production)

#### Frontend Service (fe-todo)
- [ ] Service name: `fe-todo`
- [ ] Environment: Docker
- [ ] Dockerfile path: `./frontend/Dockerfile`
- [ ] Plan: Free
- [ ] Environment variables configured:
  - [ ] REACT_APP_API_URL (points to backend)
  - [ ] NODE_ENV (production)

### Deployment Status
- [ ] Backend service shows "Running" status
- [ ] Frontend service shows "Running" status
- [ ] Both services deployed within last 24 hours
- [ ] No critical errors in deployment logs

### Service URLs
- [ ] Backend URL is accessible
- [ ] Frontend URL is accessible
- [ ] Frontend loads without errors
- [ ] Frontend can reach backend API

### Deploy Hook Configuration
- [ ] Deploy hook URL generated
- [ ] Hook URL added to GitHub Secrets
- [ ] Hook URL allows automatic redeployments

---

## Phase 6: Application Functionality

### Frontend Testing
- [ ] Home page loads (https://fe-todo-02230286.onrender.com)
- [ ] Layout displays correctly
- [ ] CSS styling applied
- [ ] React components render without errors
- [ ] No console errors in browser DevTools

### Backend Testing
- [ ] API endpoints respond (https://be-todo-02230286.onrender.com)
- [ ] Health check endpoint returns status
- [ ] Database connection established
- [ ] CORS configured properly

### Integration Testing
- [ ] Frontend successfully calls backend API
- [ ] Task list loads from backend
- [ ] New tasks can be created
- [ ] Tasks can be updated
- [ ] Tasks can be deleted
- [ ] No CORS errors

### Database
- [ ] PostgreSQL connected
- [ ] Tables created
- [ ] Data persisted between requests
- [ ] No connection errors in logs

---

## Phase 7: CI/CD Pipeline Testing

### Automated Deployment Trigger
1. [ ] Make a small change to code
2. [ ] Commit: `git commit -am "Test CI/CD"`
3. [ ] Push: `git push origin main`
4. [ ] GitHub Actions workflow triggers automatically
5. [ ] Workflow completes successfully
6. [ ] New images appear on DockerHub
7. [ ] Render services redeploy with new images
8. [ ] Changes appear in live application

### Manual Redeployment
- [ ] Can trigger redeployment from Render dashboard
- [ ] Can manually rebuild images locally
- [ ] Can push images manually to DockerHub

---

## Phase 8: Documentation & Deliverables

### Documentation Files
- [ ] `README.md` comprehensive and complete
- [ ] `SETUP.md` provides clear setup instructions
- [ ] `task.md` contains checklist and references
- [ ] Code comments explain complex sections
- [ ] Docker comments explain build stages

### Deliverables
- [ ] GitHub repository link (public)
- [ ] Frontend deployment URL functional
- [ ] Backend deployment URL functional
- [ ] Screenshots/evidence of:
  - [ ] GitHub Actions workflow success
  - [ ] DockerHub images pushed
  - [ ] Render services running
  - [ ] Application functionality

---

## Phase 9: Security Review

### Code Security
- [ ] No hardcoded credentials in code
- [ ] No credentials in commit history
- [ ] `.env` files in `.gitignore`
- [ ] `.github/workflows/deploy.yml` uses secrets

### Container Security
- [ ] Non-root user in Dockerfiles
- [ ] Minimal base images (alpine)
- [ ] Security updates applied
- [ ] No unnecessary permissions

### CI/CD Security
- [ ] GitHub Secrets properly used
- [ ] Render environment variables configured
- [ ] DockerHub token secured
- [ ] Webhook URL protected

---

## Phase 10: Performance & Optimization

### Image Optimization
- [ ] Backend image size < 200MB
- [ ] Frontend image size < 300MB
- [ ] Multi-stage builds reduce layers
- [ ] Unnecessary files not included

### Application Performance
- [ ] Frontend loads in < 3 seconds
- [ ] API requests complete in < 1 second
- [ ] No memory leaks in logs
- [ ] CPU usage normal

---

## Final Verification

### All Tasks Completed
- [ ] Task 1: GitHub repository setup ✅
- [ ] Task 2: Dockerfiles verified and optimized ✅
- [ ] Task 3: GitHub Actions workflow created ✅
- [ ] Task 4: Render.com deployment complete ✅

### Submission Ready
- [ ] All files committed to GitHub
- [ ] README.md contains all required sections
- [ ] Screenshots included in documentation
- [ ] Deployment URLs working
- [ ] Live application functional

---

## Status Summary

| Phase | Status | Notes |
|-------|--------|-------|
| Local Setup | [ ] | |
| GitHub Repo | [ ] | |
| Actions Workflow | [ ] | |
| DockerHub | [ ] | |
| Render Deployment | [ ] | |
| Functionality | [ ] | |
| CI/CD Testing | [ ] | |
| Documentation | [ ] | |
| Security | [ ] | |
| Performance | [ ] | |

---

## Sign-Off

- **Completion Date**: _______________
- **Student Name**: Khemraj Ghalley
- **Student ID**: 02230286
- **Verified by**: _______________

---

**Date**: May 6, 2026
**Assignment**: DSO101 - Assignment 3
