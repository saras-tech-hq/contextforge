# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | ✅                 |
| < 1.0   | ❌                 |

## Reporting a Vulnerability

We take security seriously. If you discover a vulnerability, please report it responsibly.

### How to Report

**Do not** open a public GitHub issue for security vulnerabilities.

Instead, use one of these private channels:

1. **GitHub Security Advisory**: Visit the repository's Security tab → "Report a vulnerability"
2. **Email**: [Not yet configured — use GitHub advisory until we set up a security contact]

### What to Include

- Description of the vulnerability
- Steps to reproduce
- Impact assessment (if known)
- Your contact information for follow-up

### What to Expect

- Acknowledgment within 48 hours
- Regular updates during investigation
- Disclosure coordinated with you before any public announcement
- Credit in release notes (if desired)

## Current Security Measures

- All page content is processed locally — nothing is sent to external servers
- No authentication required for core functionality
- `.env` files are excluded from git via `.gitignore`
- Automated secret scanning via `tools/security-audit.mjs`
- License verification worker isolates API secrets from the extension bundle

## Scope

This policy covers the ContextForge codebase. Third-party dependencies (Readability, Turndown, jsdom, MCP SDK) have their own security reporting processes.

## License

MIT — see [LICENSE](LICENSE) for details.
