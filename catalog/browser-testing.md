# Browser Automation & Testing

**Last Updated:** 2026-12-12

- **[Playwright](https://github.com/microsoft/playwright)** — Cross-browser automation library for testing and web automation. Supports Chromium, Firefox, and WebKit. Works with Claude Code for browser-based workflows. Install: `npm install -g playwright`
- **[Browser MCP](https://registry.modelcontextprotocol.io/)** — Web automation over MCP: navigation, clicking, screenshots, DOM interaction.

- **[agent-desktop](https://github.com/vercel-labs/agent-desktop)** — Computer-use CLI for AI agents: operate macOS/Windows/Linux desktop apps via the OS accessibility tree (refs, no pixel matching). CLI + C library; no model inside. Site: [agent-browser.dev/desktop](https://agent-browser.dev/desktop). Install: `npm install -g agent-desktop` or `brew install agent-desktop`.

- **[Obscura](https://obscura.sh)** — Open-source headless browser for AI agents and web scraping, written in Rust. Runs JavaScript on V8 and renders natively without a Chromium process (screenshots, PDF, screencast); exposes a Chrome DevTools Protocol endpoint for Puppeteer and Playwright, plus a built-in MCP server (`obscura mcp`) for agents like Claude Desktop or Cursor. Optional stealth builds add fingerprint randomization and tracker blocking. Apache-2.0, ~40k★. Repo: [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura). Install: `brew install obscura`.

See also: [Playwright quick commands](../claude-code/quick-commands.md#playwright).
