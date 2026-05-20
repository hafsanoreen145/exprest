# Frontend Integration Guide

How to integrate LinkedIn OAuth with your frontend application.

## OAuth Flow Diagram

```
1. User clicks "Login with LinkedIn"
        ↓
2. Frontend calls GET /api/auth/linkedin/start
        ↓
3. Receive authUrl and redirect user to LinkedIn
        ↓
4. User logs in and grants permissions on LinkedIn
        ↓
5. LinkedIn redirects to callback URL with code
        ↓
6. Backend automatically creates session
        ↓
7. Frontend receives token
        ↓
8. Frontend stores token and makes authenticated requests
```

## JavaScript/TypeScript Frontend Example

### Step 1: Initialize Login

```typescript
async function initiateLinkedInLogin() {
  try {
    const response = await fetch('http://localhost:3000/api/auth/linkedin/start');
    const data = await response.json();
    
    if (data.success) {
      // Store state for verification
      localStorage.setItem('oauth_state', data.data.state);
      
      // Redirect user to LinkedIn
      window.location.href = data.data.authUrl;
    }
  } catch (error) {
    console.error('Failed to initiate login:', error);
  }
}
```

### Step 2: Handle Callback

Create a callback page (`/auth/callback` in your frontend):

```typescript
// pages/auth/callback.tsx (Next.js example)
import { useEffect } from 'react';
import { useRouter } from 'next/router';

export default function AuthCallback() {
  const router = useRouter();

  useEffect(() => {
    const handleCallback = async () => {
      const { code, state } = router.query;
      
      if (!code) {
        router.push('/auth/error?message=No authorization code');
        return;
      }

      try {
        // Your backend handles the code exchange
        const response = await fetch('http://localhost:3000/api/auth/linkedin/callback', {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
          },
        });

        const data = await response.json();
        
        if (data.success) {
          // Store token
          localStorage.setItem('auth_token', data.data.token);
          localStorage.setItem('user', JSON.stringify(data.data.user));
          
          // Redirect to dashboard
          router.push('/dashboard');
        } else {
          router.push(`/auth/error?message=${data.error}`);
        }
      } catch (error) {
        console.error('Callback error:', error);
        router.push('/auth/error');
      }
    };

    if (router.isReady) {
      handleCallback();
    }
  }, [router.isReady, router.query]);

  return <div>Processing login...</div>;
}
```

### Step 3: Create Authenticated Request Helper

```typescript
// lib/api.ts
export async function apiRequest(
  endpoint: string,
  options: RequestInit = {}
) {
  const token = localStorage.getItem('auth_token');

  const headers = {
    'Content-Type': 'application/json',
    ...options.headers,
  };

  if (token) {
    headers['Authorization'] = `Bearer ${token}`;
  }

  const response = await fetch(
    `http://localhost:3000${endpoint}`,
    {
      ...options,
      headers,
    }
  );

  return response.json();
}
```

### Step 4: Get Current User

```typescript
// hooks/useAuth.ts
import { useState, useEffect } from 'react';
import { apiRequest } from '@/lib/api';

export function useAuth() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchUser = async () => {
      try {
        const data = await apiRequest('/api/auth/me');
        
        if (data.success) {
          setUser(data.data);
          localStorage.setItem('user', JSON.stringify(data.data));
        } else {
          // Token invalid, clear storage
          localStorage.removeItem('auth_token');
          localStorage.removeItem('user');
        }
      } catch (error) {
        console.error('Failed to fetch user:', error);
      } finally {
        setLoading(false);
      }
    };

    const token = localStorage.getItem('auth_token');
    if (token) {
      fetchUser();
    } else {
      setLoading(false);
    }
  }, []);

  return { user, loading };
}
```

### Step 5: Logout

```typescript
async function handleLogout() {
  try {
    await apiRequest('/api/auth/logout', { method: 'POST' });
    
    // Clear local storage
    localStorage.removeItem('auth_token');
    localStorage.removeItem('user');
    
    // Redirect to home
    window.location.href = '/';
  } catch (error) {
    console.error('Logout failed:', error);
  }
}
```

## React Component Example

```typescript
// components/LoginButton.tsx
import { useState } from 'react';

export function LoginButton() {
  const [loading, setLoading] = useState(false);

  const handleLogin = async () => {
    setLoading(true);
    try {
      const response = await fetch('http://localhost:3000/api/auth/linkedin/start');
      const data = await response.json();
      
      if (data.success) {
        localStorage.setItem('oauth_state', data.data.state);
        window.location.href = data.data.authUrl;
      }
    } catch (error) {
      console.error('Login error:', error);
      setLoading(false);
    }
  };

  return (
    <button onClick={handleLogin} disabled={loading}>
      {loading ? 'Loading...' : 'Login with LinkedIn'}
    </button>
  );
}
```

## Fetch Configuration for CORS

If your frontend and backend are on different domains:

```typescript
// Configure CORS in your fetch calls
const response = await fetch('http://your-api-domain.com/api/auth/me', {
  method: 'GET',
  credentials: 'include', // Include cookies
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json',
  },
});
```

## Token Refresh Strategy

```typescript
// lib/tokenRefresh.ts
export async function refreshToken() {
  try {
    const response = await apiRequest('/api/auth/session/exchange', {
      method: 'POST',
    });

    if (response.success) {
      localStorage.setItem('auth_token', response.data.token);
      return response.data.token;
    } else {
      // Token refresh failed, clear auth
      localStorage.removeItem('auth_token');
      window.location.href = '/login';
    }
  } catch (error) {
    console.error('Token refresh failed:', error);
  }
}

