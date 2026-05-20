# Project Architecture Documentation

## Overview

This is an enterprise-grade Express.js application with proper architectural separation of concerns, following SOLID principles and best practices for Node.js backend development.

## Directory Structure

```
src/
├── config/              # Configuration files
│   ├── linkedin.ts      # LinkedIn OAuth configuration
│   └── oauth.ts         # OAuth token exchange utilities
│
├── constants/           # Global constants and enums
│   ├── config.ts        # Application configuration
│   ├── errors.ts        # Error codes and messages
│   ├── messages.ts      # API response messages
│   └── index.ts         # Barrel export
│
├── helpers/             # Utility functions and classes
│   ├── errors.ts        # Custom error classes (AppError, ValidationError, etc.)
│   ├── jwt.ts           # JWT token generation and verification
│   ├── validators.ts    # Joi validation schemas
│   └── index.ts         # Barrel export
│
├── middleware/          # Express middleware
│   ├── auth.ts          # Authentication middleware (authMiddleware, optionalAuth)
│   ├── errorHandler.ts  # Global error handler and async wrapper
│   ├── validation.ts    # Request validation middleware using Joi
│   └── index.ts         # Barrel export
│
├── routes/              # API routes
│   ├── v1/              # Version 1 API
│   │   ├── auth.ts      # Authentication endpoints
│   │   └── index.ts     # v1 routes index
│   └── index.ts         # Main routes index
│
├── services/            # Business logic layer
│   ├── authService.ts   # Authentication service
│   ├── userService.ts   # User service
│   └── index.ts         # Barrel export
│
├── types/               # TypeScript interfaces
│   └── index.ts         # Type definitions
│
└── server.ts            # Express app setup and startup
```

## Architectural Patterns

### 1. Layered Architecture

The application follows a three-layer architecture:

```
Controller/Routes
     ↓
Service (Business Logic)
     ↓
Data Access (Prisma/Database)
```

### 2. Middleware Pipeline

```
Request
  ↓
Body Parser → CORS → Validation → Authentication → Route Handler
  ↓
Response/Error Handler
```

### 3. Error Handling

All errors flow through a global error handler with custom error classes:

```typescript
throw new AppError(ErrorCode.AUTH_UNAUTHORIZED, 'Custom message');
// or specific error types
throw new ValidationError('Validation failed', { field: ['error message'] });
throw new AuthenticationError('Auth failed');
throw new NotFoundError('User');
```

### 4. Request Validation

Joi schemas define validation rules globally:

```typescript
router.get('/endpoint', validate({ query: schema }), handler);
```

### 5. Service Layer

All business logic is in services, routes only handle HTTP:

```typescript
// ❌ DON'T: Database logic in routes
app.get('/user', (req, res) => {
  const user = await prisma.user.findUnique(...);
  res.json(user);
});

// ✅ DO: Use services
app.get('/user', authMiddleware, asyncHandler(async (req, res) => {
  const user = await UserService.getUserById(req.userId);
  res.json({ success: true, data: user });
}));
```

## Key Components

### Custom Error Classes

**AppError** - Base error class with HTTP status codes

```typescript
throw new AppError(ErrorCode.OAUTH_FAILED, 'Custom message', 400, '/auth/callback');
```

**ValidationError** - For request validation failures

```typescript
throw new ValidationError('Validation failed', {
  email: ['Invalid email format', 'Email already exists'],
  password: ['Password too short']
});
```

**AuthenticationError** - For auth failures

```typescript
throw new AuthenticationError('Invalid token');
```

**NotFoundError** - For missing resources

```typescript
throw new NotFoundError('User');
```

### Middleware

#### Authentication Middleware

```typescript
// Required authentication
router.get('/protected', authMiddleware, handler);

// Optional authentication
router.get('/public', optionalAuth, handler);
```

#### Validation Middleware

```typescript
const schemas = {
  query: oauthCallbackSchema,
  body: Joi.object({ ... }),
  params: Joi.object({ ... })
};

router.post('/endpoint', validate(schemas), handler);
```

#### Error Handler

```typescript
// Wraps async route handlers to catch errors
router.get('/endpoint', asyncHandler(async (req, res) => {
  // Errors automatically caught and passed to errorHandler
  throw new AppError(...);
}));
```

### Services

Services contain all business logic:

```typescript
// authService.ts
export class AuthService {
  static async handleOAuthCallback(code: string) { ... }
  static async refreshSession(userId: string) { ... }
  static async validateSession(token: string) { ... }
  static async logout(token: string) { ... }
  static async getCurrentUser(userId: string) { ... }
}

// userService.ts
export class UserService {
  static async getUserById(userId: string) { ... }
  static async getUserByLinkedInId(linkedinId: string) { ... }
  static async createUser(data: {...}) { ... }
  static async updateUser(userId: string, data: {...}) { ... }
}
```

### JWT Utilities

Helper functions for token management:

```typescript
const token = generateToken({ userId: '123', email: 'user@example.com' });
const decoded = verifyToken(token);
const extracted = extractTokenFromHeader(authHeader);
```

