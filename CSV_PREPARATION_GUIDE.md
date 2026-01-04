# Préparer un export CSV d’opérations bancaires pour BilanAnalyser

Ce guide explique :
1) **où récupérer** votre export d’opérations (CSV) dans quelques banques/néobanques,  
2) **comment choisir la période**,
3) **quoi garder / quoi supprimer** dans le CSV (colonnes sensibles ou inutiles),  
4) **comment uploader** le fichier dans BilanAnalyser.

> Bonne nouvelle : pour une **catégorisation fiable**, BilanAnalyser a justement besoin de colonnes comme **catégorie / sous‑catégorie / contrepartie / référence**.  
> L’idée n’est donc pas de “déshabiller” le CSV, mais de **retirer uniquement ce qui est inutile ou non nécessaire**.

---

## Table des matières

- [1) Les colonnes utiles (à conserver)](#toc-1)
- [2) Choisir la période (avant l’export)](#toc-2)
- [3) Télécharger / exporter le CSV (exemples)](#toc-3)
- [4) Comment Importer dans BilanAnalyser le fichier dans BilanAnalyser](#toc-4)
- [5) Supprimer les colonnes sensibles / non utilisées](#toc-5)
  - [5.1 Ce que vous pouvez supprimer sans impact](#toc-5-1)
  - [5.2 Ce que vous devez garder (catégorisation)](#toc-5-2)
  - [5.3 Exemple concret (CSV fourni)](#toc-5-3)
- [6) Format du fichier (problèmes fréquents)](#toc-6)
- [7) Comment “nettoyer” vite (Excel / Google Sheets)](#toc-7)
- [8) Checklist “avant envoi” (10 secondes)](#toc-8)

---

<a id="toc-1"></a>
## 1) Les colonnes utiles (à conserver)

BilanAnalyser fonctionne mieux quand il dispose des signaux suivants :

### Indispensables (toujours)
- **Date d’opération** (ou date de valeur)
- **Montant** (débit/crédit)
- **Devise**

### Pour la catégorisation (fortement recommandé)
- `category` (ou équivalent : *Catégorie*, *Catégorie de trésorerie*)
- `subCategory` (ou équivalent : *Sous‑catégorie*)
- `counterparty` (ou équivalent : *Nom de la contrepartie*, *Bénéficiaire*, *Commerçant*)
- `reference` (ou équivalent : *Libellé*, *Description*, *Motif*, *Référence*)

> Remarque : certains exports n’ont pas de colonne “référence” explicite.  
> Dans ce cas, **la contrepartie suffit** souvent, mais si vous avez une colonne “libellé/description”, gardez‑la : elle améliore la précision.

---

<a id="toc-2"></a>
## 2) Choisir la période (avant l’export)

Choisissez une période cohérente avec votre objectif — **la période analysée correspond aux opérations incluses dans le CSV** (l’application analysera tout ce qu’elle trouve dans le fichier).  
Astuce : le choix se fait donc au moment de l’export (6, 12, 16, 24 mois, etc.), dans la limite de **2 ans** maximum pour le moment.

- **6 mois** : diagnostic rapide / tendance récente
- **12 mois** : vision “année” (souvent le plus parlant)
- **16–24 mois** : comparer l’évolution, repérer la saisonnalité, confirmer une tendance
- **Trimestriel** : pratique si vous suivez la TVA au trimestre (ou si vous voulez un point régulier)
- **Mensuel** : pour un suivi fin (pilotage mois par mois)

Conseils :
- Prenez des dates **début/fin inclusives** (ex. **01/01/2025 → 31/12/2025**).
- Si votre banque propose “date d’opération” et “date de valeur”, préférez **date d’opération** (plus intuitive).
- Si vous hésitez : commencez par 12 mois. C’est le meilleur compromis.
---

<a id="toc-3"></a>
## 3) Télécharger / exporter le CSV (exemples)

### A) Qonto (web)
Qonto permet d’exporter vos transactions depuis la section **Transactions**. Selon vos options, vous pouvez choisir un export **minimal** (peu de colonnes) ou un export **plus complet**.

Chemin typique :
- Ouvrir l’onglet **Transactions**
- Cliquer sur **Exporter**
- Sélectionner :
  - le **format** : CSV (recommandé) ou Excel
  - la **période** (dates de début/fin)
- Optionnel : choisir l’export **“Simple data”** (export minimal : date / contrepartie / montant)

> Pour BilanAnalyser, privilégiez l’export **complet** si vous souhaitez conserver les colonnes utiles à la catégorisation (catégorie, sous-catégorie, référence), lorsqu’elles sont disponibles.

### B) Shine (web / mobile)
Shine permet d’exporter vos opérations via l’espace **Comptabilité** (export comptable) et, selon les écrans, via l’historique des transactions.

Chemins typiques :
- **Mobile** : *Plus* → *Comptabilité* → *Export comptable*
- **Web** : onglet *Comptabilité* → *Exporter* / *Générer un export*
- Vous pouvez aussi (selon l’offre) faire un export ponctuel ou planifier des exports réguliers.

### C) Revolut Business (web)
Revolut Business permet de générer des **statements** (relevés) en filtrant par dates, puis de télécharger un export (souvent disponible en **CSV**).

Chemin typique :
- *Home* → menu “…” (ou *More*)
- **Statements**
- **Transaction statement** → choisir la période → **Generate**
- Télécharger en **CSV** (si proposé)

Note : selon votre configuration, certaines données peuvent aussi être exportées depuis les écrans **Expenses** (dépenses) avec un filtre de période.

### D) BNP Paribas (banque “classique”, web)
Depuis l’Espace Client, BNP propose généralement un téléchargement des opérations depuis la rubrique des comptes.

Chemin typique :
- Espace Client → **Comptes et Contrats**
- Choisir le compte
- Ouvrir le détail
- **Télécharger mes opérations** → choisir la période → télécharger

### E) Autres banques (principe général)
Dans votre espace client, cherchez un bouton ou menu contenant :
- **Transactions**, **Historique**, **Exporter**, **Télécharger mes opérations**, **Relevé**

Puis :
- Choisissez une **période**
- Téléchargez en **CSV** (ou **Excel**, puis ré-enregistrez en CSV si nécessaire)

---

<a id="toc-4"></a>
## 4) Comment Importer dans BilanAnalyser le fichier dans BilanAnalyser

- Ouvrez l’interface BilanAnalyser (page d’accueil / dashboard).
- Cliquez sur **Importer un CSV** (ou **Choisir un fichier**).
- Sélectionnez votre fichier CSV (tel que téléchargé depuis votre banque, éventuellement après suppression des colonnes inutiles).
- Lancez l’analyse.

BilanAnalyser gère automatiquement :
- la reconnaissance des colonnes (dates, montants, devise, TVA, contrepartie, catégories…),
- les variations de formats (selon l’export bancaire),
- et les étapes “flexibles” sont **assistées par une IA locale** (aucune donnée envoyée à des services tiers).

Une fois terminé, vous pouvez télécharger :
- le rapport (HTML/PDF),
- l’export **Excel (XLSX)**.

> À noter : le traitement est **one-shot** et les fichiers générés sont **purgés automatiquement** après une courte rétention (ex. quelques semaines, selon configuration).

---

<a id="toc-5"></a>
## 5) Supprimer les colonnes sensibles / non utilisées (sans casser la catégorisation) 

### 5.1 Ce que vous pouvez supprimer sans impact (le plus souvent) 
- **Solde**
- **Statut**
- Colonnes “doublons” de dates :
  - si vous gardez les dates **local**, vous pouvez supprimer les colonnes **UTC**
- Colonnes purement techniques (IDs internes, métadonnées)

### 5.2 Ce que vous devez garder (catégorisation) 
Conservez dès que présent :
- **Catégorie / Sous‑catégorie**
- **Nom de la contrepartie**
- **Référence / Libellé / Description** (si présent)

### 5.3 Exemple concret (CSV fourni) 
Votre fichier d’exemple contient ces colonnes :
- `Statut`
- `Date de la valeur (UTC)` / `Date de la valeur (local)`
- `Date de l'opération (UTC)` / `Date de l'opération (local)`
- `Montant total (TTC)` / `Montant total (TTC) (local)`
- `Solde`
- `Devise`
- `Montant total de la TVA`
- `Nom de la contrepartie`
- `Catégorie de trésorerie`
- `Sous-catégorie de trésorerie`

Recommandation “propre" :
- ✅ **Garder** : `Date de l'opération (local)`, `Montant total (TTC) (local)`, `Montant total de la TVA` , `Devise`, `Nom de la contrepartie`, `Catégorie de trésorerie`, `Sous-catégorie de trésorerie`
- ❌ **Supprimer** : `Solde`, `Statut`, colonnes `(...UTC)` (si vous gardez déjà les colonnes local), et doublons inutiles

---

<a id="toc-6"></a>
## 6) Format du fichier (problèmes fréquents) 

### Séparateur
- Beaucoup de banques en France exportent en CSV **séparé par `;`** (point‑virgule).  
- D’autres utilisent `,` (virgule).

### Décimales
- Fréquent : `-17,42` (virgule décimale).  
- C’est acceptable : l’important est d’avoir un format cohérent.

### Encodage (accents)
- Certains exports sont en **Windows‑1252 / Latin‑1** (c’est courant).
- Si vous avez le choix, enregistrez en **CSV UTF‑8** (plus robuste pour les accents).

### Format de date (pas besoin de modifier)

BilanAnalyser accepte plusieurs formats de dates. Vous pouvez donc **laisser le format tel qu’il sort de votre banque**.

Formats généralement supportés (selon export) :
- `JJ/MM/AAAA` (ex. `31/12/2025`)
- `AAAA-MM-JJ` (ex. `2025-12-31`)
- `JJ-MM-AAAA` (ex. `31-12-2025`)
- Date + heure (ex. `2025-12-31 14:35`)

Conseil :
- Si votre export contient **deux dates** (ex. *date d’opération* et *date de valeur*), gardez-les telles quelles : l’application utilisera la plus pertinente selon le cas.

---

<a id="toc-7"></a>
## 7) Comment “nettoyer” vite (Excel / Google Sheets) 

### Avec Excel
1. Ouvrez le CSV.
2. Supprimez les colonnes inutiles (ex. `Solde`, `Statut`, dates UTC si non utilisées).
3. **Ne supprimez pas** `Nom de la contrepartie` / `Catégorie` / `Sous‑catégorie` (elles aident la catégorisation).
4. Enregistrez en **CSV** (idéalement **CSV UTF‑8** si l’option existe).

### Avec Google Sheets
1. Importer le CSV (Google Drive → ouvrir avec Sheets)
2. Supprimer les colonnes inutiles
3. Fichier → Télécharger → **Valeurs séparées par des virgules (.csv)**

---

<a id="toc-8"></a>
## 8) Checklist “avant envoi” (10 secondes) 

- [ ] La période est correcte (export filtré ou filtre dans BilanAnalyser)
- [ ] Le fichier contient : **date + montant + devise**
- [ ] Le fichier contient (si disponible) : **category / subCategory / counterparty / reference**
- [ ] J’ai supprimé les colonnes inutiles (solde, statut, doublons UTC…)
- [ ] Le CSV s’ouvre bien dans Excel/Sheets


## Annexe — Format et validation du fichier extra‑comptable (`detail_charges_extra.json`)

Lorsque vous souhaitez fournir des informations complémentaires (charges, lignes externes, justifications) à l'analyse, l'application accepte un fichier JSON appelé classiquement `detail_charges_extra.json` (ou un upload nommé `extra`). Voici les règles et exemples pour préparer ce fichier afin qu'il soit accepté par l'application.

### 1) But et usages
- Ce fichier permet d'ajouter des lignes complémentaires à la simulation (charges extra‑comptables, quotes‑part, justificatifs chiffrés, etc.).
- L'application peut charger :
  - un **tableau** d'objets (liste de lignes), ou
  - un **objet** contenant une propriété `lignes` (et optionnellement `total`).

### 2) Règles générales de validation
- Taille maximale : 1 MB (le contenu est lu avec une limite pour éviter les fichiers trop volumineux).
- Encodage recommandé : UTF‑8.
- Le JSON doit contenir soit :
  - une racine de type `Array` (liste de lignes) ;
  - ou une racine `Object` contenant au moins `lignes` (tableau) :
    {
    "total": 1234.56,              // optionnel (sera recalculé si manquant)
    "lignes": [ { ... }, { ... } ]
    }
- Pour chaque ligne (élément) les champs attendus :
  - `categorie` : chaîne (obligatoire, non vide)
  - `montant` : nombre > 0 (obligatoire)
  - `explication` : chaîne (optionnel)

> Si une ligne ne respecte pas ces contraintes (ex. `montant` manquant ou ≤ 0, `categorie` vide), la validation renverra une erreur indiquant l'index de la ligne posant problème.

### 3) Variantes de noms de colonnes acceptées (tolérance)
L'outil est tolérant : il accepte plusieurs variantes de noms pour les champs et les normalise automatiquement. Exemples reconnus et mappés :
- `categorie`, `Categorie`, `Catégorie`, `category`, `Category` → `categorie`
- `montant`, `Montant`, `Montant (€)`, `Montant_EUR`, `montant_eur` → `montant`
- `explication`, `Explication`, `commentaire`, `Commentaire` → `explication`

De plus, l'application accepte des fichiers qui ont un préfixe texte avant le JSON comme :
```
detail_charges_extra = [ { ... } ]
```
Dans ce cas l'application extrait la partie JSON (à partir du premier `[` ou `{`) et la normalise.

### 4) Formats numériques acceptés et nettoyage
- Les montants peuvent être fournis comme `Number` JSON ou comme `String` (ex. "10 370,00 €").
- L'application nettoie automatiquement les montants :
  - suppression des espaces de milliers (ex. "10 370" → "10370"),
  - suppression du symbole `€`,
  - conversion de la virgule décimale en point si nécessaire ("10370,00" → 10370.00),
  - parsing en `BigDecimal` côté serveur.
- Si le nettoyage échoue (valeur non numérique), la ligne sera rejetée en validation.

### 5) Exemples valides
- Exemple (format tableau simple) — fichier commençant par `[` :

```json
[
  {
    "categorie": "Frais de bureau",
    "montant": 123.45,
    "explication": "Achat fournitures et papeterie"
  },
  {
    "categorie": "Abonnement internet",
    "montant": 45.67,
    "explication": "Forfait mensuel fournisseur internet"
  }
]
```

- Exemple (objet avec `total` et `lignes`) :

```json
{
  "total": 269.12,
  "lignes": [
    {"categorie": "Frais de bureau", "montant": 123.45, "explication": "Achat fournitures"},
    {"categorie": "Abonnement internet", "montant": 45.67, "explication": "Forfait mensuel"},
    {"categorie": "Frais de déplacement", "montant": 100.00, "explication": "Transport occasionnel"}
  ]
}
```

- Exemple acceptable (fichier provenant d'une source externe, avec préfixe) :
```
detail_charges_extra = [ { "Catégorie": "Abonnement", "Montant (€)": "12,34 €" } ]
```
L'application extraira le tableau et normalisera les clés et le montant.

### 6) Messages d'erreur courants
- "Le fichier 'extra' n'est pas un JSON valide" → JSON malformé; vérifiez les crochets/accollades.
- "La 'categorie' est obligatoire pour la ligne X." → une ligne a une catégorie manquante ou vide.
- "Le 'montant' est obligatoire pour la ligne X." → montant absent ou non convertible en nombre.
- "Le 'montant' doit être strictement positif pour la ligne X." → montant ≤ 0.
- "Le fichier JSON dépasse la taille maximale autorisée (1MB)." → fichier trop volumineux.

### 7) Conseils de production rapide
- Si vous éditez depuis Excel/Sheets :
  - Construisez un tableau avec colonnes `categorie`, `montant`, `explication` puis exportez en JSON via un petit script ou outil en ligne (ou utilisez un export CSV puis un convertisseur CSV→JSON en respectant les noms de colonnes).
  - Vérifiez que `montant` est un nombre sans séparateur de milliers ou laissez l'application nettoyer les valeurs (mais testez sur quelques lignes).
- Nommez le fichier `detail_charges_extra.json` (recommandé) et uploadez‑le via l'interface "Extra" du formulaire d'upload, ou collez le JSON dans le champ prévu si disponible.

### 8) Résumé pratique (checklist)
- [ ] Le fichier commence par `[` (tableau) ou `{` (objet) après extraction du préfixe éventuel
- [ ] Chaque ligne contient `categorie` et `montant` valides
- [ ] Les montants sont > 0 (ou convertibles en tel)
- [ ] Taille ≤ 1 MB
- [ ] Encodage UTF‑8 recommandé
