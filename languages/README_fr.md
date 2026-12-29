# E-Rechnung Studio

**XRechnung et PDF de facture, dans votre navigateur.**

[English](../README.md) | [中文](README_zh.md) | [Deutsch](README_de.md) | [Español](README_es.md) | [日本語](README_ja.md) | Français

E-Rechnung Studio est une extension Chrome / Edge (Manifest V3) qui crée des factures directement dans le navigateur : XML **XRechnung 3.0 (UBL 2.1, EN 16931)** structuré et **PDF A4** lisible. Les données d’entreprise, clients, factures et fichiers générés restent sur votre appareil. Sans compte, sans envoi, sans télémétrie.

## Ce qu’elle fait

- **Données d’entreprise et compte bancaire** — émetteur, personne de contact, numéro fiscal / numéro de TVA, IBAN/BIC, conditions de paiement et format de numérotation.
- **Clients** — créer, modifier et rechercher des clients ; leurs données sont copiées dans la facture au moment de l’émission. Chaque client affiche son historique de factures et les montants ouverts.
- **Modèles de prestation** — enregistrez une fois vos lignes récurrentes et insérez-les dans l’éditeur en un clic.
- **Éditeur de factures** avec aperçu A4 en direct, vrai aperçu PDF et totaux en direct :
  - Lignes avec description, quantité (décimales acceptées), unité, prix unitaire et TVA de 19 %, 7 % ou 0 %.
  - Date ou période de prestation, échéance, référence de commande, référence acheteur / Leitweg-ID.
  - **Régime des micro-entreprises (§ 19 UStG)** : TVA 0 %, catégorie E, mention automatique et champ facultatif de chiffre d’affaires de l’année précédente pour le contrôle du seuil légal.
  - **Autoliquidation (B2B UE / § 13b UStG)** : TVA 0 %, catégorie AE avec `VATEX-EU-AE`, vérifie les deux numéros de TVA.
  - **Factures d’annulation (Storno)** — type 381, quantités et montants négatifs, référence à la facture d’origine et mention propre. L’original reste intact et est marqué comme annulé. Les annulations ne consomment pas le quota gratuit.
- **Émettre et télécharger** — attribue le numéro (saute ceux déjà utilisés et avance le compteur après un numéro saisi à la main), écrit `<numéro>_Rechnung_<client>.xml` et `.pdf`, et conserve les deux de manière immuable sur votre appareil.
- **GiroCode dans le PDF** — QR code de paiement SEPA (EPC069-12) avec montant et motif, lisible par les applications bancaires.
- **Rappel de paiement** — pour les factures ouvertes, un PDF d’une page avec la référence de facture, le montant dû, une nouvelle échéance à sept jours, les coordonnées bancaires et le GiroCode.
- **Contrôles avant émission** — champs obligatoires (§ 14 UStG / XRechnung), logique des dates, doublons de numéros, clé IBAN, format et chiffre de contrôle du numéro de TVA allemand (ISO 7064 MOD 11,10), totaux et arrondis.
- **Liste des factures** — recherche, filtres (Ouvertes / En retard / Payées / Émises / Brouillons), statut payé, retard en rouge et aperçu annuel (net, brut, montants ouverts et en retard ; progression du seuil § 19, avec le chiffre d’affaires de l’année précédente s’il est renseigné). Les brouillons se modifient et se suppriment ; les factures émises restent inchangées et peuvent être copiées ou annulées dans un nouveau brouillon.
- **Archive annuelle et export** — un ZIP par année avec XML, PDF et aperçu CSV ; export CSV complet de toutes les factures pour votre comptable (21 colonnes, UTF-8 avec BOM) ; sauvegarde/restauration JSON complète avec XML et PDF, et rappel si aucune sauvegarde n’a été faite depuis 30 jours.
- **Six langues d’interface** — allemand, anglais, espagnol, français, japonais et chinois. Les documents de facture (PDF et XML) restent en allemand, conformément au texte légal.

## Confidentialité et autorisations

| Autorisation | À quoi elle sert |
|---|---|
| `storage` | Enregistrer localement les données d’entreprise, clients, compteurs, réglages et état de licence |
| `unlimitedStorage` | Données de factures locales plus volumineuses et logo de l’entreprise |
| `downloads` | Télécharger XML, PDF, rappel, CSV, archive ZIP et sauvegarde JSON |
| `https://api.annmax1983.com/*` | Activation et validation de licence uniquement |

- Pas de content script, pas d’accès aux pages que vous consultez, pas d’autorisation `tabs` ni `scripting`.
- Aucune analyse, aucune télémétrie, aucun compte. Les fonctions gratuites ne font aucune requête réseau.
- Aucun code distant : tous les scripts et `pdf-lib` sont inclus dans le paquet (CSP `script-src 'self'`).

## Gratuit vs Pro

- **Gratuit** — jusqu’à 3 factures émises par mois calendaire (Europe/Berlin). Toutes les fonctions essentielles sont incluses : éditeur, XML XRechnung et PDF, GiroCode, Storno, rappel de paiement, export CSV, archive annuelle et sauvegarde. Les brouillons sont illimités et les annulations ne consomment pas le quota.
- **Pro** — factures illimitées et logo d’entreprise sur la facture et le PDF. Licence unique, sans abonnement.

