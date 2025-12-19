## Vue d'ensemble

Ce document présente la vision à moyen/long terme du développement de l'application de gestion des prélèvements d'eau. Il détaille les fonctionnalités prévues, les workflows envisagés et les priorités de développement.

**Objectif principal** : Remplacer complètement Démarches Simplifiées par une interface de saisie intégrée, avec validation instructeur et système d'alertes automatisées.

---

## Phase 1 : Gestion des Seuils et Conformité

### Priorité A : Intégration automatique règles → graphiques

**Statut actuel** :
- ✅ Modèle de données `regles` implémenté (backend)
- ✅ CRUD complet des règles (frontend)
- ✅ `TimeSeriesChart` supporte les seuils techniques
- ❌ **Pas de connexion automatique** entre les deux

**Objectif** :
Afficher automatiquement les seuils réglementaires sur tous les graphiques de séries temporelles.

**Fonctionnalités à développer** :

#### 1. Récupération des règles applicables

**Nouvelle Server Action** : `getApplicableReglesAction(filters)`

```javascript
// Filters possibles :
{
  pointId: string,
  preleveurId: string,
  exploitationId: string,
  parameter: string,
  dateDebut: 'YYYY-MM-DD',
  dateFin: 'YYYY-MM-DD'
}

// Retourne :
{
  success: true,
  data: [
    {
      id: string,
      parameter: 'debit',
      contrainte_type: 'inferieur',  // < seuil
      contrainte_valeur: 100,
      contrainte_unite: 'm³/h',
      date_debut_validite: '2024-01-01',
      date_fin_validite: '2024-12-31',
      periode_saisonniere: {
        jour_debut: 1,
        mois_debut: 6,
        jour_fin: 30,
        mois_fin: 9
      }
    }
  ]
}
```

**Logique backend** :
- Filtrer règles par point/préleveur/exploitation
- Filtrer par paramètre
- Vérifier validité temporelle (`date_debut_validite`, `date_fin_validite`)
- Calculer périodes saisonnières pour l'année en cours
- Retourner règles actives uniquement

#### 2. Conversion règle → threshold pour TimeSeriesChart

**Nouvelle fonction** : `src/lib/regles.js` - `convertRegleToThreshold(regle, {start, end})`

```javascript
function convertRegleToThreshold(regle, {start, end}) {
  // Cas 1 : Règle annuelle (pas de période saisonnière)
  if (!regle.periode_saisonniere) {
    return {
      type: 'static',
      value: regle.contrainte_valeur,
      color: getColorForContrainte(regle.contrainte_type)
    }
  }
  
  // Cas 2 : Règle saisonnière → threshold dynamique
  const points = []
  
  // Générer points pour chaque année dans la période [start, end]
  for (let year = start.getFullYear(); year <= end.getFullYear(); year++) {
    const debutSaison = new Date(year, regle.periode_saisonniere.mois_debut - 1, regle.periode_saisonniere.jour_debut)
    const finSaison = new Date(year, regle.periode_saisonniere.mois_fin - 1, regle.periode_saisonniere.jour_fin)
    
    points.push(
      {x: debutSaison, y: regle.contrainte_valeur},
      {x: finSaison, y: regle.contrainte_valeur}
    )
    
    // Hors saison : valeur null ou infinie (pas de seuil)
    if (points.length > 0) {
      const lastPoint = points[points.length - 2]
      const dayBefore = new Date(debutSaison)
      dayBefore.setDate(dayBefore.getDate() - 1)
      points.push({x: dayBefore, y: null})
    }
  }
  
  return {
    type: 'dynamic',
    points: points,
    color: getColorForContrainte(regle.contrainte_type)
  }
}

function getColorForContrainte(type) {
  return {
    'inferieur': '#e74c3c',    // Rouge : ne pas dépasser
    'superieur': '#27ae60',    // Vert : minimum à respecter
    'environ': '#f39c12'       // Orange : valeur cible
  }[type]
}
```

#### 3. Intégration dans SeriesExplorer

**Modification** : `src/components/PrelevementsSeriesExplorer/use-chart-series.js`

