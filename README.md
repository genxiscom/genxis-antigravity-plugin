# GenXis Plugin for Antigravity

Build, edit, QA, host, and monetize GAVEL-verified websites, local directories, interactive web apps, and hosted APIs directly from Google Antigravity using the **GenXis Wishbox MCP** server (`https://genxis.com/api/public/wishbox-mcp`).

## Features

- **31 Live Wishbox MCP Tools** over Streamable HTTP (`genxis_wishbox`), supporting **OAuth 2.1 + PKCE (`S256`) + RFC 7591 Dynamic Client Registration** across Antigravity App, Antigravity CLI, Antigravity IDE, and Remote Agents.
- **3 On-Demand Workflow Skills**:
  - `/wishbox-build` — Opportunity discovery, site migration cookbooks, `$0` verified `wishbox_true_listings`, Research Notebooks, visual Design DNA, builds, Chromium QA, and launch.
  - `/wishbox-edit-design` — `$0` surgical HTML/CSS/JS/JSON file patches, 24 curated Layout Remixes, native `gx-*` UI components, Agency Vector Logo Studio, and in-place media uploads.
  - `/wishbox-monetize-grow` — Custom domain quoting & auto-wired HTTPS, Stripe Connect & zero-fee Direct P2P checkouts (Venmo, Cash App, PayPal.me), Cloudflare R2 deliverables, Account-Level Ads Manager, and Traffic/AEO audits.
- **Read-Only QA Agent (`wishbox-qa-auditor`)** — Pre-launch Chromium QA, desktop/mobile preview inspection, asset slot verification, AEO audit, and commerce readiness checks without modifying files or spending credits.
- **Safety Guardrails (`rules/genxis-wishbox.md`)** — Prioritizes `$0` in-place edits over paid rebuilds, requires explicit confirmation before spending credits/buying domains/publishing, and forbids fabricated local directory data.

## Authentication & Setup

1. Install the plugin in Antigravity App (**Plugins > Marketplace**) or via Antigravity CLI:
   ```bash
   agy plugin install https://github.com/genxiscom/genxis-antigravity-plugin
   ```
2. On first tool use, Antigravity connects to `https://genxis.com/api/public/wishbox-mcp` and prompts you to sign in to your GenXis account via **OAuth 2.1 + PKCE** (Dynamic Client Registration works automatically on both local surfaces and Remote Agents).
3. Pay-as-you-go GenXis accounts have no monthly subscription fee ([genxis.com/pricing](https://genxis.com/pricing)). Many core workflows — including `wishbox_true_listings`, `wishbox_project_files`, `wishbox_design_canvas`, `wishbox_gx_ui`, and `wishbox_logo_studio` — run at `$0` rebuild cost.

## Included Tools (`genxis_wishbox`)

| Category | Tools |
| --- | --- |
| **Discovery & Migration** | `wishbox_list_trending`, `wishbox_migration_cookbook`, `wishbox_true_listings`, `wishbox_scan_design_inspiration` |
| **Research & Notebooks** | `wishbox_research_dossier`, `wishbox_create_notebook`, `wishbox_list_notebooks`, `wishbox_get_notebook`, `wishbox_add_notebook_source`, `wishbox_get_project_research` |
| **Build, QA & Publishing** | `wishbox_create_wish`, `wishbox_list_projects`, `wishbox_get_wish_status`, `wishbox_manage_build`, `wishbox_run_qa`, `wishbox_get_preview`, `wishbox_publish_wish` |
| **Zero-Cost Design & Editing** | `wishbox_project_files`, `wishbox_design_canvas`, `wishbox_gx_ui`, `wishbox_logo_studio`, `wishbox_list_assets`, `wishbox_upload_asset` |
| **Domains, Commerce & Growth** | `wishbox_search_domains`, `wishbox_manage_domains`, `wishbox_commerce_status`, `wishbox_manage_products`, `wishbox_manage_deliverables`, `wishbox_commerce_analytics`, `wishbox_manage_ads`, `wishbox_get_traffic` |

## Example Prompts

- *"Discover high-demand website opportunities and launch a verified Wishbox project"*
- *"List my live Wishbox projects and audit their traffic, AEO score, and QA health"*
- *"Remix my Wishbox site layout, generate an SVG logo, and patch copy at $0 cost"*
- *"Run `@wishbox-qa-auditor` on my latest Wishbox project before publishing"*

## Validation

Validate the plugin manifest and all bundled components with the Antigravity CLI:

```bash
agy plugin validate --strict https://github.com/genxiscom/genxis-antigravity-plugin
```

## Support, Links & License

- Website: [https://genxis.com](https://genxis.com)
- Pricing & FAQ: [https://genxis.com/pricing](https://genxis.com/pricing) · [https://genxis.com/faq](https://genxis.com/faq)
- Support: [support@genxis.com](mailto:support@genxis.com) · [GitHub Issues](https://github.com/genxiscom/genxis-antigravity-plugin/issues)
- License: [MIT](./LICENSE)
