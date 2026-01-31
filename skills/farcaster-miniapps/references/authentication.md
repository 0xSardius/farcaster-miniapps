# Authentication Reference

Complete guide to authenticating users in Farcaster Mini Apps.

## Overview: Why No OAuth?

Farcaster's decentralized architecture eliminates the need for traditional OAuth:

| Traditional Web | Farcaster Equivalent |
|-----------------|---------------------|
| OAuth 2.0 flow | Quick Auth / SIWF |
| Access tokens | Public data (no tokens needed) |
| Permission scopes | Filters (data is public) |
| API rate limits | Sync chain or use indexers |

**Key insight:** User identity is proven via cryptographic signatures, not intermediary tokens.

## Quick Auth (Recommended)

The simplest authentication method. Returns a signed JWT that your backend can verify.

### Frontend Usage

```typescript
import { sdk } from '@farcaster/miniapp-sdk'

// Option 1: Automatic token handling
const res = await sdk.quickAuth.fetch('https://your-api.com/me')
if (res.ok) {
  const user = await res.json()
}

// Option 2: Get token directly
const { token } = await sdk.quickAuth.getToken()

// Force fresh token (bypasses cache)
const { token: fresh } = await sdk.quickAuth.getToken({ force: true })

// Access cached token synchronously (may be undefined)
const cachedToken = sdk.quickAuth.token
```

### Backend Verification

```bash
npm install @farcaster/quick-auth
```

```typescript
import { createClient, Errors } from '@farcaster/quick-auth'

const client = createClient()

async function verifyAuth(authHeader: string, expectedDomain: string) {
  if (!authHeader?.startsWith('Bearer ')) {
    throw new Error('Missing token')
  }

  try {
    const payload = await client.verifyJwt({
      token: authHeader.split(' ')[1],
      domain: expectedDomain,  // Must match your domain
    })

    return {
      fid: payload.sub,         // User's Farcaster ID
      iss: payload.iss,         // Quick Auth server
      aud: payload.aud,         // Your domain
      exp: payload.exp,         // Expiration time
      iat: payload.iat,         // Issued at time
    }
  } catch (e) {
    if (e instanceof Errors.InvalidTokenError) {
      throw new Error('Invalid token')
    }
    throw e
  }
}
```

### JWT Payload Structure

```json
{
  "sub": 6841,                      // User's FID
  "iss": "https://auth.farcaster.xyz", // Issuer
  "aud": "your-domain.com",         // Your domain
  "exp": 1747768419,                // Expiration (Unix timestamp)
  "iat": 1747764819                 // Issued at (Unix timestamp)
}
```

### Performance Optimization

Add preconnect hint in your HTML:

```html
<link rel="preconnect" href="https://auth.farcaster.xyz" />
```

Or in React:

```typescript
import { preconnect } from 'react-dom'

function AppRoot() {
  preconnect("https://auth.farcaster.xyz")
  return <App />
}
```

## Sign In with Farcaster (SIWF)

For more control over the authentication flow.

### Frontend Usage

```typescript
import { sdk } from '@farcaster/miniapp-sdk'

// Generate secure nonce on server
const nonce = await fetchNonceFromServer()

try {
  const result = await sdk.actions.signIn({
    nonce,                    // 8+ alphanumeric chars
    acceptAuthAddress: true,  // Recommended for best UX
  })

  // Send to server for verification
  await sendToServer({
    message: result.message,
    signature: result.signature,
  })
} catch (error) {
  if (error.name === 'RejectedByUser') {
    // User declined sign-in
  }
}
```

### Backend Verification

```bash
npm install @farcaster/auth-client
```

```typescript
import { verifySignInMessage } from '@farcaster/auth-client'

async function verifySignIn(message: string, signature: string, nonce: string) {
  // Verify nonce matches what was generated
  if (!isValidNonce(nonce)) {
    throw new Error('Invalid nonce')
  }

  const result = await verifySignInMessage({
    message,
    signature,
    nonce,
  })

  if (!result.success) {
    throw new Error('Invalid signature')
  }

  return {
    fid: result.fid,
    custody: result.custody,  // Custody address that signed
  }
}
```

### Auth Address Support

Farcaster supports signing with "auth addresses" (additional wallets linked to an account).

**For Quick Auth:** No changes needed - handled automatically.