```javascript
// Hook modifié pour charger et appliquer les règles

const useChartSeries = ({selectedParameters, seriesValues, timelineRange, pointId, preleveurId}) => {
  const [regles, setRegles] = useState([])
  
  // Charger règles applicables
  useEffect(() => {
    async function loadRegles() {
      const result = await getApplicableReglesAction({
        pointId,
        preleveurId,
        parameters: selectedParameters.map(p => p.parameter),
        dateDebut: formatDate(timelineRange.start),
        dateFin: formatDate(timelineRange.end)
      })
      
      if (result.success) {
        setRegles(result.data)
      }
    }
    
    loadRegles()
  }, [pointId, preleveurId, selectedParameters, timelineRange])
  
  // Construction des séries avec seuils
  const chartSeries = useMemo(() => {
    return selectedParameters.map(param => {
      // Trouver règle applicable pour ce paramètre
      const regle = regles.find(r => r.parameter === param.parameter)
      
      const threshold = regle 
        ? convertRegleToThreshold(regle, timelineRange)
        : null
      
      return {
        id: param.parameter,
        label: PARAMETER_CONFIG[param.parameter].name,
        axis: param.axis,
        color: PARAMETER_CONFIG[param.parameter].color,
        data: seriesValues[param.parameter] || [],
        threshold: threshold  // Ajout du seuil
      }
    })
  }, [selectedParameters, seriesValues, regles, timelineRange])
  
  return chartSeries
}
```

**Impact visuel** :
- Ligne de seuil affichée sur le graphique
- Segments de série colorés selon conformité (au-dessus/en-dessous)
- Légende indiquant le seuil et sa source (règle X)

#### 4. Badge de conformité

**Nouveau composant** : `src/components/regles/conformite-badge.js`

```javascript
export function ConformiteBadge({serie, threshold}) {
  const depassements = detectDepassements(serie.data, threshold)
  
  if (depassements.length === 0) {
    return <Badge severity="success">Conforme</Badge>
  }
  
  return (
    <Badge severity="error">
      {depassements.length} dépassement(s)
    </Badge>
  )
}
```

**Affichage** : Sous le graphique, un badge par série avec seuil.

---

### Priorité B : Système d'alertes visuelles

**Objectif** :
Afficher les alertes de dépassement de seuils dans le dashboard instructeur et les pages de détails.

**Fonctionnalités à développer** :

#### 1. Détection automatique des dépassements

**Nouvelle Server Action** : `detectDepassementsAction(filters)`

```javascript
// Filters :
{
  territoireCode: string,  // Filtrage par territoire instructeur
  pointId: string,         // Optionnel : point spécifique
  preleveurId: string,     // Optionnel : préleveur spécifique
  dateDebut: 'YYYY-MM-DD',
  dateFin: 'YYYY-MM-DD',
  parameter: string        // Optionnel
}

// Retourne :
{
  success: true,
  data: {
    depassements: [
      {
        id: string,
        pointId: string,
        pointNom: string,
        preleveurId: string,
        preleveurNom: string,
        parameter: 'debit',
        regleId: string,
        date: '2024-06-15T14:30:00Z',
        valeur: 125,
        seuil: 100,
        unite: 'm³/h',
        ecart_pourcent: 25,
        gravite: 'high' | 'medium' | 'low'
      }
    ],
    stats: {
      total: 42,
      high: 5,
      medium: 18,
      low: 19
    }
  }
}
```

**Logique backend** :
1. Récupérer toutes les règles actives du territoire
2. Pour chaque règle, récupérer les séries de données correspondantes
3. Comparer chaque valeur au seuil (en tenant compte du `contrainte_type`)
4. Détecter les dépassements
5. Calculer gravité basée sur l'écart au seuil :
   - `high` : > 50% d'écart
   - `medium` : 20-50% d'écart
   - `low` : < 20% d'écart

#### 2. Widget d'alertes dans EntityHeader

**Nouveau composant** : `src/components/regles/alertes-widget.js`

