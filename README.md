# SEO360: Visual API Workbench & Zero-Hallucination MCP Server for DataForSEO

An open-source toolkit for working with DataForSEO v3 APIs without writing boilerplate scripts or raw cURL commands—combining an interactive **[Chrome Extension](./chrome-extension)** for visual API testing and data export with a local **[MCP Server](./mcp)** (`seo360-mcp`) for controlled, zero-hallucination AI workflows.

---

## How It Works: Two-Part Workflow

1. **Configure & Export Visually ([Chrome Extension](./chrome-extension))**: Build and test DataForSEO v3 Live endpoints in a visual form interface, inspect responses via data tables or collapsible tree views, export/copy datasets as CSV/JSON, and save verified JSON preset packs.
2. **Execute Safely via AI ([MCP Server](./mcp))**: Import or paste JSON preset packs from the extension into `seo360-mcp`—or explicitly provide an exact DataForSEO v3 endpoint and concrete parameters—across your AI clients (Claude Desktop, Cursor, Cherry Studio, Windsurf, Cline). AI agents never guess endpoints or fabricate parameters—every paid API call executes only after explicit confirmation with real-time USD spend and account balance tracking.

---

## Quick MCP Setup

Add `seo360-mcp` to Claude Desktop, Cursor, Cherry Studio, Windsurf, Cline, or any MCP-compatible client:

```json
{
  "mcpServers": {
    "seo360-mcp": {
      "command": "npx",
      "args": ["-y", "seo360-mcp"],
      "env": {
        "DATAFORSEO_LOGIN": "your_dataforseo_email",
        "DATAFORSEO_PASSWORD": "your_dataforseo_api_password"
      }
    }
  }
}
```

For full tool reference and workflow examples, see [`mcp/README.md`](./mcp/README.md).

---

## Repository Structure

- [`/chrome-extension`](./chrome-extension) — **SEO360 Chrome Extension**: Interactive visual console for DataForSEO v3 APIs featuring dynamic parameter builders, data table & expandable tree inspectors, 1-click CSV/JSON export & copy, code snippet generation, and preset management. See [`chrome-extension/README.md`](./chrome-extension/README.md) for installation and full guide.
- [`/mcp`](./mcp) — **SEO360 MCP Server** (`seo360-mcp`): Local Model Context Protocol server enabling AI agents to run verified DataForSEO preset packs—or user-specified exact v3 endpoints and parameters—with zero parameter hallucinations and strict spend protection. See [`mcp/README.md`](./mcp/README.md) for setup and documentation.
- [`/dataforseo`](./dataforseo) — **Endpoint & Schema Definitions**: Data-driven endpoint and parameter configurations powering the toolkit.
- [`index.html`](./index.html) — **Project Landing Page**: Web overview and quick links.

---

## Why Use SEO360?

- **Visual Playground & 1-Click Data Export**: Configure complex API requests through visual forms or an indented JSON editor, inspect nested payloads in data tables or tree views, and download or copy structured records as clean CSV or JSON.
- **Zero-Hallucination MCP Execution**: Unlike generic MCP servers that guess API paths and waste credits, `seo360-mcp` only runs imported extension presets or explicitly supplied DataForSEO v3 endpoints and parameters, requiring explicit confirmation before spending credits.
- **Pay Wholesale Per Request**: Connect directly to DataForSEO at raw pay-as-you-go rates (fractions of a cent per query) instead of paying expensive monthly SaaS markups.
- **Bring Your Own Key (BYOK) & Local-First Privacy**: Your API credentials and request data remain strictly on your local machine—requests go straight to official DataForSEO v3 endpoints with zero middleman servers.

---

## 🔒 Test Safely with Free $1 Credit

- **Zero Risk & Zero Entry Cost**: Every new [DataForSEO account](https://try.dataforseo.com/seo360) includes **$1 in complimentary trial credit**—no credit card required to get started.
- **Local Storage Only**: Credentials are stored exclusively in your local browser or local environment configuration.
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

*Disclaimer: SEO360 is an independent open-source project and is not affiliated, endorsed by, or sponsored by DataForSEO or Google LLC.*
