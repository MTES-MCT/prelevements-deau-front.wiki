## Vue d'ensemble

L'application est organisée en trois catégories de pages :
1. **Pages publiques** : accessibles sans authentification
2. **Pages protégées (Reader minimum)** : nécessitent authentification
3. **Pages éditeur uniquement** : nécessitent le rôle `editor`

## Pages publiques

### `/` - Page d'accueil

**Fichier** : `src/app/page.js`

**Accès** : Public (non authentifié)

**Objectif** : Landing page présentant le projet et les statistiques globales (tous territoires confondus).

**Contenu** :
- Présentation du projet de gestion des prélèvements d'eau
- Statistiques globales :
  - Nombre de points de prélèvement actifs
  - Nombre de préleveurs actifs
  - Répartition surface/souterrain (graphiques)
  - Dernières mises à jour
- Carte interactive des points (prévisualisation publique)
- Liens vers :
  - `/login` (connexion)
  - `/validateur` (outil public)
  - Carte complète `/points-prelevement`

**Server Action** : `getStatsAction()` **sans filtre territoire**

**Particularité** : Seule page affichant des données multi-territoires (vue nationale).

---

### `/login` - Connexion

**Fichier** : `src/app/login/page.js`

**Accès** : Public

**Objectif** : Demander un magic link pour s'authentifier.

**Contenu** :
- Formulaire simple : champ email
- Bouton "Recevoir un lien de connexion"
- Explication du processus magic link
- Message de confirmation après envoi

**Workflow** :
1. Utilisateur entre son email
2. Soumission appelle `requestMagicLinkAction(email)`
3. Backend envoie email avec lien
4. Affichage message "Consultez vos emails"

**Server Action** : `requestMagicLinkAction(email)`

---

### `/validateur` - Validateur de fichiers

**Fichier** : `src/app/validateur/page.js`

**Accès** : Public

**Objectif** : Outil de validation de fichiers Excel/CSV de séries temporelles **sans authentification**.

**Rôle** : Permettre aux préleveurs de **vérifier leurs fichiers avant dépôt** sur Démarches Simplifiées ou import dans l'interface.

**Fonctionnalités** :
- Upload de fichiers (.xlsx, .xls, .ods, .csv)
- Sélection du type :
  - `aep-zre` : multi-paramètres (débit, niveau, qualité)
  - `camion-citerne` : volumes prélevés
- Parsing en temps réel côté client
- Affichage :
  - **Erreurs** (bloquantes) : format invalide, colonnes manquantes, dates incohérentes
  - **Warnings** (non-bloquants) : valeurs suspectes, trous dans les données
  - **Statistiques** : nombre de lignes, période couverte, paramètres détectés
  - **Prévisualisation** : tableau des premières lignes
- **Pas de sauvegarde** : validation uniquement (stockage local temporaire)

**Parser** : `@fabnum/prelevements-deau-timeseries-parsers`

**Limite** : Fichiers max 10MB

**État** : Entièrement client-side (pas de Server Action)

---

### `/auth/callback` - Callback magic link

**Fichier** : `src/app/auth/callback/page.js`

**Accès** : Public (lien depuis email)

**Objectif** : Vérifier le token du magic link et créer la session.

**Workflow** :
1. Utilisateur clique lien : `/auth/callback?token=xxx`
2. Page appelle `signIn('credentials', {token})`
3. NextAuth vérifie le token via backend
4. Création session JWT
5. Redirection vers `/dossiers` (ou page demandée initialement)

**Gestion d'erreurs** :
- Token invalide → `/auth/error?reason=invalid_token`
- Token expiré → `/auth/error?reason=session_expired`

---

### `/auth/error` - Erreurs d'authentification

**Fichier** : `src/app/auth/error/page.js`

**Accès** : Public

**Objectif** : Afficher les erreurs d'authentification avec messages traduits.

**Paramètres URL** :
- `?reason=invalid_token`
- `?reason=insufficient_permissions`
- `?reason=session_expired`

**Affichage** : Message d'erreur DSFR + bouton retour login.

---

## Pages protégées (Reader minimum)

### `/points-prelevement` - Carte des points

**Fichier** : `src/app/points-prelevement/page.js`

**Accès** : Reader minimum

**Objectif** : Vue cartographique interactive de tous les points de prélèvement du territoire.

**Composants principaux** :
- **MapLibre GL** : carte avec clustering, popup, styles multiples
- **Liste latérale** : tableau des points avec tri et pagination
- **Filtres** :
  - Recherche textuelle (nom, identifiant)
  - Type de milieu (surface, souterrain)
  - Statut (actif, inactif)
  - Communes (autocomplete)
  - Usages (AEP, irrigation, industrie, etc.)
- **Export CSV** : téléchargement de la liste filtrée