```javascript
export function AlertesWidget({pointId, preleveurId}) {
  const [alertes, setAlertes] = useState([])
  
  useEffect(() => {
    async function loadAlertes() {
      const result = await detectDepassementsAction({
        pointId,
        preleveurId,
        dateDebut: formatDate(subDays(new Date(), 30)),  // 30 derniers jours
        dateFin: formatDate(new Date())
      })
      
      if (result.success) {
        setAlertes(result.data.depassements)
      }
    }
    
    loadAlertes()
  }, [pointId, preleveurId])
  
  if (alertes.length === 0) return null
  
  return (
    <Alert severity="warning">
      <strong>{alertes.length} alerte(s) détectée(s)</strong>
      <Button size="small" onClick={() => showDetails()}>
        Voir détails
      </Button>
    </Alert>
  )
}
```

**Affichage** :
- Dans l'header de `/points-prelevement/[id]`
- Dans l'header de `/preleveurs/[id]`
- Dans l'header de `/exploitations/[id]`

#### 3. Modal de détails des alertes

**Nouveau composant** : `src/components/regles/alertes-details-modal.js`

**Contenu** :
- Liste des dépassements avec :
  - Date et heure
  - Paramètre
  - Valeur mesurée vs seuil
  - Écart en %
  - Badge de gravité
- Graphique timeline des dépassements
- Bouton export CSV
- Actions : marquer comme vu, demander correction au préleveur

---

### Priorité C : Dashboard de conformité

**Objectif** :
Vue d'ensemble des dépassements, retards de déclaration et nouvelles saisies pour les instructeurs.

**Nouvelle page** : `/dashboard` (remplace `/statistiques`)

#### Sections du dashboard

##### 1. Vue d'ensemble (KPIs)

**Cartes de compteurs** :
- 🔴 Alertes critiques (dépassements > 50%)
- 🟠 Alertes moyennes (dépassements 20-50%)
- 🔵 Données en attente de validation
- ⏰ Retards de déclaration
- ✅ Points conformes

##### 2. Alertes de dépassement

**Tableau** :
- Liste des dépassements triée par gravité
- Colonnes : Date, Point, Préleveur, Paramètre, Valeur, Seuil, Écart, Actions
- Filtres : gravité, paramètre, préleveur, période
- Pagination

**Actions par ligne** :
- Voir détails point
- Contacter préleveur
- Marquer comme traité

##### 3. Données en attente de validation

**Tableau** :
- Liste des saisies préleveurs avec statut `en_attente_validation`
- Colonnes : Date saisie, Préleveur, Point, Période, Nb valeurs, Actions
- Filtres : préleveur, point, date saisie

**Actions** :
- Valider
- Demander correction
- Voir graphique

##### 4. Retards de déclaration

**Tableau** :
- Préleveurs sans déclaration depuis > X jours (configurable)
- Colonnes : Préleveur, Dernier relevé, Jours écoulés, Fréquence attendue, Actions

**Actions** :
- Relancer par email
- Marquer comme suspendu
- Voir historique

##### 5. Graphiques de synthèse

- **Timeline des dépassements** : évolution mensuelle
- **Top 10 préleveurs** : nombre de dépassements
- **Répartition par paramètre** : pie chart
- **Taux de conformité** : gauge chart

#### Permissions

**Accès** : **Editor uniquement** (instructeurs)

**Filtrage** : Données du territoire de l'instructeur connecté

---

## Phase 2 : Interface Préleveur

### Objectif global

Permettre aux préleveurs de saisir directement leurs données dans l'application, remplaçant progressivement Démarches Simplifiées.

### Nouveaux rôles utilisateur

#### Rôle `preleveur`

**Capacités** :
- Consultation de ses propres points, exploitations
- Saisie de données de prélèvement
- Correction de données existantes
- **Pas d'accès** aux autres préleveurs, dossiers DS, statistiques globales

**Filtrage backend** :
- Toutes les requêtes filtrées par `id_preleveur` de l'utilisateur
- Vérification stricte : un préleveur ne voit que ses données

#### Rôle `mandataire`

**Capacités** :
- **Toutes les capacités de `preleveur`**
- Saisie pour **plusieurs préleveurs** (liste définie en base)
- Sélection du préleveur lors de la saisie

**Modèle de données** :
```sql
-- Nouvelle table
CREATE TABLE user_mandataire_preleveurs (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  preleveur_id INTEGER REFERENCES preleveurs(id),
  date_debut DATE,
  date_fin DATE,
  UNIQUE(user_id, preleveur_id)
);
```

