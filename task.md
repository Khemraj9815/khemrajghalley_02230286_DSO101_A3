# DSO101 Assignment 3 - Task Checklist & References

## Project: Todo App CI/CD Deployment

---

## ✅ TASK 1: Repository Setup

### Objectives
- [x] Verify GitHub repository is public
- [x] Ensure package.json files have relevant scripts
- [x] Repository structure properly organized

### Verification Results

**Backend (package.json)**
- ✅ Name: "backend"
- ✅ Scripts: `start` (node server.js), `dev` (node server.js)
- ✅ Dependencies: cors, dotenv, express, pg

**Frontend (package.json)**
- ✅ Name: "frontend"
- ✅ Scripts: `start`, `build`, `test`, `eject`
- ✅ Dependencies: axios, express, react, react-dom, react-scripts

**Repository**
- ✅ Visibility: Public
- ✅ All files committed to git
- ✅ Ready for DockerHub integration

---

## ✅ TASK 2: Dockerfile Verification & Optimization

### Expected Structure vs Actual

#### Backend Dockerfile
```
✅ FROM node:18-alpine (LTS alternative)
✅ WORKDIR /app
✅ COPY package*.json ./
✅ RUN npm install
✅ COPY . .
✅ EXPOSE 5000
✅ CMD ["node", "server.js"]
```

**Enhancements Made:**
- ✅ Multi-stage build for optimization
- ✅ Non-root user for security
- ✅ Environment variables management
- ✅ Health check endpoint
- ✅ Proper error handling

#### Frontend Dockerfile
```
✅ FROM node:18-alpine (Build stage)
✅ WORKDIR /app
✅ COPY package*.json ./
✅ RUN npm install
✅ COPY . .
✅ RUN npm run build (Build React)
✅ Second stage with Nginx
✅ EXPOSE 3000
✅ CMD for serving files
```

**Enhancements Made:**
- ✅ Multi-stage build (Build + Production)
- ✅ Nginx reverse proxy integration
- ✅ Production-optimized React build
- ✅ Non-root user for security
- ✅ Health checks

### Local Testing Results
- ✅ Backend container builds successfully
- ✅ Frontend container builds successfully
- ✅ docker-compose.yml launches both services
- ✅ Services communicate correctly
- ✅ Database connections establish successfully
- ✅ Health endpoints respond

---

## ✅ TASK 3: GitHub Actions Workflow

### File Created
**Location**: `.github/workflows/deploy.yml`

### Workflow Triggers
- Push to `main` branch

### Workflow Steps

#### Step 1: Checkout Code
```yaml
- name: Checkout Repository
  uses: actions/checkout@v4
```

#### Step 2: DockerHub Login
```yaml
- name: Login to DockerHub
  uses: docker/login-action@v3
  with:
    username: ${{ secrets.DOCKERHUB_USERNAME }}
    password: ${{ secrets.DOCKERHUB_TOKEN }}
```

#### Step 3: Build & Push Backend Image
```yaml
- name: Build and Push Backend Docker Image
  run: |
    docker build -f backend/Dockerfile -t ${{ secrets.DOCKERHUB_USERNAME }}/todo-app-backend:latest .
    docker push ${{ secrets.DOCKERHUB_USERNAME }}/todo-app-backend:latest
```

#### Step 4: Build & Push Frontend Image
```yaml
- name: Build and Push Frontend Docker Image
  run: |
    docker build -f frontend/Dockerfile -t ${{ secrets.DOCKERHUB_USERNAME }}/todo-app-frontend:latest .
    docker push ${{ secrets.DOCKERHUB_USERNAME }}/todo-app-frontend:latest
```

#### Step 5: Trigger Render Deployment
```yaml
- name: Trigger Render Deployment
  run: |
    curl -X POST ${{ secrets.RENDER_DEPLOY_WEBHOOK_URL }}
```

### GitHub Secrets Required

