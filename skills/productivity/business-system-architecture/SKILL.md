---
name: business-system-architecture
description: ERP architecture, catering and small-business inventory, accounting, receipt OCR, QR shelving, and IRS tax filing gaps. Reachable when the user asks about accounting, inventory, receipt scanning, business systems, asset management, or tax software.
---

Recommended stack and phased plan for a single-kitchen catering business running on a local Docker host with phone-based scanning.

## Architecture overview

The full dream architecture layers three tools behind a Caddy reverse proxy with per-user auth and Tailscale for remote phone access. Each layer owns a specific slice of data.

Layer 2 (operational):
  ERPNext         books, purchasing, fixed assets, CRM, tax calculation.
  InvenTree       physical stock, shelves, QR labels, batches, expiry.
  Paperless-ngx   documents, OCR, archive, workflow webhooks.

Layer 1 (edge):
  Caddy with Let's Encrypt TLS and basic auth.
  Tailscale to reach the services from a phone without open ports.

Layer 0 (capture, phone, both platforms):
  Camera scans a QR URL (opens the shelf or item page in the mobile web UI).
  Paperless Mobile (Android) or an iOS Shortcut sends receipt PDFs to Paperless.
  Optional Bluetooth 2D scanner for faster shelf scanning.

Bridge service (optional):
  Paperless webhook on document consumed -> extract vendor, date, total -> create a draft Purchase Invoice or Expense Claim in ERPNext via REST API.
  Nightly sync pushes InvenTree quantities to ERPNext stock valuation.

External (deliberately outside open source):
  TaxBandits or Tax1099 for 1099 e-filing.
  Avalara or TaxJar for sales tax calculation and filing.
  CPA for entity returns.
  Bank CSV import or Plaid for reconciliation.
  Stripe or Square for card payments.

## Data ownership rules (critical for accuracy)

  Item master and prices: ERPNext owns, pushed to InvenTree.
  Quantity on hand: InvenTree owns. Never receive stock directly in ERPNext when InvenTree is in use. The nightly sync pushes quantities to ERPNext for valuation only.
  Documents: Paperless owns the file. ERPNext stores a link, never a duplicate.
  Fixed assets: ERPNext owns depreciation. InvenTree tracks physical location if you label equipment.

Without this rule the two inventory systems will drift within a month.

## Lean start (recommended)

Start with just ERPNext in Docker. One stack, one backup. Skip InvenTree, Paperless, bridge, and sync until a specific workflow hurts.

ERPNext alone covers: accounting, item inventory with barcode fields, assets, CRM, purchase invoices, expense claims. The phone browser camera uploads receipt photos directly into the Expense Claim or Purchase Invoice form. QR labels encode the item code; scanning opens the item in the mobile browser. No extra infrastructure.

Add pieces in order only when the manual process becomes a bottleneck.

## Gaps by priority

All of these are outside the suite and must be addressed by process or commercial API.

Tier 0 (decide before starting):
  1. Single source of truth for stock quantity. If using InvenTree, ERPNext must not receive stock directly.
  2. Backup and restore drill: restic to S3 with a monthly test restore, a UPS on the host, full disk encryption.
  3. Per-user accounts and MFA at the edge. No shared logins, especially for bill approval.
  4. Human review gate. OCR misreads totals and dates. Every bridge-created draft must be approved before it posts.
  5. Chart of accounts and tax mapping set up by a CPA before the first entry. Retrofitting a chart is expensive.

Tier 1 (needed for operations):
  6. Payroll and contractor 1099s. ERPNext payroll for US is thin; use a dedicated provider.
  7. Bank reconciliation. CSV import or Plaid.
  8. Sales tax registration and filing. Calculation is the easy half; remittance is not in any of these repos.
  9. Purchase orders and three-way match PO/receiving/bill if buying at volume.
  10. Recipe and event costing. ERPNext BOMs can model a dish; projects can model an event.
  11. Labor cost per event. Nothing in this stack tracks hours without time tracking added.
  12. Deposits and progress payments on event contracts. ERPNext can handle them; the workflow needs definition.
  13. Vendor price history.
  14. Batch and expiry tracking for food safety. InvenTree supports them; turn them on before the first delivery.
  15. Unit conversion. Case to each, pound to ounce. Get UoMs right at item creation.

Tier 2 (scale and quality):
  16. POS or payment integration for events.
  17. Equipment maintenance schedules, warranty documents, permit expiry.
  18. Allergen records and HACCP logs if jurisdiction requires them.
  19. Multi-location or multi-entity support.
  20. Reporting: P&L by event, food cost percent, labor cost percent.
  21. Document retention policy and an export/exit plan.

## Phased deployment

Phase 1, week 1-2: ERPNext and Paperless in Docker, CPA sets chart of accounts, phone receipt capture working, daily restic backup with one tested restore.
Phase 2, week 3-4: item master and UoMs, InvenTree locations and QR labels, receiving workflow on the phone, nightly sync to ERPNext.
Phase 3, month 2: bridge service with approval gate, bank reconciliation routine, first month close with the CPA.
Phase 4, month 3: recipes and event costing, labor tracking. Decide on payroll and tax APIs.