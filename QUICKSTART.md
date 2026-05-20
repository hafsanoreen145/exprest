# Quick Start Guide

Get your Express.js OAuth LinkedIn API running in 5 minutes.

## ⚡ Super Quick Setup (Local)

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment
```bash
cp .env.example .env
# Edit .env with your LinkedIn credentials
```

### 3. Setup Database
```bash
# Create PostgreSQL database
createdb expressjs_oauth

# Run migrations
npm run prisma:migrate
```

### 4. Start Server
```bash
npm run dev
```

✅ Server running at `http://localhost:3000`

---

## 🔗 LinkedIn OAuth Setup (2 minutes)

1. **Create LinkedIn App**
   - Go to: https://www.linkedin.com/developers/apps
   - Click "Create app"
   - Fill in details and submit

2. **Get Credentials**
   - Copy "Client ID" → paste in `.env` as `LINKEDIN_CLIENT_ID`
   - Copy "Client secret" → paste in `.env` as `LINKEDIN_CLIENT_SECRET`

3. **Add Redirect URI**
   - In app settings, go to "Auth" tab
   - Add: `http://localhost:3000/api/auth/linkedin/callback`

4. **Request Scopes**
   - Request: `openid`, `profile`, `email`
   - LinkedIn will review (usually 24h)

---

## 🧪 Test It

### Using cURL
```bash
# Get auth URL
curl http://localhost:3000/api/auth/linkedin/start

# Copy the authUrl and visit it in browser
# LinkedIn will redirect back with a token
```

### Using Postman
1. Import `postman_collection.json`
2. Update `{{token}}` variable after auth
3. Test endpoints

### Using Browser
```javascript
// In console
fetch('http://localhost:3000/api/auth/linkedin/start')
  .then(r => r.json())
  .then(d => {
    localStorage.setItem('state', d.data.state);
    window.location = d.data.authUrl;
  });
```

---

## 📂 Project Structure

```
expressjsrepo/
├── src/
│   ├── config/
│   │   ├── linkedin.ts       # LinkedIn OAuth config
│   │   └── oauth.ts          # OAuth token exchange
│   ├── middleware/
│   │   └── auth.ts           # JWT verification
│   ├── routes/
│   │   └── auth.ts           # Auth endpoints
│   ├── types/
│   │   └── index.ts          # TypeScript types
│   └── server.ts             # Express app
├── prisma/
│   ├── schema.prisma         # Database schema
│   └── migrations/           # Auto-generated
├── .env                      # Your config (don't commit!)
├── .env.example              # Template
├── package.json              # Dependencies
└── README.md                 # Full documentation
```

---

## 🛣️ API Endpoints

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| GET | `/api/auth/linkedin/start` | ❌ | Get LinkedIn auth URL |
| GET | `/api/auth/linkedin/callback` | ❌ | LinkedIn redirects here |
| GET | `/api/auth/me` | ✅ | Get current user |
| POST | `/api/auth/session/exchange` | ✅ | Refresh token |
| POST | `/api/auth/logout` | ✅ | Logout user |
| GET | `/health` | ❌ | Health check |

---

## 🗄️ Database Schema

### Users Table
```
id          (unique identifier)
linkedinId  (LinkedIn ID)
email       (unique)
name        (full name)
avatar      (profile picture URL)
accessToken (LinkedIn token)
createdAt   (timestamp)
updatedAt   (timestamp)
```

### Sessions Table
```
id        (unique identifier)
userId    (user reference)
token     (JWT token)
expiresAt (expiration date)
```

---

## 🚀 Deploy to Cloudflare Workers

### Prerequisites
- Cloudflare account
- Neon database (free PostgreSQL)

### Steps
```bash
# 1. Create Neon database
# https://neon.tech → create project

# 2. Update environment
npm run build

# 3. Deploy
wrangler deploy

# 4. Set secrets
wrangler secret put DATABASE_URL
wrangler secret put LINKEDIN_CLIENT_ID
# ... set other secrets
```

👉 See `DEPLOYMENT.md` for complete guide

---

## 🔑 Environment Variables Explained