**Fonctionnalités carte** :
- Clustering automatique
- Marqueurs SVG avec pie chart des usages
- Popup au clic avec infos point + lien détail
- Highlight du point sélectionné
- Géolocalisation utilisateur (optionnel)

**Server Action** : `getPointsPrelevementAction()` (chargement initial)

**État** : Client-side avec filtrage local (performance)

**Synchronisation URL** : paramètre `?selectedPoint=xxx` pour partage de lien

**Permissions** :
- Reader : consultation uniquement
- Editor : bouton "Ajouter un point" visible

---

### `/points-prelevement/[id]` - Détails point

**Fichier** : `src/app/points-prelevement/[id]/page.js`

**Accès** : Reader minimum

**Objectif** : Page de détails complète d'un point de prélèvement.

**Sections** :

1. **Header** (`EntityHeader`)
   - Nom du point
   - Identifiant national (BNPE)
   - Statut (actif/inactif)
   - Boutons : Modifier, Supprimer (si `editor`)

2. **Informations générales**
   - Type de milieu (surface/souterrain)
   - Coordonnées géographiques (X, Y, système de projection)
   - Commune, département
   - Code BSS (si piézomètre)
   - Usages

3. **Carte de localisation** (`MiniMap`)
   - Marqueur fixe
   - Géométrie du point
   - Fond de plan IGN

4. **Séries temporelles** (`PrelevementsSeriesExplorer`)
   - Explorateur de séries avec sélection de périodes
   - Calendrier de disponibilité des données
   - Graphiques multi-paramètres
   - Export de données

5. **Exploitations liées**
   - Liste des exploitations utilisant ce point
   - Liens vers pages exploitation

6. **Documents** (si présents)
   - Autorisations
   - Arrêtés
   - Rapports d'études

**Server Actions** :
- `getPointPrelevementAction(id)`
- `getSeriesMetadataAction(id)`
- `getExploitationsForPointAction(id)`

**Permissions** :
- Reader : consultation
- Editor : modification, suppression, ajout documents

---

### `/points-prelevement/new` - Création point

**Fichier** : `src/app/points-prelevement/new/page.js`

**Accès** : **Editor uniquement**

**Objectif** : Formulaire de création d'un nouveau point de prélèvement.

**Composant** : `PointCreationForm`

**Champs** :
- Nom
- Type de milieu (select)
- Coordonnées (saisie manuelle ou sélection sur carte)
- Système de projection
- Commune (autocomplete)
- Code BSS (optionnel, recherche référentiel)
- Usages (multi-select)
- Statut

**Validation** :
- Client : format coordonnées, commune obligatoire
- Serveur : unicité identifiant, cohérence géographique

**Server Action** : `createPointPrelevementAction(payload)`

**Redirection** : `/points-prelevement/[id]` après création

---

### `/points-prelevement/[id]/edit` - Édition point

**Fichier** : `src/app/points-prelevement/[id]/edit/page.js`

**Accès** : **Editor uniquement**

**Objectif** : Modification d'un point existant.

**Composant** : `PointEditionForm`

**Particularités** :
- Champs pré-remplis
- Validation modification coordonnées (impact exploitations)
- Historique des modifications (si implémenté backend)

**Server Actions** :
- `getPointPrelevementAction(id)` (chargement)
- `updatePointPrelevementAction(id, payload)` (sauvegarde)

---

### `/preleveurs` - Liste des préleveurs

**Fichier** : `src/app/preleveurs/page.js`

**Accès** : Reader minimum

**Objectif** : Annuaire des préleveurs du territoire.

**Affichage** :
- Liste triée par `updated_at` (dernière modification)
- Cartes DSFR pour chaque préleveur
- Informations affichées :
  - Nom (raison sociale si morale)
  - Type (personne physique/morale)
  - Commune
  - Nombre de points associés
  - Statut (actif/archivé)

**Fonctionnalités** :
- Recherche textuelle
- Filtrage par type
- Tri (nom, date modification, nombre points)

**Permissions** :
- Reader : consultation
- Editor : bouton "Ajouter un préleveur"

**Server Action** : `getPreleveursAction()`

---

### `/preleveurs/[id]` - Détails préleveur

**Fichier** : `src/app/preleveurs/[id]/page.js`

**Accès** : Reader minimum

**Objectif** : Page de détails d'un préleveur.

**Sections** :

1. **Informations préleveur**
   - **Personne physique** : nom, prénom, email, téléphone
   - **Personne morale** : raison sociale, SIRET, représentant légal, email, téléphone
   - Adresse complète
   - Statut

2. **Documents associés**
   - Autorisations de prélèvement
   - Déclarations
   - Courriers

3. **Règles (seuils) applicables**
   - Liste des règles définies pour ce préleveur
   - Statut de chaque règle (actif, hors-saison, inactif)
   - Paramètres et contraintes

