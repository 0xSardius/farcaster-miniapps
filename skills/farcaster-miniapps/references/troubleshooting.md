# Troubleshooting Guide

Common issues and solutions when building Farcaster Mini Apps.

## Infinite Loading Screen

**Symptom:** App shows splash screen forever, never loads content.

**Cause:** `sdk.actions.ready()` was never called.

**Solution:**
```typescript
import { sdk } from '@farcaster/miniapp-sdk'

// Call after your app is ready to display
useEffect(() => {
  const init = async () => {
    // Do your initialization
    await sdk.actions.ready()  // REQUIRED!
  }
  init()
}, [])
```

## addMiniApp() Fails

**Symptom:** `InvalidDomainManifestJson` error when calling `addMiniApp()`.

**Causes:**
1. Using tunnel URL (ngrok, localtunnel) instead of production domain
2. Domain doesn't match manifest's signed domain
3. Manifest is missing or malformed

**Solutions:**
- Deploy to production domain matching your `farcaster.json`
- Use preview tool for local testing (addMiniApp won't work locally)
- Verify manifest at `https://your-domain/.well-known/farcaster.json`

## Manifest Not Found (404)

**Symptom:** Farcaster clients can't find your manifest.

**Checklist:**
1. File exists at `/.well-known/farcaster.json` (note the leading dot)
2. Server returns correct MIME type (`application/json`)
3. No redirects blocking access
4. HTTPS is working

**For Vercel/Next.js:**
```javascript
// next.config.js - if using hosted manifests
module.exports = {
  async redirects() {
    return [{
      source: '/.well-known/farcaster.json',
      destination: 'https://api.farcaster.xyz/miniapps/hosted-manifest/YOUR_ID',
      permanent: false,
    }]
  },
}
```

## Manifest Validation Errors

**Common Issues:**

| Error | Fix |
|-------|-----|
| Missing `accountAssociation` | Sign manifest at [Manifest Tool](https://farcaster.xyz/~/developers/mini-apps/manifest) |
| Invalid JSON | Validate JSON syntax (check for trailing commas) |
| Missing required fields | Add `name`, `iconUrl`, `homeUrl` |
| Domain mismatch | Signed domain must match hosting domain exactly |
| Invalid image URLs | Ensure images return `image/*` content-type |

**Validate Manifest:**
```bash
curl -s https://your-domain/.well-known/farcaster.json | jq .
```

## App Not Appearing in Search

**Requirements for search indexing:**
1. Manifest registered with [Manifest Tool](https://farcaster.xyz/~/developers/mini-apps/manifest)
2. All required fields present: `name`, `iconUrl`, `homeUrl`, `description`
3. Working images with proper content-type headers
4. Production domain (no tunnel URLs)
5. Recent user activity and engagement
6. No `noindex: true` in manifest

**Note:** New apps need some usage before appearing in search.

## Embed Not Rendering

**Symptom:** Shared link shows generic preview instead of Mini App embed.

**Checklist:**
1. `fc:miniapp` meta tag exists in `<head>`
2. Meta tag contains valid JSON
3. `imageUrl` is accessible and returns image content-type
4. Image is 3:2 aspect ratio

**Debug:**
```bash
curl -s https://your-url | grep 'fc:miniapp'
```

**Use debug tool:** [Embed Debugger](https://farcaster.xyz/~/developers/mini-apps/embed)

## Authentication Issues

### Quick Auth Token Invalid

**Symptom:** Backend rejects Quick Auth token.

**Causes:**
1. Token expired (default 1 hour lifetime)
2. Domain mismatch between token audience and your domain
3. Invalid JWT verification

**Solutions:**
```typescript
// Force fresh token
const { token } = await sdk.quickAuth.getToken({ force: true })

// Backend: verify with correct domain
const payload = await client.verifyJwt({
  token,
  domain: 'your-exact-domain.com'  // Must match token's audience
})
```

### Sign In Verification Fails

**Symptom:** SIWF message verification fails on backend.

**Solutions:**
1. Update `@farcaster/auth-client` to 0.7.0+ for auth address support
2. Ensure `acceptAuthAddress: true` matches your verification method
3. Verify nonce matches what was generated server-side

## Wallet Connection Issues

### Ethereum Wallet Not Connecting

**Checklist:**
1. Using `@farcaster/miniapp-wagmi-connector`
2. Connector added to Wagmi config
3. User has wallet in Farcaster client

```typescript
import { farcasterMiniApp } from '@farcaster/miniapp-wagmi-connector'

const config = createConfig({
  chains: [base],
  connectors: [farcasterMiniApp()],  // Must be included!
  transports: { [base.id]: http() },
})
```

### Solana Wallet Not Connecting

**Checklist:**
1. Using `@farcaster/mini-app-solana`
2. `FarcasterSolanaProvider` wraps your app
3. Import triggers wallet registration

```typescript
import { FarcasterSolanaProvider } from '@farcaster/mini-app-solana'

// This import has side effect of registering Farcaster wallet
```

### Transaction Flagged as Malicious

**Cause:** Blockaid scanner false positive for new contracts.

**Solution:** Register your app with [Blockaid](https://report.blockaid.io/verifiedProject).

## Notification Issues

### Notifications Not Arriving

**Checklist:**
1. `webhookUrl` set in manifest
2. Webhook endpoint returns 200 OK
3. User added app AND enabled notifications
4. Token hasn't been invalidated
5. Not exceeding rate limits (1/30s, 100/day per token)

### Webhook Events Not Received

**Debug webhook:**
```typescript
// Log all incoming webhooks
app.post('/api/webhook', async (req, res) => {
  console.log('Webhook received:', req.body)

  try {
    const data = await parseWebhookEvent(req.body, verifyAppKeyWithNeynar)
    console.log('Parsed event:', data.event)
    res.status(200).send('OK')
  } catch (e) {
    console.error('Webhook error:', e)
    res.status(500).send('Error')
  }
})
```

## Context Issues

### Location Context Missing

**Symptom:** `sdk.context.location` is undefined.

**Possible reasons:**
1. App launched from launcher (no specific context)
2. Context not yet loaded

**Handle gracefully:**
```typescript
if (sdk.context.location?.type === 'cast_embed') {
  // Launched from cast
} else {
  // Default experience
}
```

### Safe Area Insets Not Working

**Symptom:** Content hidden behind mobile navigation.

**Solution:**
```typescript
const insets = sdk.context.client.safeAreaInsets

<div style={{
  paddingTop: insets?.top ?? 0,
  paddingBottom: insets?.bottom ?? 0,
  paddingLeft: insets?.left ?? 0,
  paddingRight: insets?.right ?? 0,
}}>
  {/* Your content */}
</div>
```

## Node.js Version Issues

**Symptom:** Installation or build errors with cryptic messages.

**Requirement:** Node.js 22.11.0 or higher (LTS).

**Check version:**
```bash
node --version
```

**Update with nvm:**
```bash
nvm install --lts
nvm use --lts
```

## Debugging Tools

| Tool | URL | Use For |
|------|-----|---------|
| Preview | `farcaster.xyz/~/developers/mini-apps/preview` | Test app in Farcaster context |
| Embed Debugger | `farcaster.xyz/~/developers/mini-apps/embed` | Debug embed meta tags |
| Manifest Tool | `farcaster.xyz/~/developers/mini-apps/manifest` | Sign and validate manifest |
| Debug Tool | `farcaster.xyz/~/developers/mini-apps/debug` | Full debugging interface |

## Getting Help

If issues persist:
1. Check [official docs](https://miniapps.farcaster.xyz)
2. Search [GitHub issues](https://github.com/farcasterxyz/miniapps/issues)
3. Reach out to Farcaster team (@pirosb3, @linda, @deodad) on Farcaster
4. Join the [Devs: Mini Apps](https://farcaster.xyz/~/group/X2P7HNc4PHTriCssYHNcmQ) group chat