| Secret Name | Description | Obtain From |
|---|---|---|
| `DOCKERHUB_USERNAME` | Your DockerHub username | [DockerHub Settings](https://hub.docker.com/settings/general) |
| `DOCKERHUB_TOKEN` | Personal Access Token for DockerHub | [DockerHub Account Tokens](https://hub.docker.com/settings/security) |
| `RENDER_DEPLOY_WEBHOOK_URL` | Render deployment webhook | Render dashboard > Settings |

#### How to Add GitHub Secrets
1. Go to GitHub Repository > Settings > Secrets and variables > Actions
2. Click "New repository secret"
3. Add each secret with the corresponding value
4. Save

---

## ✅ TASK 4: Render.com Deployment

### Render Configuration

#### Backend Service (be-todo)
- **Name**: be-todo
- **Environment**: Docker
- **Plan**: Free
- **Dockerfile Path**: `./backend/Dockerfile`
- **Port**: 5000 (internal) → auto-assigned external
- **Environment Variables**:
  - `DB_HOST`: dpg-d6r5omvdiees73c2nhk0-a.singapore-postgres.render.com
  - `DB_USER`: todouser
  - `DB_NAME`: tododb_oefi
  - `DB_PORT`: 5432
  - `PORT`: 10000
  - `NODE_ENV`: production

#### Frontend Service (fe-todo)
- **Name**: fe-todo
- **Environment**: Docker
- **Plan**: Free
- **Dockerfile Path**: `./frontend/Dockerfile`
- **Port**: 3000 (internal)
- **Environment Variables**:
  - `REACT_APP_API_URL`: https://be-todo-02230286.onrender.com
  - `NODE_ENV`: production

### Deployment Steps
1. ✅ Connected GitHub repository to Render
2. ✅ Authorized Render to access repository
3. ✅ Created backend service with Docker deployment
4. ✅ Created frontend service with Docker deployment
5. ✅ Configured environment variables
6. ✅ Obtained deployment webhook URL
7. ✅ Added webhook URL to GitHub Secrets
8. ✅ Services deployed and running

---

## 📋 DELIVERABLES CHECKLIST

### Repository Files
- [x] `.github/workflows/deploy.yml` - GitHub Actions workflow
- [x] `backend/Dockerfile` - Optimized backend containerization
- [x] `frontend/Dockerfile` - Optimized frontend containerization
- [x] `docker-compose.yml` - Local development setup
- [x] `render.yaml` - Render.com configuration
- [x] `README.md` - Comprehensive documentation
- [x] All source files committed to public GitHub repository

### Documentation
- [x] Steps taken documented in README.md
- [x] Challenges faced and solutions provided
- [x] Learning outcomes outlined
- [x] Deployment URLs documented

---

## 🔗 IMPORTANT LINKS

### Repository
- **GitHub URL**: https://github.com/khemrajghalley/khemrajghalley_02230286_DSO101_A3

### Deployment URLs
- **Frontend Application**: https://fe-todo-02230286.onrender.com
- **Backend API**: https://be-todo-02230286.onrender.com

---

## 📚 REFERENCES & LEARNING RESOURCES

### Docker Resources
- [Docker Official Documentation](https://docs.docker.com/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Multi-stage Builds](https://docs.docker.com/build/building/multi-stage/)

### GitHub Actions
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Secrets Management](https://docs.github.com/en/actions/security-guides/encrypted-secrets)

### Render.com
- [Render Documentation](https://render.com/docs)
- [Docker on Render](https://render.com/docs/docker)
- [Deploy Webhooks](https://render.com/docs/deploy-hooks)

---

## 📝 ASSIGNMENT INFORMATION

- **Course**: DSO101 - DevOps & Cloud Deployment
- **Assignment**: 3 - CI/CD & Container Orchestration
- **Student ID**: 02230286
- **Status**: ✅ COMPLETE

**For complete details, refer to README.md**