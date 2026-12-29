# E-Rechnung Studio — XRechnung & PDF

**XRechnung and invoice PDFs, made in your browser.**

[English](README.md) | [中文](languages/README_zh.md) | [Deutsch](languages/README_de.md) | [Español](languages/README_es.md) | [日本語](languages/README_ja.md) | [Français](languages/README_fr.md)

E-Rechnung Studio is a Chrome / Edge extension (Manifest V3) that creates invoices directly in the browser: structured **XRechnung 3.0 (UBL 2.1, EN 16931)** XML and a readable **A4 PDF**. Company details, customers, invoices and the generated files stay on your device. No account, no upload, no telemetry.

## What it does

- **Company details & bank account** — sender, contact person, tax number / VAT ID, IBAN/BIC, payment terms and invoice number format.
- **Customers** — create, edit and search customers; details are snapshotted into the invoice when you issue it. Each customer shows invoice history and open amounts.
- **Service presets** — save recurring line items once and insert them in the editor with one click.
- **Invoice editor** with live A4 preview, real PDF preview and live totals:
  - Line items with description, quantity (decimals supported), unit, unit price and 19 %, 7 % or 0 % VAT.
  - Service date or service period, due date, order reference, buyer reference / Leitweg-ID.
  - **Small-business rule (§ 19 UStG)**: 0 % VAT, tax category E, automatic note and an optional prior-year revenue field for the statutory threshold check.
  - **Reverse charge (EU B2B / § 13b UStG)**: 0 % VAT, tax category AE with `VATEX-EU-AE`, checks both VAT IDs.
  - **Cancellation invoices (Storno)** — invoice type 381, negative quantities and amounts, a reference to the original invoice and its own note. The original stays unchanged and is marked as cancelled. Stornos do not count against the free quota.
- **Issue & download** — assigns the invoice number (skipping numbers already used and advancing the counter after a manual number), writes `<number>_Rechnung_<customer>.xml` and `.pdf`, and stores both immutably on your device.
- **GiroCode in the PDF** — a SEPA payment QR code (EPC069-12) with the amount and remittance information, scannable by banking apps.
- **Payment reminder** — for open invoices, a one-page PDF with the invoice reference, outstanding amount, a new seven-day due date, bank details and GiroCode.
- **Validation before issuing** — required fields (§ 14 UStG / XRechnung), date logic, duplicate numbers, IBAN checksum, German VAT ID format and check digit (ISO 7064 MOD 11,10), totals and rounding.
- **Invoice list** — search, filters (Open / Overdue / Paid / Issued / Drafts), paid status, overdue highlighting, yearly overview (net, gross, open and overdue amounts; § 19 threshold progress, including prior-year revenue when entered). Drafts can be edited and deleted; issued invoices stay unchanged and can be copied or cancelled as new drafts.
- **Yearly archive & export** — a ZIP per year with XML, PDF and a CSV overview; a full CSV export of all invoices for your accountant (21 columns, UTF-8 with BOM); a complete JSON backup/restore including XML and PDF, with a reminder if no backup has been made for 30 days.
- **Six interface languages** — German, English, Spanish, French, Japanese and Chinese. The invoice documents themselves (PDF and XML) remain German, matching the legal text.

## Privacy & permissions

| Permission | Purpose |
|---|---|
| `storage` | Save company details, customers, counters, settings and licence state locally |
| `unlimitedStorage` | Larger local invoice records and the company logo |
| `downloads` | Download XML, PDF, reminder, CSV, ZIP archive and JSON backup files |
| `https://api.annmax1983.com/*` | Licence activation and validation only |

- No content scripts, no access to the pages you visit, no `tabs` or `scripting` permission.
- No analytics, no telemetry, no account. Free features make no network request at all.
- No remote code: all scripts and `pdf-lib` are bundled in the package (CSP `script-src 'self'`).

## Free vs Pro

- **Free** — up to 3 issued invoices per calendar month (Europe/Berlin). Every core feature is included: editor, XRechnung XML and PDF, GiroCode, Storno, payment reminder, CSV export, yearly archive and backup. Drafts are unlimited, and cancellation invoices do not count against the quota.
- **Pro** — unlimited issued invoices and a company logo on the invoice and PDF. One-time licence, no subscription.