4. **Points de prélèvement**
   - Liste des points utilisés
   - Carte de localisation
   - Liens vers détails points

5. **Exploitations**
   - Liste des exploitations du préleveur
   - Statut (en activité, terminé, abandonné)

**Server Actions** :
- `getPreleveurAction(id)`
- `getReglesForPreleveurAction(id)`
- `getPointsForPreleveurAction(id)`
- `getExploitationsForPreleveurAction(id)`

**Permissions** :
- Reader : consultation
- Editor : modification, suppression, ajout règles/documents

---

### `/preleveurs/new` - Création préleveur

**Fichier** : `src/app/preleveurs/new/page.js`

**Accès** : **Editor uniquement**

**Objectif** : Création d'un nouveau préleveur.

**Composant** : `PreleveurCreationForm`

**Workflow** :
1. Sélection type : personne physique ou morale
2. Formulaire adapté au type
3. Validation email/téléphone/SIRET
4. Sauvegarde

**Server Action** : `createPreleveurAction(payload)`

---

### `/preleveurs/[id]/edit` - Édition préleveur

**Fichier** : `src/app/preleveurs/[id]/edit/page.js`

**Accès** : **Editor uniquement**

**Composant** : `PreleveurEditionForm`

**Server Actions** :
- `getPreleveurAction(id)`
- `updatePreleveurAction(id, payload)`

---

### `/exploitations/[id]` - Détails exploitation

**Fichier** : `src/app/exploitations/[id]/page.js`

**Accès** : Reader minimum

**Objectif** : Vue d'ensemble d'une exploitation (association point + préleveur).

**Sections** :

1. **Informations exploitation**
   - Nom/description
   - Statut (en activité, terminé, abandonné, non renseigné)
   - Dates de début/fin
   - Usage principal

2. **Liens**
   - Vers préleveur
   - Vers point de prélèvement

3. **Séries temporelles** (`AggregatedSeriesExplorer`)
   - Données agrégées point + préleveur
   - Graphiques multi-paramètres
   - Sélection de résolution (jour, semaine, mois)

4. **Règles applicables** (`ReglesStatusExplorer`)
   - Règles filtrées par exploitation
   - Vérification conformité
   - Alertes dépassements

**Server Actions** :
- `getExploitationAction(id)`
- `getAggregatedSeriesAction(filters)`
- `getReglesForExploitationAction(id)`

---

### `/exploitations/new` - Création exploitation

**Fichier** : `src/app/exploitations/new/page.js`

**Accès** : **Editor uniquement**

**Composant** : `ExploitationCreationForm`

**Champs** :
- Sélection préleveur (autocomplete)
- Sélection point (autocomplete ou carte)
- Usage
- Dates validité
- Statut

**Server Action** : `createExploitationAction(payload)`

---

### `/exploitations/[id]/edit` - Édition exploitation

**Fichier** : `src/app/exploitations/[id]/edit/page.js`

**Accès** : **Editor uniquement**

**Server Actions** :
- `getExploitationAction(id)`
- `updateExploitationAction(id, payload)`

---

### `/dossiers` - Liste dossiers Démarches Simplifiées

**Fichier** : `src/app/dossiers/page.js`

**Accès** : Reader minimum

**Objectif** : Consultation des dossiers déposés via Démarches Simplifiées (historique).

**Composant principal** : `DossiersList` avec onglets

**Onglets** (états DS) :
1. `en-instruction` : Dossiers en cours de traitement
2. `accepte` : Dossiers validés
3. `refuse` : Dossiers refusés
4. `en-construction` : Brouillons non déposés
5. `sans-suite` : Classés sans suite
6. `archive` : Archivés

**Fonctionnalités** :
- Filtres :
  - Recherche par déclarant (nom)
  - Numéro de dossier
  - Période de dépôt
  - Type de prélèvement
- Pagination (50 dossiers/page)
- Tri par date de dépôt, mise à jour, numéro
- Export CSV (dossiers filtrés)

**Synchronisation URL** : `?etat=xxx&search=xxx&dateDebut=xxx&dateFin=xxx`

**Server Action** : `getDossiersAction(filters)`

**Affichage par dossier** :
- Numéro DS
- Déclarant
- Date de dépôt
- Statut (badge coloré)
- Type de prélèvement (badge)
- Lien vers détail

**Note importante** : Cette page sera **supprimée** à terme (voir `docs/FUTURE_DEVELOPMENT.md`).

---

### `/dossiers/[dossierId]` - Détails dossier DS

**Fichier** : `src/app/dossiers/[dossierId]/page.js`

**Accès** : Reader minimum

**Objectif** : Détails d'un dossier Démarches Simplifiées.

**Sections** :

1. **Header**
   - Numéro dossier
   - Statut
   - Date de dépôt
   - Lien vers DS (ouverture externe)