**Workflow** :
1. Mandataire se connecte
2. Sélectionne un préleveur dans sa liste
3. Saisit les données pour ce préleveur
4. Données associées au préleveur sélectionné (pas au mandataire)

### Nouvelles pages

#### `/mes-points` - Points du préleveur

**Accès** : `preleveur` ou `mandataire`

**Contenu** :
- Liste des points du préleveur connecté (ou sélectionné si mandataire)
- Carte des points
- Filtres : statut, commune, usage
- Lien vers détails point (vue limitée, pas de modification)

**Différence avec `/points-prelevement`** :
- Données filtrées par préleveur
- Pas de bouton "Ajouter" (gestion par instructeur)
- Vue simplifiée (moins d'informations administratives)

#### `/mes-exploitations` - Exploitations du préleveur

**Accès** : `preleveur` ou `mandataire`

**Contenu** :
- Liste des exploitations du préleveur
- Statut d'exploitation
- Graphiques de prélèvement
- Alertes de dépassement (si applicable)

#### `/mes-donnees` - Saisie de données

**Accès** : `preleveur` ou `mandataire`

**Objectif** : Interface unifiée de saisie de données de prélèvement.

##### Section 1 : Sélection (mandataires uniquement)

**Composant** : `PreleveurSelector`

**Contenu** :
- Dropdown des préleveurs autorisés
- Badge indiquant le préleveur actif
- Changement dynamique sans refresh

##### Section 2 : Sélection point et période

**Composant** : `PointPeriodSelector`

**Contenu** :
- Autocomplete des points du préleveur
- Sélection de période (mois ou plage personnalisée)
- Affichage des données existantes sur la période

##### Section 3A : Saisie simplifiée (camion-citerne)

**Objectif** : Formulaire calendaire pour petits préleveurs (volume uniquement).

**Composant** : `SimplifiedDataEntryForm`

**Fonctionnalités** :
- **Calendrier mensuel** : saisie rapide jour par jour
- **Input numérique** : clic sur jour → popup de saisie
- **Validation** : valeurs > 0, format numérique
- **Sauvegarde** : batch save à la fin du mois
- **Indicateurs visuels** :
  - Jour avec données : vert
  - Jour sans données : blanc
  - Jour avec alerte (seuil dépassé) : rouge

##### Section 3B : Import de fichiers (multi-paramètres)

**Objectif** : Upload de fichiers Excel pour préleveurs avancés (AEP, industrie).

**Composant** : `FileImportForm`

**Workflow** :

```mermaid
flowchart TD
    Start[Sélection fichier] --> Upload[Upload]
    Upload --> Validate[Validation avec parser]
    
    Validate --> CheckErrors{Erreurs ?}
    CheckErrors -->|Oui| ShowErrors[Affichage erreurs]
    ShowErrors --> UserFix{Correction ?}
    UserFix -->|Re-upload| Upload
    UserFix -->|Abandon| End[Annulation]
    
    CheckErrors -->|Non| Preview[Prévisualisation données]
    Preview --> UserConfirm{Confirmation ?}
    UserConfirm -->|Non| End
    UserConfirm -->|Oui| Save[Sauvegarde en base]
    
    Save --> StatusPending[Statut: en_attente_validation]
    StatusPending --> Notify[Notification instructeur]
    Notify --> Success[Succès]
```

**Fonctionnalités** :
- Réutilisation de `FileValidationResult` (composant existant)
- Prévisualisation graphique avant import
- Détection des doublons (merge ou remplacement)
- Statut `en_attente_validation` automatique
- Email de confirmation au préleveur

##### Section 3C : Correction de données existantes

**Objectif** : Permettre la correction de valeurs déjà saisies.

**Composant** : `DataCorrectionForm`

**Interface** :
- Tableau des valeurs existantes sur la période sélectionnée
- Colonnes : Date, Heure, Paramètre, Valeur actuelle, Nouvelle valeur, Actions
- Inline editing : clic sur cellule → édition
- Bouton "Supprimer" par ligne
- Historique des modifications (audit trail)

**Validation instructeur** :
- Corrections > X% → nécessitent validation instructeur
- Corrections < X% → appliquées directement (seuil configurable)

##### Section 3D : Complétion de trous

**Objectif** : Identifier et combler les trous dans les données.

**Composant** : `GapFillingForm`

**Workflow** :
1. Détection automatique des trous (jours sans données)
2. Affichage liste des trous détectés
3. Saisie rapide pour chaque trou
4. Option "Pas de prélèvement ce jour" (valeur 0 ou null selon paramètre)

**Interface** :
```
Trous détectés (15) :

┌────────────────────────────────────┐
│ 05/06/2024 - Débit                 │
│ [ 50 m³/h ] [Pas de prélèvement]   │
└────────────────────────────────────┘

┌────────────────────────────────────┐
│ 07/06/2024 - Débit                 │
│ [ 45 m³/h ] [Pas de prélèvement]   │
└────────────────────────────────────┘

[Suivant] [Enregistrer tout]
```

### Workflow de validation instructeur

```mermaid
sequenceDiagram
    participant Preleveur
    participant Interface
    participant Backend
    participant Instructeur
    
    Preleveur->>Interface: Saisit/importe données
    Interface->>Backend: POST /api/series (statut: en_attente_validation)
    Backend->>Backend: Enregistre données + log audit
    Backend->>Instructeur: Email notification nouvelle saisie
    Backend->>Preleveur: Email confirmation saisie
    
    Instructeur->>Interface: Visite /dashboard
    Interface->>Backend: GET /api/validations-en-attente
    Backend->>Interface: Liste saisies à valider
    
    Instructeur->>Interface: Clic "Valider" ou "Demander correction"
    
    alt Validation
        Interface->>Backend: POST /api/series/:id/valider
        Backend->>Backend: Statut → validee
        Backend->>Preleveur: Email validation OK
    else Demande correction
        Interface->>Backend: POST /api/series/:id/demander-correction {commentaire}
        Backend->>Backend: Statut → correction_demandee
        Backend->>Preleveur: Email avec commentaire instructeur
        
        Preleveur->>Interface: Corrige données
        Interface->>Backend: PUT /api/series/:id (statut: en_attente_validation)
        Backend->>Instructeur: Email nouvelle soumission après correction
    end
```

**États des données** :
- `brouillon` : Saisie en cours, non soumise
- `en_attente_validation` : Soumise, attend instructeur
- `correction_demandee` : Instructeur demande correction
- `validee` : Validée par instructeur
- `refusee` : Refusée par instructeur (cas exceptionnel)

**Table audit** :
```sql
CREATE TABLE series_audit_log (
  id SERIAL PRIMARY KEY,
  series_id INTEGER REFERENCES series(id),
  user_id INTEGER REFERENCES users(id),
  action VARCHAR(50),  -- 'created', 'updated', 'validated', 'correction_requested', 'deleted'
  old_statut VARCHAR(50),
  new_statut VARCHAR(50),
  commentaire TEXT,
  timestamp TIMESTAMP DEFAULT NOW()
);
```

---

## Phase 3 : Notifications et Migration DS

### Système de notifications email

**Objectif** :
Automatiser les communications avec les préleveurs et instructeurs.

#### Types de notifications

##### 1. Notifications préleveurs

**Déclencheurs** :
- Nouvelle validation de données (statut `validee`)
- Demande de correction (statut `correction_demandee`)
- Alerte de dépassement de seuil
- Retard de déclaration (> X jours sans saisie)
- Approche de quota annuel (> 80% consommé)

**Template exemple** (retard de déclaration) :
```
Objet : Rappel - Déclaration de prélèvement à effectuer

Bonjour [Nom préleveur],

Nous constatons que vous n'avez pas déclaré de prélèvement sur le point 
"[Nom point]" depuis [X jours].

Selon votre fréquence habituelle, une déclaration est attendue.

Merci de vous connecter à l'interface pour :
- Saisir vos données : [Lien /mes-donnees]
- Ou signaler une interruption de prélèvement

Cordialement,
[Service instructeur]
```

##### 2. Notifications instructeurs

**Déclencheurs** :
- Nouvelle saisie préleveur (statut `en_attente_validation`)
- Dépassement de seuil critique (> 50%)
- Nouvelle correction soumise après demande
- Quota annuel dépassé par un préleveur

**Template exemple** (nouvelle saisie) :
```
Objet : Nouvelle déclaration à valider - [Nom préleveur]

Bonjour,

[Nom préleveur] a soumis une nouvelle déclaration :
- Point : [Nom point]
- Période : [Dates]
- Nombre de valeurs : [X]

Accéder au dashboard de validation : [Lien /dashboard]

Données en attente de validation : [Y]
```

#### Infrastructure technique

**Solution recommandée** : Système de queues avec workers

```mermaid
flowchart LR
    Trigger[Événement déclencheur] --> Queue[Queue Redis/Bull]
    Queue --> Worker1[Worker Email]
    Queue --> Worker2[Worker Email]
    Queue --> Worker3[Worker Email]
    
    Worker1 --> SMTP[Serveur SMTP]
    Worker2 --> SMTP
    Worker3 --> SMTP
    
    SMTP --> User[Destinataire]
    
    Worker1 --> Log[Log d'envoi]
    Log --> DB[(Database)]
```

**Stack** :
- **Bull** (job queue) + Redis
- **Nodemailer** (envoi SMTP)
- **Handlebars** (templates email)

**Table logs** :
```sql
CREATE TABLE email_logs (
  id SERIAL PRIMARY KEY,
  recipient_email VARCHAR(255),
  template_name VARCHAR(100),
  subject TEXT,
  status VARCHAR(50),  -- 'sent', 'failed', 'bounced'
  error_message TEXT,
  sent_at TIMESTAMP,
  user_id INTEGER REFERENCES users(id)
);
```

#### Configuration préleveur

**Nouvelle section** : `/mes-donnees/preferences`

**Options** :
- ☑️ Recevoir alertes de dépassement
- ☑️ Recevoir rappels de déclaration
- ☑️ Recevoir résumés mensuels
- Fréquence rappels : [Dropdown : 7j, 14j, 30j]

**Stockage** : table `user_email_preferences`

### Migration complète hors Démarches Simplifiées

**Objectif** :
Une fois l'interface de saisie stable et adoptée, supprimer la dépendance à DS.

#### Plan de migration

##### Phase 1 : Coexistence (durée : 6-12 mois)

**Double saisie** :
- DS reste disponible pour préleveurs habitués
- Interface proposée en alternative
- Import automatique des dossiers DS dans l'interface (comme actuellement)

**Communication** :
- Emails aux préleveurs : incitation à tester l'interface
- Formation/tutoriels vidéo
- Support technique dédié

##### Phase 2 : Bascule progressive (durée : 3-6 mois)

**Territoire par territoire** :
- Sélection de territoires pilotes
- Désactivation DS pour ces territoires
- Interface obligatoire
- Monitoring retours utilisateurs

**Critères de bascule** :
- > 80% des préleveurs ont utilisé l'interface
- Taux de satisfaction > 75%
- Pas de bugs critiques depuis 3 mois

##### Phase 3 : Arrêt complet DS (durée : 1 mois)

**Actions** :
- Désactivation de tous les endpoints DS
- Suppression de la page `/dossiers`
- Suppression de la page `/statistiques` (déjà remplacée par `/dashboard`)
- Archivage des données DS historiques
- Communication officielle

**Cleanup code** :
- Supprimer `src/server/actions/dossiers.js`
- Supprimer `src/components/declarations/`
- Supprimer `/app/dossiers/`
- Supprimer `/app/statistiques/`
- Mettre à jour documentation

#### Archivage données DS

**Stratégie** :
- Conservation des données DS historiques (obligation légale)
- Création d'une vue read-only : `/archives-ds`
- Export CSV de tous les dossiers historiques
- Pas de nouvelles imports DS

**Table** :
```sql
CREATE TABLE dossiers_ds_archive (
  -- Copie de la table dossiers actuelle
  -- + champ archived_at TIMESTAMP
);
```

---

## Diagrammes de workflows futurs

### Workflow complet : Saisie préleveur → Validation instructeur

```mermaid
sequenceDiagram
    participant P as Préleveur
    participant UI as Interface
    participant API as Backend
    participant Email as Système Email
    participant I as Instructeur
    
    Note over P,I: Phase 1 : Saisie
    P->>UI: Visite /mes-donnees
    UI->>API: GET /api/mes-points
    API->>UI: Liste points
    P->>UI: Sélectionne point + période
    
    alt Saisie simplifiée
        P->>UI: Remplit calendrier
        UI->>API: POST /api/series/batch {statut: en_attente_validation}
    else Import fichier
        P->>UI: Upload fichier
        UI->>UI: Validation locale
        P->>UI: Confirme import
        UI->>API: POST /api/series/import {statut: en_attente_validation}
    end
    
    API->>API: Enregistre données + audit log
    API->>Email: Queue email confirmation (préleveur)
    API->>Email: Queue email notification (instructeur)
    Email->>P: Email confirmation
    Email->>I: Email nouvelle saisie
    
    Note over P,I: Phase 2 : Validation
    I->>UI: Visite /dashboard
    UI->>API: GET /api/validations-en-attente
    API->>UI: Liste saisies
    I->>UI: Consulte graphique + détails
    
    alt Validation OK
        I->>UI: Clic "Valider"
        UI->>API: POST /api/series/:id/valider
        API->>API: Statut → validee
        API->>Email: Queue email validation (préleveur)
        Email->>P: Email données validées
    else Demande correction
        I->>UI: Clic "Demander correction" + commentaire
        UI->>API: POST /api/series/:id/demander-correction
        API->>API: Statut → correction_demandee
        API->>Email: Queue email correction (préleveur)
        Email->>P: Email avec commentaire
        
        P->>UI: Corrige données
        UI->>API: PUT /api/series/:id {statut: en_attente_validation}
        API->>Email: Queue email re-soumission (instructeur)
        Email->>I: Email nouvelle soumission
    end
```

### Workflow détection et traitement alertes

```mermaid
flowchart TD
    Start[Cron job quotidien] --> LoadRegles[Charger règles actives]
    LoadRegles --> LoadData[Charger données dernières 24h]
    
    LoadData --> Compare{Pour chaque règle}
    Compare --> CheckThreshold{Valeur vs seuil ?}
    
    CheckThreshold -->|Dépassement| CalcGravity[Calculer gravité]
    CalcGravity --> SaveAlert[Enregistrer alerte en base]
    SaveAlert --> QueueEmail{Gravité ?}
    
    QueueEmail -->|High| EmailImmediate[Email immédiat instructeur + préleveur]
    QueueEmail -->|Medium| EmailDaily[Email dans résumé quotidien]
    QueueEmail -->|Low| EmailWeekly[Email dans résumé hebdomadaire]
    
    CheckThreshold -->|OK| Compare
    
    EmailImmediate --> UpdateDashboard[Mise à jour dashboard]
    EmailDaily --> UpdateDashboard
    EmailWeekly --> UpdateDashboard
    
    UpdateDashboard --> End[Fin]
```

---

## Priorités et estimations

### Phase 1 : Gestion des seuils (2-3 mois)

| Tâche | Priorité | Estimation | Dépendances |
|-------|----------|------------|-------------|
| Server Action `getApplicableReglesAction` | Haute | 2j | Backend : endpoint API |
| Fonction `convertRegleToThreshold` | Haute | 1j | - |
| Modification `use-chart-series.js` | Haute | 3j | Les 2 précédentes |
| Composant `ConformiteBadge` | Moyenne | 1j | - |
| Server Action `detectDepassementsAction` | Haute | 3j | Backend : algorithme détection |
| Composant `AlertesWidget` | Moyenne | 2j | `detectDepassementsAction` |
| Modal `AlertesDetailsModal` | Basse | 2j | - |
| Page `/dashboard` - structure | Haute | 3j | - |
| Dashboard - section KPIs | Haute | 2j | `detectDepassementsAction` |
| Dashboard - section alertes | Haute | 3j | - |
| Dashboard - section validations | Moyenne | 2j | - |
| Dashboard - section retards | Moyenne | 2j | Backend : détection retards |
| Dashboard - graphiques synthèse | Basse | 3j | - |

**Total estimé** : **29 jours** (≈6 semaines avec tests et imprévus)

### Phase 2 : Interface préleveur (3-4 mois)

| Tâche | Priorité | Estimation | Dépendances |
|-------|----------|------------|-------------|
| Modèle `user_mandataire_preleveurs` | Haute | 1j | Backend : migration DB |
| Middleware : nouveaux rôles | Haute | 2j | - |
| Hook `usePermissions` étendu | Haute | 1j | - |
| Composants `RequirePreleveur`, etc. | Haute | 1j | - |
| Page `/mes-points` | Moyenne | 3j | - |
| Page `/mes-exploitations` | Moyenne | 2j | - |
| Composant `PreleveurSelector` | Haute | 1j | - |
| Composant `PointPeriodSelector` | Haute | 2j | - |
| Composant `SimplifiedDataEntryForm` | Haute | 5j | - |
| Composant `FileImportForm` | Haute | 3j | Réutilisation validateur |
| Composant `DataCorrectionForm` | Moyenne | 4j | - |
| Composant `GapFillingForm` | Basse | 3j | - |
| Workflow validation : backend | Haute | 5j | Backend : endpoints + audit |
| Workflow validation : frontend | Haute | 3j | Backend prêt |
| Table `series_audit_log` | Haute | 1j | Backend : migration DB |

**Total estimé** : **37 jours** (≈8 semaines)

### Phase 3 : Notifications et migration DS (2-3 mois)

| Tâche | Priorité | Estimation | Dépendances |
|-------|----------|------------|-------------|
| Setup Bull + Redis | Haute | 2j | Infra : Redis installé |
| Worker emails | Haute | 3j | Bull setup |
| Templates Handlebars | Moyenne | 2j | - |
| Table `email_logs` | Moyenne | 1j | Backend : migration DB |
| Notifications préleveurs (tous types) | Haute | 5j | Worker emails |
| Notifications instructeurs | Haute | 3j | Worker emails |
| Page `/mes-donnees/preferences` | Basse | 2j | - |
| Table `user_email_preferences` | Basse | 1j | Backend : migration DB |
| Plan communication migration | Haute | 3j | - |
| Tutoriels vidéo | Moyenne | 5j | - |
| Monitoring adoption | Haute | 2j | - |
| Bascule pilote | Haute | 5j | Adoption > 80% |
| Cleanup code DS | Moyenne | 3j | Bascule complète |
| Vue `/archives-ds` | Basse | 2j | - |

**Total estimé** : **39 jours** (≈8 semaines)

---

## Risques et mitigations

### Risques techniques

| Risque | Impact | Probabilité | Mitigation |
|--------|--------|-------------|------------|
| Performance graphiques avec seuils | Moyen | Faible | Decimation + memoization |
| Charge serveur (détection quotidienne) | Élevé | Moyen | Cron optimisé + indexation DB |
| Volume emails (spam) | Élevé | Moyen | Throttling + préférences user |
| Perte de données lors migration DS | Critique | Faible | Double vérification + archivage |

### Risques métier

| Risque | Impact | Probabilité | Mitigation |
|--------|--------|-------------|------------|
| Adoption faible de l'interface | Élevé | Moyen | Formation + communication + support |
| Résistance au changement (DS) | Moyen | Élevé | Transition progressive + pilotes |
| Validation instructeur = goulot | Élevé | Moyen | Auto-validation partielle + SLA |
| Erreurs de saisie préleveurs | Moyen | Élevé | Validation stricte + aide contextuelle |

---

## Conclusion et recommandations

### Recommandations générales

1. **Approche incrémentale** : Déployer phase par phase avec validation utilisateurs
2. **Feedback loops** : Collecter retours préleveurs/instructeurs à chaque étape
3. **Tests utilisateurs** : Sessions de test avant chaque release majeure
4. **Documentation** : Maintenir docs à jour + tutoriels vidéo
5. **Monitoring** : Logs, métriques, alertes sur tous les flux critiques

### Ordre de priorité suggéré

**Court terme (3-6 mois)** :
1. Intégration règles → graphiques (Phase 1A)
2. Dashboard instructeur v1 (Phase 1C partiel)
3. Interface préleveur consultation (Phase 2 partiel)

**Moyen terme (6-12 mois)** :
4. Système d'alertes visuelles (Phase 1B)
5. Saisie simplifiée préleveur (Phase 2)
6. Workflow validation (Phase 2)

**Long terme (12-18 mois)** :
7. Notifications email (Phase 3)
8. Dashboard instructeur complet (Phase 1C complet)
9. Migration hors DS (Phase 3)
