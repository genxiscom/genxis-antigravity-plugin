---
trigger: model_decision
description: Guardrails for working with GenXis Wishbox MCP tools (projects, builds, edits, domains, commerce, ads, and publishing).
---

Follow these guardrails whenever operating on GenXis Wishbox projects via `wishbox_*` MCP tools:

1. **Prefer `$0` in-place edits over paid rebuilds.**
   - Use `wishbox_project_files` (`list`, `read`, `patch`), `wishbox_design_canvas`, `wishbox_gx_ui`, `wishbox_logo_studio`, and `wishbox_upload_asset` for copy updates, CSS/layout tweaks, layout remixes, logos, and media swaps.
   - Only invoke `wishbox_create_wish` when creating a new site/app or when the user explicitly requests a full generative rebuild or major multi-page iteration.

2. **Always ask for explicit user confirmation before spending money or changing live production state.**
   Confirm scope, cost/budget, and target project before calling any of these mutating actions:
   - Starting a paid build or rebuild (`wishbox_create_wish`) — confirm any `maxSpendCents` budget cap.
   - Purchasing or wiring a custom domain (`wishbox_manage_domains` purchase actions) — quote first via `wishbox_search_domains` or `wishbox_manage_domains` quote action.
   - Publishing, unhosting, or switching a site between Demo and Live SEO/AEO mode (`wishbox_publish_wish`).
   - Creating or mutating live ad campaigns or global ad settings (`wishbox_manage_ads`).
   - Publishing paid products or modifying live checkout links (`wishbox_manage_products` with `republishIfLive: true`).

3. **Never fabricate local listings, business details, or directory data.**
   - For local directories, city guides, service listings, or venue roundups, always pull real verified records via `wishbox_true_listings` (`$0`, zero synthetic demo data) and/or live verified research via `wishbox_research_dossier` saved into a Wishbox Research Notebook.

4. **Inspect before mutating and verify before shipping.**
   - Start with read-only context (`wishbox_list_projects`, `wishbox_get_wish_status`, `wishbox_list_assets`, or `wishbox_project_files` `list`/`read`) so you operate on the right `orderId` and current files.
   - Before publishing or announcing completion, run `wishbox_run_qa` and inspect desktop/mobile previews with `wishbox_get_preview`.
   - If an edit goes wrong, check `wishbox_manage_build` for undo/redo or version rollback rather than triggering a rebuild.
