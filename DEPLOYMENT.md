# 🚀 Railway Deployment Guide

Deploy your Express.js OAuth LinkedIn API to **Railway** in minutes with **automatic GitHub integration**.

---

## **⚡ Quick Start (5 Minutes)**

### **Option 1: Deploy via GitHub (Recommended)**

1. **Push code to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

2. **Deploy on Railway:**
   - Go to https://railway.app
   - Click **"Create New Project"**
   - Select **"Deploy from GitHub repo"**
   - Authorize GitHub
   - Select your repository
   - Click **"Deploy Now"**

3. **Set Environment Variables:**
   - In Railway dashboard → **Variables**
   - Add all variables from below

4. **Done!** Railway auto-builds and deploys ✅

### **Option 2: Deploy via Railway CLI**

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login
railway login

# Create & deploy
railway init
railway up
```

---

## **📋 Required Environment Variables**

Set these in Railway dashboard under **Variables**:

```env
NODE_ENV=production
PORT=3000

# Database (Railway auto-creates PostgreSQL)
DATABASE_URL=<Railway auto-fills this>

# LinkedIn OAuth (get from https://www.linkedin.com/developers/apps)
LINKEDIN_CLIENT_ID=your_client_id_here
LINKEDIN_CLIENT_SECRET=your_client_secret_here
LINKEDIN_REDIRECT_URI=https://your-railway-app-name.up.railway.app/api/auth/linkedin/callback

# Security Secrets (generate below)
SESSION_SECRET=<generated_secret_1>
JWT_SECRET=<generated_secret_2>

# App URL
APP_URL=https://your-railway-app-name.up.railway.app
```

### **Generate Secrets Locally:**

```bash
# Generate SESSION_SECRET
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Generate JWT_SECRET  
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Copy output and paste into Railway Variables.

---

## **🔐 Setup LinkedIn OAuth**

1. Go to https://www.linkedin.com/developers/apps
2. Create or select app
3. Go to **Settings → Auth**
4. Copy:
   - `Client ID`
   - `Client Secret`
5. Add to **"Authorized redirect URLs"**:
   ```
   https://your-railway-app-name.up.railway.app/api/auth/linkedin/callback
   ```
6. Click **Save**

---

## **✅ Verify Deployment**

After Railway completes build (2-3 minutes):

```bash
# Test health endpoint
curl https://your-railway-app-name.up.railway.app/health

# Check logs
railway logs
```

Expected response:
```json
{
  "success": true,
  "message": "Server is running",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

---

## **🧪 Test OAuth Flow**

### **1. Get Authorization URL**
```bash
curl https://your-railway-app-name.up.railway.app/api/auth/linkedin/start
```

Response:
```json
{
  "success": true,
  "message": "OAuth flow initiated",
  "data": {
    "authUrl": "https://www.linkedin.com/oauth/v2/authorization?...",
    "state": "random_state_value"
  }
}
```

### **2. Click Auth URL**
Visit the returned `authUrl` and authorize with LinkedIn account.

### **3. Check Redirect**
LinkedIn redirects to: `https://your-railway-app-name.up.railway.app/api/auth/linkedin/callback?code=...&state=...`

You should receive a session token.

---

## **📊 API Endpoints**

After deployment, use these endpoints:

```
🔐 OAuth & Auth:
  GET  /api/auth/linkedin/start              Start OAuth
  GET  /api/auth/linkedin/callback           OAuth callback (auto)
  POST /api/auth/session/exchange            Refresh token
  GET  /api/auth/me                          Get current user
  POST /api/auth/logout                      Logout

❤️ Health & Info:
  GET  /health                               Health check
  GET  /                                     API docs
```

---

## **🗄️ Database Management**

### **Connect to Database**
```bash
railway connect postgresql
```
Then use `psql` commands.

### **Run Migrations**
```bash
railway run npx prisma migrate deploy
```

### **View Database**
In Railway dashboard:
- Click **PostgreSQL** service
- Go to **Data** tab

