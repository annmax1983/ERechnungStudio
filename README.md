# E-Rechnung Studio

Chrome-Erweiterung (Manifest V3) zum Erstellen von **XRechnung 3.0 (UBL 2.1 / EN 16931)** und lesbaren **Rechnungs-PDFs** direkt im Browser. Alle Daten – Firmendaten, Kunden, Rechnungen, XML- und PDF-Dateien – bleiben lokal auf dem Gerät. Kein Konto, kein Upload, keine Telemetrie.

Für Freelancer, Selbstständige und kleine Betriebe, die Rechnungen an Geschäftskunden und öffentliche Auftraggeber stellen und dafür keine monatliche Buchhaltungssoftware abonnieren möchten.

## Funktionen

- **Firmendaten & Bankverbindung**: Absender, Ansprechpartner, Steuernummer/USt-IdNr., IBAN/BIC, Zahlungsbedingungen, Nummernformat
- **Kundenverwaltung**: Kunden anlegen, bearbeiten, suchen; Daten werden beim Ausstellen als Snapshot in die Rechnung übernommen; pro Kunde Rechnungshistorie mit offenen und überfälligen Beträgen
- **Leistungsvorlagen**: häufig genutzte Positionen einmal speichern und im Editor mit einem Klick einfügen
- **Rechnungseditor** mit Live-Vorschau (A4), echter PDF-Vorschau („PDF ansehen“) und Live-Summen
  - Positionen mit Beschreibung, Menge (Dezimalwerte), Einheit, Einzelpreis, Steuersatz (19 %, 7 %, 0 %)
  - Leistungsdatum oder Leistungszeitraum, Fälligkeitsdatum, Bestellreferenz, Buyer-Referenz/Leitweg-ID
  - Kleinunternehmerregelung (§ 19 UStG): 0 % USt, Steuerkategorie E, automatischer Hinweistext
  - Reverse Charge (Steuerschuldnerschaft des Leistungsempfängers, EU-B2B / § 13b UStG): 0 % USt, Steuerkategorie AE mit VATEX-EU-AE, prüft eigene und Kunden-USt-IdNr.
  - **Stornorechnung**: ausgestellte Rechnung stornieren (Rechnungsart 381, negative Mengen/Beträge, Bezug auf die Ursprungsrechnung, neuer Hinweistext); die Ursprungsrechnung bleibt unverändert und wird als „Storniert“ markiert. Stornos verbrauchen kein Free-Kontingent.
- **Ausstellen & herunterladen**: vergibt die Rechnungsnummer (überspringt bereits vergebene Nummern, zieht den Zähler bei manueller Nummer nach), erzeugt `<Nummer>_Rechnung_<Kunde>.xml` (XRechnung 3.0 UBL) und `<Nummer>_Rechnung_<Kunde>.pdf`, speichert beides unveränderbar lokal
- **GiroCode im PDF**: SEPA-Zahlungs-QR-Code (EPC069-12) mit Betrag und Verwendungszweck, von Banking-Apps scanbar
- **Zahlungserinnerung**: für offene Rechnungen als einseitiges PDF mit Rechnungsbezug, offenem Betrag, neuer Zahlungsfrist (7 Tage), Bankverbindung und GiroCode – ohne Einfluss auf die E-Rechnung
- **Prüfung vor dem Ausstellen**: Pflichtfelder (§ 14 UStG / XRechnung), Datumslogik, Nummern-Eindeutigkeit, IBAN-Prüfsumme, USt-IdNr.-Format und Prüfziffer (deutsche USt-IdNr., ISO 7064 MOD 11,10), Summen- und Rundungsprüfung
- **Rechnungsliste** mit Suche, Filter (Offen / Überfällig / Bezahlt / Ausgestellt / Entwürfe) und Jahresübersicht (netto/brutto, offene und überfällige Beträge; bei § 19 UStG Fortschritt zur 100.000-€-Grenze und – bei hinterlegtem Vorjahresumsatz – zur 25.000-€-Grenze); überfällige unbezahlte Rechnungen werden rot markiert; Entwürfe sind editierbar und löschbar, ausgestellte Rechnungen bleiben unverändert (Kopie oder Storno als neuer Entwurf möglich)
- **Datensicherung**: vollständiger JSON-Export/-Import (Firmendaten, Kunden, Leistungsvorlagen, Rechnungen inkl. XML und PDF), Erinnerung nach 30 Tagen ohne Backup sowie **Jahresarchiv** als ZIP (XML, PDF und CSV-Übersicht je Jahr)
- **Free / Pro**: Free stellt bis zu 3 Rechnungen pro Kalendermonat aus; Pro hebt das Limit auf und schaltet das Firmenlogo auf Rechnung/PDF frei. Aktivierung über Lizenzschlüssel (Creem-Proxy).
- **Sechs Oberflächensprachen** (Deutsch, Englisch, Spanisch, Französisch, Japanisch, Chinesisch) – folgt der Browsersprache, fällt sonst auf Deutsch zurück; Rechnungsdokumente (PDF/XML) bleiben deutsch, lokale Verarbeitung, minimalistische Berechtigungen

