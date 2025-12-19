## Vue d'ensemble

Ce document détaille les composants les plus complexes et critiques de l'application, leur rôle, leurs capacités et leurs interactions.

Ces composants sont documentés visuellement dans **Storybook** (pour les aspects visuels, variations et tests interactifs).

## PrelevementsSeriesExplorer

### Localisation

`src/components/PrelevementsSeriesExplorer/index.js` (323 lignes)

### Rôle

Composant composite orchestrant l'exploration interactive de séries temporelles de prélèvements. Permet de sélectionner des périodes, visualiser la disponibilité des données dans un calendrier, choisir des paramètres à afficher et visualiser les données dans un graphique avec zoom.

### Objectif métier

Permettre aux utilisateurs (instructeurs, readers) d'analyser les données de prélèvement d'un point spécifique :
- Identifier rapidement les périodes avec données disponibles
- Comparer plusieurs paramètres (débit, niveau, qualité)
- Détecter les trous dans les données
- Exporter des données pour analyse externe

### Capacités principales

#### 1. Sélection de périodes

- **Modes de sélection** :
  - Année complète
  - Mois spécifique
  - Trimestre
- **Multi-sélection** : plusieurs périodes simultanées
- **Visualisation** : périodes sélectionnées en surbrillance

#### 2. Calendrier de disponibilité

- **Grille mensuelle** : affichage des jours avec données
- **Coloration** :
  - Jour avec données : couleur paramètre
  - Jour sans données : gris clair
  - Plusieurs paramètres : dégradé diagonal multi-couleurs
- **Tooltips** : détails au survol (paramètres disponibles, nombre de valeurs)
- **Interactif** : clic sur jour pour sélection fine

#### 3. Sélection de paramètres

- **Multi-select** : affichage simultané de plusieurs paramètres
- **Validation** : maximum 2 unités différentes (limite dual Y-axis)
- **Configuration** : couleurs, unités, noms prédéfinis par paramètre
- **Paramètres supportés** :
  - Débit (m³/h)
  - Volume (m³)
  - Niveau de nappe (m NGF)
  - Niveau piézométrique (m)
  - Température (°C)
  - Conductivité (µS/cm)
  - pH
  - Turbidité (NTU)
  - Chlorures, Nitrates, Sulfates (mg/L)

#### 4. Visualisation graphique

- **Graphique multi-séries** : via `TimeSeriesChart`
- **Range slider** : zoom sur période d'intérêt
- **Export** : téléchargement CSV des données affichées
- **Commentaires** : affichage annotations par paramètre

### Props principales

```javascript
{
  series: Array<SeriesMetadata>,
  // Métadonnées des séries disponibles pour ce point
  // Structure : {_id, parameter, unit, frequency, valueType, minDate, maxDate, hasSubDaily, numberOfValues}

  getSeriesValues: async (seriesId, {start, end}) => {series, values},
  // Fonction asynchrone de chargement des valeurs
  // Retourne : {series: metadata, values: Array<{date_heure_releve, valeur}>}

  defaultPeriods: Array<{type: 'year'|'month'|'quarter', value}>,
  // Périodes sélectionnées par défaut au chargement

  selectablePeriods: {years: Array<number>, months: Array<string>, quarters: Array<string>},
  // Périodes disponibles pour sélection (calculées depuis metadata ou passées en prop)

  defaultInitialViewType: 'years' | 'months',
  // Vue initiale du sélecteur de période

  onPeriodChange: Function,
  // Callback appelé lors de changement de période

  onParameterChange: Function,
  // Callback appelé lors de changement de paramètre

  showPeriodSelector: boolean,  // Afficher le sélecteur de période (défaut: true)
  showCalendar: boolean,         // Afficher le calendrier (défaut: true)
  showChart: boolean,            // Afficher le graphique (défaut: true)
  showRangeSlider: boolean,      // Afficher le range slider (défaut: true)

  timeSeriesChartProps: Object   // Props supplémentaires pour TimeSeriesChart
}
```

### Architecture interne

Le composant est construit à partir de **5 hooks custom** spécialisés :

#### `use-available-periods.js`
- Calcule les périodes disponibles depuis les métadonnées de séries
- Extrait années, mois, trimestres uniques
- Gère les périodes par défaut

#### `use-parameter-selection.js`
- Gère la sélection multi-paramètre
- Valide le nombre d'unités différentes (max 2)
- Fournit fonctions d'ajout/suppression de paramètres

#### `use-load-series-values.js`
- Charge les valeurs de séries via `getSeriesValues`
- **Cache** : évite rechargements inutiles (Map par seriesId)
- Gère état loading par série
- Détecte erreurs de chargement

