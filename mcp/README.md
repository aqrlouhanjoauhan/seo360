# SEO360 MCP Server: Zero-Hallucination & Spend-Protected DataForSEO Client

Import or paste SEO360 JSON preset packs—or supply an exact DataForSEO v3 endpoint with concrete parameters—then let AI edit parameter values, check your DataForSEO account balance, and execute live API requests with explicit confirmation and real-time USD cost tracking.

---

## Components

1. **SEO360 Chrome Extension (No-Code Preset Exporter)**: A visual [Chrome extension](https://github.com/aqrlouhanjoauhan/seo360/tree/main/chrome-extension) for selecting DataForSEO v3 endpoints, configuring parameters without code, inspecting responses, and exporting single or multi-endpoint JSON preset packs (`[{"note", "api", "payload"}]`).
2. **SEO360 MCP Server (Controlled AI Execution)**: A local Model Context Protocol server for AI clients (Claude Desktop, Cursor, Cherry Studio, Windsurf, Cline). It strictly accepts user-imported/pasted preset packs or tasks where the user explicitly provides both an exact DataForSEO v3 endpoint and concrete parameters—preventing AI models from guessing API paths, fabricating parameters, or wasting credits.

---

## Features

* **Zero-Hallucination Input Gate**: Requires importing/pasting a valid SEO360 JSON preset pack or explicitly providing an exact DataForSEO v3 endpoint and concrete parameters—the AI cannot fabricate tasks or infer missing endpoints on its own.
* **Explicit Execution Confirmation**: Never sends a live paid API request unless `user_agreed` is explicitly confirmed by the user.
* **Account Balance & Spend Tracking**: Check real-time DataForSEO account balance via the free `v3/appendix/user_data` endpoint, and log per-request and cumulative USD costs in memory.
* **Task & Parameter Editing**: Update parameter values, delete specific parameter keys, remove individual tasks, or clear all loaded tasks in memory at $0 cost.

---

## Quick Start

### 1. Get Free $1 Testing Credit
Don't have an account yet? Sign up for a [DataForSEO account](https://try.dataforseo.com/seo360) to get **$1 in free testing credit** (no credit card required).

### 2. Configure Your MCP Client
Add the following configuration to your MCP client (Claude Desktop, Cursor, Cherry Studio, Windsurf, Cline):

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

> **Local-First Security**: Your `DATAFORSEO_LOGIN` and `DATAFORSEO_PASSWORD` remain strictly in your local environment variables. All API calls go directly from your machine to official DataForSEO v3 endpoints with zero middleman servers.

---

## Available Tools

1. `import_seo360_preset` — Import from file or paste a single/compound SEO360 JSON preset pack (`[{"note", "api", "payload"}]`).
2. `create_user_task` — Register a task only when the user explicitly provides both an exact DataForSEO v3 endpoint and concrete parameter key-values.
3. `update_seo360_preset` — Update or add parameter values on a loaded task in memory ($0 cost).
4. `delete_seo360_preset` — Delete specific parameter keys from a task, delete a single task, or clear all loaded tasks.
5. `list_seo360_presets` — List all currently loaded tasks and their parameter values.
6. `execute_seo360_preset` — Execute a specific loaded task against the live DataForSEO v3 API after explicit user agreement, logging request count and USD cost.
7. `get_usage_and_cost` — View session request count, success/failure count, cumulative USD cost, and recent request history.
8. `get_account_balance` — Query your live DataForSEO account balance, total deposited, and total spent via the free `v3/appendix/user_data` endpoint.
9. `lookup_seo360_param` — Return the SEO360 Chrome Extension link and direct endpoint/parameter questions to DataForSEO Official AI.

---

## Workflow

1. **Provide Input**: Either export a JSON preset pack from the [SEO360 Chrome Extension](https://github.com/aqrlouhanjoauhan/seo360/tree/main/chrome-extension) (import file or paste JSON) or explicitly specify an exact DataForSEO v3 endpoint and concrete parameters.
2. **Adjust Parameters**: Ask the AI to update or remove parameter values on the loaded task in memory without spending credits.
3. **Confirm & Execute**: Review the final parameters, confirm execution (`user_agreed`), and inspect the returned data along with request cost and remaining account balance.

---

## Links

* **Main Repository**: [SEO360 GitHub Overview](https://github.com/aqrlouhanjoauhan/seo360)
* **Chrome Extension**: [Chrome Web Store](https://chromewebstore.google.com/detail/seo360-dataforseo-free-no/mpphhakiifalmlkphalklimjfkhkpbmp) | [Extension Guide](https://github.com/aqrlouhanjoauhan/seo360/tree/main/chrome-extension)
* **npm Package**: [`seo360-mcp`](https://www.npmjs.com/package/seo360-mcp)
* **Official DataForSEO AI**: [https://chat.dataforseo.com/](https://chat.dataforseo.com/)
