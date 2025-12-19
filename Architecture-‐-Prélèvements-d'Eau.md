## Vue d'ensemble

Application Next.js 15 de gestion des prélèvements d'eau pour le compte du Ministère de la Transition Écologique et de la Cohésion des Territoires (MTES-MCT).

Cette application permet de gérer, visualiser et analyser les données de prélèvements d'eau sur le territoire français, avec un système de permissions par territoire et par rôle utilisateur.

## Stack technique

### Framework et outils principaux

- **Next.js 15** avec App Router (Server Components par défaut)
- **React 18** avec Server Components et Client Components
- **Node.js** (version LTS recommandée)
- **NextAuth.js** pour l'authentification par magic link
- **MapLibre GL JS** pour la cartographie interactive

### Design System et UI

- **Design System de l'État** (`@codegouvfr/react-dsfr`) - Composants officiels
- **Material-UI (MUI)** - Intégré via `MuiDsfrThemeProvider` pour compatibilité DSFR
- **Tailwind CSS** - Utilities CSS complémentaires
- **Recharts** - Visualisation de graphiques
- **MUI X Charts** - Graphiques avancés avec dual Y-axis

### Outils de développement

- **XO** - Linter avec règles strictes d'import
- **AVA** - Framework de tests (structure en place)
- **Storybook** - Documentation visuelle des composants

### Parsing et validation

- **`@fabnum/prelevements-deau-timeseries-parsers`** - Parsing de fichiers Excel/CSV de séries temporelles
- Support des formats : `.xlsx`, `.xls`, `.ods`, `.csv`

## Structure du projet

```
prelevement-eau/
├── src/
│   ├── app/                      # Pages Next.js (App Router)
│   │   ├── page.js               # Landing page (publique)
│   │   ├── login/                # Authentification
│   │   ├── dossiers/             # Dossiers Démarches Simplifiées
│   │   ├── points-prelevement/   # Points de prélèvement
│   │   ├── preleveurs/           # Préleveurs
│   │   ├── exploitations/        # Exploitations
│   │   ├── statistiques/         # Statistiques (à remplacer par /dashboard)
│   │   ├── validateur/           # Validateur de fichiers
│   │   └── api/auth/             # Endpoints NextAuth
│   │
│   ├── components/               # Composants React organisés par domaine
│   │   ├── declarations/         # Gestion dossiers DS
│   │   ├── documents/            # Gestion documents
│   │   ├── exploitations/        # Composants exploitation
│   │   ├── form/                 # Formulaires réutilisables
│   │   ├── layout/               # Layout (Header, Footer, SidePanel)
│   │   ├── map/                  # Composants MapLibre
│   │   ├── permissions/          # RequireEditor, RequireReader
│   │   ├── points-prelevement/   # Composants points
│   │   ├── PrelevementsSeriesExplorer/  # Explorateur séries temporelles
│   │   ├── preleveurs/           # Composants préleveur
│   │   ├── regles/               # Gestion règles/seuils
│   │   └── ui/                   # Composants UI génériques
│   │
│   ├── server/                   # Code serveur
│   │   ├── actions/              # Server Actions (API calls)
│   │   ├── api-wrapper.js        # Wrapper authentifié pour fetch
│   │   └── auth.js               # Configuration NextAuth
│   │
│   ├── lib/                      # Fonctions métier et helpers
│   ├── utils/                    # Utilitaires génériques
│   ├── hook/                     # Custom React hooks
│   ├── contexts/                 # React Contexts
│   ├── hoc/                      # Higher-Order Components
│   └── middleware.js             # Next.js middleware (protection routes)
│
├── public/                       # Assets statiques
│   └── images/
│
├── data/                         # Données statiques (styles cartes, etc.)
├── docs/                         # Documentation développeur
├── .github/                      # Configurations GitHub, instructions IA
└── package.json
```

## Conventions de code

### Langues

- **Code, commentaires, commit messages** : Anglais (US)
- **Textes UI, PR titles/descriptions** : Français (langue du README)
- **Docstrings** : Anglais avec style concis et impératif

### Nomenclature

#### Noms de fichiers

- Composants : `kebab-case.js` (ex: `point-prelevement-form.js`)
- Formulaires : `*-creation-form.js`, `*-edition-form.js`, `*-form.js`
- Server Actions : `camelCase.js` (ex: `pointsPrelevement.js`)

#### Noms de variables

- **IDs avec underscores** : `id_point`, `id_preleveur`, `id_exploitation`
- **CamelCase** pour le reste : `pointPrelevement`, `validationErrors`
- **Paramètres mesurables** : `debit`, `niveau_nappe`, `temperature`, `conductivite`, etc.

#### Ordre d'import (XO)

Ordre strictement défini et vérifié par le linter :