#### `use-chart-series.js`
- Construit les séries formatées pour `TimeSeriesChart`
- Assigne axes Y (left/right) selon unités
- Applique couleurs et labels
- Filtre données par timeline (range slider)

#### `use-timeline.js`
- Gère la timeline globale (min/max date des séries)
- Gère le range slider (zoom)
- Synchronise avec périodes sélectionnées

### Workflow utilisateur typique

```mermaid
flowchart TD
    Start[Chargement composant] --> LoadMeta[Chargement métadonnées]
    LoadMeta --> CalcPeriods[Calcul périodes disponibles]
    CalcPeriods --> Display[Affichage sélecteur]
    
    Display --> UserSelect[Utilisateur sélectionne période]
    UserSelect --> UpdateState[Mise à jour state périodes]
    UpdateState --> LoadValues[Chargement valeurs via getSeriesValues]
    LoadValues --> BuildCalendar[Construction données calendrier]
    BuildCalendar --> RenderCalendar[Affichage calendrier coloré]
    
    RenderCalendar --> UserParam[Utilisateur sélectionne paramètre]
    UserParam --> ValidateUnits{Max 2 unités ?}
    ValidateUnits -->|Non| ShowError[Erreur : trop d'unités]
    ValidateUnits -->|Oui| BuildChart[Construction séries graphique]
    
    BuildChart --> RenderChart[Affichage TimeSeriesChart]
    RenderChart --> UserZoom[Utilisateur utilise range slider]
    UserZoom --> FilterData[Filtrage données par range]
    FilterData --> RenderChart
    
    RenderChart --> Export[Utilisateur exporte CSV]
```

### Sous-composants

- **`PeriodSelector`** : Sélecteur année/mois/trimestre avec onglets
- **`CalendarGrid`** : Grille calendaire mensuelle interactive
- **`ParameterMultiSelect`** : Multi-select de paramètres avec validation
- **`TimeSeriesChart`** : Graphique (voir section dédiée)
- **`RangeSlider`** : Slider de zoom temporel
- **`CommentsDisplay`** : Affichage commentaires par paramètre

### Limitations actuelles

- **Maximum 2 unités différentes** : limite technique du dual Y-axis
- **Pas de seuils affichés** : capacité technique présente (TimeSeriesChart) mais non connectée aux règles en base
- **Cache in-memory** : perdu au refresh de page (pas de persistance localStorage)

### Extensions futures

- Connexion aux règles/seuils (voir `docs/FUTURE_DEVELOPMENT.md`)
- Persistance des sélections (localStorage ou URL params)
- Comparaison inter-points (plusieurs points simultanés)

---

## AggregatedSeriesExplorer

### Localisation

`src/components/PrelevementsSeriesExplorer/aggregated-series-explorer.js` (926 lignes)

### Rôle

Variante du `SeriesExplorer` pour données **agrégées** calculées dynamiquement par le backend avec différentes résolutions temporelles (jour, semaine, mois).

### Différence avec SeriesExplorer

| SeriesExplorer | AggregatedSeriesExplorer |
|----------------|--------------------------|
| Métadonnées préchargées | Métadonnées calculées à la volée |
| Séries fixes (un paramètre = une série) | Séries dynamiques (paramètre × fréquence × opérateur) |
| Données brutes | Données agrégées (somme, moyenne, min, max) |
| Utilisé pour **un point** | Utilisé pour **exploitation** (point + préleveur) |

### Objectif métier

Permettre l'analyse de données agrégées pour une exploitation :
- Comparer volumes prélevés par jour/semaine/mois
- Analyser tendances sur longues périodes
- Vérifier conformité aux quotas (annuels, mensuels)

### Capacités principales

#### 1. Résolution temporelle adaptative

- **Fréquences disponibles** :
  - `1 day` : agrégation journalière
  - `1 week` : agrégation hebdomadaire
  - `1 month` : agrégation mensuelle
- **Opérateurs** :
  - `sum` : somme (pour volumes)
  - `mean` : moyenne (pour débits, qualité)
  - `min` : minimum
  - `max` : maximum

#### 2. Filtrage dynamique

- **Par point** : liste de `pointIds`
- **Par préleveur** : `preleveurId`
- **Par paramètre** : un paramètre à la fois
- **Par période** : `start` et `end` dates

#### 3. Badges de fréquence

Indicateurs visuels de la résolution et agrégation :
- `1D` : journalier
- `1W` : hebdomadaire
- `1M` : mensuel
- `SUM` : somme
- `AVG` : moyenne

