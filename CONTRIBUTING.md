# Contributing to ContextForge

Thank you for your interest in ContextForge! We welcome contributions of all kinds.

## Getting Started

1. **Fork** the repository and clone it locally.
2. Create a branch: `git checkout -b feat/your-feature-name`
3. Make your changes and commit with clear messages.
4. Push and open a Pull Request.

## Development Setup

Requires Node.js 22.12+.

```bash
npm ci
npm run build
npm test
```

### Running the Extension Locally

1. Open `chrome://extensions` (or `edge://extensions`)
2. Enable Developer mode
3. Load unpacked → select `chrome-extension/`

### Running the MCP Server Locally

```bash
npm run build:shared
npm run build:mcp
```

Register in Cursor (`.cursor/mcp.json`) or Claude Desktop (`claude_desktop_config.json`).

## Code Style

- Vanilla JavaScript for the extension (small bundle target)
- TypeScript for the MCP server and shared packages
- Follow existing patterns; no strict linter configured yet
- Keep PRs focused — one feature or fix per PR

## Testing

```bash
npm test            # Unit + integration tests (vitest)
npm run test:e2e    # Playwright browser tests
```

All new features should include tests.

## Reporting Issues

Use the GitHub issue templates:
- **Bug report** — for unexpected behavior
- **Extraction issue** — for Readability/Turndown problems
- **Feature request** — for new capabilities

## License

By contributing, you agree that your contributions are licensed under the MIT License.
