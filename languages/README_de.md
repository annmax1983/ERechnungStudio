# E-Rechnung Studio — XRechnung & PDF

[English](../README.md) | Deutsch | [Español](README_es.md) | [Français](README_fr.md) | [日本語](README_ja.md) | [中文](README_zh.md)

Chrome-Erweiterung (Manifest V3) zum Erstellen von **XRechnung 3.0 (UBL 2.1 / EN 16931)** und lesbaren **Rechnungs-PDFs** direkt im Browser. Alle Daten – Firmendaten, Kunden, Rechnungen, XML- und PDF-Dateien – bleiben lokal auf dem Gerät. Kein Konto, kein Upload, keine Telemetrie.

Für Freelancer, Selbstständige und kleine Betriebe, die Rechnungen an Geschäftskunden und öffentliche Auftraggeber stellen – ohne monatliche Buchhaltungssoftware zu abonnieren.

> Chrome / Edge · Manifest V3 · Lokale Verarbeitung · Minimale Berechtigungen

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
- **Sechs Oberflächensprachen** (Deutsch, Englisch, Spanisch, Französisch, Japanisch, Chinesisch) – folgt der Browsersprache, fällt sonst auf Deutsch zurück; Rechnungsdokumente (PDF/XML) bleiben deutsch, lokale Verarbeitung, minimalistische Berechtigungen

## Free / Pro

- **Free**: bis zu 3 Rechnungen pro Kalendermonat – alle Kernfunktionen inklusive.
- **Pro**: unbegrenzt viele Rechnungen und Firmenlogo auf Rechnung und PDF. Aktivierung mit Lizenzschlüssel.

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

## Rechtlicher Hinweis

Die Software unterstützt bei der Erstellung von Rechnungen und prüft Pflichtfelder und Summen. Sie ersetzt keine Steuer- oder Rechtsberatung. Für die gesetzlichen Aufbewahrungsfristen und die korrekte Archivierung der XML-Dateien ist der Anwender verantwortlich. Prüfe Rechnungen im Zweifel mit deinem Steuerberater.

## Kontakt

- Website: <https://annmax1983.com/extensions/erechnung>
- Feedback: <mailto:support@annmax1983.com>