### Props principales

```javascript
{
  getAggregatedSeries: async (filters) => {series, values},
  // Fonction de récupération séries agrégées
  // Filters : {pointIds, preleveurId, parameter, frequency, temporalOperator, start, end}

  pointIds: Array<string>,
  // IDs des points à inclure dans l'agrégation

  preleveurId: string,
  // ID du préleveur (optionnel, complémentaire à pointIds)

  defaultPeriods: Array<{type, value}>,
  // Périodes par défaut

  // ... autres props similaires à SeriesExplorer
}
```

### Workflow API

```mermaid
sequenceDiagram
    participant User
    participant Component
    participant Hook
    participant API

    User->>Component: Sélectionne période + paramètre
    Component->>Hook: updateFilters({parameter, start, end})
    Hook->>API: getAggregatedSeries(filters)
    
    Note over API: Calcule agrégation<br/>sur données brutes
    
    API->>Hook: {series: metadata, values: [{date, valeur}]}
    Hook->>Component: État mis à jour
    Component->>User: Affichage graphique
    
    User->>Component: Change fréquence (1D → 1W)
    Component->>Hook: updateFilters({frequency: '1 week'})
    Hook->>API: getAggregatedSeries({...filters, frequency: '1 week'})
    API->>Hook: Nouvelles données agrégées
    Hook->>Component: Graphique re-rendu
```

### Wrapper ExploitationSeriesExplorer

**Fichier** : `src/components/PrelevementsSeriesExplorer/exploitation-series-explorer.js`

**Rôle** : Wrapper spécifique pour exploitations qui :
- Récupère les options de paramètres disponibles via API
- Pré-configure `getAggregatedSeries`
- Simplifie l'usage dans pages exploitation

### Cas d'usage

- **Page `/exploitations/[id]`** : analyse des prélèvements d'une exploitation
- **Comparaisons multi-points** : plusieurs points d'un même préleveur
- **Rapports mensuels** : agrégation automatique pour exports

---

## TimeSeriesChart

### Localisation

`src/components/ui/time-series-chart.js` (834 lignes)

### Rôle

Composant de graphique avancé pour visualisation de séries temporelles avec support :
- Dual Y-axis (2 unités différentes)
- Seuils statiques et dynamiques
- Coloration conditionnelle
- Annotations de métadonnées
- Tooltips interactifs
- Decimation pour performance

### Basé sur

**MUI X Charts** (Community Edition) - `@mui/x-charts`

### Objectif métier

Fournir un graphique professionnel pour :
- Visualiser l'évolution temporelle de paramètres
- Détecter visuellement les dépassements de seuils
- Identifier les anomalies et trous dans les données
- Analyser les corrélations entre paramètres

### Capacités principales

#### 1. Dual Y-axis (2 unités)

- **Axe gauche** (left) : première unité
- **Axe droit** (right) : deuxième unité
- **Assignment automatique** : premier paramètre → left, autre unité → right
- **Labels personnalisables** : `yAxisLabels.left` et `yAxisLabels.right`
- **Formatage** : entiers vs décimaux selon paramètre

**Limitation** : Maximum 2 unités différentes (contrainte UX)

#### 2. Gestion des seuils (Thresholds)

**Objectif** : Visualiser les limites réglementaires et colorer les données selon conformité.

**Types de seuils** :

##### Seuil statique
```javascript
{
  id: 'serie-1',
  threshold: 100  // Valeur fixe
}
```
→ Ligne horizontale à y=100

##### Seuil dynamique
```javascript
{
  id: 'serie-1',
  threshold: [
    {x: new Date('2024-01-01'), y: 100},
    {x: new Date('2024-06-01'), y: 80},
    {x: new Date('2024-12-01'), y: 100}
  ]
}
```
→ Ligne évolutive (interpolation linéaire)

**Segmentation et coloration** :

Le composant découpe chaque série en **segments** selon le seuil :
- **Au-dessus du seuil** : couleur d'alerte (rouge, orange)
- **En-dessous du seuil** : couleur normale

**Activation/désactivation** : prop `enableThresholds` (défaut: `true`)

**Statut actuel** : Fonctionnalité technique implémentée mais **non connectée aux règles en base**. Voir `docs/FUTURE_DEVELOPMENT.md` pour intégration prévue.

#### 3. Gap detection (Détection de trous)

**Problème** : Les données temporelles peuvent avoir des trous (périodes sans mesure). Sans traitement, MUI Charts trace une ligne continue, ce qui est trompeur.

