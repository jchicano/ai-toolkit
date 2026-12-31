# Browser Automation & Testing

**Last Updated:** 2026-12-31

- **[Playwright](https://github.com/microsoft/playwright)** — Cross-browser automation library for testing and web automation. Supports Chromium, Firefox, and WebKit. Works with Claude Code for browser-based workflows. Install: `npm install -g playwright`
- **[Browser MCP](https://registry.modelcontextprotocol.io/)** — Web automation over MCP: navigation, clicking, screenshots, DOM interaction.

- **[agent-desktop](https://github.com/vercel-labs/agent-desktop)** — Computer-use CLI for AI agents: operate macOS/Windows/Linux desktop apps via the OS accessibility tree (refs, no pixel matching). CLI + C library; no model inside. Site: [agent-browser.dev/desktop](https://agent-browser.dev/desktop). Install: `npm install -g agent-desktop` or `brew install agent-desktop`.

- **[Obscura](https://obscura.sh)** — Open-source headless browser for AI agents and web scraping, written in Rust. Runs JavaScript on V8 and renders natively without a Chromium process (screenshots, PDF, screencast); exposes a Chrome DevTools Protocol endpoint for Puppeteer and Playwright, plus a built-in MCP server (`obscura mcp`) for agents like Claude Desktop or Cursor. Optional stealth builds add fingerprint randomization and tracker blocking. Apache-2.0, ~40k★. Repo: [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura). Install: `brew install obscura`.
- **[Scrapling](https://scrapling.readthedocs.io/en/latest/)** — BSD-3-Clause Python web scraping framework, from a single request to a full crawl, with adaptive parsing, fetchers that handle dynamic pages, spiders, a CLI, and an MCP server plus Agent Skill for AI agents. Repo: [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling). Install: `pip install scrapling` (fetchers: `pip install "scrapling[fetchers]"`; everything: `pip install "scrapling[all]"`).
- **[Browser Use](https://browser-use.com/)** — MIT Python library and CLI that lets an AI agent operate websites to fill in forms, collect data and complete tasks, using a hosted or local LLM. The library is free, but the default setup uses Browser Use's paid gateway model and cloud browsers; choose a local browser and your own model to run it locally. Collects anonymized telemetry, which can be disabled with `ANONYMIZED_TELEMETRY=false`. Requires Python 3.11+. Repo: [browser-use/browser-use](https://github.com/browser-use/browser-use). Install: `pip install 'browser-use==1.0.12'`.

See also: [Playwright quick commands](../claude-code/quick-commands.md#playwright).
