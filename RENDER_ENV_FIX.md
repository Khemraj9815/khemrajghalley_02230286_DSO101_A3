# Render.com Environment Variables Fix

## Problem
The backend service on Render.com is failing to connect to the database with error:
```
Error: getaddrinfo ENOTFOUND dpg-d82jrcfavr4c73dunmfg-a.c123.render.com
```

This happens because the environment variables from `render.yaml` are not being properly loaded into the Docker container.

## Root Cause
- The `render.yaml` file configures services but environment variables must be set directly in Render Dashboard
- The Docker container is not reading environment variables from `render.yaml` automatically
- The internal database hostname needs to be used: `dpg-d82jrcfavr4c73dunmfg-a` (NOT the external hostname with `.c123.render.com`)

## Solution: Set Environment Variables in Render Dashboard

### Step 1: Go to Render Dashboard
1. Log in to https://dashboard.render.com
2. Select your backend service: `be-todo`

### Step 2: Add Environment Variables
Click on **Environment** in the left sidebar and add these variables:

| Key | Value |
|-----|-------|
| `DB_HOST` | `dpg-d82jrcfavr4c73dunmfg-a` |
| `DB_USER` | `tododb_48je` |
| `DB_PASSWORD` | `dss9YRnphxUmWOwklK6lp7mjWaP4lPgj` |
| `DB_NAME` | `tododb_oefi` |
| `DB_PORT` | `5432` |
| `PORT` | `10000` |
| `NODE_ENV` | `production` |

**IMPORTANT:** The `DB_HOST` must be the **internal hostname** only (without `.c123.render.com`).

### Step 3: Redeploy
1. Click **Manual Deploy** or push a new commit to trigger redeployment
2. Check the deployment logs to verify environment variables are loaded:
```
Environment Configuration:
- DB_HOST: dpg-d82jrcfavr4c73dunmfg-a
- DB_USER: tododb_48je
- DB_NAME: tododb_oefi
- DB_PORT: 5432
- NODE_ENV: production
- PORT: 10000
```

## Why Internal Hostname?
- **External hostname** (`dpg-d82jrcfavr4c73dunmfg-a.c123.render.com`): Used for external connections (your laptop, etc.)
- **Internal hostname** (`dpg-d82jrcfavr4c73dunmfg-a`): Used for communication between Render services

Since the backend and database are both on Render, use the internal hostname for faster, more reliable connections.

## Testing Database Connection
Once variables are set, you can test with:

```bash
# In Render bash terminal
apt-get update && apt-get install -y postgresql-client
psql -h dpg-d82jrcfavr4c73dunmfg-a -U tododb_48je -d tododb_oefi
```

## Changes Made to Code
- Updated `server.js` to skip `.env` file loading in production mode
- Added environment variable logging for debugging
- dotenv only loads from `.env` in development; production relies on platform env vars

## Reference
- Render Docs: https://render.com/docs/environment-variables
- PostgreSQL Internal Networking: https://render.com/docs/databases#private-networking