**Solution** : Insertion de points `null` pour casser la ligne.

**Algorithme** :
1. Trier les données par date
2. Pour chaque paire de points consécutifs :
   - Calculer l'écart temporel
   - Si écart > `1.5 × fréquence attendue` → insérer `{x: dateIntermédiaire, y: null}`
3. MUI Charts interprète `null` comme "ne pas tracer"

**Threshold** : `1.5x` la fréquence (ex: pour données horaires, gap > 1.5h)

**Fichier** : `src/utils/chart.js` - fonction `detectGaps()`

**Résultat** : Lignes discontinues visuellement claires.

#### 4. Decimation (Réduction de points)

**Problème** : Graphiques avec >10 000 points ralentissent le navigateur.

**Solution** : Réduction algorithmique à ~5 000 points via **LTTB** (Largest Triangle Three Buckets).

**LTTB** :
- Algorithme de downsampling qui préserve les **pics et creux**
- Sélectionne les points les plus représentatifs visuellement
- Meilleure conservation de la forme que simple sampling uniforme

**Activation** : prop `enableDecimation` (défaut: `true`)

**Seuils** :
- > 10 000 points : décimation à 5 000
- < 10 000 points : pas de décimation

**Trade-off** : Légère perte de précision vs performance optimale

#### 5. Métadonnées et annotations

**Commentaires** :
```javascript
{
  x: Date,
  y: number,
  meta: {
    comment: "Valeur suspecte, capteur défaillant"
  }
}
```
→ Annotation affichée dans tooltip et liste sous le graphique

**Alertes** :
```javascript
{
  meta: {
    alert: "Dépassement seuil réglementaire"
  }
}
```
→ Badge d'alerte dans tooltip

**Composant associé** : `CommentsDisplay` affiche tous les commentaires sous le graphique.

#### 6. Tooltips custom

**Contenu** :
- Date formatée selon fréquence (jour/heure/minute)
- Toutes les séries à cette date (multi-séries)
- Valeur + unité
- Commentaire (si présent)
- Alerte (si présente)

**Formatage contextuel** :
- Fréquence journalière → `DD/MM/YYYY`
- Fréquence horaire → `DD/MM/YYYY HH:mm`
- Fréquence minute → `DD/MM/YYYY HH:mm:ss`

**Personnalisation** : prop `customTooltipContent(point)` pour override complet

#### 7. Interaction et événements

**Clic sur point** : prop `onDataPointClick(point)` → permet drill-down ou affichage modal

**Zoom** : Géré en externe via `RangeSlider` (prop `timelineRange`)

**Export** : Bouton externe pour téléchargement CSV

### Props principales

```javascript
{
  series: Array<{
    id: string,
    label: string,
    axis: 'left' | 'right',
    color: string,
    data: Array<{
      x: Date,
      y: number | null,
      meta: {comment: string, alert: string}
    }>,
    threshold: number | Array<{x: Date, y: number}>
  }>,

  locale: 'fr-FR',
  // Locale pour formatage dates/nombres

  frequency: '1 day' | '1 hour' | '15 minutes' | etc.,
  // Fréquence des données (pour gap detection et formatage)

  timelineRange: {start: Date, end: Date},
  // Range de zoom (si utilisé avec RangeSlider)

  enableThresholds: boolean,
  // Active/désactive le traitement des seuils (défaut: true)

  enableDecimation: boolean,
  // Active/désactive la decimation (défaut: true)

  height: number,
  // Hauteur du graphique en pixels

  yAxisLabels: {left: string, right: string},
  // Labels des axes Y

  customTooltipContent: (point) => ReactNode,
  // Fonction de rendu custom du tooltip

  onDataPointClick: (point) => void
  // Callback au clic sur un point
}
```

### Utilities associées

**`src/utils/chart.js`** (1400+ lignes) :
- `detectGaps()` : Détection et insertion de gaps
- `decimateData()` : LTTB decimation
- `segmentSeriesByThreshold()` : Découpage par seuil
- `formatDateForFrequency()` : Formatage contextuel dates
- `calculateYAxisDomain()` : Calcul domaines Y automatiques

**`src/components/ui/build-chart-series.js`** :
- Construction finale des séries MUI Charts
- Application couleurs, labels, axes
- Gestion des séries de seuils (affichage lignes)

### Exemple d'utilisation

