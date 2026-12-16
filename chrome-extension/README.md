# SEO360 Chrome Extension: Free No-Code DataForSEO API Workbench

A free, no-code visual workbench for **DataForSEO v3 APIs**. Test any DataForSEO v3 endpoint, configure parameters via visual forms, inspect raw DataForSEO JSON responses in data tables or collapsible JSON trees, and export verified JSON preset packs for [`seo360-mcp`](../mcp)—all without writing a single line of code.

---

## Preview

| Parameter Form (No Code) | Data Table & JSON Tree |
| :---: | :---: |
| ![Form Interface](../images/01.png) | ![Result Table](../images/02.png) |

---

## Why Use SEO360 Extension?

- **100% No-Code Request Builder**: Test any DataForSEO v3 endpoint and build complex API requests by filling out intuitive visual forms instead of writing curl commands or Python scripts.
- **Pay Wholesale Per Request**: Pay only official pay-as-you-go provider rates (fractions of a cent per search) rather than expensive monthly SaaS subscriptions.
- **Direct & Local-First Privacy**: Your API credentials stay strictly in your browser's local storage. All requests go directly from your machine to official DataForSEO v3 endpoints with zero middleman servers.
- **Inspect & Export**: View raw DataForSEO JSON responses in a collapsible tree or data tables, and export or copy the data as CSV or JSON.
- **Zero-Hallucination MCP Bridge**: Export single-endpoint or multi-endpoint JSON preset packs (`[{"note", "api", "payload"}]`) to run safely inside [`seo360-mcp`](../mcp) without letting AI models guess API paths or waste credits.

---

## 🔒 Test Safely with Free $1 Credit

- **Zero Risk & Zero Cost**: Every new [DataForSEO account](https://try.dataforseo.com/seo360) comes with **$1 in free testing credit**—no credit card required to try it out.
- **Local Storage Only**: Your Login and API Password/Token remain inside your local browser environment.
- **Full Key Control**: If you use the extension solely to test your complimentary $1 credit, you can reset your API password in your official DataForSEO dashboard afterward before moving to production workflows.

---

## Quick Setup

### Option 1: Install from Chrome Web Store (Recommended)
1. Install **SEO360** from the [Chrome Web Store](https://chromewebstore.google.com/detail/seo360-dataforseo-free-no/mpphhakiifalmlkphalklimjfkhkpbmp) and pin it to your browser toolbar.
2. Open the extension and paste your DataForSEO **Login** and **API Password/Token** into the credentials window.
3. Select a DataForSEO v3 endpoint (or enter any v3 API path), adjust your target keyword/location parameters, and click **Send Request**.

### Option 2: Load Unpacked from Source (For Code Audit & Local Dev)
1. Clone or download this repository (`https://github.com/aqrlouhanjoauhan/seo360.git`).
2. Open `chrome://extensions/` in Chrome and enable **Developer mode** in the top right corner.
3. Click **Load unpacked** and select this `/chrome-extension` directory.

---

## Presets & Team Collaboration

- **Save Presets**: Save frequently used query configurations with custom notes directly in the extension.
- **Import & Export**: Export presets as portable `.json` files to share with teammates, back up workflows, or load directly into [`seo360-mcp`](../mcp) for controlled AI execution.

---

## Feedback & Issues

Have an endpoint request or found a bug? Feel free to open a [GitHub Issue](https://github.com/aqrlouhanjoauhan/seo360/issues) or return to the [main repository overview](../README.md).

---

*Disclaimer: SEO360 is an independent open-source project and is not affiliated, endorsed by, or sponsored by DataForSEO or Google LLC.*