# 🔐 GitHub Secrets Setup Guide

This guide will help you add the required secrets to your GitHub repository for the CI/CD pipeline.

---

## 📋 Required Secrets

You need to add **4 secrets** to your GitHub repository:

| Secret Name | Value | Description |
|---|---|---|
| `DOCKERHUB_USERNAME` | `khemraj9815` | Your DockerHub username |
| `DOCKERHUB_TOKEN` | Your DockerHub access token | DockerHub Personal Access Token |
| `RENDER_BACKEND_WEBHOOK_URL` | Your Render backend webhook | Render backend service deployment webhook |
| `RENDER_FRONTEND_WEBHOOK_URL` | Your Render frontend webhook | Render frontend service deployment webhook |

---

## 🔑 Secret 1: DOCKERHUB_USERNAME

**Value:** `khemraj9815`

This is your DockerHub username.

---

## 🔑 Secret 2: DOCKERHUB_TOKEN

**How to get your DockerHub Personal Access Token:**

1. Go to [Docker Hub](https://hub.docker.com) and log in
2. Click on your **username** in the top-right corner → **Account Settings**
3. Click on **Security** in the left sidebar
4. Click **New Access Token**
5. Give it a name like `github-actions` or `ci-cd-token`
6. Select **Read & Write** permissions
7. Click **Create**
8. **Copy the token** (you won't be able to see it again!)
9. Save this token - you'll need it for GitHub Secrets

**Example token format:**
```
dckr_pat_aBcDeFgHiJkLmNoPqRsT123456
```

---

## 🔑 Secret 3: RENDER_DEPLOY_WEBHOOK_URL

**How to get your Render Webhook URL:**

### For Backend Service (todo-app-backend):

1. Go to [Render Dashboard](https://dashboard.render.com)
2. Click on your **backend service** (todo-app-backend-7lba)
3. Go to the **Settings** tab
4. Scroll down to **Deploy Hook**
5. Copy the **Deploy Hook URL**
6. The URL format will be:
   ```
   https://api.render.com/deploy/srv-...?key=...
   ```

### For Frontend Service (if deployed separately):

If you have a separate frontend service on Render, you can add its webhook as well, or use the backend webhook for both.

---

## ✅ Step-by-Step: Adding Secrets to GitHub

### Step 1: Go to Repository Settings

1. Go to your GitHub repository: `https://github.com/khemrajghalley/khemrajghalley_02230286_DSO101_A3`
2. Click on **Settings** (top navigation bar)

![GitHub Settings](https://docs.github.com/assets/cb-25535/images/help/repository/repo-actions-settings.png)

---

### Step 2: Access Secrets Section

1. In the left sidebar, click **Secrets and variables** → **Actions**
2. You should see a page titled "Actions Secrets and Variables"

---

### Step 3: Add Secret 1 - DOCKERHUB_USERNAME

1. Click **New repository secret** (green button)
2. **Name:** `DOCKERHUB_USERNAME`
3. **Secret:** `khemraj9815`
4. Click **Add secret**

**Screenshot example:**
```
Name: DOCKERHUB_USERNAME
Secret: khemraj9815
```

---

### Step 4: Add Secret 2 - DOCKERHUB_TOKEN

1. Click **New repository secret** again
2. **Name:** `DOCKERHUB_TOKEN`
3. **Secret:** Paste your DockerHub Personal Access Token
4. Click **Add secret**

**Example:**
```
Name: DOCKERHUB_TOKEN
Secret: dckr_pat_aBcDeFgHiJkLmNoPqRsT123456
```

⚠️ **IMPORTANT:** Never share this token publicly!

---

### Step 5: Add Secret 3 - RENDER_DEPLOY_WEBHOOK_URL

1. Click **New repository secret** again
2. **Name:** `RENDER_DEPLOY_WEBHOOK_URL`
3. **Secret:** Paste your Render Deploy Hook URL
4. Click **Add secret**

**Example:**
```
Name: RENDER_DEPLOY_WEBHOOK_URL
Secret: https://api.render.com/deploy/srv-abcdef1234567890ghijkl/mnopqr?key=st1234567890uvwxyz
```

---

## ✓ Verification Checklist

After adding all secrets, verify they're correctly set:

- [ ] `DOCKERHUB_USERNAME` = `khemraj9815`
- [ ] `DOCKERHUB_TOKEN` = Your DockerHub PAT
- [ ] `RENDER_DEPLOY_WEBHOOK_URL` = Your Render webhook URL

To verify:
1. Go to **Settings** → **Secrets and variables** → **Actions**
2. You should see all 3 secrets listed (values are hidden for security)

---

## 🔄 CI/CD Pipeline Workflow

Once secrets are set, the workflow will:

1. **Trigger:** When you push code to the `main` branch
2. **Build Backend:** Build Docker image for backend
3. **Push Backend:** Push to DockerHub as `khemraj9815/todo-app-backend:latest`
4. **Build Frontend:** Build Docker image for frontend
5. **Push Frontend:** Push to DockerHub as `khemraj9815/todo-app-frontend:latest`
6. **Deploy:** Trigger Render webhook to redeploy services

---

## 🧪 Test the CI/CD Pipeline

To test if everything is working:

1. Make a small change to your code (e.g., add a comment)
2. Commit and push to the `main` branch:
   ```bash
   git add .
   git commit -m "test: trigger CI/CD pipeline"
   git push origin main
   ```
3. Go to **Actions** tab in your GitHub repository
4. Watch the workflow run
5. Verify it completes successfully

**Expected output:**
- ✅ Checkout Repository
- ✅ Login to DockerHub
- ✅ Build and Push Backend Docker Image
- ✅ Build and Push Frontend Docker Image
- ✅ Trigger Render Deployment

---

## 🔍 Troubleshooting

### Error: "Docker push failed" or "Login failed"

**Solution:** 
- Verify `DOCKERHUB_TOKEN` is correct
- Verify `DOCKERHUB_USERNAME` is correct (`khemraj9815`)
- Token may have expired - regenerate a new one

### Error: "Render deployment failed"

**Solution:**
- Verify `RENDER_DEPLOY_WEBHOOK_URL` is correct
- Check that the URL starts with `https://api.render.com/deploy/`
- Ensure the webhook hasn't expired

### Actions tab shows no workflows

**Solution:**
- GitHub Actions may be disabled
- Go to **Settings** → **Actions** → **General**
- Ensure "Actions permissions" is set to **Allow all actions and reusable workflows**

---

## 📚 References

- [GitHub Secrets Documentation](https://docs.github.com/en/actions/security-guides/encrypted-secrets)
- [DockerHub Access Tokens](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-docker-registry)
- [Render Deploy Hooks](https://render.com/docs/deploy-hooks)
- [GitHub Actions Workflows](https://docs.github.com/en/actions)

---

## ✨ Summary

**You're all set!** Once you add these 3 secrets to GitHub:

1. ✅ Every push to `main` will trigger the workflow
2. ✅ Docker images will be built and pushed to DockerHub
3. ✅ Render will automatically redeploy your services
4. ✅ Your CI/CD pipeline is fully automated!

---

**Last Updated:** May 14, 2026