```javascript
<TimeSeriesChart
  series={[
    {
      id: 'debit',
      label: 'Débit',
      axis: 'left',
      color: '#0078f3',
      data: [
        {x: new Date('2024-01-01'), y: 50},
        {x: new Date('2024-01-02'), y: 55},
        {x: new Date('2024-01-03'), y: 105, meta: {alert: 'Dépassement'}},
        // ...
      ],
      threshold: 100  // Seuil à 100 m³/h
    },
    {
      id: 'niveau',
      label: 'Niveau nappe',
      axis: 'right',
      color: '#6e445a',
      data: [/* ... */]
    }
  ]}
  frequency="1 day"
  enableThresholds={true}
  enableDecimation={true}
  height={400}
  yAxisLabels={{left: 'Débit (m³/h)', right: 'Niveau (m NGF)'}}
/>
```

### Limitations

- **Maximum 2 axes Y** (contrainte MUI Charts Community)
- **Pas de zoom natif** (doit utiliser RangeSlider externe)
- **Pas d'export intégré** (bouton externe requis)

### Extensions futures

- Connexion automatique aux règles/seuils en base
- Annotations interactives (ajout commentaires)
- Export PDF/PNG du graphique
- Comparaison inter-périodes (overlay années)

---

## MapLibre GL - Carte interactive

### Localisation

`src/components/map/map.js` (390 lignes)

### Rôle

Carte interactive des points de prélèvement avec clustering, popup, styles multiples et synchronisation URL.

### Basé sur

**MapLibre GL JS** - Alternative open-source de Mapbox GL

### Objectif métier

Permettre aux utilisateurs de :
- Visualiser géographiquement tous les points de prélèvement
- Identifier rapidement les zones à forte densité
- Consulter les informations d'un point via popup
- Filtrer et rechercher des points spécifiques

### Capacités principales

#### 1. Styles de fond de plan

**Styles disponibles** :

| ID | Nom | Source | Usage |
|----|-----|--------|-------|
| `plan-ign` | Plan IGN | IGN | Défaut (routes, villes, relief) |
| `orthophoto` | Photo aérienne | IGN | Vue satellite |
| `vector-light` | Vecteur clair | OpenMapTiles | Minimaliste |
| `vector-dark` | Vecteur sombre | OpenMapTiles | Mode nuit |

**Fichiers** : `data/map-styles/*.json`

**Sélection** : Bouton basculement dans coin supérieur droit

#### 2. Marqueurs personnalisés SVG

**Génération dynamique** : Fonction `createUsagePieChart(usages)`

**Principe** :
- Chaque point a des **usages** (AEP, irrigation, industrie, etc.)
- Marqueur = **pie chart SVG** coloré selon usages
- Taille : 24×24px (32×32px si sélectionné)

**Exemple SVG généré** :
```xml
<svg width="24" height="24" viewBox="0 0 24 24">
  <!-- Cercle par usage avec arc correspondant au % -->
  <path d="M12,12 L12,0 A12,12 0 0,1 ..." fill="#0078f3" />
  <path d="M12,12 L... A12,12 0 0,1 ..." fill="#6e445a" />
</svg>
```

**Encodage** : SVG encodé en data URL pour utilisation MapLibre

#### 3. Clustering automatique

**Principe** : Points proches regroupés en clusters à petites échelles.

**Configuration** :
- Rayon de clustering : 50px
- Distance max : 100px
- Nombre de niveaux : auto

**Affichage cluster** :
- Cercle avec nombre de points
- Taille proportionnelle au nombre
- Couleur dégradée (bleu → rouge selon densité)

**Interaction** : Clic sur cluster → zoom et décomposition

#### 4. Labels des points

**Affichage** : Nom du point à côté du marqueur

**Conditions** :
- Zoom > 12 : tous les labels
- Zoom 10-12 : labels points sélectionnés uniquement
- Zoom < 10 : pas de labels (clustering actif)

**Style** :
- Font : Marianne (DSFR)
- Taille : 12px (20px si sélectionné)
- Halo blanc pour lisibilité
- Placement : automatique (évitement collisions)

#### 5. Popup interactif

**Déclenchement** : Clic sur marqueur

**Contenu** : Component React `MapPopup` rendu via `ReactDOM.createRoot()`

**Informations affichées** :
- Nom du point
- Type de milieu (surface/souterrain)
- Commune
- Usages (badges)
- Statut (actif/inactif)
- **Lien vers détails** : `/points-prelevement/[id]`

**Fermeture** : Clic hors popup ou bouton fermer

**Particularité technique** : Le popup MapLibre est un élément DOM natif, pas React. Le contenu React est monté via `createRoot()` dans le DOM du popup.

#### 6. Highlight du point sélectionné

**Synchronisation URL** : paramètre `?selectedPoint=xxx`

