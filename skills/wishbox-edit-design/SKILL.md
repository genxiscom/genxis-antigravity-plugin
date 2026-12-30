---
name: wishbox-edit-design
description: >-
  Edit, restyle, remix, and brand an existing GenXis Wishbox project at $0
  rebuild cost using surgical file patches, 24 Layout Remixes, native gx-* UI
  components, Vector Logo Studio, and in-place media uploads. Use when updating
  copy, layout, colors, logos, images, or HTML/CSS/JS on a Wishbox project.
---

# GenXis Wishbox — `$0` Surgical Editing & Design Studio

Always prefer these `$0` in-place tools over launching a paid `wishbox_create_wish` rebuild whenever modifying an existing Wishbox project.

## 1. Identify Target Project & Inspect Current State

1. Call `wishbox_list_projects` (if `orderId` is not yet known) and `wishbox_get_wish_status` to check live status.
2. List files with `wishbox_project_files` (`action: "list"`, `orderId`) and inspect relevant ranges with `wishbox_project_files` (`action: "read"`, `fileName`, `startLine`, `endLine`).
3. Audit every image slot across HTML and JS/JSON data files with `wishbox_list_assets` (`orderId`).

## 2. Choose the Right `$0` Editing Tool

| Task | Tool | Notes |
| --- | --- | --- |
| Copy, HTML, CSS, JS, JSON fixes | `wishbox_project_files` (`action: "patch"`) | Surgical edits without full rebuilds; pass `republishIfLive: true` only when the user wants live changes published immediately. |
| Full layout remix, section reordering, vector overlays, accent colors | `wishbox_design_canvas` | List and apply any of the 24 curated Wishbox Layout Remixes with custom `accentColor`, `siteProps`, `sectionOrder`, or inline SVG layers at `$0`. |
| Studio-grade CTA buttons, conversion bands, stats & blurb blocks | `wishbox_gx_ui` | Inspect and apply native GenXis `gx-*` designer-coder components (`ctaVariant`, `primaryBtn`, `secondaryBtn`, `listVariant`, `blurbVariant`, `statsVariant`) across one page or `allPages: true`. |
| Brand logo creation & lockups | `wishbox_logo_studio` | Generate agency-caliber SVG vector logos across 18 geometric/monogram families, 12 industry archetypes, and 6 editorial lockups at `$0`. |
| Replace or upload images (PNG, JPEG, WebP up to 15 MB) | `wishbox_upload_asset` | Pass `dataUrl` (base64) and target a specific `replaceMediaId`, `replaceSrc`, or `slotFile` + `slotIndex`. |

## 3. Verify & Safely Roll Back If Needed

1. After applying edits, capture fresh desktop and mobile previews with `wishbox_get_preview` (`orderId`, `refreshScreenshot: true`).
2. Run `wishbox_run_qa` (`orderId`) to verify there are no console errors, broken images, or layout overflows introduced by the edit.
3. If an edit needs to be reverted, use `wishbox_manage_build` to inspect version lineage and undo/redo or roll back to a prior working snapshot — never rebuild from scratch to undo a small change.
