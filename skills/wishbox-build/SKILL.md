---
name: wishbox-build
description: >-
  Discover high-demand opportunities, migrate existing sites, collect verified
  local data and live research notebooks, extract visual Design DNA, launch a
  GenXis Wishbox build, run Chromium QA, and publish live. Use when creating,
  migrating, researching, or launching a website, directory, or web app on GenXis.
---

# GenXis Wishbox — Research, Build & Launch Workflow

Use this workflow to take a GenXis Wishbox project from idea (or migration URL) to a GAVEL-verified, QA-checked, published website or web app.

## 1. Discovery or Migration Intake

- **Find validated ideas**: Call `wishbox_list_trending` (optionally filtering `goal`: `sellable_asset`, `recurring_revenue`, or `both`) to surface high-demand opportunities.
- **Migrate an existing site**: If the user shares an existing Shopify, WordPress/WooCommerce, Wix/Squarespace, Webflow/Framer, Gumroad, RSS/Atom feed, portfolio, or Airtable/Notion URL, call `wishbox_migration_cookbook` with `sourceUrl`, `platform`, and `targetGoal` to extract a migration plan before building.
- **Check existing projects**: Call `wishbox_list_projects` to avoid duplicating an existing project or to find the `parentOrderId` for an iteration.

## 2. Collect Real Verified Data & Research Notebooks

Never invent placeholder business listings, prices, or facts. Assemble grounded context in a Wishbox Research Notebook first:

1. Check existing notebooks with `wishbox_list_notebooks` (and read details via `wishbox_get_notebook`), or create a fresh one with `wishbox_create_notebook`.
2. **Local directories, city guides, and event hubs**: Run `wishbox_true_listings` (`$0`, real verified businesses, addresses, phones, websites, opening hours, GPS coordinates, and optional `includeEvents: true`) and save the curated results into the notebook via `wishbox_add_notebook_source`.
3. **Market, niche, or editorial research**: Run `wishbox_research_dossier` with `topic`, optional `seedUrls`, and `saveToNotebookId` to populate verified live sources and a Roundtable summary directly into the notebook.
4. **Visual Design DNA**: Call `wishbox_scan_design_inspiration` with a reference `url` (or `topic`) to extract color swatches, surface polarity, typography pairings, and section rhythm — without copying demo copy.

## 3. Confirm Scope & Launch Build

Before calling `wishbox_create_wish`:
- Summarize the planned build prompt, attached `notebookIds`, any `designInspirationUrl`, whether it is a new build or iteration (`parentOrderId`), and any budget limit (`maxSpendCents`).
- **Get explicit user confirmation** before triggering the paid build.

Once confirmed, call `wishbox_create_wish` and monitor progress via `wishbox_get_wish_status` (which reports build stage, live URL, exact metered spend, and project metrics). If a build pauses or needs recovery, inspect lineage or recover with `wishbox_manage_build`. To inspect a completed project's attached research snapshot, use `wishbox_get_project_research`.

## 4. Pre-Launch QA, Preview & Publish

1. Run `wishbox_run_qa` (`orderId`) to execute the sandboxed Chromium audit (JS runtime errors, broken links/images, layout overflow/overlaps, form behavior, and static placeholder/template-leak checks).
2. Inspect desktop and mobile staged renders with `wishbox_get_preview` (`orderId`, `viewports`, `refreshScreenshot: true` when re-checking fixes).
3. Fix any small issues at `$0` using `/wishbox-edit-design` rather than triggering a full rebuild.
4. Confirm with the user whether to publish in **Live** (full SEO/AEO indexation) or **Demo** (`noindex`/`nofollow`) mode, then call `wishbox_publish_wish` (`orderId`, `action`, `isExampleSite`).
