<p align="center">
  <img src="screenshots/icon.png" alt="ParcelRecon" width="80" />
</p>

<h1 align="center">ParcelRecon</h1>

<p align="center">
  Deterministic 3-way parcel audit and cash-on-delivery reconciliation engine for e-commerce merchants.
</p>

> **Showcase repository.** Source code, datasets, and private development history are not published.

## Why it exists

In Serbia and much of South-Eastern Europe, cash on delivery still accounts for roughly half of e-commerce orders. A merchant therefore depends on the courier twice: once for the shipping invoice and once for paying out the cash it collected. Checking either one means matching three spreadsheets by hand, so in practice nobody does. Inflated weight classes, duplicate charges, unauthorized surcharges, and missing or short COD payouts are paid without question, and the legal window to dispute them quietly expires.

ParcelRecon reconciles the dispatch manifest, the courier's invoice specification, the COD settlement report, and optionally the official SEF e-invoice (UBL 2.1 XML) against the contracted rate card. Every discrepancy carries a step-by-step mathematical proof, and the result is a dispute package that fits Serbian law: a reasoned rejection on the SEF e-invoicing system within 15 days, or a request for a credit note (document type 381).

The project was built as a hackathon entry. It runs fully locally, with no AI models, no government or third-party APIs, and no external scripts. The engine is a pure, deterministic function: the same files always produce the same result.

## Preview

Every preview below uses synthetic demo data and carries an embedded diagonal watermark. Images are published for portfolio review only and may not be copied, cropped, redistributed, or reused without written permission.

<p align="center">
  <img src="screenshots/desktop-overview.png" alt="Overview with recoverable leakage, withheld COD, courier accuracy score and statutory deadline timers" width="860" />
</p>

<p align="center">
  <img src="screenshots/desktop-bec-iban-alarm.png" alt="Critical BEC alarm when the invoice payee IBAN differs from the verified contract IBAN" width="860" />
</p>

<p align="center">
  <img src="screenshots/desktop-mathproof-drawer.png" alt="Math proof drawer showing the DIM weight calculation and the 3-way comparison of source documents" width="860" />
</p>

<p align="center">
  <img src="screenshots/desktop-workbench.png" alt="Reconciliation workbench with search, status and discrepancy class filters" width="420" />
  &nbsp;
  <img src="screenshots/desktop-zero-pii-upload.png" alt="Upload screen with four drop zones, Zero-PII notice and the RAM-only mode toggle" width="420" />
</p>

<p align="center">
  <img src="screenshots/desktop-dispute-letter-381.png" alt="Formal dispute letter and credit note 381 request" width="420" />
  &nbsp;
  <img src="screenshots/desktop-sef-erp-payload.png" alt="SEF API payload and ERP webhook generated for the dispute" width="420" />
</p>

<p align="center">
  <img src="screenshots/desktop-root-cause-audit-log.png" alt="Root-cause analysis per SKU and carton, courier accuracy index and append-only audit log" width="420" />
  &nbsp;
  <img src="screenshots/desktop-rate-cards.png" alt="Editable courier rate card with DIM divisor, fuel surcharge, COD fees and verified IBAN" width="420" />
</p>

## Key features