// Refresh token before it expires (23 hours)
export function startTokenRefreshTimer() {
  const REFRESH_INTERVAL = 23 * 60 * 60 * 1000; // 23 hours
  
  setInterval(() => {
    refreshToken();
  }, REFRESH_INTERVAL);
}
```

## Using with Redux/Zustand

### Redux Example

```typescript
// store/authSlice.ts
import { createSlice } from '@reduxjs/toolkit';

const authSlice = createSlice({
  name: 'auth',
  initialState: {
    user: null,
    token: null,
    loading: false,
  },
  reducers: {
    setUser: (state, action) => {
      state.user = action.payload.user;
      state.token = action.payload.token;
    },
    logout: (state) => {
      state.user = null;
      state.token = null;
    },
  },
});

export default authSlice.reducer;
```

### Zustand Example

```typescript
// store/authStore.ts
import { create } from 'zustand';

interface AuthStore {
  user: any | null;
  token: string | null;
  setAuth: (user: any, token: string) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthStore>((set) => ({
  user: null,
  token: null,
  setAuth: (user, token) => set({ user, token }),
  logout: () => set({ user: null, token: null }),
}));
```

## Protected Routes Example (Next.js)

```typescript
// components/ProtectedRoute.tsx
import { useRouter } from 'next/router';
import { useAuth } from '@/hooks/useAuth';
import { ReactNode } from 'react';

interface ProtectedRouteProps {
  children: ReactNode;
}

export function ProtectedRoute({ children }: ProtectedRouteProps) {
  const router = useRouter();
  const { user, loading } = useAuth();

  if (loading) {
    return <div>Loading...</div>;
  }

  if (!user) {
    router.push('/login');
    return null;
  }

  return <>{children}</>;
}

// Usage in page
// <ProtectedRoute>
//   <Dashboard />
// </ProtectedRoute>
```

## Axios Configuration

```typescript
// lib/axiosInstance.ts
import axios from 'axios';

const axiosInstance = axios.create({
  baseURL: 'http://localhost:3000',
  timeout: 5000,
});

// Add token to every request
axiosInstance.interceptors.request.use((config) => {
  const token = localStorage.getItem('auth_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Handle 401 responses
axiosInstance.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('auth_token');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default axiosInstance;
```

## Environment Variables (.env.local)

```env
# Frontend .env.local
NEXT_PUBLIC_API_URL=http://localhost:3000
```

## Testing with cURL

```bash
# 1. Get auth URL
curl http://localhost:3000/api/auth/linkedin/start

# 2. Get user (replace TOKEN)
curl -H "Authorization: Bearer TOKEN" \
  http://localhost:3000/api/auth/me

# 3. Logout
curl -X POST \
  -H "Authorization: Bearer TOKEN" \
  http://localhost:3000/api/auth/logout
```

## Error Handling

```typescript
export async function apiRequest(endpoint: string, options = {}) {
  try {
    const response = await fetch(`http://localhost:3000${endpoint}`, {
      ...options,
      headers: {
        'Content-Type': 'application/json',
        ...options.headers,
      },
    });

    const data = await response.json();

    if (!response.ok) {
      throw new Error(data.error || 'API request failed');
    }

    return data;
  } catch (error) {
    if (error instanceof TypeError) {
      throw new Error('Network error - is the server running?');
    }
    throw error;
  }
}
```

## CORS Configuration

If frontend and backend are on different origins, update your server:

```typescript
// In src/server.ts
app.use((req, res, next) => {
  res.header('Access-Control-Allow-Origin', process.env.FRONTEND_URL || '*');
  res.header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS');
  res.header('Access-Control-Allow-Headers', 'Origin, X-Requested-With, Content-Type, Accept, Authorization');
  res.header('Access-Control-Allow-Credentials', 'true');
  
  if (req.method === 'OPTIONS') {
    return res.sendStatus(200);
  }
  
  next();
});
```

## Next.js App Router (Experimental)

```typescript
// app/auth/callback/page.tsx
'use client';

import { useEffect } from 'react';
import { useRouter, useSearchParams } from 'next/navigation';

export default function AuthCallback() {
  const router = useRouter();
  const searchParams = useSearchParams();

  useEffect(() => {
    const code = searchParams.get('code');
    const state = searchParams.get('state');

    if (!code) {
      router.push('/login?error=no_code');
      return;
    }

    // Handle callback...
    // The actual exchange happens on your backend
  }, [searchParams, router]);

  return <div>Authenticating...</div>;
}
```

## Security Best Practices

1. **Never store sensitive data in localStorage**
   - Use httpOnly cookies for tokens
   - Store non-sensitive user data only

2. **Validate token on server before each request**
   - Don't trust frontend tokens

3. **Implement token refresh**
   - Refresh before expiry
   - Handle refresh failures gracefully

4. **Use HTTPS in production**
   - Update LINKEDIN_REDIRECT_URI to use https

5. **Implement CSRF protection**
   - Use state parameter in OAuth
   - Validate state on callback

6. **Clear tokens on logout**
   - Remove from localStorage
   - Clear cookies if used

## Troubleshooting

### "CORS error"
- Check backend CORS headers
- Ensure frontend URL is in CORS whitelist

### "Token is not valid"
- Token may have expired
- Implement refresh logic
- Clear localStorage and re-login

### "LinkedIn callback not working"
- Verify redirect URI in LinkedIn app settings
- Check backend is running and accessible
- Review browser console for errors

## Resources

- [LinkedIn OAuth Documentation](https://learn.microsoft.com/en-us/linkedin/shared/authentication/authentication)
- [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [JWT Tokens](https://jwt.io/)
- [CORS Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
