# SEO360 MCP Server: Zero-Hallucination & Spend-Protected DataForSEO Client

A zero-hallucination, preset-driven, human-in-the-loop DataForSEO v3 MCP server—preventing AI from guessing endpoints or wasting credits while keeping you in full control before every paid call.

---

## Components

1. **SEO360 Chrome Extension (No-Code Preset Exporter)**: A visual [Chrome extension](https://github.com/aqrlouhanjoauhan/seo360/tree/main/chrome-extension) for selecting DataForSEO v3 endpoints, configuring parameters without code, inspecting responses, and exporting single or multi-endpoint JSON preset packs (`[{"note", "api", "payload"}]`).
2. **SEO360 MCP Server (Controlled AI Execution)**: A local Model Context Protocol server for Claude Desktop, Cursor, Cherry Studio, Windsurf, Cline, and other MCP clients. You can either import/paste SEO360 JSON preset packs or explicitly tell the AI an exact DataForSEO v3 endpoint and concrete parameters—and either way, you can ask the AI to edit parameter values before execution. This prevents AI models from guessing API paths, fabricating parameters, or wasting credits.

---

## Features

* **Zero-Hallucination Input Gate**: Accepts either a valid SEO360 JSON preset pack (imported or pasted) or an exact DataForSEO v3 endpoint with concrete parameters explicitly provided by you—the AI cannot fabricate endpoints or guess parameters on its own.
* **Flexible Parameter Editing**: Regardless of which input method you use, you can ask the AI to update, add, or delete parameter values before running the request.
* **Explicit Execution Confirmation**: Never sends a live paid API request unless `user_agreed` is explicitly confirmed by the user.
* **Account Balance & Spend Tracking**: Check real-time DataForSEO account balance via the free `v3/appendix/user_data` endpoint, and track per-request and cumulative USD costs during your session.

---

## Quick Start

### 1. Get Free $1 Testing Credit
Don't have an account yet? Sign up for a [DataForSEO account](https://try.dataforseo.com/seo360) to get **$1 in free testing credit** (no credit card required).

### 2. Configure Your MCP Client
Add the following configuration to your MCP client (such as Claude Desktop, Cursor, Cherry Studio, Windsurf, Cline, or other MCP-compatible tools):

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
3. `update_seo360_preset` — Let AI update or add parameter values on a loaded task.
4. `delete_seo360_preset` — Delete specific parameter keys from a task, delete a single task, or clear all loaded tasks.
5. `list_seo360_presets` — List all currently loaded tasks and their parameter values.
6. `execute_seo360_preset` — Execute a specific loaded task against the live DataForSEO v3 API after explicit user agreement, logging request count and USD cost.
7. `get_usage_and_cost` — View session request count, success/failure count, cumulative USD cost, and recent request history.
8. `get_account_balance` — Query your live DataForSEO account balance, total deposited, and total spent via the free `v3/appendix/user_data` endpoint.
9. `lookup_seo360_param` — When requirements are unclear, recommends the SEO360 Chrome Extension for visual preset setup or directs users to DataForSEO Official AI to understand endpoints and parameters.

---

## Workflow

1. **Provide Input**: Either export a JSON preset pack from the [SEO360 Chrome Extension](https://github.com/aqrlouhanjoauhan/seo360/tree/main/chrome-extension) (import file or paste JSON) or explicitly specify an exact DataForSEO v3 endpoint and concrete parameters.
2. **Adjust Parameters**: Whichever way the task was loaded, ask the AI to update, add, or remove parameter values before execution.
3. **Confirm & Execute**: Review the final parameters, confirm execution (`user_agreed`), and inspect the returned data along with request cost and remaining account balance.

---

## Links

* **Main Repository**: [SEO360 GitHub Overview](https://github.com/aqrlouhanjoauhan/seo360)
* **Chrome Extension**: [Chrome Web Store](https://chromewebstore.google.com/detail/seo360-dataforseo-free-no/mpphhakiifalmlkphalklimjfkhkpbmp) | [Extension Guide](https://github.com/aqrlouhanjoauhan/seo360/tree/main/chrome-extension)
* **npm Package**: [`seo360-mcp`](https://www.npmjs.com/package/seo360-mcp)
* **Official DataForSEO AI**: [https://chat.dataforseo.com/](https://chat.dataforseo.com/)