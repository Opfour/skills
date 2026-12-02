## What it does

`business-system-architecture` describes a recommended open-source ERP stack for a single-kitchen catering business that runs on a laptop inside Docker, uses phones for receipt scanning and QR shelf inventory, and stays honest about what open source cannot do (IRS e-filing, payroll, sales tax remittance). It covers the architecture, data ownership rules, a lean start you can run in one Docker compose, a full dream layout with three tools, and a layered gap analysis.

## When to reach for it

Reach for it when the conversation touches any of these:

| The user asks about | Reach for |
|---|---|
| Accounting, bookkeeping, or double-entry software | `business-system-architecture` |
| Inventory tracking, QR codes, shelf locations, barcodes | `business-system-architecture` |
| Receipt scanning, OCR, document archive, Paperless | `business-system-architecture` |
| Asset management for catering equipment | `business-system-architecture` |
| IRS forms, 1099s, sales tax, e-filing (to explain what open source cannot do) | `business-system-architecture` |
| Phone scanning (iOS or Android) into a business system | `business-system-architecture` |
| How to choose between ERPNext, Odoo, tryton, LedgerSMB, InvenTree | `business-system-architecture` |
| Catering-specific needs: event costing, recipe BOMs, labour cost | `business-system-architecture` |

If the user is asking about a different business context (manufacturing, retail, professional services), the architecture still applies, but the gap analysis will differ.

## Common questions

**Why not Odoo?** Odoo Community covers the same ground, but its best features (Studio, many localisation modules, e-sign, IoT) are Enterprise-only, and VAT/tax handling for US is weaker than ERPNext's.

**Why not keep everything in one tool?** Six of the gaps (stock in two systems, chart of accounts, payroll, bank reconciliation, sales tax filing, recipe costing) are not software problems. They are business process problems that one tool cannot fix.

**Can I skip InvenTree?** Yes. ERPNext alone handles item inventory with barcode fields. InvenTree is only needed when shelf-level location tracking matters and the clipboard hurts.

**Does this work on a phone?** The ERPNext web UI is mobile-friendly. QR codes encode URLs that open items or shelves directly. Receipt photos upload from the phone camera with no app needed. Paperless has a dedicated Android app (Paperless Mobile) and iOS works through an email Shortcut.

**When do I need a real server?** The Docker host needs at least 8 GB RAM and a backed-up disk. The aatr VPS (3.8 GB, running cPanel) cannot host any of these. Use the laptop (30 GB) or a separate 8 GB VPS for always-on operation.

**What about US business tax e-file?** No open-source repo provides IRS e-file for business returns (1120S, 1065, 941, 940, 1099 series). Use TaxBandits or Tax1099 for 1099s, Avalara for sales tax, and a CPA for entity returns.

## It's working if

- A phone in the kitchen scans a shelf QR and sees everything stored there.
- A receipt photo ends up OCR'd in Paperless and a draft bill waiting in ERPNext, with the right vendor, date, and total.
- The CPA can log in and run a P&L by event without calling you.
- A nightly restic push runs without errors, and the last restore test passed within the month.
- The kitchen has one rule for where stock lives (InvenTree) and follows it.
- No-one has touched the clipboard spreadsheet in six weeks.