The licence is checked at most every two hours. Without a licence key no network request is made; if the licence server cannot be reached, an unexpired cached licence keeps working.

## Build

```bash
npm install
npm test                  # node --test tests/*.test.mjs — 75 tests
npm run locales           # regenerate _locales/<lang>/messages.json from scripts/locales-data.mjs
npm run locales:check     # verify the six locales (keys, placeholders, lengths)
npm run icons             # render icons/icon{16,32,48,128,220}.png
npm run pages             # rebuild index.html and privacy-policy.html from tools/templates/
npm run build             # minify, verify and write publish/erechnung-studio-v<version>.zip
```

`npm run build` refuses to produce a package if versions differ, if a file referenced by the manifest or a packaged page is missing, if a locale lacks a key or if a `data-i18n` key used in HTML/JS has no message.

## Store screenshots

```bash
node tools/shoot.js
```

Writes five 1280×800 shots (Chrome Web Store and Edge Add-ons size), `promo.png` at 1400×560 and `erechnung-promo.png` at 440×280. Each shot is the real workspace page with `chrome.*` answered by `tools/harness/mock-chrome.js`; Chrome 137+ refuses `--load-extension` from the command line, so the extension is never actually installed. `promo.html` is the 1400×560 tile itself.

## Pages

`index.html` (landing page) and `privacy-policy.html` ship with the store listing. Both carry their own six-language model and a small renderer. The copy lives in `tools/make-pages.js`; run `node tools/make-pages.js` to rebuild both from `tools/templates/` — edit the data, not the generated markup. `promo.html` is the 1400×560 promotional tile.

## Layout

```
manifest.json         MV3 manifest (permissions, icons, popup, service worker)
background.js         service worker: opens the workspace tab
license.js            licence client (activate / validate / cached fallback)
lib/format.js         German formatting/parsing, amounts in whole cents
lib/iban.js           IBAN validation, formatting and normalisation
lib/calc.js           line and tax calculation, rounding, § 19, reverse charge, Storno
lib/numbering.js      number format and per-year counters
lib/validate.js       required fields, dates, tax rules, IBAN and VAT ID checks
lib/vatid.js          German VAT ID format and ISO 7064 MOD 11,10 check digit
lib/xml-ubl.js        XRechnung 3.0 UBL 2.1 serialisation
lib/pdf.js            PDF rendering with pdf-lib, GiroCode and payment reminder
lib/insights.js       overdue status, customer summaries, backup reminder, § 19 limits
lib/storage.js        chrome.storage.local + IndexedDB for invoices and files
lib/backup.js         full JSON backup and restore
lib/csv.js            full invoice CSV export
lib/quota.js          monthly free quota (Europe/Berlin)
lib/girocode.js       EPC069-12 GiroCode payload
lib/zip-store.js      ZIP writer for the yearly archive
lib/i18n.js           six-language UI via chrome.i18n with German fallback
lib/vendor/           bundled pdf-lib and qrcode-generator
app/                  workspace: list, editor, customers, settings, licence, help
popup/                toolbar popup: entry point, quota, recent invoices, licence
_locales/             six UI languages (generated from scripts/locales-data.mjs)
icons/                extension icons
scripts/              build, icons, locales data and generator
tests/                node --test suites
store-listing/        six store descriptions
screenshots/          store shots and promo tiles
tools/                screenshot harness, page templates and generator
languages/            README_de / es / fr / ja / zh
```

## Known limits

- The invoice documents (PDF and XML) remain German regardless of the interface language.
- This version produces XRechnung XML plus a separate PDF. ZUGFeRD (PDF/A-3 with embedded CII XML) is not included.
- No KoSIT validator is bundled and XRechnung 4.0 is not implemented yet; check your XML files with your accountant or the official validator if you need formal sign-off.
- The extension does not send invoices by e-mail or store them in a cloud; it writes files to your Downloads folder.
- Desktop Chrome and Microsoft Edge (Manifest V3, Chrome 116+). Not affiliated with Google or Microsoft.
- E-Rechnung Studio helps create and check invoices; it is not tax or legal advice. Statutory retention and archiving of invoices remain your responsibility.

More tools and support: https://annmax1983.com/extensions/erechnung
