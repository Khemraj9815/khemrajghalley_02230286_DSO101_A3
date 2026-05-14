# Render Environment Variables Setup - Quick Reference

## Copy-Paste Environment Variables for Render Backend Service

Add these variables to your **Backend Service Environment** on Render.com Dashboard:

```
DB_HOST=dpg-d82jrcfavr4c73dunmfg-a
DB_USER=tododb_48je_user
DB_PASSWORD=dss9YRnphxUmWOwklK6lp7mjWaP4lPgj
DB_NAME=tododb_48je
DB_PORT=5432
PORT=10000
NODE_ENV=production
```

---

## Steps to Apply

1. **Login to Render.com**
2. **Go to Backend Service** → "todo-app-backend" (or your service name)
3. **Click Settings**
4. **Scroll to "Environment"**
5. **Add/Update each variable above** (one per row)
6. **Click "Save"**
7. **Click "Redeploy latest commit"** at the top
8. **Wait for deployment to complete** (usually 2-5 minutes)

---

## Verification Commands

Test the health endpoint after redeployment:

```bash
# Replace <YOUR_BACKEND_URL> with your actual Render backend URL
curl https://<YOUR_BACKEND_URL>/health

# Expected response:
# {"status":"OK","message":"Server is running"}
```

Test getting tasks:
```bash
curl https://<YOUR_BACKEND_URL>/tasks
```

---

## Database Connection Details

**From Render PostgreSQL Dashboard:**
- Internal Hostname: `dpg-d82jrcfavr4c73dunmfg-a`
- Database Name: `tododb_48je`
- Username: `tododb_48je_user`
- Password: `dss9YRnphxUmWOwklK6lp7mjWaP4lPgj`
- Port: `5432`

---

## Troubleshooting

### Error: "password authentication failed"
→ Check that `DB_USER` is `tododb_48je_user` (NOT `tododb_48je`)

### Error: "database does not exist"
→ Check that `DB_NAME` is `tododb_48je` (NOT `tododb_oefi`)

### Error: "getaddrinfo ENOTFOUND"
→ Check that `DB_HOST` is `dpg-d82jrcfavr4c73dunmfg-a` (internal hostname, no `.c123.render.com` suffix)

### Still having issues?
→ Check Render service logs: Settings → Logs
→ Look for "Error initializing database" message
→ Re-verify all environment variable values match exactly
