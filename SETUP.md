# Express.js OAuth LinkedIn Setup Guide

## Quick Start Checklist

- [ ] Install Node.js 18+
- [ ] Create PostgreSQL database
- [ ] Create LinkedIn Developer app
- [ ] Configure `.env` file
- [ ] Run database migrations
- [ ] Start development server

## Step-by-Step Setup

### 1. Initial Project Setup

```bash
# Navigate to project directory
cd expressjsrepo

# Install dependencies
npm install

# Create environment file
cp .env.example .env
```

### 2. PostgreSQL Database Setup

#### Local PostgreSQL
```bash
# macOS (Homebrew)
brew install postgresql
brew services start postgresql

# Ubuntu/Debian
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql

# Windows
# Download from https://www.postgresql.org/download/windows/
```

#### Create Database
```bash
psql -U postgres

# In psql
CREATE DATABASE expressjs_oauth;
```

#### Or Use Cloud Database
- **Neon**: https://neon.tech (free tier available)
- **Supabase**: https://supabase.com (PostgreSQL + free tier)
- **Railway**: https://railway.app (PostgreSQL hosting)

### 3. Configure Environment Variables

Edit `.env`:
```env
# Server
PORT=3000
NODE_ENV=development

# Database URL
DATABASE_URL="postgresql://username:password@localhost:5432/expressjs_oauth"

# LinkedIn OAuth - Get from https://www.linkedin.com/developers/apps
LINKEDIN_CLIENT_ID=your_client_id_here
LINKEDIN_CLIENT_SECRET=your_client_secret_here
LINKEDIN_REDIRECT_URI=http://localhost:3000/api/auth/linkedin/callback

# Security
SESSION_SECRET=super_secret_session_key_$(date +%s)
JWT_SECRET=super_secret_jwt_key_$(date +%s)

# App URL
APP_URL=http://localhost:3000
```

### 4. LinkedIn Developer Setup

1. **Go to LinkedIn Developers**
   - Visit: https://www.linkedin.com/developers/apps
   - Click "Create app"

2. **Fill Application Details**
   - App name: "Express OAuth LinkedIn"
   - LinkedIn Page: Create or select existing page
   - App logo: Upload an image
   - Legal agreement: Accept terms

3. **Configure OAuth Settings**
   - Go to "Auth" tab
   - Authorized redirect URLs: Add
     ```
     http://localhost:3000/api/auth/linkedin/callback
     ```

4. **Request OAuth 2.0 Scopes**
   - Request access for:
     - `openid`
     - `profile`
     - `email`
   - LinkedIn reviews these requests (usually 24 hours)

5. **Get Credentials**
   - Copy "Client ID" → LINKEDIN_CLIENT_ID
   - Copy "Client secret" → LINKEDIN_CLIENT_SECRET

### 5. Database Migrations

```bash
# Initialize Prisma and create first migration
npm run prisma:migrate

# When prompted, enter a name (e.g., "init")
# This creates:
# - prisma/migrations/ folder
# - User and Session tables in PostgreSQL
```

### 6. Start Development Server

```bash
npm run dev
```

Server will start at `http://localhost:3000`

## Testing the OAuth Flow

### Test With cURL

1. **Get Authorization URL**
```bash
curl http://localhost:3000/api/auth/linkedin/start
```

Response:
```json
{
  "success": true,
  "data": {
    "authUrl": "https://www.linkedin.com/oauth/v2/authorization?...",
    "state": "abc123..."
  }
}
```

2. **Click the `authUrl` in your browser**
   - LinkedIn login page appears
   - Grant permissions
   - Redirected to callback URL with code

3. **Check current user**
```bash
# Use the token from callback response
curl -H "Authorization: Bearer YOUR_TOKEN" \
  http://localhost:3000/api/auth/me
```

### Test With Postman

1. **Create a collection**
2. **Get Start URL**
   - GET: `http://localhost:3000/api/auth/linkedin/start`
   - Save the `authUrl`

3. **Manually visit authUrl in browser**
   - Complete LinkedIn login
   - Copy the token from response

4. **Get User Info**
   - GET: `http://localhost:3000/api/auth/me`
   - Header: `Authorization: Bearer YOUR_TOKEN`

## Common Issues & Solutions

### Issue: "Cannot find database"
```
Error: connect ECONNREFUSED 127.0.0.1:5432
```

**Solution:**
- Ensure PostgreSQL is running
- Check DATABASE_URL in .env is correct
- For cloud databases, ensure IP is whitelisted

### Issue: "Client ID not found"
```
Error: linkedin client id is empty
```

**Solution:**
- Verify LINKEDIN_CLIENT_ID in .env
- Ensure no extra spaces or quotes

### Issue: "Invalid state parameter"
```
Error: Invalid or expired state parameter
```

**Solution:**
- This is normal after 10 minutes of inactivity
- Start OAuth flow again with fresh state

### Issue: Prisma migration fails
```
Error: Migration failed
```

**Solution:**
```bash
# Reset database (local only!)
npx prisma migrate reset

# Or manually check database connection:
psql -U postgres expressjs_oauth
```

## Production Deployment Checklist

### Before Deploying

- [ ] Update `.env` with production database URL
- [ ] Change LINKEDIN_REDIRECT_URI to production domain
- [ ] Update NODE_ENV to "production"
- [ ] Generate new SESSION_SECRET and JWT_SECRET
- [ ] Set up production LinkedIn app
- [ ] Enable HTTPS
- [ ] Configure CORS properly

### Cloudflare Workers Deployment

See [README.md](./README.md#deployment-on-cloudflare-workers) for detailed instructions.

### Environment Variables on Cloudflare

```bash
wrangler secret put DATABASE_URL
wrangler secret put LINKEDIN_CLIENT_ID
wrangler secret put LINKEDIN_CLIENT_SECRET
wrangler secret put JWT_SECRET
wrangler secret put SESSION_SECRET
wrangler secret put LINKEDIN_REDIRECT_URI
```

## Useful Commands Reference

```bash
# Development
npm run dev                 # Start with hot reload
npm run type-check         # TypeScript type checking
npm run build              # Build for production

# Database
npm run prisma:generate    # Generate Prisma client
npm run prisma:migrate     # Create/run migrations
npm run prisma:studio      # Open database UI
npm run prisma:seed        # Run seed script

# Database Reset (local only!)
npx prisma migrate reset
npx prisma db push
```

## Next Steps

1. Customize the User model in `prisma/schema.prisma`
2. Add more OAuth providers
3. Implement refresh token rotation
4. Add rate limiting middleware
5. Set up logging and monitoring
6. Deploy to Cloudflare Workers

## Support

For issues:
1. Check the troubleshooting section above
2. Review error logs in terminal
3. Check Prisma docs: https://www.prisma.io/docs/
4. Check Express docs: https://expressjs.com/
