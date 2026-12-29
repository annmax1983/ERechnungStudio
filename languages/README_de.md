# E-Rechnung Studio

**XRechnung und Rechnungs-PDF direkt im Browser.**

[English](../README.md) | [中文](README_zh.md) | Deutsch | [Español](README_es.md) | [日本語](README_ja.md) | [Français](README_fr.md)

E-Rechnung Studio ist eine Chrome-/Edge-Erweiterung (Manifest V3), die Rechnungen direkt im Browser erstellt: strukturierte **XRechnung 3.0 (UBL 2.1, EN 16931)** als XML und ein lesbares **A4-PDF**. Firmendaten, Kunden, Rechnungen und die erzeugten Dateien bleiben auf deinem Gerät. Kein Konto, kein Upload, keine Telemetrie.

## Funktionen

- **Firmendaten & Bankverbindung** – Absender, Ansprechpartner, Steuernummer/USt-IdNr., IBAN/BIC, Zahlungsbedingungen und Rechnungsnummernformat.
- **Kundenverwaltung** – Kunden anlegen, bearbeiten und suchen; beim Ausstellen werden die Daten als Snapshot in die Rechnung übernommen. Pro Kunde siehst du Rechnungshistorie und offene Beträge.
- **Leistungsvorlagen** – häufig genutzte Positionen einmal speichern und im Editor mit einem Klick einfügen.
- **Rechnungseditor** mit Live-Vorschau (A4), echter PDF-Vorschau („PDF ansehen“) und Live-Summen:
  - Positionen mit Beschreibung, Menge (Dezimalwerte möglich), Einheit, Einzelpreis und 19 %, 7 % oder 0 % USt.
  - Leistungsdatum oder Leistungszeitraum, Fälligkeitsdatum, Bestellreferenz, Buyer-Referenz/Leitweg-ID.
  - **Kleinunternehmerregelung (§ 19 UStG)**: 0 % USt, Steuerkategorie E, automatischer Hinweistext und optionales Feld für den Vorjahresumsatz zur Prüfung der gesetzlichen Grenzen.
  - **Reverse Charge (EU-B2B / § 13b UStG)**: 0 % USt, Steuerkategorie AE mit `VATEX-EU-AE`, prüft eigene und Kunden-USt-IdNr.
  - **Stornorechnung** – Rechnungsart 381, negative Mengen und Beträge, Bezug auf die Ursprungsrechnung und eigener Hinweistext. Die Ursprungsrechnung bleibt unverändert und wird als „Storniert“ markiert. Stornos verbrauchen kein Free-Kontingent.
- **Ausstellen & herunterladen** – vergibt die Rechnungsnummer (überspringt bereits vergebene Nummern, zieht den Zähler bei manueller Nummer nach), erzeugt `<Nummer>_Rechnung_<Kunde>.xml` und `.pdf` und speichert beides unveränderbar lokal.
- **GiroCode im PDF** – SEPA-Zahlungs-QR-Code (EPC069-12) mit Betrag und Verwendungszweck, von Banking-Apps scanbar.
- **Zahlungserinnerung** – für offene Rechnungen ein einseitiges PDF mit Rechnungsbezug, offenem Betrag, neuer Zahlungsfrist (7 Tage), Bankverbindung und GiroCode.
- **Prüfung vor dem Ausstellen** – Pflichtfelder (§ 14 UStG / XRechnung), Datumslogik, Nummern-Eindeutigkeit, IBAN-Prüfsumme, Format und Prüfziffer der deutschen USt-IdNr. (ISO 7064 MOD 11,10), Summen- und Rundungsprüfung.
- **Rechnungsliste** – Suche, Filter (Offen / Überfällig / Bezahlt / Ausgestellt / Entwürfe), Bezahlt-Status, rote Markierung überfälliger Rechnungen und Jahresübersicht (netto, brutto, offene und überfällige Beträge; Fortschritt zu den § 19-Grenzen, inklusive Vorjahresumsatz, wenn hinterlegt). Entwürfe sind editierbar und löschbar; ausgestellte Rechnungen bleiben unverändert und lassen sich als Kopie oder Storno in einen neuen Entwurf übernehmen.
- **Jahresarchiv & Export** – ZIP je Jahr mit XML, PDF und CSV-Übersicht; vollständiger CSV-Export aller Rechnungen fürs Steuerbüro (21 Spalten, UTF-8 mit BOM); vollständiges JSON-Backup/-Restore inklusive XML und PDF, mit Erinnerung nach 30 Tagen ohne Backup.
- **Sechs Oberflächensprachen** – Deutsch, Englisch, Spanisch, Französisch, Japanisch und Chinesisch. Die Rechnungsdokumente (PDF/XML) bleiben deutsch, passend zum gesetzlichen Text.

