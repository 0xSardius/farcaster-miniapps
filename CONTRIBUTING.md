# Contributing to Farcaster Mini Apps Skill

Thanks for your interest in contributing! This skill helps developers build Farcaster Mini Apps with Claude Code.

## How to Contribute

### Reporting Issues

- Check existing issues first
- Include SDK version and specific error messages
- Provide minimal reproduction steps

### Improving Documentation

The main areas where contributions are welcome:

1. **New SDK Features** - When new actions or capabilities are added
2. **Framework Examples** - Next.js, Remix, Astro, etc.
3. **Troubleshooting** - New common issues and solutions
4. **Integration Patterns** - Neynar, databases, third-party services

### File Structure

```
skills/farcaster-miniapps/
├── SKILL.md                      # Main skill file (keep concise)
└── references/
    ├── sdk-actions.md            # All SDK actions
    ├── authentication.md         # Auth patterns
    ├── wallets.md               # Wallet integration
    └── troubleshooting.md        # Common issues
```

### Guidelines

#### SKILL.md (Main File)

- Keep it concise and scannable
- Include the most common patterns
- Use tables for quick reference
- Link to reference files for details

#### Reference Files

- Be comprehensive
- Include working code examples
- Document edge cases and gotchas
- Keep examples up to date with SDK versions

#### Code Examples

- Use TypeScript
- Include `as const` for ABIs
- Show both success and error handling
- Mark experimental features clearly

### Style Guide

- Use fenced code blocks with language identifiers
- Keep line lengths reasonable (< 100 chars)
- Use consistent heading hierarchy
- Include type annotations in examples

### Testing Changes

1. Add the skill to your local Claude Code installation
2. Test with common prompts like:
   - "Create a Farcaster Mini App"
   - "Add authentication to my mini app"
   - "Set up wallet connection"
   - "Why is my mini app showing infinite loading?"

### Keeping Up to Date

The Farcaster Mini App SDK evolves quickly. Key resources:

- [SDK Changelog](https://miniapps.farcaster.xyz/docs/sdk/changelog)
- [GitHub Releases](https://github.com/farcasterxyz/miniapps/releases)
- [llms-full.txt](https://miniapps.farcaster.xyz/llms-full.txt) - Latest docs

### Pull Request Process

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with Claude Code
5. Submit PR with description of changes

## Questions?

- Open an issue for discussion
- Reach out to Farcaster team (@pirosb3, @linda, @deodad) on Farcaster

## License

By contributing, you agree that your contributions will be licensed under MIT.
