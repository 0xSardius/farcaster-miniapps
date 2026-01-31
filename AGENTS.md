# AI Agent Instructions

This document provides guidance for AI agents helping developers build Farcaster Mini Apps.

## Critical Requirements

### 1. Always Call ready()

Every Mini App MUST call `sdk.actions.ready()` after loading:

```typescript
import { sdk } from '@farcaster/miniapp-sdk'
await sdk.actions.ready()
```

**If you forget this, users see an infinite loading screen.**

### 2. Manifest + Embed = Complete App

- **Manifest** at `/.well-known/farcaster.json` for app registration
- **Embed** meta tags (`fc:miniapp`) on shareable pages for social discovery

Both are required for a fully functional Mini App.

### 3. Use fc:miniapp, NOT fc:frame

For new Mini Apps, always use `fc:miniapp` meta tags:

```html
<meta name="fc:miniapp" content='...' />
```

`fc:frame` is only for legacy apps (backward compatibility).

## Common LLM Pitfalls

### DO NOT:

- Reference Frames v1 syntax (`fc:frame:image`, `fc:frame:button`)
- Invent manifest fields not in the official schema
- Mix Frame and Mini App terminology
- Use outdated examples
- Skip the `ready()` call
- Suggest tunnel URLs work with `addMiniApp()`

### DO:

- Verify fields against `@farcaster/miniapp-sdk` schema
- Use official docs at miniapps.farcaster.xyz
- Use `"version": "1"` in manifests/embeds
- Include error handling in examples
- Remind users about production domain requirements

## Quick Reference

### SDK Setup

```typescript
import { sdk } from '@farcaster/miniapp-sdk'

// Check if in Mini App context
const isMiniApp = await sdk.isInMiniApp()

// Required: hide splash screen
await sdk.actions.ready()

// Access context
const { user, client, location } = sdk.context
```

### Authentication (Quick Auth)

```typescript
// Frontend
const res = await sdk.quickAuth.fetch('https://api.example.com/me')

// Backend verification
import { createClient } from '@farcaster/quick-auth'
const client = createClient()
const payload = await client.verifyJwt({ token, domain: 'your-domain.com' })
const fid = payload.sub
```

### Wallet Connection (Ethereum)

```typescript
import { farcasterMiniApp } from '@farcaster/miniapp-wagmi-connector'

const config = createConfig({
  chains: [base],
  connectors: [farcasterMiniApp()],
  transports: { [base.id]: http() },
})
```

### Manifest Structure

```json
{
  "accountAssociation": { "header": "...", "payload": "...", "signature": "..." },
  "miniapp": {
    "version": "1",
    "name": "App Name",
    "iconUrl": "https://...",
    "homeUrl": "https://...",
    "webhookUrl": "https://..."
  }
}
```

### Embed Structure

```json
{
  "version": "1",
  "imageUrl": "https://...",
  "button": {
    "title": "Open App",
    "action": {
      "type": "launch_frame",
      "name": "App Name",
      "url": "https://..."
    }
  }
}
```

## Debugging Questions

When a developer reports issues, ask about:

1. **Infinite loading?** → Did they call `ready()`?
2. **addMiniApp() fails?** → Are they on production domain?
3. **Manifest not found?** → Is it at `/.well-known/farcaster.json`?
4. **Embed not rendering?** → Is `fc:miniapp` meta tag present?
5. **Auth failing?** → Is domain correct in JWT verification?

## Resources

- Docs: https://miniapps.farcaster.xyz
- Full LLM docs: https://miniapps.farcaster.xyz/llms-full.txt
- SDK: https://github.com/farcasterxyz/miniapps
- Example: https://github.com/farcasterxyz/frames-v2-demo