La licence est vérifiée au plus toutes les deux heures. Sans clé de licence, aucune requête réseau n’est faite ; si le serveur est injoignable, une licence en cache non expirée continue de fonctionner.

## Compilation

```bash
npm install
npm test                  # node --test tests/*.test.mjs — 75 tests
npm run locales           # régénérer _locales/<lang>/messages.json depuis scripts/locales-data.mjs
npm run locales:check     # vérifier les six langues (clés, espaces réservés, longueurs)
npm run icons             # générer icons/icon{16,32,48,128,220}.png
npm run build             # minifier, vérifier et écrire publish/erechnung-studio-v<version>.zip
```

`npm run build` refuse de produire le paquet si les versions diffèrent, si un fichier référencé par le manifest ou une page empaquetée manque, si une langue n’a pas une clé ou si une clé `data-i18n` utilisée en HTML/JS n’a pas de message.

## Captures pour la boutique

```bash
node tools/shoot.js
```

Produit cinq captures 1280×800 (taille Chrome Web Store et Edge Add-ons), `promo.png` en 1400×560 et `erechnung-promo.png` en 440×280. Chaque capture est la vraie page de l’espace de travail avec `chrome.*` servi par `tools/harness/mock-chrome.js` ; Chrome 137+ refuse `--load-extension` en ligne de commande, l’extension n’est donc jamais réellement installée. `promo.html` est la tuile 1400×560 elle-même.

## Pages

`index.html` (page de présentation) et `privacy-policy.html` sont livrés avec la fiche de la boutique. Les deux portent leur propre modèle en six langues et un petit moteur de rendu. Les textes se trouvent dans `tools/make-pages.js` ; lancez `node tools/make-pages.js` pour régénérer les deux depuis `tools/templates/` — modifiez les données, pas le balisage généré. `promo.html` est la tuile promotionnelle 1400×560.

## Structure

```
manifest.json         manifest MV3 (autorisations, icônes, popup, service worker)
background.js         service worker : ouvre l’onglet de l’espace de travail
license.js            client de licence (activer / valider / cache)
lib/format.js         formatage et analyse allemands, montants en centimes entiers
lib/iban.js           validation, formatage et normalisation IBAN
lib/calc.js           calcul des lignes et taxes, arrondi, § 19, autoliquidation, Storno
lib/numbering.js      format de numérotation et compteurs par année
lib/validate.js       champs obligatoires, dates, règles fiscales, IBAN et numéro de TVA
lib/vatid.js          format et chiffre de contrôle du numéro de TVA allemand (ISO 7064 MOD 11,10)
lib/xml-ubl.js        sérialisation XRechnung 3.0 UBL 2.1
lib/pdf.js            PDF avec pdf-lib, GiroCode et rappel de paiement
lib/insights.js       retards, résumés clients, rappel de sauvegarde, seuils § 19
lib/storage.js        chrome.storage.local + IndexedDB pour factures et fichiers
lib/backup.js         sauvegarde et restauration JSON complètes
lib/csv.js            export CSV de toutes les factures
lib/quota.js          quota mensuel gratuit (Europe/Berlin)
lib/girocode.js       charge utile GiroCode EPC069-12
lib/zip-store.js      écrivain ZIP pour l’archive annuelle
lib/i18n.js           interface en six langues via chrome.i18n avec repli en allemand
lib/vendor/           pdf-lib et qrcode-generator inclus
app/                  espace de travail : liste, éditeur, clients, réglages, licence, aide
popup/                popup de barre : entrée, quota, factures récentes, licence
_locales/             six langues d’interface (générées depuis scripts/locales-data.mjs)
icons/                icônes de l’extension
scripts/              build, icônes, données et générateur de langues
tests/                suites node --test
store-listing/        six descriptions de boutique
screenshots/          captures et tuiles promotionnelles
tools/                harnais de captures, modèles et générateur de pages
languages/            README_de / es / fr / ja / zh
```

## Limites connues

- Les documents de facture (PDF et XML) restent en allemand, quelle que soit la langue de l’interface.
- Cette version produit un XML XRechnung et un PDF séparé. ZUGFeRD (PDF/A-3 avec XML CII intégré) n’est pas inclus.
- Aucun validateur KoSIT n’est intégré et XRechnung 4.0 n’est pas encore implémenté ; vérifiez vos XML avec votre comptable ou le validateur officiel si vous avez besoin d’une validation formelle.
- L’extension n’envoie pas les factures par e-mail et ne les stocke pas dans le cloud ; elle écrit les fichiers dans votre dossier Téléchargements.
- Chrome et Microsoft Edge sur ordinateur (Manifest V3, Chrome 116+). Sans lien avec Google ou Microsoft.
- E-Rechnung Studio aide à créer et vérifier des factures ; il ne s’agit pas de conseil fiscal ou juridique. La conservation et l’archivage légaux des factures restent à votre charge.

Plus d’outils et de support : https://annmax1983.com/extensions/erechnung