## Datenschutz & Berechtigungen

| Berechtigung | Zweck |
|---|---|
| `storage` | Firmendaten, Kunden, Nummernzähler, Einstellungen und Lizenzstatus lokal speichern |
| `unlimitedStorage` | Größere lokale Rechnungsbestände und Firmenlogo |
| `downloads` | XML, PDF, Erinnerung, CSV, ZIP-Archiv und JSON-Backup herunterladen |
| `https://api.annmax1983.com/*` | Ausschließlich Lizenzaktivierung und -prüfung |

- Keine Content-Scripts, kein Zugriff auf besuchte Webseiten, keine `tabs`- oder `scripting`-Berechtigung.
- Keine Analyse, keine Telemetrie, kein Konto. Die kostenlosen Funktionen lösen keine Netzwerkanfrage aus.
- Kein Remote-Code; alle Skripte und `pdf-lib` sind lokal gebündelt (CSP `script-src 'self'`).

## Free vs. Pro

- **Free** – bis zu 3 ausgestellte Rechnungen pro Kalendermonat (Europe/Berlin). Alle Kernfunktionen sind enthalten: Editor, XRechnung-XML und PDF, GiroCode, Storno, Zahlungserinnerung, CSV-Export, Jahresarchiv und Backup. Entwürfe sind unbegrenzt, Stornos zählen nicht zum Kontingent.
- **Pro** – unbegrenzt viele Rechnungen und Firmenlogo auf Rechnung und PDF. Einmalige Lizenz, kein Abo.

Die Lizenz wird höchstens alle zwei Stunden geprüft. Ohne Lizenzschlüssel erfolgt keine Netzwerkanfrage; ist der Lizenzserver nicht erreichbar, arbeitet eine nicht abgelaufene gecachte Lizenz weiter.

## Entwicklung

```bash
npm install
npm test                  # node --test tests/*.test.mjs — 75 Tests
npm run locales           # _locales/<lang>/messages.json aus scripts/locales-data.mjs erzeugen
npm run locales:check     # sechs Locales prüfen (Keys, Platzhalter, Längen)
npm run icons             # icons/icon{16,32,48,128,220}.png rendern
npm run build             # minifizieren, prüfen und publish/erechnung-studio-v<version>.zip schreiben
```

`npm run build` bricht ab, wenn die Versionen auseinanderlaufen, eine im Manifest oder in einer gepackten Seite referenzierte Datei fehlt, einem Locale ein Key fehlt oder ein in HTML/JS genutzter `data-i18n`-Key keine Nachricht hat.

## Store-Screenshots

```bash
node tools/shoot.js
```

Erzeugt fünf 1280×800-Screenshots (Größe für Chrome Web Store und Edge Add-ons), `promo.png` mit 1400×560 und `erechnung-promo.png` mit 440×280. Jeder Screenshot ist die echte Arbeitsbereichsseite, `chrome.*` wird von `tools/harness/mock-chrome.js` beantwortet; Chrome 137+ verweigert `--load-extension` auf der Kommandozeile, die Erweiterung wird also nie tatsächlich installiert. `promo.html` ist die 1400×560-Kachel selbst.

## Seiten