**For SIWF:**
1. Update `@farcaster/auth-client` to 0.7.0+
2. Use `acceptAuthAddress: true` (default)
3. `verifySignInMessage` automatically handles both custody and auth addresses

```typescript
// Opt out if your verification doesn't support auth addresses
const result = await sdk.actions.signIn({
  nonce,
  acceptAuthAddress: false,  // Only accept custody address signatures
})
```

## Session Management Patterns

### JWT Session with Quick Auth

```typescript
// Frontend
async function authenticatedFetch(url: string, options?: RequestInit) {
  return sdk.quickAuth.fetch(url, options)
}

// Backend middleware
function authMiddleware(req, res, next) {
  const auth = req.headers.authorization
  if (!auth?.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Unauthorized' })
  }

  try {
    const payload = await client.verifyJwt({
      token: auth.split(' ')[1],
      domain: process.env.DOMAIN,
    })
    req.user = { fid: payload.sub }
    next()
  } catch {
    return res.status(401).json({ error: 'Invalid token' })
  }
}
```

### Cookie Session with SIWF

```typescript
// After SIWF verification, set session cookie
app.post('/api/auth/signin', async (req, res) => {
  const { message, signature } = req.body
  const nonce = req.session.nonce  // Get from session

  const result = await verifySignInMessage({ message, signature, nonce })

  if (result.success) {
    // Create session
    req.session.user = { fid: result.fid }
    res.json({ success: true, fid: result.fid })
  } else {
    res.status(401).json({ error: 'Verification failed' })
  }
})
```

## Resolving User Data

After authentication, you'll have a user's FID. To get more info:

### Using Farcaster API

```typescript
async function getUserInfo(fid: number) {
  // Get primary address
  const addressRes = await fetch(
    `https://api.farcaster.xyz/fc/primary-address?fid=${fid}&protocol=ethereum`
  )
  const { result } = await addressRes.json()
  const primaryAddress = result?.address?.address

  return { fid, primaryAddress }
}
```

### Using Neynar

```typescript
import { NeynarAPIClient } from '@neynar/nodejs-sdk'

const client = new NeynarAPIClient(process.env.NEYNAR_API_KEY)

async function getUserInfo(fid: number) {
  const { users } = await client.fetchBulkUsers([fid])
  const user = users[0]

  return {
    fid: user.fid,
    username: user.username,
    displayName: user.display_name,
    pfpUrl: user.pfp_url,
    custodyAddress: user.custody_address,
    verifiedAddresses: user.verified_addresses,
  }
}
```

## Security Best Practices

### Nonce Generation

```typescript
import { randomBytes } from 'crypto'

function generateNonce(): string {
  return randomBytes(16).toString('hex')  // 32 chars
}

// Store in session/database with expiration
async function createNonce(sessionId: string): Promise<string> {
  const nonce = generateNonce()
  await redis.setex(`nonce:${sessionId}`, 300, nonce)  // 5 min expiry
  return nonce
}

async function validateNonce(sessionId: string, nonce: string): Promise<boolean> {
  const stored = await redis.get(`nonce:${sessionId}`)
  if (stored !== nonce) return false
  await redis.del(`nonce:${sessionId}`)  // Single use
  return true
}
```

### Domain Verification

Always verify the domain in JWT tokens matches your expected domain:

```typescript
const payload = await client.verifyJwt({
  token,
  domain: process.env.APP_DOMAIN,  // e.g., 'myapp.com'
})

// The SDK automatically sets the audience to your domain
// Verification fails if domain doesn't match
```

### Token Storage

- **Quick Auth tokens:** Stored in SDK memory, managed automatically
- **Custom JWTs:** Use `httpOnly`, `secure`, `sameSite` cookies
- **Never store tokens in localStorage** for sensitive apps

## Comparison: Quick Auth vs SIWF

| Aspect | Quick Auth | SIWF |
|--------|------------|------|
| Setup complexity | Low | Medium |
| Token type | JWT (from Farcaster) | Custom (you create) |
| Verification | Remote + local | Local only |
| Session management | Per-request tokens | Your own sessions |
| Use case | Simple apps, stateless | Complex apps, custom sessions |
| Performance | Edge-optimized | Depends on your infra |

**Recommendation:** Start with Quick Auth. Switch to SIWF only if you need:
- Complete control over session management
- No dependency on Farcaster's auth server
- Integration with existing auth systems