## Zwei lokale Ausgabedateien

| Datei | Inhalt |
|---|---|
| `RE-2026-0001_Rechnung_Muster_AG.xml` | XRechnung 3.0, UBL 2.1, EN 16931-konforme Struktur inkl. Steueraufschlüsselung, Zahlungsangaben und elektronischer Adressen |
| `RE-2026-0001_Rechnung_Muster_AG.pdf` | Lesbares A4-PDF mit Positionstabelle, Summen, Zahlungsinformationen und Seitenzahlen (mehrseitig) |

Hinweis: ZUGFeRD (PDF/A-3 mit eingebettetem CII-XML) ist für eine spätere Version vorgesehen; diese Version erzeugt XRechnung-XML plus separates PDF.

## Datenschutz & Berechtigungen

| Berechtigung | Zweck |
|---|---|
| `storage` | Firmendaten, Kunden, Nummernzähler, Einstellungen lokal speichern |
| `unlimitedStorage` | Größere lokale Bestände (Logo, Rechnungsdaten) |
| `downloads` | XML/PDF/Backup herunterladen |
| `host_permissions: https://api.annmax1983.com/*` | Ausschließlich Lizenzaktivierung und -prüfung |

- Keine Content-Scripts, kein Zugriff auf Webseiten, keine `tabs`-/`scripting`-Berechtigung
- Keine Netzwerkanfragen außer der Lizenzprüfung (nur bei vorhandenem Lizenzschlüssel; Free-Nutzer lösen keine Anfrage aus)
- Kein Remote-Code; alle Skripte und `pdf-lib` sind lokal gebündelt (CSP `script-src 'self'`)

## Entwicklung

```bash
npm install
npm test          # node --test tests/*.test.mjs
npm run locales   # _locales/<lang>/messages.json aus scripts/locales-data.mjs erzeugen
npm run locales:check  # sechs Locales prüfen (Keys, Platzhalter, Längen)
npm run icons     # Icons aus scripts/icons.js rendern
npm run build     # publish/erechnung-studio-v<version>.zip
```

### Projektstruktur

```
manifest.json  background.js  license.js
_locales/      de/ en/ es/ fr/ ja/ zh_CN/ messages.json
popup/         popup.html popup.css popup.js
app/           app.html app.css app.js
lib/           format.js calc.js iban.js vatid.js numbering.js validate.js girocode.js insights.js
               xml-ubl.js pdf.js storage.js backup.js quota.js zip-store.js i18n.js
               vendor/pdf-lib.min.js vendor/qrcode.js
icons/         icon16/32/48/128/220.png
scripts/       build.js icons.js make-locales.mjs locales-data.mjs
tests/         *.test.mjs fixtures/
store-listing/ de.txt en.txt es.txt fr.txt ja.txt zh_CN.txt
```

