# Todo App - CI/CD Deployment Report

This assignment have the implementation of a complete CI/CD pipeline for a full-stack Todo Application. The project includes GitHub Actions automation, DockerHub image registry, and Render.com cloud deployment.

As the Docker images are already build in the assignment I, both frontend and backend, so I am skipping Docker build step in this report.

### GitHub Actions Workflow 

**Workflow Configuration:**
- **Trigger**: Automated deployment on push to `main` branch
- **Steps**:
  1. **DockerHub Login**: Authenticates using secrets
  2. **Build & Push Backend Image**: Creates and pushes backend container
  3. **Build & Push Frontend Image**: Creates and pushes frontend container
  4. **Render Deployment Webhook**: Triggers automatic redeployment on Render

### Render.com Deployment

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

## Challenges Faced

### Multi-Stage Docker Builds
Initial Dockerfiles were inefficient and large.Implemented multi-stage builds to reduce final image size and compile time.

### Environment Variable Management
Hardcoded credentials posed security risks.
Moved all sensitive data to GitHub Secrets and Render environment variables.

### Render Webhook Integration
Automatic redeployment on image push wasn't straightforward.
Created webhook trigger in GitHub Actions that calls Render's deployment API.

## Screenshots & Evidence

### GitHub Actions Workflow
- Workflow file: `.github/workflows/deploy.yml`

### DockerHub Images
- **Backend Image**: `khemraj9815/todo-app-backend:latest`
- **Frontend Image**: `khemraj9815/todo-app-frontend:latest`
![images](assets/1.png)

## Deployment Links

### Application URLs
- **Frontend**: https://todo-app-frontend-h96h.onrender.com
- **Backend API**: https://todo-app-backend-7lba.onrender.com
- **GitHub Repository**: https://github.com/Khemraj9815/khemrajghalley_02230286_DSO101_A3


![render](assets/2.png)


### **GitHub Secrets Configuration** 
![git hub secrets](assets/3.png)

## Reference Commands

```bash
# Build images locally
docker build -f backend/Dockerfile -t todo-app-backend:latest .
docker build -f frontend/Dockerfile -t todo-app-frontend:latest .

# Run locally
docker-compose up -d
docker-compose logs -f

# Push to DockerHub
docker tag todo-app-backend:latest khemraj9815/todo-app-backend:latest
docker push khemraj9815/todo-app-backend:latest

```

The application is now ready for development and production use with continuous integration and continuous deployment capabilities.