### **Reset Database (⚠️ Deletes all data)**
```bash
railway run npx prisma migrate reset
```

---

## **🔍 Monitoring & Logs**

### **View Live Logs**
```bash
railway logs -f
```

### **Check Deployment Status**
- Railway dashboard → Your project → Build logs

### **Rollback to Previous Version**
```bash
railway down
railway up
```

---

## **🐛 Troubleshooting**

### **Build Fails**
```
Error: npm install failed
```
**Solution:**
- Check `package.json` syntax
- Verify all dependencies have versions
- Run locally: `npm install && npm run build`

### **Database Connection Error**
```
Error: connect ECONNREFUSED 127.0.0.1:5432
```
**Solution:**
- Ensure PostgreSQL plugin is added in Railway
- Check DATABASE_URL environment variable
- Railway → Services → PostgreSQL → check status

### **OAuth Redirect URI Mismatch**
```
Error: redirect_uri does not match registered URI
```
**Solution:**
1. Get exact Railway app URL: `https://your-app-name.up.railway.app`
2. Update in LinkedIn app: `https://your-app-name.up.railway.app/api/auth/linkedin/callback`
3. Update in Railway Variables: same URL
4. Redeploy

### **Cannot Find Modules**
```
Error: Cannot find module 'express'
```
**Solution:**
- Ensure `node_modules` is not in `.gitignore`
- Or delete `/node_modules` and `package-lock.json`, push again
- Railway will run `npm install`

### **Port Already in Use**
```
Error: listen EADDRINUSE :::3000
```
**Solution:**
- Change PORT in Railway Variables
- Or restart the service

---

## **📈 Production Best Practices**

✅ **Security:**
- Use strong SESSION_SECRET and JWT_SECRET
- Set NODE_ENV=production
- Enable HTTPS (Railway auto-enables)
- Keep dependencies updated

✅ **Performance:**
- Monitor response times in logs
- Use Railway's built-in monitoring
- Consider caching for static endpoints

✅ **Reliability:**
- Monitor error rates
- Set up alerts (Railway Plus)
- Keep backups of PostgreSQL data
- Test migrations before deploying

✅ **Scaling:**
- Railway auto-scales based on demand
- Upgrade to Railway Plus for more control
- Use Railway's built-in load balancing

---

## **💰 Pricing**

**Railway Free Tier:**
- $5 free credit/month
- Usually sufficient for small apps
- No card required

**Typical Monthly Cost:**
- Node.js app: $2-3
- PostgreSQL: $2-3
- **Total: $4-6/month**

---

## **🔗 Useful Links**

