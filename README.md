# Express.js OAuth LinkedIn API

A TypeScript-based Express.js boilerplate with LinkedIn OAuth 2.0 integration and Prisma ORM. Designed to work with Cloudflare Workers.

## Features

- 🔐 LinkedIn OAuth 2.0 authentication
- 📦 Prisma ORM with PostgreSQL
- 📝 TypeScript with strict type checking
- 🔄 Session management with JWT
- 🚀 Ready for Cloudflare Workers deployment
- 🛡️ Protected routes with authentication middleware
- 🗄️ Database migrations support

## Prerequisites

- Node.js 18+ and npm
- PostgreSQL database (local or cloud-hosted)
- LinkedIn Developer account
- Cloudflare account (optional, for deployment)

## Installation

1. **Clone and setup:**
   ```bash
   cd expressjsrepo
   npm install
   ```

2. **Create environment file:**
   ```bash
   cp .env.example .env
   ```

3. **Configure environment variables:**
   Edit `.env` with your credentials:
   ```env
   # Database Configuration
   DATABASE_URL="postgresql://username:password@localhost:5432/expressjs_oauth"

   # LinkedIn OAuth
   LINKEDIN_CLIENT_ID=your_client_id
   LINKEDIN_CLIENT_SECRET=your_client_secret
   LINKEDIN_REDIRECT_URI=http://localhost:3000/api/auth/linkedin/callback

   # Session & JWT
   SESSION_SECRET=your_random_secret
   JWT_SECRET=your_jwt_secret
   ```

## Database Setup

### Initial Migration

```bash
# Generate Prisma client
npm run prisma:generate

# Create migrations folder and initial migration
npm run prisma:migrate
# When prompted, name your migration (e.g., "init")
```

This creates the `User` and `Session` tables in your database.

### View Database (Optional)

```bash
npm run prisma:studio
```

Opens Prisma Studio in your browser to view and manage data.

## LinkedIn OAuth Setup

### 1. Register LinkedIn Application

