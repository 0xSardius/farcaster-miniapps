# SDK Actions Reference

Complete reference for all Farcaster Mini App SDK actions.

## Lifecycle Actions

### ready()

**Required.** Hides the splash screen and displays your app.

```typescript
await sdk.actions.ready()

// With options
await sdk.actions.ready({
  disableNativeGestures: true  // Disable swipe-to-dismiss if your app has conflicting gestures
})
```

**Important:** If you don't call `ready()`, users see an infinite loading screen.

### close()

Closes the mini app.

```typescript
await sdk.actions.close()
```

### addMiniApp()

Prompts the user to add the app to their Farcaster client.

```typescript
await sdk.actions.addMiniApp()
```

**Errors:**
- `RejectedByUser` - User declined
- `InvalidDomainManifestJson` - Invalid manifest or domain mismatch

**Note:** Only works on production domains matching your manifest. Fails with tunnel URLs.

## Authentication Actions

### signIn()

Request a Sign In with Farcaster credential.

```typescript
const result = await sdk.actions.signIn({
  nonce: 'your-secure-nonce',  // 8+ alphanumeric chars
  acceptAuthAddress: true       // Accept auth address signatures (recommended)
})

// result.signature - The signature
// result.message - The signed message

// Send to your server for verification
```

**Errors:**
- `RejectedByUser` - User declined sign-in

## Social Actions

### composeCast()

Open the cast composer with suggested content.

```typescript
const result = await sdk.actions.composeCast({
  text: 'Hello @farcaster!',           // Optional: suggested text with @mentions
  embeds: ['https://example.com'],      // Optional: up to 2 embeds
  parent: { type: 'cast', hash: '0x...' }, // Optional: make it a reply
  channelKey: 'farcaster',              // Optional: post to channel
  close: false                          // Optional: close app after composing
})

// result.cast - The created cast (null if user cancelled)
// result.cast.hash - Cast hash
// result.cast.channelKey - Channel if posted to one
```

### viewProfile()

Display a user's Farcaster profile.

```typescript
await sdk.actions.viewProfile({
  fid: 3  // Farcaster ID of user to view
})
```

### viewCast()

Open a specific cast.

```typescript
await sdk.actions.viewCast({
  hash: '0x...',           // Cast hash
  authorUsername: 'dwr',   // Optional: author username
  close: true              // Optional: close app after opening
})
```

### openMiniApp()

Open another Mini App.

```typescript
await sdk.actions.openMiniApp({
  url: 'https://other-app.com'  // Mini App embed URL or launch URL
})
```

**Note:** Your app closes after successful navigation. The target app receives referrer info:

```typescript
// In the target app
if (sdk.context.location?.type === 'open_miniapp') {
  console.log('Referred by:', sdk.context.location.referrerDomain)
}
```

## Navigation Actions

### openUrl()

Open an external URL.

```typescript
// As string
await sdk.actions.openUrl('https://example.com')

// As object
await sdk.actions.openUrl({ url: 'https://example.com' })
```

## Token Actions

### swapToken()

Open the swap interface with pre-filled tokens.

```typescript
const result = await sdk.actions.swapToken({
  sellToken: 'eip155:8453/erc20:0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913', // CAIP-19 ID
  buyToken: 'eip155:10/native',  // ETH on Optimism
  sellAmount: '1000000'           // Amount in smallest unit (6 decimals for USDC)
})

if (result.success) {
  console.log('Transactions:', result.swap.transactions)  // Array of tx hashes
} else {
  console.log('Failed:', result.reason)  // 'rejected_by_user' | 'swap_failed'
}
```

### sendToken()

Open the send interface with pre-filled details.

```typescript
const result = await sdk.actions.sendToken({
  token: 'eip155:8453/erc20:0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913',
  amount: '1000000',
  recipientFid: 3,              // OR
  recipientAddress: '0x...'     // Recipient address
})

if (result.success) {
  console.log('Transaction:', result.send.transaction)
} else {
  console.log('Failed:', result.reason)  // 'rejected_by_user' | 'send_failed'
}
```

### viewToken()

Display token information.

```typescript
await sdk.actions.viewToken({
  token: 'eip155:8453/erc20:0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913'
})
```

## Media Actions

### requestCameraAndMicrophoneAccess()

Request camera and microphone permissions (iOS/Android only).

```typescript
try {
  await sdk.actions.requestCameraAndMicrophoneAccess()
  // Permissions granted - can now use getUserMedia
  const stream = await navigator.mediaDevices.getUserMedia({
    video: true,
    audio: true
  })
} catch (error) {
  // User denied or feature not supported
}
```

**Platform Support:**
- iOS: Full support with stored preferences
- Android: Supported (permissions may vary)
- Web: Not supported

## Experimental Actions

### signManifest() (Experimental)

Sign a domain manifest for verification.

```typescript
const result = await sdk.experimental.signManifest({
  domain: 'example.com'
})

// result.header - Header component
// result.payload - Payload with domain
// result.signature - Cryptographic signature
```

**Errors:**
- `RejectedByUser` - User declined
- `InvalidDomain` - Invalid domain format
- `GenericError` - Host restrictions or other failures

## Quick Auth

### getToken()

Get a Quick Auth session token.

```typescript
const { token } = await sdk.quickAuth.getToken()

// Token is cached and reused until expiration
// Use force: true to get a fresh token
const { token: fresh } = await sdk.quickAuth.getToken({ force: true })
```

### fetch()

Make authenticated requests with automatic token handling.

```typescript
const res = await sdk.quickAuth.fetch('https://api.example.com/me')
const user = await res.json()

// Equivalent to:
// const { token } = await sdk.quickAuth.getToken()
// fetch(url, { headers: { Authorization: `Bearer ${token}` } })
```

### token (property)

Access the current token synchronously (if available).

```typescript
// May be undefined if not yet acquired
const currentToken = sdk.quickAuth.token
```

## Return Types Reference

### ComposeCastResult

```typescript
type ComposeCastResult = {
  cast: {
    hash: string
    channelKey?: string
  } | null  // null if user cancelled
}
```

### SwapTokenResult

```typescript
type SwapTokenResult =
  | { success: true; swap: { transactions: `0x${string}`[] } }
  | { success: false; reason: 'rejected_by_user' | 'swap_failed'; error?: { error: string; message?: string } }
```

### SendTokenResult

```typescript
type SendTokenResult =
  | { success: true; send: { transaction: `0x${string}` } }
  | { success: false; reason: 'rejected_by_user' | 'send_failed'; error?: { error: string; message?: string } }
```

### SignInResult

```typescript
type SignInResult = {
  signature: string
  message: string
}
```

## CAIP-19 Token Format

Token identifiers use [CAIP-19](https://github.com/ChainAgnostic/CAIPs/blob/main/CAIPs/caip-19.md) format:

```
{chain_namespace}:{chain_id}/{asset_namespace}:{asset_address}
```

Examples:
- USDC on Base: `eip155:8453/erc20:0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`
- ETH on Optimism: `eip155:10/native`
- ETH on Ethereum: `eip155:1/native`
