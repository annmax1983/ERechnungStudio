# E-Rechnung Studio — XRechnung & PDF

[English](../README.md) | [Deutsch](README_de.md) | [Español](README_es.md) | Français | [日本語](README_ja.md) | [中文](README_zh.md)

Extension Chrome (Manifest V3) permettant de créer des **XRechnung 3.0 (UBL 2.1 / EN 16931)** et des **PDF de factures** lisibles directement dans le navigateur. Toutes les données — coordonnées de l'entreprise, clients, factures, fichiers XML et PDF — restent sur votre appareil. Sans compte, sans envoi, sans télémétrie.

Pour les freelances, indépendants et petites entreprises qui facturent des clients professionnels et des organismes publics, sans souscrire à un logiciel de comptabilité mensuel.

> Chrome / Edge · Manifest V3 · Traitement local · Autorisations minimales

## Fonctionnalités

- **Coordonnées de l'entreprise et coordonnées bancaires** : expéditeur, interlocuteur, numéro fiscal/numéro de TVA, IBAN/BIC, conditions de paiement, format de numérotation
- **Gestion des clients** : créer, modifier et rechercher des clients ; leurs données sont reprises en instantané dans la facture lors de l'émission ; historique des factures et montants ouverts et échus par client
- **Modèles de prestation** : enregistrez une fois les lignes récurrentes et insérez-les dans l'éditeur d'un clic
- **Éditeur de factures** avec aperçu en direct (A4), aperçu réel du PDF (« Voir le PDF ») et totaux en direct
  - Lignes avec description, quantité (décimales), unité, prix unitaire, taux de TVA (19 %, 7 %, 0 %)
  - Date ou période de prestation, date d'échéance, référence de commande, référence acheteur/Leitweg-ID
  - Régime des petites entreprises (§ 19 UStG) : TVA 0 %, catégorie de taxe E, mention automatique
  - Autoliquidation (B2B UE / § 13b UStG) : TVA 0 %, catégorie de taxe AE avec VATEX-EU-AE, vérifie le numéro de TVA du vendeur et du client
  - **Facture d'annulation (Storno)** : annule une facture émise (type de facture 381, quantités/montants négatifs, référence à la facture d'origine, nouvelle mention) ; la facture d'origine reste inchangée et porte la mention « Annulée ». Les annulations ne consomment pas de quota Free.
- **Émettre et télécharger** : attribue le numéro de facture (saute les numéros déjà utilisés, ajuste le compteur en cas de saisie manuelle), génère `<numéro>_Rechnung_<client>.xml` (XRechnung 3.0 UBL) et `<numéro>_Rechnung_<client>.pdf`, et conserve les deux localement de manière immuable
- **GiroCode dans le PDF** : QR code de paiement SEPA (EPC069-12) avec montant et motif, lisible par les applications bancaires
- **Rappel de paiement** : pour les factures ouvertes, en PDF d'une page avec référence de facture, montant restant dû, nouvelle échéance (7 jours), coordonnées bancaires et GiroCode — sans incidence sur la facture électronique
- **Contrôles avant émission** : champs obligatoires (§ 14 UStG / XRechnung), logique des dates, unicité des numéros, somme de contrôle IBAN, format et chiffre de contrôle du numéro de TVA (numéro de TVA allemand, ISO 7064 MOD 11,10), contrôle des totaux et des arrondis
- **Liste des factures** avec recherche, filtres (Ouvertes / Échues / Payées / Émises / Brouillons) et synthèse annuelle (net/brut, montants ouverts et échus ; pour § 19 UStG, progression vers le seuil de 100 000 € et — si le chiffre d'affaires de l'année précédente est renseigné — vers celui de 25 000 €) ; les factures échues non payées sont signalées en rouge ; les brouillons sont modifiables et supprimables, les factures émises restent inchangées (copie ou annulation possible comme nouveau brouillon)
- **Sauvegarde** : export/import JSON complet (coordonnées, clients, modèles de prestation, factures avec XML et PDF), rappel après 30 jours sans sauvegarde et **archive annuelle** en ZIP (XML, PDF et synthèse CSV par année)
- **Six langues d'interface** (allemand, anglais, espagnol, français, japonais, chinois) — suit la langue du navigateur, sinon allemand ; les documents de facture (PDF/XML) restent en allemand ; traitement local, autorisations minimales

## Free et Pro

- **Free** : jusqu'à 3 factures par mois calendaire, toutes les fonctions essentielles incluses.
- **Pro** : factures illimitées et logo de l'entreprise sur la facture et le PDF. Activation par clé de licence.

## Deux fichiers de sortie locaux

| Fichier | Contenu |
|---|---|
| `RE-2026-0001_Rechnung_Muster_AG.xml` | Structure conforme XRechnung 3.0, UBL 2.1 et EN 16931, avec ventilation des taxes, données de paiement et adresses électroniques |
| `RE-2026-0001_Rechnung_Muster_AG.pdf` | PDF A4 lisible avec tableau des lignes, totaux, informations de paiement et numéros de page (multipage) |

Remarque : ZUGFeRD (PDF/A-3 avec XML CII intégré) est prévu pour une version ultérieure ; cette version produit le XML XRechnung et un PDF séparé.

## Confidentialité et autorisations

| Autorisation | Finalité |
|---|---|
| `storage` | Enregistrer localement les coordonnées de l'entreprise, les clients, le compteur de numéros et les paramètres |
| `unlimitedStorage` | Volumes de données locales plus importants (logo, données de facturation) |
| `downloads` | Télécharger XML/PDF/sauvegarde |
| `host_permissions: https://api.annmax1983.com/*` | Uniquement pour l'activation et la validation de la licence |

- Aucun content script, aucun accès aux sites web, aucune autorisation `tabs`/`scripting`
- Aucune requête réseau hormis la validation de licence (uniquement si une clé est enregistrée ; les utilisateurs Free n'en déclenchent aucune)
- Aucun code distant ; tous les scripts et `pdf-lib` sont intégrés localement (CSP `script-src 'self'`)

## Avis juridique

Le logiciel aide à établir des factures et contrôle les champs obligatoires et les totaux. Il ne remplace pas un conseil fiscal ou juridique. Les délais légaux de conservation et l'archivage correct des fichiers XML relèvent de la responsabilité de l'utilisateur. En cas de doute, vérifiez vos factures avec votre conseiller fiscal.

## Contact

- Site : <https://annmax1983.com/extensions/erechnung>
- Retours : <mailto:support@annmax1983.com>