2. **Informations déclarant**
   - Nom, email, téléphone
   - Adresse

3. **Fichiers déposés** (`FileValidationResult`)
   - Liste des fichiers joints
   - Statut validation :
     - ✅ **Valide** : fichier parsé avec succès
     - ⚠️ **Warnings** : données suspectes mais acceptables
     - ❌ **Erreurs** : fichier invalide
   - Détails erreurs/warnings par fichier
   - Prévisualisation données parsées

4. **Points de prélèvement associés**
   - Points créés/mis à jour depuis ce dossier
   - Liens vers détails points

5. **Timeline** (si disponible backend)
   - Historique des changements de statut
   - Commentaires instructeur

**Server Actions** :
- `getDossierAction(dossierId)`
- `validateDossierFilesAction(dossierId)` (re-validation à la demande)

**Permissions** :
- Reader : consultation
- Editor : changement de statut, ajout commentaires (si implémenté)

**Note** : Lecture seule actuellement. Évolution future : workflow validation intégré.

---

### `/statistiques` - Statistiques territoire

**Fichier** : `src/app/statistiques/page.js`

**Accès** : Reader minimum

**Force dynamic** : `export const dynamic = 'force-dynamic'` (désactive cache)

**Objectif** : Tableaux de bord statistiques **filtrés par territoire de l'utilisateur**.

**Différence avec page d'accueil** :
- `/` : stats globales (tous territoires)
- `/statistiques` : stats du territoire de l'utilisateur connecté

**Sections** :

1. **Statut des exploitations**
   - Pie chart : en activité, terminé, abandonné, non renseigné
   - Compteurs

2. **Statistiques documents**
   - Nombre de documents par type
   - Taux de complétude documentaire
   - Documents manquants

3. **Régularisations** (`RegularizationStats`)
   - Timeline des régularisations
   - Taux de régularisation
   - Délais moyens

4. **Débits réservés** (`DebitReserveStats`)
   - Respect des débits réservés
   - Graphiques par point
   - Alertes dépassements

**Server Action** : `getStatsAction()` **avec filtre territoire backend**

**Note critique** : Cette page sera **supprimée et remplacée par `/dashboard`** (voir `docs/FUTURE_DEVELOPMENT.md`).

La nouvelle page `/dashboard` sera orientée :
- Validation des données préleveurs
- Suivi de conformité
- Alertes en temps réel
- Retards de déclaration

---

## Hiérarchie des routes et permissions

```
/ (public)
├── /login (public)
├── /validateur (public)
├── /auth/
│   ├── /callback (public)
│   ├── /error (public)
│   └── /verify (public)
│
├── /points-prelevement (reader)
│   ├── /new (editor)
│   └── /[id]
│       ├── (reader)
│       └── /edit (editor)
│
├── /preleveurs (reader)
│   ├── /new (editor)
│   └── /[id]
│       ├── (reader)
│       └── /edit (editor)
│
├── /exploitations
│   ├── /new (editor)
│   └── /[id]
│       ├── (reader)
│       └── /edit (editor)
│
├── /dossiers (reader)
│   └── /[dossierId] (reader)
│
└── /statistiques (reader)
    [À SUPPRIMER → /dashboard editor]
```

## Futures pages (voir `docs/FUTURE_DEVELOPMENT.md`)

### `/dashboard` - Dashboard instructeur

**Accès** : **Editor uniquement** (instructeurs)

**Objectif** : Tableau de bord de pilotage pour les instructeurs.

**Remplace** : `/statistiques` (suppression de l'ancienne page)

**Sections prévues** :
- Données en attente de validation
- Retards de déclaration
- Quotas dépassés
- Alertes seuils
- Nouvelles saisies préleveurs
- Actions requises (priorisation)

---

### `/mes-donnees` - Interface préleveur

**Accès** : **Preleveur/Mandataire uniquement**

**Objectif** : Saisie de données de prélèvement par les préleveurs.

**Fonctionnalités** :
- Formulaire simplifié (camion-citerne)
- Import fichiers multi-paramètres
- Correction données existantes
- Complétion trous
- Calendrier de saisie

---

### `/mes-points` - Points du préleveur

**Accès** : **Preleveur/Mandataire uniquement**

**Objectif** : Consultation des points du préleveur connecté.

---

### `/mes-exploitations` - Exploitations du préleveur

**Accès** : **Preleveur/Mandataire uniquement**

**Objectif** : Consultation des exploitations du préleveur.

---

## Ressources complémentaires

- **`docs/AUTHENTICATION.md`** : système de permissions détaillé
- **`docs/COMPONENTS.md`** : composants complexes (SeriesExplorer, MapLibre, etc.)
- **`docs/FUTURE_DEVELOPMENT.md`** : vision développement futur
- **Storybook** : documentation visuelle des composants
