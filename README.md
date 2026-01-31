# Farcaster Mini Apps Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Mini App SDK](https://img.shields.io/badge/SDK-0.0.61+-purple)](https://www.npmjs.com/package/@farcaster/miniapp-sdk)

Claude Code skill for building Farcaster Mini Apps (formerly Frames v2) - web applications that run inside Farcaster clients with native authentication, notifications, and wallet integration.

**SDK Version:** 0.0.61+ | [Official Docs](https://miniapps.farcaster.xyz)

## Installation

### Via npx (Recommended)

```bash
npx add-skill your-username/farcaster-miniapps
```

### Via Claude Code Plugin

```bash
/plugin marketplace add your-username/farcaster-miniapps
/plugin install farcaster-miniapps@your-username/farcaster-miniapps
```

## What This Skill Covers

### Core Concepts
- Manifest configuration (`/.well-known/farcaster.json`)
- Embed meta tags for social sharing (`fc:miniapp`)
- Manifest vs Embed differences and when to use each

### Authentication
- **Quick Auth** - JWT-based authentication (recommended)
- **Sign In with Farcaster** - Direct SIWF integration
- Backend token verification

### SDK Actions
- Lifecycle: `ready()`, `close()`, `addMiniApp()`
- Social: `composeCast()`, `viewProfile()`, `viewCast()`, `openMiniApp()`
- Token: `swapToken()`, `sendToken()`, `viewToken()`
- Navigation: `openUrl()`
- Media: `requestCameraAndMicrophoneAccess()`

### Wallet Integration
- **Ethereum/EVM** via Wagmi connector
- **Solana** via Wallet Standard
- Batch transactions (EIP-5792)

### Notifications
- Webhook setup and handling
- Sending notifications to users
- Event handling (added, removed, enabled, disabled)

### Context & Capabilities
- User context and location types
- Safe area insets for mobile
- Capability and chain detection
- Haptic feedback

### Troubleshooting
- Common issues and solutions
- Debugging tools
- Testing strategies

## When to Use This Skill

This skill triggers when working with:
- `@farcaster/miniapp-sdk` imports
- `farcaster.json` manifest files
- `fc:miniapp` or `fc:frame` meta tags
- Farcaster authentication flows
- Mini app development for Farcaster clients

## Key Patterns Encoded

### Critical: Always Call ready()

```typescript
import { sdk } from '@farcaster/miniapp-sdk'

// After your app is ready to display
await sdk.actions.ready()  // Required or users see infinite loading!
```

### Quick Auth for Simple Authentication

```typescript
// Frontend: make authenticated request
const res = await sdk.quickAuth.fetch('https://api.example.com/me')

// Backend: verify token
const payload = await client.verifyJwt({ token, domain: 'your-domain.com' })
const userFid = payload.sub
```

### Manifest + Embed = Complete Mini App

You need **both**:
- **Manifest** at `/.well-known/farcaster.json` for app identity
- **Embed** meta tags on shareable pages for social discovery

## Common Mistakes Prevented

| Mistake | This Skill Teaches |
|---------|-------------------|
| Infinite loading screen | Always call `ready()` |
| `addMiniApp()` fails locally | Only works on production domain |
| Using `fc:frame` for new apps | Use `fc:miniapp` instead |
| Mixing Frames v1 syntax | Mini Apps have different API |
| Missing manifest fields | All required fields documented |
| Not handling auth addresses | `acceptAuthAddress: true` for best UX |

## File Structure

```
skills/farcaster-miniapps/
├── SKILL.md                      # Main skill file
└── references/
    ├── sdk-actions.md            # Complete SDK actions reference
    └── troubleshooting.md        # Common issues and solutions
```

## Related Resources

- [Official Documentation](https://miniapps.farcaster.xyz)
- [Mini App SDK](https://github.com/farcasterxyz/miniapps)
- [Example App](https://github.com/farcasterxyz/frames-v2-demo)
- [llms-full.txt](https://miniapps.farcaster.xyz/llms-full.txt) - Full docs for LLMs

## Contributing

PRs welcome! Focus areas:
- New SDK action documentation
- Additional troubleshooting scenarios
- Integration patterns (Neynar, etc.)
- Framework-specific examples (Next.js, Remix, etc.)

## License

MIT