- [Railway Dashboard](https://railway.app)
- [Railway Docs](https://docs.railway.app)
- [Express.js Docs](https://expressjs.com)
- [Prisma Docs](https://www.prisma.io/docs)
- [LinkedIn OAuth Docs](https://docs.microsoft.com/en-us/linkedin/shared/authentication/authentication)

---

## **Local Development**

Before deploying, test locally:

```bash
# Setup
cp .env.example .env
npm install

# Start PostgreSQL locally (Docker)
docker run -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres

# Setup database
npm run prisma:migrate

# Start dev server
npm run dev

# Visit
open http://localhost:8080
```

---

## **Deploy Updates**

After making changes:

```bash
# Push to GitHub
git add .
git commit -m "Update feature"
git push origin main

# Railway auto-rebuilds and deploys ✅
# Check Railway dashboard for status
```

---

**✨ That's it! Your app is now live on Railway with automatic deployments on every GitHub push.**


## Prerequisites

- Cloudflare account
- Node.js 18+
- Wrangler CLI: `npm install -g wrangler`

## Step 1: Prepare for Cloudflare Deployment

### Update Cloudflare Configuration

Edit `wrangler.toml`:

```toml
name = "expressjs-oauth-linkedin"
type = "javascript"
account_id = "your_cloudflare_account_id"  # Get from Cloudflare dashboard
workers_dev = true
```

### Install Wrangler Globally

```bash
npm install -g wrangler
```

### Login to Cloudflare

```bash
wrangler login
```

This opens your browser to authenticate with Cloudflare.

## Step 2: Setup Database

Cloudflare Workers have limitations with traditional Node.js databases. Choose one:

### Option A: Neon PostgreSQL (Recommended)

1. **Create Neon Account**
   - Go to https://neon.tech
   - Sign up with GitHub
   - Create a new project

2. **Get Connection String**
   - Copy the PostgreSQL connection string
   - Should look like: `postgresql://user:password@...neon.tech/dbname`

3. **Save to Cloudflare Secret**
   ```bash
   wrangler secret put DATABASE_URL
   # Paste your Neon connection string
   ```

### Option B: Supabase PostgreSQL

1. **Create Supabase Project**
   - Go to https://supabase.com
   - Create new project
   - Wait for project initialization

2. **Get Connection String**
   - Go to Project Settings → Database
   - Copy "Connection string" (URI format)

3. **Save to Cloudflare Secret**
   ```bash
   wrangler secret put DATABASE_URL
   # Paste your Supabase connection string
   ```

## Step 3: Configure Environment Variables

Set all secrets in Cloudflare:

```bash
# Database
wrangler secret put DATABASE_URL
# Paste: postgresql://user:password@host/dbname

# LinkedIn OAuth
wrangler secret put LINKEDIN_CLIENT_ID
# Paste: your_client_id

wrangler secret put LINKEDIN_CLIENT_SECRET
# Paste: your_client_secret

wrangler secret put LINKEDIN_REDIRECT_URI
# Paste: https://yourdomain.com/api/auth/linkedin/callback

# Security
wrangler secret put SESSION_SECRET
# Paste: (generate with: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")

wrangler secret put JWT_SECRET
# Paste: (generate with: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")

# Server Config
wrangler secret put NODE_ENV
# Paste: production

wrangler secret put APP_URL
# Paste: https://yourdomain.com
```

## Step 4: Prepare Your Domain

### Option A: Use Cloudflare Subdomain

Your app will be available at:
```
https://expressjs-oauth-linkedin.yourname.workers.dev
```

Update LinkedIn OAuth redirect URI:
```
https://expressjs-oauth-linkedin.yourname.workers.dev/api/auth/linkedin/callback
```

### Option B: Use Custom Domain

1. **Add Domain to Cloudflare**
   - Go to Cloudflare Dashboard
   - Add your domain
   - Update nameservers with your registrar

2. **Configure Cloudflare for Workers**
   - DNS → Add DNS record (if needed)
   - Workers Routes → Add new route
   - Route: `api.yourdomain.com/*`
   - Select your worker

3. **Update LinkedIn Redirect URI**
   ```
   https://api.yourdomain.com/api/auth/linkedin/callback
   ```

## Step 5: Update LinkedIn OAuth Settings

1. Go to [LinkedIn Developers](https://www.linkedin.com/developers/apps)
2. Select your app
3. Go to "Auth" tab
4. Update "Authorized redirect URLs":
   - Remove: `http://localhost:3000/api/auth/linkedin/callback`
   - Add: `https://yourdomain.com/api/auth/linkedin/callback`
5. Save changes

## Step 6: Build and Deploy

### Build

```bash
npm run build
```

This compiles TypeScript to JavaScript in the `dist/` folder.

### Deploy to Cloudflare

```bash
wrangler deploy
```

This uploads your app to Cloudflare Workers.

### Verify Deployment

```bash
# Check deployment status
wrangler tail

# Or visit your app
curl https://expressjs-oauth-linkedin.yourname.workers.dev/health
```

## Step 7: Run Migrations

Since your database is on Neon or Supabase, run migrations via your app or CLI:

```bash
# Using npx (assumes DATABASE_URL is set locally)
DATABASE_URL="your_neon_connection_string" npx prisma migrate deploy

# Or via your deployed app (add migration endpoint)
# In production, consider running migrations before deploying
```

## Step 8: Test Deployment

### Test Health Endpoint

```bash
curl https://expressjs-oauth-linkedin.yourname.workers.dev/health
```

Expected response:
```json
{
  "success": true,
  "message": "Server is running",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### Test OAuth Flow

1. **Get auth URL**
   ```bash
   curl https://expressjs-oauth-linkedin.yourname.workers.dev/api/auth/linkedin/start
   ```

2. **Visit the returned `authUrl` in browser**

3. **Verify callback is received**

## Monitoring & Logs

### View Real-time Logs

```bash
wrangler tail
```

### Check Recent Deployments

```bash
wrangler deployments list
```

### Rollback to Previous Version

```bash
wrangler rollback
```

## Cloudflare Workers Limitations

⚠️ Important to know:

1. **No persistent filesystem**
   - Don't rely on local file storage
   - Use databases for persistence

2. **Cold starts**
   - First request may take longer
   - Subsequent requests are fast (cached)

3. **Memory limits**
   - 128MB per request
   - Connection pooling is important

4. **CPU time limits**
   - 30 seconds per request (on free tier)
   - Long-running tasks won't work

5. **Connection pooling**
   - Use Neon's serverless driver for PostgreSQL:
   ```bash
   npm install @neondatabase/serverless
   ```

## Upgrade for Production

### Increase Performance

1. **Worker Variants** (paid plan)
   - Better cold start times
   - More consistent performance

2. **Cron Triggers** (paid plan)
   - Run scheduled tasks
   - Clean up expired sessions

3. **KV Storage** (paid plan)
   - Cache frequently accessed data
   - Store session state

4. **Durable Objects** (paid plan)
   - Stateful serverless computing
   - Rate limiting and counters

## Cost Estimation

**Cloudflare Workers Free Tier:**
- 100,000 requests/day included
- First 10ms CPU time/request free
- After: $0.50 per million requests

**Database Costs (Neon/Supabase):**
- Free tier: sufficient for most small projects
- Paid tiers: starting at $9-15/month

## Troubleshooting

### Issue: "Failed to start worker"

```
Error: Worker is configured to be deployed but has errors
```

**Solution:**
- Run `npm run build` locally to check TypeScript errors
- Check `wrangler.toml` syntax
- Ensure all dependencies are listed in `package.json`

### Issue: "Database connection timeout"

```
Error: connect timeout
```

**Solution:**
- Verify DATABASE_URL is correct
- Check database is accessible from Cloudflare IP
- For Neon: enable "Serverless driver"
- Add retry logic for connection failures

### Issue: "Unauthorized: Invalid LinkedIn credentials"

**Solution:**
- Verify LINKEDIN_CLIENT_ID and LINKEDIN_CLIENT_SECRET
- Check redirect URI exactly matches in LinkedIn app settings
- Ensure LinkedIn app is approved (wait 24h if newly created)

### Issue: "Token invalid or expired"

**Solution:**
- Check JWT_SECRET and SESSION_SECRET are set
- Ensure secrets are consistent across deployments
- Clear browser cookies and try again

## Environment-Specific Configuration

### Development
```bash
# Local
npm run dev
```

### Production
```bash
# Build
npm run build

# Deploy
wrangler deploy --env production
```

## Best Practices

1. **Use environment variables** for all configuration
2. **Never hardcode secrets** in code
3. **Test migrations** before deploying
4. **Monitor logs** after deployment
5. **Keep dependencies updated** for security
6. **Use connection pooling** for databases
7. **Implement error handling** for edge cases
8. **Set up monitoring/alerting** for production

## Resources

- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- [Neon PostgreSQL](https://neon.tech/docs/)
- [Supabase PostgreSQL](https://supabase.com/docs/)
- [Prisma Cloudflare Guide](https://www.prisma.io/docs/orm/deployment/edge-platforms/cloudflare-workers)