- **lib/format.js** – deutsche Formatierung/Parsing, Beträge in ganzen Cent
- **lib/calc.js** – Positions- und Steuerberechnung (kaufmännische Rundung auf Cent)
- **lib/numbering.js** – Nummernformat `{YYYY} {YY} {NNNN} {NNN} {NN} {N}`, Zähler pro Jahr
- **lib/validate.js** – Pflichtfeld-, Datums-, IBAN- und Steuerprüfung; **lib/vatid.js** – USt-IdNr.-Format und Prüfziffer (DE)
- **lib/xml-ubl.js** – XRechnung-3.0-UBL-Serialisierung (CustomizationID/ProfileID/Version zentral)
- **lib/pdf.js** – PDF-Rendering mit `pdf-lib` (Helvetica/WinAnsi, mehrseitig) inkl. Zahlungserinnerung
- **lib/insights.js** – Überfälligkeit, Kundenhistorie, Backup-Erinnerung, § 19-Grenzen
- **lib/storage.js** – `chrome.storage.local` + IndexedDB für Rechnungen und Dateien
- **lib/backup.js**, **lib/quota.js** – Backup-Serialisierung, Monatslimit (Europe/Berlin)
- **lib/girocode.js** – EPC069-12-Payload für den GiroCode; **lib/zip-store.js** – eigener ZIP-Writer für das Jahresarchiv
- **lib/i18n.js** – Oberflächensprachen über `chrome.i18n` (`data-i18n*`-Attribute, `tf()` mit deutschem Fallback); Texte zentral in **scripts/locales-data.mjs**

## Tests

`npm test` deckt ab:

- Betrags-/Mengenparsing, Formatierung, Datums- und IBAN-Helfer
- Positions- und Steuerberechnung inkl. Mischsätzen, Rundungsgrenzen, § 19 UStG und Reverse Charge (Kategorie AE)
- Nummernformat, Jahreswechsel, Eindeutigkeit, Überspringen belegter Nummern, Zählerabgleich bei manueller Nummer
- Pflichtfeldprüfung, Datumslogik, Kleinunternehmer-/Reverse-Charge-Konflikte, Buyer-Reference-Fallback
- XML-Struktur, Elementreihenfolge, Escaping, Steuerkategorien S/Z/E/AE, IBAN-Normalisierung, Käuferkontakt
- PDF-Textextraktion (pdf.js), Mehrseitigkeit, § 19- und Reverse-Charge-Hinweis, ungültige Zeichen
- Backup-Roundtrip (inkl. Vorlagen, abwärtskompatibel), Monatszähler in Europe/Berlin
- Storno (negative Summen, Typ 381, BillingReference, PDF, Steuerfall-Übernahme), GiroCode-Payload und QR-Decode-Test (jsQR), ZIP-Archiv, Zahlungserinnerung (PDF-Inhalt inkl. GiroCode)
- Überfälligkeit, Statuslogik, Kundenhistorie/offene Beträge, Backup-Erinnerung, § 19-Grenzen, deutsche USt-IdNr.-Prüfziffer (Warnung ohne Blockade)
- Oberflächenlokalisierung: sechs Locales mit identischen Keys und Platzhaltern, Längenlimits, Abgleich aller in HTML/JS verwendeten Keys, `tf()`-Fallback
- Hinweis: `qrcode-generator` (MIT) und `pdf-lib` sind lokal unter `lib/vendor/` gebündelt; `jsqr`/`qrcode-generator` werden nur für Tests bzw. Build benötigt

## Rechtlicher Hinweis

Die Software unterstützt bei der Erstellung von Rechnungen und prüft Pflichtfelder und Summen. Sie ersetzt keine Steuer- oder Rechtsberatung. Für die gesetzlichen Aufbewahrungsfristen und die korrekte Archivierung der XML-Dateien ist der Anwender verantwortlich. Prüfe Rechnungen im Zweifel mit deinem Steuerberater.
