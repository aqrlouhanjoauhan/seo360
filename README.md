# SEO360: No-Code Workbench & Zero-Hallucination MCP Server for DataForSEO

A free, open-source toolkit for working with DataForSEO APIs without writing code—combining a visual **[Chrome Extension](./chrome-extension)** for no-code API testing with a local **[MCP Server](./mcp)** (`seo360-mcp`) for controlled, zero-hallucination AI workflows.

---

## How It Works: Two-Part Workflow

1. **Configure Visually ([Chrome Extension](./chrome-extension))**: Build and test DataForSEO endpoints in a no-code form interface, inspect structured results, and export verified JSON preset packs.
2. **Execute Safely via AI ([MCP Server](./mcp))**: Import your verified presets into AI clients (Claude Desktop, Cursor, Cherry Studio, Windsurf, Cline). The AI never guesses endpoints or parameters—every paid API call requires explicit confirmation and tracks exact USD spend.

---

## Repository Structure

- [`/chrome-extension`](./chrome-extension) — **SEO360 Chrome Extension**: Visual DataForSEO API workbench for no-code request building, collapsible JSON/table inspection, code snippet generation, and preset management. See [`chrome-extension/README.md`](./chrome-extension/README.md) for installation and full guide.
- [`/mcp`](./mcp) — **SEO360 MCP Server** (`seo360-mcp`): Local Model Context Protocol server enabling AI agents to run verified DataForSEO preset packs with strict spend protection. See [`mcp/README.md`](./mcp/README.md) for setup and documentation.
- [`/dataforseo`](./dataforseo) — **Endpoint & Schema Definitions**: Data-driven endpoint and parameter configurations powering the toolkit.
- [`index.html`](./index.html) — **Project Landing Page**: Web overview and quick links.

---

## Why Use SEO360?

- **100% No-Code Workflow**: Configure complex API requests through visual forms or natural language AI prompts without writing boilerplate scripts.
- **Zero-Hallucination AI Execution**: Unlike generic MCP servers that guess API paths and waste credits, `seo360-mcp` only runs verified presets exported from the extension.
- **Pay Wholesale Per Request**: Connect directly to DataForSEO at raw pay-as-you-go rates (fractions of a cent per query) instead of paying expensive monthly SaaS markups.
- **Local-First Privacy**: Your API credentials stay strictly on your local machine—requests go straight to official DataForSEO endpoints with zero middleman servers.

---

## 🔒 Test Safely with Free $1 Credit

- **Zero Risk & Zero Cost**: Every new [DataForSEO account](https://try.dataforseo.com/seo360) includes **$1 in free testing credit**—no credit card required to get started.
- **Local Storage Only**: Credentials are stored exclusively in your browser or local environment configuration.
- **Full Key Control**: You can reset or revoke your API password/key anytime directly inside your DataForSEO dashboard.

---

## Quick Links

- **Chrome Web Store**: [Install SEO360 Extension](https://chromewebstore.google.com/detail/seo360-dataforseo-free-no/mpphhakiifalmlkphalklimjfkhkpbmp)
- **npm Package**: [`seo360-mcp`](https://www.npmjs.com/package/seo360-mcp)
- **Extension Guide**: [`chrome-extension/README.md`](./chrome-extension/README.md)
- **MCP Server Guide**: [`mcp/README.md`](./mcp/README.md)

---

## Feedback & Issues

Have an endpoint request or found a bug? Open an issue on [GitHub Issues](https://github.com/aqrlouhanjoauhan/seo360/issues).

---

*Disclaimer: SEO360 is an independent open-source project and is not affiliated with, endorsed by, or sponsored by DataForSEO or Google LLC.*