### Joi Validation Schemas

Centralized validation rules:

```typescript
export const oauthCallbackSchema = Joi.object({
  code: Joi.string().required(),
  state: Joi.string().required(),
});
```

## Constants Organization

### error Constants

```typescript
enum ErrorCode {
  AUTH_UNAUTHORIZED = 'AUTH_401',
  VALIDATION_FAILED = 'VALIDATION_400',
  OAUTH_FAILED = 'OAUTH_400',
  ...
}
```

### Message Constants

```typescript
export const MESSAGES = {
  LOGIN_SUCCESS: 'User authenticated successfully',
  LOGOUT_SUCCESS: 'User logged out successfully',
  ...
};
```

### Config Constants

```typescript
export const CONFIG = {
  API_VERSION: 'v1',
  JWT_EXPIRES_IN: '24h',
  STATE_EXPIRY: 10 * 60 * 1000,
  ...
};
```

## API Versioning

Routes are organized by version:

```
/api/v1/auth/linkedin/start
/api/v1/auth/me
/api/v1/auth/logout
```

Future versions can be added without breaking existing ones:

```
/api/v2/auth/linkedin/start
/api/v2/auth/me
```

## Response Format

All API responses follow a consistent format:

**Success Response:**
```json
{
  "success": true,
  "message": "Operation successful",
  "data": { ... }
}
```

**Error Response:**
```json
{
  "success": false,
  "error": "ERROR_CODE_401",
  "message": "Detailed error message",
  "statusCode": 401,
  "timestamp": "2024-01-01T00:00:00.000Z",
  "path": "/api/v1/auth/callback",
  "details": { "field": ["error"] }  // For validation errors
}
```

## Request Validation Flow

```
Incoming Request
        ↓
validate() middleware checks query/body/params against Joi schema
        ↓
If valid: passes to route handler with req.validated object
If invalid: throws ValidationError caught by errorHandler
        ↓
errorHandler formats error response
```

## Error Handling Flow

```
Route Handler
        ↓
Throws AppError or other error
        ↓
asyncHandler catches it
        ↓
errorHandler middleware processes it
        ↓
Returns formatted JSON response with proper HTTP status
```

## Best Practices Implemented

✅ **Separation of Concerns**
- Routes handle HTTP only
- Services handle business logic
- Middleware handles cross-cutting concerns

✅ **Error Handling**
- Custom error classes with codes
- Consistent error responses
- Global error handler

✅ **Validation**
- Joi schemas for all inputs
- Request validation middleware
- Detailed validation errors

✅ **TypeScript**
- Strict mode enabled
- Proper type annotations
- Custom interfaces

✅ **API Versioning**
- Routes organized by version
- Easy to maintain multiple versions
- Clear upgrade paths

✅ **Middleware Composition**
- Reusable middleware functions
- Middleware chains for complex flows
- Async error handling with wrapper

✅ **Environment Configuration**
- Constants in dedicated files
- Configuration separated from logic
- Easy to override per environment

✅ **Code Organization**
- Barrel exports for clean imports
- Logical folder structure
- Clear file purposes

## Usage Examples

### Creating a New Endpoint

1. Create validation schema in `helpers/validators.ts`
2. Create business logic in appropriate service
3. Create route in `routes/v1/[domain].ts`
4. Use middleware and validation

```typescript
// routes/v1/users.ts
router.get(
  '/users/:id',
  authMiddleware,
  validate({ params: idParamSchema }),
  asyncHandler(async (req, res) => {
    const user = await UserService.getUserById(req.validated.params.id);
    res.json({ success: true, data: user });
  })
);
```

### Adding Error Handling

```typescript
try {
  // operation
} catch (error) {
  throw new AppError(ErrorCode.DATABASE_ERROR, 'Failed to create user');
}
```

### Adding Validation

```typescript
const schema = Joi.object({
  email: Joi.string().email().required(),
  name: Joi.string().min(2).required(),
});

router.post('/users', validate({ body: schema }), handler);
```

## Next Steps for Extending

1. **Add more services** - Create additional service classes for domains
2. **Add more routes** - Create routes for new features under v1
3. **Add caching** - Integrate Redis for session/data caching
4. **Add logging** - Implement structured logging (Winston, Bunyan)
5. **Add rate limiting** - Implement rate limiting middleware
6. **Add monitoring** - Add APM (Application Performance Monitoring)
7. **Add testing** - Add Jest tests for services and routes
8. **Add database migrations** - Version control database changes

## Configuration

All configuration is in `src/constants/config.ts`:

```typescript
export const CONFIG = {
  API_VERSION: 'v1',
  PORT: 3000,
  JWT_EXPIRES_IN: '24h',
  NODE_ENV: 'development',
  // ... more config
};
```

## Performance Considerations

- Connection pooling for database
- Session validation caching
- Token expiry checks
- Database query optimization
- Middleware ordering for fast paths

## Security Considerations

- JWT token validation
- Session invalidation on logout
- CORS headers
- Input validation with Joi
- Error messages don't leak sensitive info
- Environment variables for secrets