**Effets visuels** :
- Marqueur agrandi (32px vs 24px)
- Label agrandi (20px vs 12px)
- Zoom automatique sur le point
- Popup ouvert automatiquement

**Usage** : Permet de partager un lien direct vers un point spécifique.

#### 7. Géolocalisation utilisateur

**Bouton** : Icône GPS dans coin inférieur droit

**Fonctionnalité** :
- Demande permission navigateur
- Centre la carte sur position utilisateur
- Affiche marqueur position (cercle bleu pulsant)
- Zoom à niveau 14

**Gestion d'erreur** : Toast si refus permission ou erreur GPS

### Props principales

```javascript
{
  points: Array<{
    id: string,
    nom: string,
    type_milieu: 'surface' | 'souterrain',
    geometry: {type: 'Point', coordinates: [lng, lat]},
    commune: string,
    usages: Array<string>,
    statut: 'actif' | 'inactif'
  }>,

  selectedPointId: string,
  // ID du point à highlighter

  onPointSelect: (pointId) => void,
  // Callback au clic sur point

  defaultCenter: [lng, lat],
  // Centre initial de la carte

  defaultZoom: number,
  // Zoom initial (défaut: 6 pour France entière)

  defaultStyle: 'plan-ign' | 'orthophoto' | 'vector-light' | 'vector-dark',
  // Style de fond initial

  showGeolocate: boolean
  // Afficher bouton géolocalisation (défaut: true)
}
```

### Composants associés

**`MapPopup`** (`src/components/map/map-popup.js`) :
- Contenu du popup
- Affichage détails point
- Lien vers page détails

**`MapLegend`** (`src/components/map/map-legend.js`) :
- Légende des usages (couleurs)
- Légende clustering
- Toggle affichage

**`PointsList`** (`src/components/map/points-list.js`) :
- Liste latérale des points
- Synchronisée avec la carte
- Filtrage et recherche

**`MapFilters`** (`src/components/map/map-filters.js`) :
- Filtres : type milieu, statut, communes, usages
- Appliqués côté client (performance)

### Workflow utilisateur

```mermaid
flowchart TD
    Start[Chargement /points-prelevement] --> LoadData[Chargement points via API]
    LoadData --> InitMap[Initialisation MapLibre]
    InitMap --> RenderMarkers[Rendu marqueurs + clusters]
    
    RenderMarkers --> UserClick{Action ?}
    
    UserClick -->|Clic marqueur| ShowPopup[Affichage popup]
    ShowPopup --> UserClickLink{Clic lien détails ?}
    UserClickLink -->|Oui| Navigate[Navigation vers page détails]
    UserClickLink -->|Non| UserClick
    
    UserClick -->|Clic cluster| ZoomCluster[Zoom + décomposition]
    ZoomCluster --> RenderMarkers
    
    UserClick -->|Change style| SwitchStyle[Changement fond de plan]
    SwitchStyle --> RenderMarkers
    
    UserClick -->|Géolocalisation| GetPosition[Récup position GPS]
    GetPosition --> CenterMap[Centre carte + zoom]
    CenterMap --> RenderMarkers
    
    UserClick -->|Recherche/filtre| FilterPoints[Filtrage points]
    FilterPoints --> RenderMarkers
```

### Performance

**Optimisations** :
- **Clustering** : réduction drastique du nombre de marqueurs affichés
- **Filtrage client-side** : pas de requête API pour chaque filtre
- **Sprites SVG** : génération cachée des marqueurs
- **Debounce** : recherche textuelle avec délai 300ms

**Limitations** :
- > 5000 points : clustering obligatoire (performance)
- Pas de rendu serveur (client-side uniquement)

### Extensions futures

- **Couches thématiques** : affichage zones ZRE, bassins versants
- **Heatmap** : densité de prélèvements
- **Isochrones** : zones à X km d'un point
- **Export carte** : PNG/PDF du viewport

---

## CalendarGrid - Calendrier de disponibilité

### Localisation

`src/components/ui/calendar-grid.js` (145 lignes)

### Rôle

Grille calendaire mensuelle avec coloration par statut, tooltips et interaction au clic.

### Objectif métier

Visualiser rapidement la disponibilité des données sur un mois :
- Jours avec données : colorés
- Jours sans données : gris
- Plusieurs paramètres : dégradé multi-couleurs

### Capacités principales

#### 1. Grille 7×6 (semaines complètes)

- **7 colonnes** : lundi → dimanche
- **6 lignes** : couvre tous les cas (mois commençant dimanche + 31 jours)
- **Jours hors mois** : invisibles (classe `invisible pointer-events-none`)