- **3-way reconciliation engine:** Joins the manifest, the invoice lines, and the COD settlement on a canonical tracking ID in a single O(n) pass. A 1,200-parcel invoice is audited in a few milliseconds, and the benchmark test holds 5,000 parcels under 250 ms. All money is handled as integer cents, so totals never drift through floating-point rounding.
- **Eight deterministic discrepancy classes:** Overbilled weight or DIM class, unremitted COD past the contractual SLA, short COD payout, duplicate billing (within one invoice or across earlier ones), wrong zone or unauthorized fuel and surcharges, charges on cancelled or returned parcels, payee IBAN mismatch, and a SEF e-invoice total that does not match the invoice specification.
- **Math proof for every line:** Each disputed parcel opens a drawer with the full calculation, for example `max(actual, L×W×H / divisor)` followed by the contracted weight class and fuel surcharge, next to the raw values from all three source documents.
- **SEF e-invoice support:** A parser for Serbian CIUS-RS UBL 2.1 XML reads the payable amount, invoice number, and payee account from the official e-invoice and checks them against the CSV specification. DTD and entity declarations are rejected before parsing to block XXE attacks.
- **Business email compromise alarm:** When the payee IBAN on an invoice or e-invoice differs from the verified account in the courier contract, the app raises a critical alarm, shows the amount at risk, and asks for a call-back check before payment.
- **Statutory deadline tracking:** Live timers for the 15-day SEF rejection window (Article 10 of the Serbian e-invoicing law), the VAT input deadline on the 10th of the following month, and the 60-day postal claim period, with the recommended legal path for the current date.
- **Dispute package:** A formal dispute letter with a credit note 381 request, a CSV attachment protected against formula injection, a ready JSON payload for the SEF purchase invoice accept/reject endpoint, and an ERP webhook payload for accounting systems.
- **Live rate card recalculation:** Changing the DIM divisor, fuel percentage, COD fees, or weight classes recalculates the active audit immediately.
- **Root-cause insight:** Separates courier scanner overbilling from the merchant's own oversized packaging, per SKU and carton type, and ranks couriers by billing accuracy.
- **Multi-tenant demo:** Two sample companies with different couriers, plus one-click scenarios for a clean audit, a SEF total mismatch, and a BEC alarm.

## Privacy, security and compliance

- **Client-side Zero-PII stripper:** CSV, XLSX, and XML files are parsed in the browser. Columns with customer names, addresses, phone numbers, email addresses, and personal ID numbers (in Latin, Cyrillic, and English headers) are removed before any network request, and free-text notes are masked. Only operational parcel data reaches the server.
- **Zero-retention mode:** An optional RAM-only mode runs the audit without writing parcel rows to the database, for clients bound by strict NDAs.
- **Right to erasure:** A dedicated action deletes all audits of the active company while keeping rate cards and the audit trail, in line with GDPR Article 17 and the Serbian data protection law.
- **Server hardening:** Zod validation of every request body, security headers (`X-Frame-Options: DENY`, `frame-ancestors 'none'`, `nosniff`, `no-referrer`, `Permissions-Policy`), a locked CORS allowlist, an `Idempotency-Key` guard against double submission, a request size limit, and no stack traces in error responses.
- **Tamper-evident audit log:** SQLite triggers block every `UPDATE` and `DELETE` on the audit events table, so the trail is append-only.
- **No external dependencies at runtime:** Fonts are bundled, there are no CDNs, analytics, or tracking cookies, and production builds ship without source maps.

## Architecture

- **Monorepo with a pure engine:** npm workspaces split shared domain types and money arithmetic, a reconciliation engine with no I/O, an Express API, and a React client. The engine runs identically in the API and in tests.
- **Storage:** Embedded SQLite through the built-in `node:sqlite` module in WAL mode, so the app needs no native compilation and no database server.
- **Automated verification:** **49 automated tests**: 24 engine tests (rate calculation, all discrepancy classes, SEF XML parsing, dispute formatting, and a 5,000-parcel benchmark), 9 Zero-PII stripper tests, and 16 API and end-to-end tests covering security headers, CORS, idempotency, erasure, and the full pipeline from raw CSV to dispute package.

## Stack and tools

| Layer | Technologies |
|---|---|
| Engine | TypeScript, integer-cent arithmetic, `fast-xml-parser` (UBL 2.1) |
| Front end | React 19, Vite 6, Tailwind CSS 4 (OKLCH), Geist fonts, Lucide icons, PapaParse, SheetJS |
| API | Node.js 22.13+, Express 5, Zod 4 |
| Database | SQLite via `node:sqlite` (WAL, append-only triggers) |
| Quality & testing | Vitest (49 tests), strict TypeScript across all packages |

## Data

All companies, couriers, invoices, parcels, amounts, tax IDs, and bank accounts shown in the previews are synthetic and generated by a seeded script. The couriers are fictional placeholders (Kurir Alfa, Kurir Beta), and the figures do not describe the billing practices of any real courier.

## Privacy

ParcelRecon is self-hosted and does not contact third-party services. Details are in [PRIVACY.md](PRIVACY.md).

## License

Copyright (c) 2026 Dimitrije Jović. All rights reserved. See [LICENSE](LICENSE).