1. Go to [LinkedIn Developers](https://www.linkedin.com/developers/apps)
2. Click "Create app"
3. Fill in the required details
4. In "Authorized redirect URLs", add:
   ```
   http://localhost:3000/api/auth/linkedin/callback
   ```
5. Get your **Client ID** and **Client Secret**

### 2. Request LinkedIn OAuth 2.0 Access

1. In your app settings, go to "Auth" tab
2. Ensure these scopes are enabled:
   - `openid`
   - `profile`
   - `email`

## Running the Server

### Development Mode

```bash
npm run dev
```

Server runs at `http://localhost:3000` with hot reload.

### Production Build

```bash
npm run build
npm start
```

## API Endpoints

### 1. Initiate OAuth
```bash
GET /api/auth/linkedin/start
```
Returns an authorization URL to redirect the user to.

**Response:**
```json
{
  "success": true,
  "data": {
    "authUrl": "https://www.linkedin.com/oauth/v2/authorization?...",
    "state": "random_state_string"
  }
}
```

### 2. OAuth Callback
```bash
GET /api/auth/linkedin/callback?code=CODE&state=STATE
```
LinkedIn redirects here after user authorizes. Automatically creates/updates user.

**Response:**
```json
{
  "success": true,
  "data": {
    "token": "jwt_token",
    "user": {
      "id": "user_id",
      "email": "user@example.com",
      "name": "User Name",
      "avatar": "image_url"
    }
  }
}
```

### 3. Get Current User
```bash
GET /api/auth/me
Authorization: Bearer <token>
```
Requires authentication.

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "user_id",
    "email": "user@example.com",
    "name": "User Name",
    "avatar": "image_url",
    "linkedinId": "linkedin_id",
    "createdAt": "2024-01-01T00:00:00Z",
    "updatedAt": "2024-01-01T00:00:00Z"
  }
}
```

### 4. Exchange Session Token
```bash
POST /api/auth/session/exchange
Authorization: Bearer <token>
```
Generates a new token with refreshed expiry. Requires authentication.

**Response:**
```json
{
  "success": true,
  "data": {
    "token": "new_jwt_token"
  }
}
```

### 5. Logout
```bash
POST /api/auth/logout
Authorization: Bearer <token>
```
Invalidates the current session token.

**Response:**
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

## Database Schema

### User Table
```
id (String, primary key)
email (String, unique)
name (String?)
avatar (String?)
linkedinId (String, unique)
accessToken (String)
refreshToken (String?)
tokenExpiration (DateTime?)
createdAt (DateTime)
updatedAt (DateTime)
```

### Session Table
```
id (String, primary key)
userId (String, foreign key)
token (String, unique)
expiresAt (DateTime)
createdAt (DateTime)
updatedAt (DateTime)
```

## Deployment on Cloudflare Workers

### Prerequisites
- Cloudflare account
- Wrangler CLI: `npm install -g wrangler`

### Setup Steps

1. **Initialize Wrangler project:**
   ```bash
   wrangler init
   ```

2. **Create `wrangler.toml`:**
   ```toml
   name = "expressjs-oauth-linkedin"
   type = "javascript"
   account_id = "your_account_id"
   workers_dev = true
   
   [env.production]
   name = "expressjs-oauth-linkedin-prod"
   route = "api.yourdomain.com/*"
   zone_id = "your_zone_id"

   [[r2_buckets]]
   binding = "BUCKET"
   bucket_name = "your-bucket"
   ```

3. **Create Cloudflare Workers adapter:**
   Create `src/worker.ts`:
   ```typescript
   import app from './server';

   export default {
     fetch: (request: Request) => {
       return new Promise((resolve) => {
         const { request: req, respondWith } = require('./server');
         respondWith((app as any)(new Request(request))).then(resolve);
       });
     },
   };
   ```

4. **Build and deploy:**
   ```bash
   npm run build
   wrangler deploy
   ```

5. **Set environment variables on Cloudflare:**
   ```bash
   wrangler secret put DATABASE_URL
   wrangler secret put LINKEDIN_CLIENT_ID
   wrangler secret put LINKEDIN_CLIENT_SECRET
   wrangler secret put JWT_SECRET
   wrangler secret put SESSION_SECRET
   ```

### Database Connection for Workers

For PostgreSQL on Cloudflare Workers, use:
- **Neon**: PostgreSQL serverless platform
- **Supabase**: PostgreSQL hosting with Prisma support
- **PlanetScale**: MySQL serverless platform

Update `DATABASE_URL` in your Cloudflare secrets with the connection string.

## Project Structure

```
expressjsrepo/
├── src/
│   ├── config/
│   │   ├── linkedin.ts       # LinkedIn OAuth configuration
│   │   └── oauth.ts          # OAuth utilities
│   ├── middleware/
│   │   └── auth.ts           # Authentication middleware
│   ├── routes/
│   │   └── auth.ts           # Auth endpoints
│   ├── types/
│   │   └── index.ts          # TypeScript types
│   └── server.ts             # Express app setup
├── prisma/
│   ├── schema.prisma         # Database schema
│   └── seed.ts               # Database seeding script
├── dist/                     # Compiled JavaScript
├── .env                      # Environment variables (local)
├── .env.example              # Environment template
├── .gitignore
├── package.json
└── tsconfig.json
```

## Type Safety

The codebase is fully typed with TypeScript. Key interfaces:

- `LinkedInProfile`: LinkedIn user profile data
- `LinkedInTokenResponse`: OAuth token response
- `AuthSession`: User session data
- `ApiResponse<T>`: Generic API response wrapper

## Development Tips

### Hot Reload
Uses `ts-node-dev` for auto-restart on file changes:
```bash
npm run dev
```

### Type Checking
```bash
npm run type-check
```

### Prisma Commands
```bash
# Generate Prisma client
npm run prisma:generate

# Create a new migration
npm run prisma:migrate

# View database UI
npm run prisma:studio

# Seed database
npm run prisma:seed
```

## Security Best Practices

1. **Never commit `.env`** - Only commit `.env.example`
2. **Rotate secrets regularly** - Update JWT_SECRET and SESSION_SECRET
3. **HTTPS only in production** - Update LINKEDIN_REDIRECT_URI
4. **Validate inputs** - All routes validate user input
5. **Rate limiting** - Consider adding rate limiting middleware
6. **CORS** - Currently allows all origins; restrict in production

## Troubleshooting

### "DATABASE_URL is not set"
- Ensure `.env` file exists and contains DATABASE_URL
- Verify PostgreSQL is running and accessible

### "LinkedIn OAuth failed"
- Verify LINKEDIN_CLIENT_ID and LINKEDIN_CLIENT_SECRET in .env
- Check LINKEDIN_REDIRECT_URI matches registered URL
- Ensure LinkedIn app is approved for OAuth

### "Prisma client not generated"
- Run: `npm run prisma:generate`
- Ensure DATABASE_URL is set

### Port already in use
- Change PORT in `.env` to an available port
- Or kill process: `lsof -i :3000` (macOS/Linux)

## Contributing

1. Create a feature branch
2. Make changes
3. Run type-check: `npm run type-check`
4. Commit and push
5. Create pull request

## License

MIT

## Resources

- [Express.js Documentation](https://expressjs.com/)
- [Prisma Documentation](https://www.prisma.io/docs/)
- [LinkedIn OAuth 2.0](https://learn.microsoft.com/en-us/linkedin/shared/authentication/authentication)
- [Cloudflare Workers](https://workers.cloudflare.com/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
#   e x p r e s t  
 