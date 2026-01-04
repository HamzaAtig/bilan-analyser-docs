# BilanAnalyser — Présentation rapide (MVP) pour **solopreneurs / petites entreprises (SASU/auto/SARL IR/IS)** & **experts-comptables**

**⚠️ DISCLAIMER IMPORTANT :** cet outil fournit une **analyse INDICATIVE uniquement**. Il **ne remplace pas** un bilan officiel, un expert‑comptable, ni un document fiscal/administratif utilisable. En cas de doute, consultez un professionnel.

![Accueil](imgs/001_home_dashboard.jpg)

---

## Table des matières

- [accroche](#accroche)
- [en-un-coup-d-oeil-fonctionnalites-principales](#en-un-coup-d-oeil-fonctionnalites-principales)
- [valeur-benefices-pour-lutilisateur](#valeur-benefices-pour-lutilisateur)
- [confiance-donnees-securite-message-simple](#confiance-donnees-securite-message-simple)
- [parcours-utilisateur-workflow](#parcours-utilisateur-workflow)
- [captures-extraits](#captures-extraits)
- [graphiques-cles](#graphiques-cles)
- [export-excel-xlsx-pourquoi-cest-important](#export-excel-xlsx-pourquoi-cest-important)

---

## accroche

BilanAnalyser transforme un export bancaire (**CSV**) en un **rapport financier clair, visuel et actionnable** — **page web + PDF + Excel** — pensé pour les indépendants, micro‑entreprises et petites sociétés.

Pourquoi l’essayer ?
- **Rapide** : import CSV → diagnostic en **moins de 2 minutes** (selon taille du fichier).
- **Concret** : CA, trésorerie, TVA, répartition des charges, indicateurs clés.
- **Compréhensible** : graphes + tableaux + synthèse.
- **Utile** : export Excel prêt à partager / retravailler (ex. pour échange avec un expert‑comptable).

---

## en-un-coup-d-oeil-fonctionnalites-principales

- Import **CSV** + **JSON complémentaire** (dépenses hors‑banque si besoin).
- Catégorisation automatique (règles + normalisation ; fuzzy matching quand pertinent).
- Calculs essentiels :
    - CA, dépenses par catégorie,
    - **TVA** (collectée / déductible / due),
    - trésorerie, ratios,
    - **estimation d’impôt** (**IR/IS**) selon type d’entreprise / régime fiscal choisi.
- Rapports :
    - **HTML** (consultation),
    - **PDF** (partage),
    - **Excel (XLSX)** (tableaux, chiffres clés).
- Visualisations : CA mensuel, répartition des charges, volume d’opérations par catégorie.
- Administration : ajuster les règles de catégorisation (si tu veux “tuner” le moteur).

---

## valeur-benefices-pour-lutilisateur

- **Gain de temps** : vision globale rapide (CA / charges / TVA / trésorerie).
- **Moins d’erreurs** : catégorisation automatique + corrections simples.
- **Meilleure lecture** : graphes + tableaux par mois / année / catégorie.
- **Pont naturel avec un expert‑comptable** : PDF propre + **Excel** exploitable.

---

## confiance-donnees-securite-message-simple

🔒 **Confidentialité / sécurité (MVP)**
- **Pas de partage / revente** de données.
- **Pas de données personnelles sensibles requises** : privilégier un CSV “chiffres only”.
- Selon le mode d’exécution/déploiement : **pas de stockage long terme** ou **purge courte** (à confirmer selon l’environnement).

**Recommandation pour tester :** pas d’IBAN, pas de noms/adresses, pas de libellés trop personnels. Utiliser un CSV anonymisé si possible.

---

## parcours-utilisateur-workflow

1. Tu m’envoies un **CSV anonyme** (chiffres only, **sans IBAN / perso**).
2. Génération du **rapport** (web/PDF) + **export Excel (XLSX)**.
3. Tu me donnes 2–3 retours : compréhension, catégories, chiffres utiles.
4. On itère : tuning des règles / ajout de visualisations si nécessaire.

> Tarif : **tarif de lancement à venir**. Objectif actuel : feedback & amélioration rapide.

---

## captures-extraits

> Note : images extraites du dossier `docs/imgs`. Les images ont été renommées pour faciliter la réutilisation.

### Formulaire d’upload
![Formulaire upload](imgs/002_upload_form_extrajson.jpg "Formulaire upload CSV")

### Saisie des données supplémentaires (JSON / lignes extra)
![Formulaire extra JSON](imgs/003_upload_form_extrajson_step2.jpg "Modal extra JSON pour lignes supplémentaires")

### Résultat — Message de succès et téléchargement Excel
L’image suivante indique qu’une génération du rapport s’est correctement terminée ; l’interface propose également un bouton permettant de télécharger la synthèse au format Excel (XLSX) pour réutilisation ou archivage.

![Téléchargement synthèse (exemple)](imgs/web/004_result_summary_text.jpg "Génération terminée — bouton de téléchargement Excel")
### Résultat — synthèse & tableaux
![Synthèse globale](imgs/web/004_result_summary.jpg "Synthèse — page résultat (résumé)")

### Détail opérations / aperçu par poste
![Opérations - aperçu](imgs/web/005_result_operations_overview.jpg "Détail opérations — par poste")

### Détails par mois (CA, tendances)
![Par mois](imgs/web/006_result_by_month.jpg "Détails par mois — CA mensuel et évolution")

### Opérations / volumes par année
![Par année](imgs/web/009_operations_by_year.jpg "Opérations par année — volumes et totaux")

### Signalement problème (feedback)
![Signalement problème](imgs/web/008_report_issue_flow.jpg "Flux signalement / notifier un problème")

---

## graphiques-cles

Les graphes sont centraux : ils permettent une lecture rapide et “actionnable”.

1) **Évolution mensuelle du chiffre d'affaires**
- Type : colonnes ou courbe
- Données : CA agrégé par mois

![Évolution CA mensuel](imgs/web/006_result_by_month.jpg "Évolution mensuelle du CA")

2) **Répartition des charges par catégorie**
- Type : camembert / histogramme horizontal
- Données : total par catégorie (période sélectionnée)

![Répartition des charges](imgs/web/007_charts_overview.jpg "Répartition des charges par catégorie")

3) **Volume d'opérations par catégorie**
- Type : histogramme
- Données : nombre d’opérations par catégorie

![Volume ops par catégorie](imgs/web/005_result_operations_overview.jpg "Nombre d'opérations par catégorie")

> Astuce : un titre clair + la période (ex. “Août 2024 → Décembre 2025”) rendent le graphe immédiatement compréhensible.

---

## export-excel-xlsx-pourquoi-cest-important

L’Excel n’est pas un “bonus”, c’est un **livrable opérationnel** :

- **Résumé chiffré** : CA / charges / TVA / trésorerie (période)
- **Détails** : tableaux par catégorie / mois / année
- **Partage facile** : tu peux l’envoyer à ton comptable ou le garder comme base de travail
- **Réconciliation** : tu peux recouper rapidement avec tes propres suivis


**⚠️ Dernier rappel :** outil indicatif (MVP). **Ne remplace pas** un bilan officiel / un pro.  
Test possible via DM (CSV anonymisé recommandé).