```env
# Server
PORT=3000                           # Server port
NODE_ENV=development                # dev or production

# Database
DATABASE_URL="postgresql://..."     # PostgreSQL connection

# LinkedIn
LINKEDIN_CLIENT_ID=abc123          # From LinkedIn app
LINKEDIN_CLIENT_SECRET=xyz789      # From LinkedIn app
LINKEDIN_REDIRECT_URI=http://...   # Must match LinkedIn settings

# Security (generate these!)
SESSION_SECRET=super_secret_key    # For session management
JWT_SECRET=jwt_secret_key          # For token signing

# App
APP_URL=http://localhost:3000      # Frontend URL
```

---

## 📝 Useful Commands

```bash
# Development
npm run dev              # Start with hot reload
npm run type-check      # Check TypeScript

# Build & Run
npm run build           # Compile TypeScript
npm start              # Run compiled code

# Database
npm run prisma:migrate # Create/run migrations
npm run prisma:studio  # View database UI
npm run prisma:seed    # Run seed script

# Deployment
wrangler deploy        # Deploy to Cloudflare
wrangler tail         # View live logs
```

---

## ⚠️ Common Issues

| Problem | Solution |
|---------|----------|
| "Cannot find database" | Ensure PostgreSQL is running and DATABASE_URL is correct |
| "LinkedIn auth fails" | Verify CLIENT_ID, CLIENT_SECRET, and REDIRECT_URI |
| "Token is invalid" | Token may have expired, or JWT_SECRET is wrong |
| "CORS error" | Check backend is running on correct port |
| "Port 3000 already in use" | Change PORT in .env or kill the process |

---

## 🔗 OAuth Flow Visualization

```
┌─────────────┐
│   Frontend  │
│  (Browser)  │
└──────┬──────┘
       │ 1. Click "Login with LinkedIn"
       ↓
┌──────────────────┐
│  Your Express    │
│    Backend       │
└──────┬───────────┘
       │ 2. GET /api/auth/linkedin/start
       │    (returns LinkedIn auth URL)
       ↓
   ┌───────────────────┐
   │  LinkedIn.com     │
   │  (OAuth Provider) │
   └────────┬──────────┘
            │ 3. User logs in
            │ 4. Approves permissions
            │ 5. Redirects back with code
            ↓
       ┌──────────────────┐
       │  Your Backend    │
       │ /api/auth/       │
       │ linkedin/callback│
       └──────┬───────────┘
              │ 6. Exchange code for token
              │ 7. Create user in database
              │ 8. Issue JWT token
              ↓
        ┌────────────────┐
        │   Frontend     │
        │ Receives token │
        │ Stores & uses  │
        │ for API calls  │
        └────────────────┘
```

---

## 📚 Documentation Files

- **[README.md](./README.md)** - Full project documentation
- **[SETUP.md](./SETUP.md)** - Detailed setup instructions
- **[DEPLOYMENT.md](./DEPLOYMENT.md)** - Cloudflare Workers deployment
- **[FRONTEND_INTEGRATION.md](./FRONTEND_INTEGRATION.md)** - Frontend usage examples
- **[postman_collection.json](./postman_collection.json)** - Postman API tests

---

## 🆘 Need Help?

### Check Logs
```bash
# Terminal shows all errors
# Check DATABASE_URL and credentials
# Review LinkedIn app settings
```

### Test Endpoints
```bash
curl http://localhost:3000/health
# Should return: { "success": true, "message": "Server is running" }
```

### View Database
```bash
npm run prisma:studio
# Opens web UI to inspect database
```

### Verify LinkedIn Setup
1. Go to: https://www.linkedin.com/developers/apps
2. Select your app
3. Check "Auth" section for settings
4. Ensure scopes are approved

---

## 🎉 You're All Set!

Your Express.js OAuth LinkedIn API is ready to use. 

**Next Steps:**
1. Test the OAuth flow in browser
2. Integrate with your frontend (see FRONTEND_INTEGRATION.md)
3. Deploy to Cloudflare Workers (see DEPLOYMENT.md)
4. Customize as needed

**Questions?**
- Check documentation files
- Review endpoint definitions in `src/routes/auth.ts`
- Check Prisma schema in `prisma/schema.prisma`

Happy coding! 🚀
