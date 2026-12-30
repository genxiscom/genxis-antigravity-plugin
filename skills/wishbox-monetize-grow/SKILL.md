---
name: wishbox-monetize-grow
description: >-
  Connect custom domains with auto-wired DNS and HTTPS, configure Stripe Connect
  or zero-fee Direct P2P checkouts, upload Cloudflare R2 digital deliverables,
  manage account-level ads, and audit SEO/AEO traffic on GenXis Wishbox sites.
  Use when monetizing, adding a domain, selling products, or growing traffic.
---

# GenXis Wishbox — Domains, Monetization & Growth Workflow

Use this workflow to attach custom domains, enable paid or zero-fee P2P commerce, host digital downloads, manage ads, and monitor human + AI crawler visibility.

## 1. Custom Domains & Auto-Wired HTTPS

1. **Discover & quote**: Call `wishbox_search_domains` with `keyword` (plus optional `location` and `includeQuotes: true`) to find eligible standard domains with live 1-year auto-wire pricing.
2. **Verify status or quote a specific domain**: Call `wishbox_manage_domains` using its status or quote action before any purchase.
3. **Confirm before purchase**: Always present the exact domain name, 1-year price, and target `orderId` to the user and get explicit approval before invoking `wishbox_manage_domains` to buy and auto-wire DNS + free HTTPS (pass `maxPriceCents` to cap spend).

## 2. Products, Checkout & Digital Deliverables

1. **Check payment readiness first**: Call `wishbox_commerce_status` (`orderId`) to verify Stripe Connect charges/payouts readiness, currency, platform fee percent, and configured zero-fee Direct P2P handles (Venmo, Cash App, PayPal.me).
2. **Create & wire products**: Use `wishbox_manage_products` to list, create, update, or archive products, bind Stripe Connect or Direct P2P checkout buttons into HTML (`fileName`, `buttonSelector`, `checkoutMode`, `p2pProvider`), and run checkout & fulfillment readiness checks. Confirm before publishing live checkout changes (`republishIfLive: true`).
3. **Attach digital deliverables**: Use `wishbox_manage_deliverables` to upload private paid deliverables (PDF, ZIP, XLSX, DOCX, CSV, templates, media) linked to a `productId` or public `$0`-egress CDN downloads on Cloudflare R2 (250 MB per-project storage cap).
4. **Track revenue**: Inspect aggregate sales, gross revenue, platform fees, net merchant revenue, and per-product performance with `wishbox_commerce_analytics` (`orderId`).

## 3. Ads Manager & Traffic / AEO Audits

- **Account-Level Ads Manager**: Inspect current ad settings and campaigns across all Real Live properties via `wishbox_manage_ads` before making changes. Confirm with the user before enabling/mutating Wishbox House Ads, Google AdSense + `/ads.txt`, Hybrid fallback, or ad campaigns.
- **Traffic & AEO/LLM Visibility Audit**: Call `wishbox_get_traffic` (`orderId` optional for portfolio-wide view, `includeAeoAudit: true`, `includeHourly: true`) alongside `wishbox_list_projects` to review:
  - 24h unique human visitors, Google indexed pages, and ranked keywords
  - AI/LLM crawler activity (`GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`)
  - Actionable AEO improvements that can be applied at `$0` via `/wishbox-edit-design`.
