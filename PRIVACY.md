# Privacy Policy

**Updated:** 2026-12-18

## Overview

ParcelRecon is a self-hosted tool for auditing courier invoices and cash-on-delivery settlements. It runs on the operator's own server or computer. It does not use advertising, third-party analytics, tracking, or session recording, and it does not send data to third parties, including government e-invoicing services.

## Data processed

- **Uploaded files:** Manifest, invoice, COD settlement, and SEF e-invoice files are parsed in the browser. Columns containing customer personal data (names, addresses, phone numbers, email addresses, and personal ID numbers) are removed on the device, and free-text notes are masked, before anything is sent to the server.
- **Audit data:** The remaining operational data (tracking IDs, weights, zones, amounts, invoice numbers, and payee accounts) and the audit results are stored in the operator's SQLite database. In zero-retention mode, parcel rows are processed in server memory only and are not written to the database.
- **Company and contract data:** Company names, tax IDs, courier rate cards, and verified courier bank accounts entered by the operator are stored in the same database.
- **Audit trail:** Audit runs, status changes, and deletions are recorded in an append-only log that cannot be edited or deleted through the application.
- **Browser storage:** ParcelRecon does not use cookies, local storage, or session storage.
- **Server logs:** Access logs (IP address, time, path) may exist depending on the environment the operator deploys the app in.

## Network access

All assets, including fonts, are served from the same origin. The application makes no requests to external domains. SEF and ERP payloads are generated for the operator to copy and are never sent automatically.

## Deleting data

All audits of a company can be deleted from the Privacy, DPA and Terms dialog in the app footer. Contract data and the audit trail are kept. Server-side data is controlled by the organization that deploys ParcelRecon, and requests for access or deletion should be sent to that organization.

## Contact

Dimitrije Jović ([GitHub](https://github.com/DimitrijeJovic))