#### 2. Coloration des jours

**Un paramètre** :
```javascript
{date: '01-01-2024', colorA: '#0078f3'}
```
→ Fond bleu uni

**Deux paramètres** :
```javascript
{date: '01-01-2024', colorA: '#0078f3', colorB: '#6e445a'}
```
→ Dégradé diagonal 45° (bleu → violet)

**CSS généré** :
```css
background: linear-gradient(45deg, #0078f3 50%, #6e445a 50%);
```

#### 3. Tooltips Material-UI

**Contenu personnalisable** : prop `renderTooltipContent(date, data)`

**Usage typique** :
```javascript
renderTooltipContent={(date, data) => (
  <div>
    <p>Date : {formatDate(date)}</p>
    <p>Paramètres : {data.parameters.join(', ')}</p>
    <p>Valeurs : {data.count}</p>
  </div>
)}
```

**Placement** : automatique (évitement bords)

#### 4. Interaction au clic

**Callback** : prop `onDayClick(date, data)`

**Usage** :
- Drill-down vers données journalières
- Sélection de jour dans formulaire
- Ouverture modale de détails

### Props principales

```javascript
{
  year: number,
  // Année (ex: 2024)

  month: number,
  // Mois (0-indexed, 0 = janvier)

  data: Array<{
    date: 'DD-MM-YYYY',
    colorA: string,
    colorB: string  // Optionnel
  }>,
  // Données de coloration par jour

  renderTooltipContent: (date, dayData) => ReactNode,
  // Fonction de rendu du tooltip

  onDayClick: (date, dayData) => void
  // Callback au clic sur jour
}
```

### Utilisation dans l'application

**`PrelevementsSeriesExplorer`** :
- Affiche la disponibilité des données de prélèvement
- Couleur par paramètre
- Tooltip avec liste des paramètres disponibles

**`MonthPrelevementCalendar`** :
- Visualisation des dossiers mensuels
- Couleur selon statut DS
- Clic → redirection vers dossier

### Extensions futures

- **Multi-sélection** : sélection de plages de dates
- **Annotations** : icônes sur certains jours (alerte, validation, etc.)
- **Zoom** : vue année complète (12 mini-calendriers)

---

## FileValidationResult - Validateur de fichiers

### Localisation

`src/components/declarations/file-validation-errors.js`

### Rôle

Affichage des résultats de validation de fichiers Excel/CSV de séries temporelles.

### Objectif métier

Permettre aux utilisateurs (préleveurs, instructeurs) de :
- Vérifier la validité d'un fichier avant import
- Identifier précisément les erreurs (lignes, colonnes)
- Corriger les problèmes dans le fichier source
- Confirmer que le fichier est prêt pour import

### Capacités principales

#### 1. Parsing avec `@fabnum/prelevements-deau-timeseries-parsers`

**Types de fichiers supportés** :

##### `aep-zre` (multi-paramètres)
- Colonnes : Date, Heure, Paramètre1, Paramètre2, ...
- Paramètres : débit, niveau_nappe, température, conductivité, pH, etc.
- Format libre : colonnes détectées automatiquement

##### `camion-citerne` (volumes)
- Colonnes : Date, Heure, Volume
- Volume en m³
- Format fixe

**Parser** :
```javascript
import {parseAepZreFile, parseCamionCiterneFile} from '@fabnum/prelevements-deau-timeseries-parsers'

const result = await parseAepZreFile(file)
// Retourne : {entries, errors, warnings, metadata}
```

#### 2. Détection d'erreurs

**Erreurs bloquantes** (statut `error`) :
- Colonnes obligatoires manquantes
- Format de date invalide
- Valeurs non numériques pour paramètres numériques
- Fichier corrompu ou illisible
- Encodage invalide

**Warnings** (statut `warning`) :
- Valeurs suspectes (hors plage attendue)
- Trous dans les données (dates manquantes)
- Doublons de dates
- Paramètres non reconnus (ajout quand même)

#### 3. Affichage structuré

**Statut global** :
- ✅ **Success** : aucune erreur, warnings possibles
- ⚠️ **Warning** : pas d'erreur mais avertissements
- ❌ **Error** : erreurs bloquantes

**Sections** :

##### Erreurs
- Liste avec numéro de ligne
- Description précise
- Colonne concernée
- Valeur problématique

##### Warnings
- Liste similaire aux erreurs
- Non-bloquants mais à vérifier

##### Statistiques
- Nombre de lignes parsées
- Période couverte (min/max dates)
- Paramètres détectés
- Nombre de valeurs par paramètre