```javascript
// 1. React (toujours en premier)
import {useState} from 'react'

// 2. Bibliothèques externes
import {Button} from '@codegouvfr/react-dsfr/Button'
import {Typography} from '@mui/material'

// 3. Modules internes (ordre strict: routes → services → helpers → components)
import {getPointPrelevementAction} from '@/server/actions/pointsPrelevement'
import {formatDate} from '@/lib/format-date'
import {PointForm} from '@/components/points-prelevement/point-form'
```

### ESLint overrides

Les fichiers interagissant avec l'API backend utilisent souvent :

```javascript
/* eslint-disable camelcase */
```

Car l'API retourne des objets avec snake_case (ex: `id_point`, `date_heure_releve`).

## Patterns architecturaux

### 1. Server Actions

**Localisation** : `src/server/actions/`

Toutes les interactions avec l'API backend passent par des Server Actions Next.js.

#### Pattern de base

```javascript
// src/server/actions/pointsPrelevement.js
import {fetchJSON} from '../api-wrapper'
import {withErrorHandling} from './utils'

export async function getPointPrelevementAction(id) {
  return withErrorHandling(async () => {
    return fetchJSON(`api/points-prelevement/${id}`)
  })
}
```

#### Wrapper `withErrorHandling`

Toutes les actions utilisent ce wrapper qui :
- Capture les erreurs
- Retourne un objet standardisé :
  - Succès : `{ success: true, data: {...} }`
  - Erreur : `{ success: false, error: "message", code: 400, validationErrors: [...] }`
- Log les erreurs côté serveur

#### API Wrapper (`src/server/api-wrapper.js`)

Deux fonctions principales :

**`authenticatedFetch(url, options)`**
- Récupère automatiquement la session NextAuth
- Ajoute le header `Authorization: Bearer ${token}`
- Gère FormData, JSON, Blob
- Throw error 401 si pas de session

**`fetchJSON(url, options)`**
- Wrapper au-dessus de `authenticatedFetch`
- Parse automatiquement la réponse JSON
- Gère les erreurs HTTP standardisées

#### Organisation des actions

```
src/server/actions/
├── auth.js              # Authentification (demande magic link)
├── pointsPrelevement.js # CRUD points + recherche référentiels (BNPE, BSS, MESO)
├── preleveurs.js        # CRUD préleveurs
├── exploitations.js     # CRUD exploitations
├── documents.js         # Gestion documents
├── regles.js            # CRUD règles (seuils)
├── series.js            # Séries temporelles (métadonnées, valeurs, agrégation)
├── dossiers.js          # Dossiers DS (récupération, validation)
└── stats.js             # Statistiques
```

### 2. Formulaires

#### Structure de state

Tous les formulaires suivent ce pattern :

```javascript
const [validationErrors, setValidationErrors] = useState([])
const [error, setError] = useState(null)
const [payload, setPayload] = useState({...})
const [isDisabled, setIsDisabled] = useState(true)
```

#### Workflow de soumission

```javascript
const handleSubmit = async () => {
  setError(null)
  setValidationErrors([])
  
  try {
    const cleanedPayload = emptyStringToNull(payload)
    const result = await createPointPrelevementAction(cleanedPayload)
    
    if (result.success) {
      router.push(`/points-prelevement/${result.data.id}`)
    } else if (result.validationErrors) {
      setValidationErrors(result.validationErrors)
    } else {
      setError(result.error)
    }
  } catch (error) {
    setError(error.message)
  }
}
```

#### Validation client

- **Téléphone** : `/^\d{10}$/`
- **Code postal** : `/^\d{5}$/`
- **Email** : validation HTML5 native
- **Fichiers** : types MIME et taille (max 10MB)

#### Helper `emptyStringToNull`

Convertit les chaînes vides en `null` avant envoi API pour éviter les validations backend incohérentes.

### 3. Gestion d'erreur

#### Erreurs de validation (400)

```javascript
// Backend retourne
{
  code: 400,
  validationErrors: [
    { field: 'nom', message: 'Le nom est requis' },
    { field: 'telephone', message: 'Format invalide' }
  ]
}

// Frontend affiche
validationErrors.map(e => (
  <Alert severity="error" key={e.field}>
    {e.field}: {e.message}
  </Alert>
))
```

#### Erreurs génériques

```javascript
if (!result.success) {
  if (result.validationErrors) {
    setValidationErrors(result.validationErrors)
  } else {
    setError(result.error)  // Message générique
  }
}
```

### 4. Data fetching

#### Server Components (défaut)

Les pages Next.js sont des Server Components par défaut :

```javascript
// src/app/points-prelevement/page.js
export default async function PointsPrelevementPage() {
  const result = await getPointsPrelevementAction()
  
  if (!result.success) {
    return <ErrorDisplay error={result.error} />
  }
  
  return <PointsPrelevementMap points={result.data} />
}
```

#### Client Components

Marqués avec `'use client'` pour :
- Interactivité (hooks, event handlers)
- State management
- Browser APIs (localStorage, etc.)

