---
name: farcaster-miniapps
description: Build Farcaster Mini Apps (formerly Frames v2) - web apps that run inside Farcaster clients with native authentication, notifications, and wallet integration. Use when building mini apps for Farcaster, implementing Quick Auth, Sign In with Farcaster, SDK actions, wallet connections, or notifications. Triggers on @farcaster/miniapp-sdk imports, farcaster.json manifests, fc:miniapp meta tags, or Farcaster authentication.
version: "1.x"
docs: https://miniapps.farcaster.xyz
---

# Farcaster Mini Apps Skill

> **Version:** Mini App SDK 0.0.61+ | [Official Docs](https://miniapps.farcaster.xyz)

Farcaster Mini Apps are web applications that render inside Farcaster clients with native access to authentication, notifications, and wallets.

## Quick Start

```bash
# Create new mini app
npm create @farcaster/mini-app

# Or add to existing project
npm install @farcaster/miniapp-sdk
```

**Critical:** Call `ready()` after your app loads or users see infinite loading!

```typescript
import { sdk } from '@farcaster/miniapp-sdk'

// After your app is ready to display
await sdk.actions.ready()
```

## Core Concepts

### Manifest vs Embed

| Concept | Purpose | Location | Count |
|---------|---------|----------|-------|
| **Manifest** | App identity & configuration | `/.well-known/farcaster.json` | One per domain |
| **Embed** | Social sharing metadata | `<meta name="fc:miniapp">` in HTML | One per shareable page |

**You need both** for a complete Mini App experience.

## Manifest Configuration

Host at `/.well-known/farcaster.json`:

```json
{
  "accountAssociation": {
    "header": "eyJmaWQiOjM2MjEsInR5cGUiOiJjdXN0b2R5Iiwia2V5IjoiMHgyY2Q4NWEwOTMyNjFmNTkyNzA4MDRBNkVBNjk3Q2VBNENlQkVjYWZFIn0",
    "payload": "eyJkb21haW4iOiJ5b2luay5wYXJ0eSJ9",
    "signature": "MHgwZmJiYWIwODg3YTU2MDFiNDU3MzVkOTQ5MDRjM2Y1NGUxMzVhZTQxOGEzMWQ5ODNhODAzZmZlYWNlZWMyZDYzNWY4ZTFjYWU4M2NhNTAwOTMzM2FmMTc1NDlmMDY2YTVlOWUwNTljNmZiNDUxMzg0Njk1NzBhODNiNjcyZWJjZTFi"
  },
  "miniapp": {
    "version": "1",
    "name": "My App",
    "iconUrl": "https://example.com/icon.png",
    "homeUrl": "https://example.com",
    "imageUrl": "https://example.com/og-image.png",
    "buttonTitle": "Open App",
    "splashImageUrl": "https://example.com/splash.png",
    "splashBackgroundColor": "#ffffff",
    "webhookUrl": "https://example.com/api/webhook"
  }
}
```

### Required Manifest Fields

| Field | Description | Constraints |
|-------|-------------|-------------|
| `version` | Must be `"1"` | String literal |
| `name` | App display name | Max 32 chars |
| `iconUrl` | App icon | 200x200px, PNG recommended |
| `homeUrl` | Main app URL | HTTPS required |

### Generate Account Association

Use the [Manifest Tool](https://farcaster.xyz/~/developers/mini-apps/manifest) to sign your domain.

## Embed Meta Tags

Add to each shareable page's `<head>`:

```html
<meta name="fc:miniapp" content='{"version":"1","imageUrl":"https://example.com/og.png","button":{"title":"Open App","action":{"type":"launch_frame","name":"My App","url":"https://example.com","splashImageUrl":"https://example.com/splash.png","splashBackgroundColor":"#ffffff"}}}' />
```

### Embed Schema

```typescript
const embed = {
  version: "1",
  imageUrl: "https://...",  // 3:2 aspect ratio, PNG/JPG/GIF/WebP
  button: {
    title: "Open App",      // Max 32 chars
    action: {
      type: "launch_frame", // or "launch_miniapp"
      name: "App Name",
      url: "https://...",   // Optional, defaults to current page
      splashImageUrl: "https://...",
      splashBackgroundColor: "#ffffff"
    }
  }
}
```

## Authentication

### Quick Auth (Recommended)

Simplest way to authenticate users with JWT tokens:

```typescript
import { sdk } from '@farcaster/miniapp-sdk'

// Make authenticated request
const res = await sdk.quickAuth.fetch('https://your-api.com/me')
const user = await res.json()

// Or get token directly
const { token } = await sdk.quickAuth.getToken()
```

#### Backend Validation

```typescript
import { createClient } from '@farcaster/quick-auth'

const client = createClient()

// In your API handler
const payload = await client.verifyJwt({
  token: authHeader.split(' ')[1],
  domain: 'your-domain.com',
})

const userFid = payload.sub // User's Farcaster ID
```

### Sign In with Farcaster

For more control over the auth flow:

```typescript
const result = await sdk.actions.signIn({
  nonce: 'your-secure-nonce',  // 8+ alphanumeric chars
  acceptAuthAddress: true,      // Recommended for best UX
})

// Send result.message and result.signature to your server for verification
```

## SDK Actions

### Essential Actions

```typescript
import { sdk } from '@farcaster/miniapp-sdk'

// REQUIRED: Hide splash screen when ready
await sdk.actions.ready()

// Close the mini app
await sdk.actions.close()

// Prompt user to add app
await sdk.actions.addMiniApp()

// Open external URL
await sdk.actions.openUrl('https://example.com')
```

### Social Actions

```typescript
// Compose a cast
const result = await sdk.actions.composeCast({
  text: 'Check this out!',
  embeds: ['https://example.com'],
  channelKey: 'farcaster',  // Optional
})

// View a profile
await sdk.actions.viewProfile({ fid: 3 })

// View a cast
await sdk.actions.viewCast({ hash: '0x...' })

// Open another mini app
await sdk.actions.openMiniApp({
  url: 'https://other-app.com'
})
```

### Token Actions

```typescript
// Swap tokens
const swapResult = await sdk.actions.swapToken({
  sellToken: 'eip155:8453/erc20:0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913',
  buyToken: 'eip155:10/native',
  sellAmount: '1000000',
})

// Send tokens
const sendResult = await sdk.actions.sendToken({
  token: 'eip155:8453/erc20:0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913',
  amount: '1000000',
  recipientFid: 3,
})

// View token
await sdk.actions.viewToken({
  token: 'eip155:8453/erc20:0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913'
})
```

## Wallet Integration

### Ethereum (EVM)

Use with Wagmi for React apps:

```typescript
// config.ts
import { http, createConfig } from 'wagmi'
import { base } from 'wagmi/chains'
import { farcasterMiniApp } from '@farcaster/miniapp-wagmi-connector'

export const config = createConfig({
  chains: [base],
  transports: { [base.id]: http() },
  connectors: [farcasterMiniApp()]
})
```

```tsx
// Component
import { useAccount, useConnect } from 'wagmi'

function WalletButton() {
  const { isConnected, address } = useAccount()
  const { connect, connectors } = useConnect()

  if (isConnected) return <div>Connected: {address}</div>

  return (
    <button onClick={() => connect({ connector: connectors[0] })}>
      Connect
    </button>
  )
}
```

### Solana

```bash
npm install @farcaster/mini-app-solana
```

```tsx
import { FarcasterSolanaProvider } from '@farcaster/mini-app-solana'
import { useWallet } from '@solana/wallet-adapter-react'

function App() {
  return (
    <FarcasterSolanaProvider endpoint="https://mainnet.helius-rpc.com/?api-key=KEY">
      <Content />
    </FarcasterSolanaProvider>
  )
}

function Content() {
  const { publicKey } = useWallet()
  return <span>{publicKey?.toBase58()}</span>
}
```

## Context

Access information about the current session:

```typescript
const context = sdk.context

// User info (untrusted, verify with auth)
context.user.fid        // Farcaster ID
context.user.username   // Username
context.user.pfpUrl     // Profile picture

// Client info
context.client.platformType     // 'web' | 'mobile'
context.client.clientFid        // Client app FID (9152 for Warpcast)
context.client.added            // User added this app
context.client.safeAreaInsets   // Mobile safe areas

// Launch location
context.location?.type  // 'cast_embed' | 'notification' | 'launcher' | etc.
```

### Location Types

```typescript
// From cast embed
if (context.location?.type === 'cast_embed') {
  const castHash = context.location.cast.hash
  const author = context.location.cast.author
}

// From notification
if (context.location?.type === 'notification') {
  const { notificationId, title, body } = context.location.notification
}

// From another mini app
if (context.location?.type === 'open_miniapp') {
  const referrer = context.location.referrerDomain
}
```

## Notifications

### Setup Webhook

Add `webhookUrl` to your manifest, then handle events:

```typescript
import { parseWebhookEvent, verifyAppKeyWithNeynar } from '@farcaster/miniapp-node'

// POST /api/webhook
const data = await parseWebhookEvent(requestBody, verifyAppKeyWithNeynar)

switch (data.event) {
  case 'miniapp_added':
    // Save data.notificationDetails.token and .url
    break
  case 'miniapp_removed':
  case 'notifications_disabled':
    // Invalidate stored tokens
    break
  case 'notifications_enabled':
    // Save new token
    break
}
```

### Send Notification

```typescript
await fetch(notificationUrl, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    notificationId: 'unique-id-for-dedup',
    title: 'New Activity',
    body: 'Something happened!',
    targetUrl: 'https://your-app.com/activity',
    tokens: [userToken],
  })
})
```

**Rate limits:** 1/30s per token, 100/day per token

## Events

Listen to client events:

```typescript
sdk.on('miniappAdded', () => {
  console.log('User added the app!')
})

sdk.on('miniappRemoved', () => {
  console.log('User removed the app')
})

sdk.on('notificationsEnabled', () => {
  // Can now send notifications
})

sdk.on('notificationsDisabled', () => {
  // Stop sending notifications
})

// Clean up
sdk.removeListener('miniappAdded', handler)
sdk.removeAllListeners()
```

## Haptics

Provide tactile feedback on supported devices:

```typescript
// Check support first
const capabilities = await sdk.getCapabilities()

if (capabilities.includes('haptics.impactOccurred')) {
  await sdk.haptics.impactOccurred('medium')  // light|medium|heavy|soft|rigid
}

if (capabilities.includes('haptics.notificationOccurred')) {
  await sdk.haptics.notificationOccurred('success')  // success|warning|error
}

if (capabilities.includes('haptics.selectionChanged')) {
  await sdk.haptics.selectionChanged()
}
```

## Back Navigation

Integrate with native back controls:

```typescript
// Automatic web navigation integration
await sdk.back.enableWebNavigation()

// Or manual control
sdk.back.onback = () => {
  // Handle back action
}
await sdk.back.show()
```

## Capability Detection

Check what features are available:

```typescript
// Check supported chains
const chains = await sdk.getChains()
// Returns CAIP-2 identifiers: ['eip155:1', 'eip155:8453', 'solana:mainnet']

// Check supported SDK methods
const capabilities = await sdk.getCapabilities()
// Returns: ['actions.composeCast', 'wallet.getEthereumProvider', ...]

// Declare requirements in manifest
{
  "miniapp": {
    "requiredChains": ["eip155:8453"],
    "requiredCapabilities": ["wallet.getEthereumProvider", "actions.swapToken"]
  }
}
```

## Environment Detection

```typescript
// Reliably detect Mini App environment
const isMiniApp = await sdk.isInMiniApp()

if (isMiniApp) {
  // Mini App specific code
  await sdk.actions.ready()
} else {
  // Regular web app code
}
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Infinite loading screen | Call `sdk.actions.ready()` after app loads |
| `addMiniApp()` fails with tunnel URLs | Deploy to production domain matching manifest |
| Missing `fc:miniapp` meta tag | Add to each shareable page's `<head>` |
| Manifest not found | Host at `/.well-known/farcaster.json` |
| Unsigned manifest | Use [Manifest Tool](https://farcaster.xyz/~/developers/mini-apps/manifest) to sign |
| App not in search | Ensure manifest has all required fields and recent usage |
| Using `fc:frame` for new apps | Use `fc:miniapp` (fc:frame is for legacy apps only) |
| Mixing Frames v1 syntax | Mini Apps use completely different API |

## Testing

### Preview Tool

Use the [Mini App Preview Tool](https://farcaster.xyz/~/developers/mini-apps/preview):

```
https://farcaster.xyz/~/developers/mini-apps/preview?url=YOUR_ENCODED_URL
```

### Local Development

1. Use Node.js 22.11.0+
2. Tunnel with ngrok for HTTPS
3. Visit tunnel URL in browser first (whitelists domain)
4. Test in preview tool

**Note:** `addMiniApp()` and manifest-dependent features only work on production domains.

## Next.js Integration

### Metadata for Embeds

```typescript
// app/page.tsx
import { Metadata } from 'next'

const frame = {
  version: "1",
  imageUrl: "https://example.com/og.png",
  button: {
    title: "Open App",
    action: {
      type: "launch_frame",
      name: "My App",
      url: "https://example.com",
    }
  }
}

export const metadata: Metadata = {
  title: "My Mini App",
  other: {
    "fc:miniapp": JSON.stringify(frame)
  }
}
```

### Client Component Setup

```tsx
'use client'

import { useEffect, useState } from 'react'
import { sdk } from '@farcaster/miniapp-sdk'

export default function App() {
  const [isReady, setIsReady] = useState(false)

  useEffect(() => {
    const init = async () => {
      const inMiniApp = await sdk.isInMiniApp()
      if (inMiniApp) {
        await sdk.actions.ready()
      }
      setIsReady(true)
    }
    init()
  }, [])

  if (!isReady) return null

  return <div>Your app content</div>
}
```

## References

For detailed patterns, see:
- `references/sdk-actions.md` - Complete SDK actions reference
- `references/authentication.md` - Quick Auth, SIWF, and session management
- `references/wallets.md` - Ethereum and Solana wallet integration
- `references/troubleshooting.md` - Common issues and solutions

External resources:
- [Official Documentation](https://miniapps.farcaster.xyz)
- [SDK GitHub](https://github.com/farcasterxyz/miniapps)
- [Example App](https://github.com/farcasterxyz/frames-v2-demo)
- [llms-full.txt](https://miniapps.farcaster.xyz/llms-full.txt) - Full docs for LLMs