`index.html` (Landingpage) und `privacy-policy.html` werden mit der Store-Listung ausgeliefert. Beide enthalten ihr eigenes sechssprachiges Modell und einen kleinen Renderer. Die Texte liegen in `tools/make-pages.js`; `node tools/make-pages.js` baut beide aus `tools/templates/` neu — bearbeite die Daten, nicht das erzeugte Markup. `promo.html` ist die 1400×560-Werbekachel.

## Projektstruktur

```
manifest.json         MV3-Manifest (Berechtigungen, Icons, Popup, Service Worker)
background.js         Service Worker: öffnet den Arbeitsbereich-Tab
license.js            Lizenz-Client (aktivieren / prüfen / gecachter Fallback)
lib/format.js         deutsche Formatierung/Parsing, Beträge in ganzen Cent
lib/iban.js           IBAN prüfen, formatieren und normalisieren
lib/calc.js           Positions- und Steuerberechnung, Rundung, § 19, Reverse Charge, Storno
lib/numbering.js      Nummernformat und Zähler pro Jahr
lib/validate.js       Pflichtfelder, Datumslogik, Steuerregeln, IBAN- und USt-IdNr.-Prüfung
lib/vatid.js          Format und Prüfziffer der deutschen USt-IdNr. (ISO 7064 MOD 11,10)
lib/xml-ubl.js        XRechnung-3.0-UBL-2.1-Serialisierung
lib/pdf.js            PDF-Rendering mit pdf-lib, GiroCode und Zahlungserinnerung
lib/insights.js       Überfälligkeit, Kundenübersicht, Backup-Erinnerung, § 19-Grenzen
lib/storage.js        chrome.storage.local + IndexedDB für Rechnungen und Dateien
lib/backup.js         vollständiges JSON-Backup und Restore
lib/csv.js            vollständiger Rechnungs-CSV-Export
lib/quota.js          Monatslimit der kostenlosen Version (Europe/Berlin)
lib/girocode.js       EPC069-12-Payload für den GiroCode
lib/zip-store.js      ZIP-Writer für das Jahresarchiv
lib/i18n.js           Oberflächensprachen über chrome.i18n mit deutschem Fallback
lib/vendor/           gebündeltes pdf-lib und qrcode-generator
app/                  Arbeitsbereich: Liste, Editor, Kunden, Einstellungen, Lizenz, Hilfe
popup/                Toolbar-Popup: Einstieg, Kontingent, letzte Rechnungen, Lizenz
_locales/             sechs Oberflächensprachen (erzeugt aus scripts/locales-data.mjs)
icons/                Erweiterungssymbole
scripts/              Build, Icons, Locale-Daten und Generator
tests/                node --test-Suites
store-listing/        sechs Store-Beschreibungen
screenshots/          Store-Screenshots und Promo-Kacheln
tools/                Screenshot-Harness, Seiten-Templates und Generator
languages/            README_de / es / fr / ja / zh
```

## Bekannte Grenzen

- Die Rechnungsdokumente (PDF und XML) bleiben unabhängig von der Oberflächensprache deutsch.
- Diese Version erzeugt XRechnung-XML plus separates PDF. ZUGFeRD (PDF/A-3 mit eingebettetem CII-XML) ist nicht enthalten.
- Es ist kein KoSIT-Validator eingebunden und XRechnung 4.0 noch nicht umgesetzt; prüfe deine XML-Dateien bei Bedarf mit deinem Steuerbüro oder dem offiziellen Validator.
- Die Erweiterung versendet keine Rechnungen per E-Mail und speichert sie nicht in einer Cloud; sie schreibt Dateien in deinen Download-Ordner.
- Desktop-Chrome und Microsoft Edge (Manifest V3, Chrome 116+). Nicht mit Google oder Microsoft verbunden.
- E-Rechnung Studio hilft beim Erstellen und Prüfen von Rechnungen und ist keine Steuer- oder Rechtsberatung. Für gesetzliche Aufbewahrungsfristen und die korrekte Archivierung bleibst du verantwortlich.

Mehr Werkzeuge und Support: https://annmax1983.com/extensions/erechnung
