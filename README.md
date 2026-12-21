# E-Rechnung Studio — XRechnung & PDF

[English](README.md) | [Deutsch](languages/README_de.md) | [Español](languages/README_es.md) | [Français](languages/README_fr.md) | [日本語](languages/README_ja.md) | [中文](languages/README_zh.md)

Chrome extension (Manifest V3) for creating **XRechnung 3.0 (UBL 2.1 / EN 16931)** and readable **invoice PDFs** directly in the browser. All data — company details, customers, invoices, XML and PDF files — stays local on your device. No account, no upload, no telemetry.

For freelancers, sole traders and small businesses that invoice business customers and public-sector clients — without subscribing to monthly accounting software.

> Chrome / Edge · Manifest V3 · Local processing · Minimal permissions

## Features

- **Company details & bank connection**: sender, contact person, tax number/VAT ID, IBAN/BIC, payment terms, number format
- **Customer management**: create, edit and search customers; data is copied into the invoice as a snapshot when issuing; per-customer invoice history with open and overdue amounts
- **Service presets**: save frequently used line items once and insert them in the editor with one click
- **Invoice editor** with live preview (A4), real PDF preview ("View PDF") and live totals
  - Line items with description, quantity (decimal values), unit, unit price, VAT rate (19 %, 7 %, 0 %)
  - Service date or service period, due date, purchase order reference, buyer reference/Leitweg-ID
  - Small-business rule (§ 19 UStG): 0 % VAT, tax category E, automatic note
  - Reverse charge (EU B2B / § 13b UStG): 0 % VAT, tax category AE with VATEX-EU-AE, checks your own and the customer's VAT ID
  - **Cancellation invoice (Storno)**: cancel an issued invoice (invoice type 381, negative quantities/amounts, reference to the original invoice, new note); the original invoice stays unchanged and is marked as "Cancelled". Cancellations do not count towards the Free quota.
- **Issue & download**: assigns the invoice number (skips numbers already used, catches the counter up when entering a number manually), creates `<number>_Rechnung_<customer>.xml` (XRechnung 3.0 UBL) and `<number>_Rechnung_<customer>.pdf`, and stores both locally in unchangeable form
- **GiroCode in the PDF**: SEPA payment QR code (EPC069-12) with amount and payment reference, scannable by banking apps
- **Payment reminder**: for open invoices as a one-page PDF with invoice reference, open amount, new payment deadline (7 days), bank details and GiroCode — without affecting the e-invoice
- **Checks before issuing**: required fields (§ 14 UStG / XRechnung), date logic, unique numbers, IBAN checksum, VAT ID format and check digit (German VAT ID, ISO 7064 MOD 11,10), totals and rounding check
- **Invoice list** with search, filters (Open / Overdue / Paid / Issued / Drafts) and yearly overview (net/gross, open and overdue amounts; for § 19 UStG progress towards the €100,000 limit and — if prior-year revenue is stored — the €25,000 limit); overdue unpaid invoices are marked in red; drafts can be edited and deleted, issued invoices stay unchanged (copy or cancellation as a new draft is possible)
- **Backup**: full JSON export/import (company details, customers, service presets, invoices incl. XML and PDF), reminder after 30 days without a backup, and a **yearly archive** as ZIP (XML, PDF and CSV overview per year)
- **Six interface languages** (German, English, Spanish, French, Japanese, Chinese) — follows the browser language, falls back to German otherwise; invoice documents (PDF/XML) remain German; local processing, minimal permissions

## Free / Pro

- **Free**: up to 3 invoices per calendar month — all core features included.
- **Pro**: unlimited invoices and the company logo on the invoice and PDF. Activation via licence key.

## Two local output files

| File | Content |
|---|---|
| `RE-2026-0001_Rechnung_Muster_AG.xml` | XRechnung 3.0, UBL 2.1, EN 16931-compliant structure incl. tax breakdown, payment details and electronic addresses |
| `RE-2026-0001_Rechnung_Muster_AG.pdf` | Readable A4 PDF with line-item table, totals, payment information and page numbers (multi-page) |

Note: ZUGFeRD (PDF/A-3 with embedded CII XML) is planned for a later version; this version produces XRechnung XML plus a separate PDF.

## Privacy & permissions

| Permission | Purpose |
|---|---|
| `storage` | Store company details, customers, number counter and settings locally |
| `unlimitedStorage` | Larger local data sets (logo, invoice data) |
| `downloads` | Download XML/PDF/backup |
| `host_permissions: https://api.annmax1983.com/*` | Licence activation and validation only |

- No content scripts, no access to websites, no `tabs`/`scripting` permission
- No network requests other than licence validation (only when a licence key is present; Free users trigger no request)
- No remote code; all scripts and `pdf-lib` are bundled locally (CSP `script-src 'self'`)

## Legal notice

The software helps create invoices and checks required fields and totals. It does not replace tax or legal advice. The user is responsible for statutory retention periods and correct archiving of the XML files. If in doubt, check invoices with your tax advisor.

## Contact

- Website: <https://annmax1983.com/extensions/erechnung>
- Feedback: <mailto:support@annmax1983.com>