##### Prévisualisation
- Tableau des 10 premières lignes
- Formatage des dates et valeurs
- Mise en évidence des valeurs suspectes

#### 4. Normalisation des données

**Fonction** : `buildLocalSeriesValues(entries)`

**Opérations** :
1. **Normalisation dates** : conversion en ISO 8601
2. **Coercition numérique** : `parseFloat()` avec validation
3. **Détection volumes** : paramètres contenant "volume" → type `volume`
4. **Tri chronologique** : ordre croissant de dates
5. **Dédoublonnage** : suppression doublons exacts

#### 5. Stockage local temporaire

**Utilisation** : `LocalSeriesRegistry` (`src/lib/local-series-registry.js`)

**Principe** :
- Stockage IndexedDB ou localStorage (fallback)
- Préfixe `local-validation:${fileId}`
- Durée : session (suppression au refresh)

**Usage** :
- Pré-visualisation avant import définitif
- Éviter re-parsing à chaque interaction
- Support offline partiel

### Props principales

```javascript
{
  file: File,
  // Fichier à valider

  type: 'aep-zre' | 'camion-citerne',
  // Type de fichier

  onValidationComplete: (result) => void,
  // Callback avec résultat validation

  autoValidate: boolean
  // Démarrer validation automatiquement (défaut: true)
}
```

### Workflow de validation

```mermaid
flowchart TD
    Start[Upload fichier] --> SelectType[Sélection type]
    SelectType --> Parse[Parsing avec parser]
    
    Parse --> CheckErrors{Erreurs ?}
    CheckErrors -->|Oui| ShowErrors[Affichage erreurs]
    ShowErrors --> StatusError[Statut: ERROR]
    
    CheckErrors -->|Non| CheckWarnings{Warnings ?}
    CheckWarnings -->|Oui| ShowWarnings[Affichage warnings]
    ShowWarnings --> StatusWarning[Statut: WARNING]
    
    CheckWarnings -->|Non| StatusSuccess[Statut: SUCCESS]
    
    StatusError --> UserAction{Action ?}
    StatusWarning --> UserAction
    StatusSuccess --> UserAction
    
    UserAction -->|Télécharger fichier corrigé| Download[Téléchargement]
    UserAction -->|Réessayer| Start
    UserAction -->|Importer quand même| Import[Import données]
    
    Import --> Normalize[Normalisation + tri]
    Normalize --> Store[Stockage local temporaire]
    Store --> Preview[Prévisualisation]
```

### Utilisation dans l'application

**Page `/validateur`** :
- Outil public de pré-validation
- Pas de sauvegarde backend
- Feedback immédiat

**Pages dossiers DS** :
- Validation des fichiers joints
- Affichage erreurs par dossier
- Possibilité de re-valider

**Future : Interface préleveur** :
- Validation avant import définitif
- Correction guidée
- Import dans base après validation

### Extensions futures

- **Suggestions de correction** : auto-fix de certaines erreurs
- **Templates** : téléchargement de fichiers exemples
- **Import progressif** : chunks pour gros fichiers
- **Historique validations** : sauvegarde résultats

---

## Ressources complémentaires

- **Storybook** : documentation visuelle et interactive des composants
- **`docs/ARCHITECTURE.md`** : patterns généraux et conventions
- **`docs/PAGES.md`** : utilisation des composants dans les pages
- **`docs/FUTURE_DEVELOPMENT.md`** : évolutions prévues (seuils, interface préleveur, etc.)
- **Code source** : commentaires inline détaillés

## Notes pour les développeurs

### Tests de composants

Les composants complexes devraient être testés :
- **Unit tests** (AVA) : logique métier (hooks, utilities)
- **Integration tests** : interactions composants
- **Storybook** : tests visuels et accessibilité

### Performance

Pour les composants manipulant beaucoup de données :
- Utiliser `useMemo` pour calculs coûteux
- `useCallback` pour fonctions passées en props
- `React.memo` pour éviter re-renders inutiles
- Virtualisation pour longues listes (non implémenté actuellement)

### Accessibilité

Tous les composants doivent respecter :
- **WCAG 2.1 AA** minimum
- **RGAA 4.1** (référentiel français)
- **DSFR** : utiliser composants DSFR quand possible (accessibilité garantie)

### Debugging

- **React DevTools** : inspection state et props
- **Redux DevTools** : si state management global ajouté
- **MapLibre Inspect** : debugging carte (couches, sources, styles)
- **Console logs** : utiliser `console.group()` pour structurer