```javascript
'use client'

import {useState} from 'react'

export function PointForm() {
  const [payload, setPayload] = useState({})
  // ...
}
```

#### Force Dynamic Rendering

Pages avec données user-specific :

```javascript
// src/app/statistiques/page.js
export const dynamic = 'force-dynamic'  // Désactive le cache statique

export default async function StatistiquesPage() {
  // Données filtrées par territoire utilisateur
  const stats = await getStatsAction()
  // ...
}
```

### 5. Routing et navigation

#### App Router Next.js 15

- **File-based routing** : chaque fichier `page.js` crée une route
- **Dynamic routes** : `[id]/page.js` → `/points-prelevement/123`
- **Route groups** : `(auth)/login` → `/login` (groupement sans impact URL)

#### Navigation programmatique

```javascript
import {useRouter} from 'next/navigation'

const router = useRouter()
router.push('/points-prelevement/123')
router.refresh()  // Recharge server components
```

#### URL Search Params

Utilisé pour persistance de filtres :

```javascript
// src/app/dossiers/page.js
const searchParams = useSearchParams()
const etat = searchParams.get('etat') || 'en-instruction'
const search = searchParams.get('search') || ''

// Navigation avec params
const params = new URLSearchParams()
params.set('etat', 'accepte')
router.push(`/dossiers?${params.toString()}`)
```

## Variables d'environnement

### Critiques (production)

```bash
# API Backend
NEXT_PUBLIC_API_URL=https://api.example.com

# NextAuth
NEXTAUTH_SECRET=<secret-32-chars>
NEXTAUTH_URL=https://app.example.com

# Démarches Simplifiées
NEXT_PUBLIC_PROCEDURE_DS_ID=123456
```

### Développement

```bash
# API locale
NEXT_PUBLIC_API_URL=http://localhost:8000

# NextAuth local
NEXTAUTH_URL=http://localhost:3000

# Mode dev magic link
NODE_ENV=development  # Active redirection localhost pour magic links
```

## Commandes essentielles

### Développement

```bash
yarn dev                # Lance le serveur de dev + mise à jour icônes DSFR
yarn update-icons       # Force la mise à jour des icônes DSFR (si problème)
```

### Linting et qualité

```bash
yarn lint              # XO avec règles strictes d'import
yarn lint --fix        # Auto-fix des problèmes réparables
```

### Tests

```bash
yarn test              # Lance AVA (structure en place)
```

### Build et déploiement

```bash
yarn build             # Build production
yarn start             # Lance le serveur production
```

## Intégrations externes

### Démarches Simplifiées (DS)

- **Import de dossiers** : récupération via API DS → stockage backend
- **Statut actuel** : lecture seule (consultation dossiers déposés)
- **Vision future** : migration complète vers interface de saisie (voir `docs/FUTURE_DEVELOPMENT.md`)

### Référentiels externes

L'application interroge plusieurs référentiels nationaux :

- **BSS** (Banque du Sous-Sol) : données piézomètres
- **BNPE** (Banque Nationale des Prélèvements d'Eau) : identifiants nationaux
- **MESO** (Référentiel masses d'eau)
- **API Adresse** (geocoding reverse)

Appels via Server Actions dédiées dans `src/server/actions/pointsPrelevement.js`.

## Performance et optimisation

### Stratégies implémentées

1. **Decimation de graphiques** : réduction à 5000 points si > 10000
2. **Gap detection** : insertion de `null` pour éviter lignes continues sur trous de données
3. **Clustering de carte** : groupement automatique de points proches
4. **Dynamic imports** : chargement lazy de composants lourds
5. **Memoization** : `useMemo`, `useCallback` dans composants complexes

### Cache et persistance

- **Server Components** : cache Next.js automatique
- **Force dynamic** : désactivé pour pages user-specific
- **LocalStorage** : cache temporaire validateur de fichiers

## Sécurité

### Protection des routes

- **Middleware Next.js** (`src/middleware.js`) : protège routes privées
- **Vérification backend** : filtrage par territoire automatique
- **JWT sécurisés** : cookies HTTP-only avec préfixe `__Secure-` en production
- **CORS** : géré par backend

### Bonnes pratiques

- Pas de données sensibles dans le code
- Variables d'environnement pour secrets
- Validation côté serveur (client = UX uniquement)
- Pas de logique métier côté client

## Ressources complémentaires

- **Storybook** : documentation visuelle des composants
- **`docs/AUTHENTICATION.md`** : détails système d'authentification et permissions
- **`docs/PAGES.md`** : catalogue des pages et leurs objectifs
- **`docs/COMPONENTS.md`** : composants complexes (SeriesExplorer, TimeSeriesChart, etc.)
- **`docs/FUTURE_DEVELOPMENT.md`** : vision développement (interface préleveur, dashboard instructeur, etc.)
- **`.github/copilot-instructions.md`** : instructions pour agents IA
