# SEO360: Visual API Workbench & Zero-Hallucination MCP Server for DataForSEO

An open-source toolkit for working with DataForSEO APIs without writing boilerplate scripts or raw cURL commands—combining an interactive **[Chrome Extension](./chrome-extension)** for visual API testing and data export with a local **[MCP Server](./mcp)** (`seo360-mcp`) for controlled, zero-hallucination AI workflows.

---

## How It Works: Two-Part Workflow

1. **Configure & Export Visually ([Chrome Extension](./chrome-extension))**: Build and test DataForSEO Live endpoints in a visual form interface, inspect responses via data tables or collapsible tree views, export/copy datasets as CSV/JSON, and save verified JSON preset packs.
2. **Execute Safely via AI ([MCP Server](./mcp))**: Export presets from the extension and import them directly into `seo360-mcp` across your AI clients (Claude Desktop, Cursor, Cherry Studio, Windsurf, Cline). AI agents never guess endpoints or schemas—every paid API call executes from your pre-validated presets with explicit confirmation and exact USD spend tracking.

---

## Quick MCP Setup

Add `seo360-mcp` to Cline, Claude Desktop, Cursor, or any MCP-compatible client:

```json
{
  "mcpServers": {
    "seo360": {
      "command": "npx",
      "args": ["-y", "seo360-mcp"],
      "env": {
        "DATAFORSEO_LOGIN": "your_dataforseo_login",
        "DATAFORSEO_PASSWORD": "your_dataforseo_api_password"
      }
    }
  }
}
```

For full tool reference and workflow examples, see [`mcp/README.md`](./mcp/README.md).

---

## Repository Structure

- [`/chrome-extension`](./chrome-extension) — **SEO360 Chrome Extension**: Interactive visual console for DataForSEO APIs featuring dynamic parameter builders, data table & expandable tree inspectors, 1-click CSV/JSON export & copy, code snippet generation, and preset management. See [`chrome-extension/README.md`](./chrome-extension/README.md) for installation and full guide.
- [`/mcp`](./mcp) — **SEO360 MCP Server** (`seo360-mcp`): Local Model Context Protocol server enabling AI agents to run verified DataForSEO preset packs with zero parameter hallucinations and strict spend protection. See [`mcp/README.md`](./mcp/README.md) for setup and documentation.
- [`/dataforseo`](./dataforseo) — **Endpoint & Schema Definitions**: Data-driven endpoint and parameter configurations powering the toolkit.
- [`index.html`](./index.html) — **Project Landing Page**: Web overview and quick links.

---

## Why Use SEO360?

- **Visual Playground & 1-Click Data Export**: Configure complex API requests through visual forms or an indented JSON editor, inspect nested payloads in data tables or tree views, and download or copy structured records as clean CSV or JSON.
- **Zero-Hallucination MCP Execution**: Unlike generic MCP servers that guess API paths and waste credits, `seo360-mcp` imports your exported extension presets to execute exact, hallucination-free API requests.
- **Pay Wholesale Per Request**: Connect directly to DataForSEO at raw pay-as-you-go rates (fractions of a cent per query) instead of paying expensive monthly SaaS markups.
- **Bring Your Own Key (BYOK) & Local-First Privacy**: Your API credentials and request data remain strictly on your local machine—requests go straight to official DataForSEO endpoints with zero middleman servers.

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

*Disclaimer: SEO360 is an independent open-source project and is not affiliated with, endorsed by, or sponsored by DataForSEO or Google LLC.*