## Vue d'ensemble

L'application utilise un système d'authentification par **magic link** (lien envoyé par email) basé sur NextAuth.js, avec un système de permissions à plusieurs niveaux (actuellement 2 rôles, évolution vers 4 rôles prévue).

Chaque utilisateur est rattaché à un **territoire** (département ou région), ce qui filtre automatiquement les données affichées et accessibles.

## Architecture d'authentification

### Configuration NextAuth

**Fichier** : `src/server/auth.js`

#### Provider : Credentials (Magic Link)

NextAuth est configuré avec un `CredentialsProvider` simulant un magic link :

1. **Demande de magic link** (`/login`)
   - Utilisateur entre son email
   - Server Action `requestMagicLinkAction()` appelle `POST /api/auth/magic-link`
   - Backend envoie un email avec token
   - En dev : header `X-Redirect-Uri` pour rediriger vers `localhost:3000`

2. **Vérification du token** (`/auth/callback?token=xxx`)
   - Page callback appelle `signIn('credentials', {token})`
   - CredentialsProvider appelle `GET /api/auth/verify?token=xxx`
   - Backend retourne les infos utilisateur + territoire + rôle

3. **Session JWT persistante**
   - Durée : 30 jours
   - Stratégie : JWT (pas de database)
   - Cookies HTTP-only sécurisés
   - Préfixe `__Secure-` en production HTTPS

#### Callbacks NextAuth

**`jwt` callback**
```javascript
async jwt({ token, user }) {
  if (user) {
    // Premier login : enrichir le token
    token.accessToken = user.token
    token.territoire = user.territoire
    token.role = user.role
    token.userInfo = user.userInfo
  }
  return token
}
```

**`session` callback**
```javascript
async session({ session, token }) {
  // Transférer les données du JWT vers la session
  session.accessToken = token.accessToken
  session.territoire = token.territoire
  session.role = token.role
  session.userInfo = token.userInfo
  return session
}
```

### Endpoints NextAuth

- `GET/POST /api/auth/[...nextauth]` : Endpoints NextAuth standards
- `GET /api/auth/session` : Récupération session côté client
- `POST /api/auth/signout` : Déconnexion

### Pages d'authentification

- `/login` : Formulaire de demande de magic link
- `/auth/callback` : Vérification du token et création de session
- `/auth/verify` : Redirection intermédiaire (temporisation)
- `/auth/error` : Affichage erreurs auth (permissions, token invalide, etc.)

## Système de permissions actuel

### Rôles existants

#### 1. `reader` (Lecteur)

**Capacités** :
- Consultation de toutes les pages protégées
- Lecture des points de prélèvement, préleveurs, exploitations
- Consultation des dossiers Démarches Simplifiées
- Accès aux statistiques de son territoire
- Accès aux graphiques et séries temporelles
- **Pas de modification** : lecture seule

**Cas d'usage** :
- Agents en consultation
- Partenaires institutionnels
- Observateurs

#### 2. `editor` (Éditeur)

**Capacités** :
- **Toutes les capacités de `reader`**
- Création, modification, suppression de :
  - Points de prélèvement
  - Préleveurs
  - Exploitations
  - Documents
  - Règles (seuils)
  - Séries temporelles (import de fichiers)

**Cas d'usage** :
- Instructeurs principaux
- Gestionnaires de territoire
- Administrateurs métier

### Filtrage par territoire

**Principe** : Chaque utilisateur a un territoire (code + nom) dans sa session.

**Implémentation** :
- Le token JWT contient `territoire: {code, nom}`
- L'API backend **filtre automatiquement** les requêtes par territoire
- Pas de filtrage côté frontend (confiance au backend)

**Exception** : La page d'accueil (`/`) affiche les stats **globales** (tous territoires).

### Vérification des permissions

#### Middleware Next.js (`src/middleware.js`)

**Rôle** : Protéger les routes avant même le rendu de la page.

**Routes protégées (minimum `reader`)** :
```javascript
const protectedPaths = [
  '/dossiers/:path*',
  '/points-prelevement/:path*',
  '/preleveurs/:path*',
  '/exploitations/:path*',
  '/statistiques'
]
```

**Routes nécessitant `editor`** :
```javascript
const editorOnlyPattern = /\/(new|edit|delete)/
```

Détecte les segments d'URL : `/new`, `/edit`, `/delete`

**Redirections** :
- Pas de session → `/login`
- Permissions insuffisantes → `/auth/error?reason=insufficient_permissions`

#### Hook `usePermissions()`

**Fichier** : `src/hook/use-permissions.js`

**Usage côté client** :
```javascript
const {canRead, canEdit, userRole, territoire, isLoading, isAuthenticated} = usePermissions()

if (canEdit) {
  return <Button>Modifier</Button>
}
```

**Retourne** :
```javascript
{
  canRead: boolean,           // true pour reader OU editor
  canEdit: boolean,           // true pour editor uniquement
  userRole: 'reader' | 'editor' | null,
  territoire: {code: string, nom: string} | null,
  isLoading: boolean,
  isAuthenticated: boolean
}
```

#### Composants de permission

**Fichier** : `src/components/permissions/`

**`<RequireEditor>`**
```javascript
<RequireEditor fallback={<ReadOnlyView />}>
  <EditForm />
</RequireEditor>
```

**`<RequireReader>`**
```javascript
<RequireReader fallback={<LoginPrompt />}>
  <ProtectedContent />
</RequireReader>
```

**Props** :
- `fallback` : Élément affiché si permissions insuffisantes
- `children` : Contenu protégé

### Boutons conditionnels

**Pattern** : Utilisation de `requireEditor` prop dans les headers de page.

**Exemple** (`EntityHeader` component) :
```javascript
<EntityHeader
  title="Point de prélèvement"
  actions={[
    {
      label: 'Modifier',
      onClick: handleEdit,
      requireEditor: true  // Visible uniquement pour editors
    },
    {
      label: 'Supprimer',
      onClick: handleDelete,
      requireEditor: true
    }
  ]}
/>
```

## Évolution future : 4 rôles

### Rôles prévus

#### 1. `reader` (inchangé)
Consultation pure, pas de modification.

#### 2. `editor` (inchangé)
Instructeur avec droits complets sur son territoire.

#### 3. `preleveur` (futur)

**Objectif** : Permettre aux préleveurs de gérer leurs propres données.

**Capacités prévues** :
- Consultation de **ses propres** points de prélèvement
- Consultation de **ses propres** exploitations
- **Saisie de données** de prélèvement :
  - Formulaire simplifié (camion-citerne, calendrier)
  - Import de fichiers multi-paramètres
  - Correction de données existantes
  - Complétion de trous dans les séries
- **Pas d'accès** aux dossiers DS, préleveurs, statistiques globales

**Workflow validation** :
1. Préleveur saisit/importe des données
2. Statut : `en_attente_validation`
3. Instructeur (`editor`) valide ou demande correction
4. Préleveur corrige si nécessaire
5. Instructeur valide définitivement

**Filtrage de données** :
- Backend filtre par `id_preleveur` de l'utilisateur connecté
- Pas d'accès aux données d'autres préleveurs

#### 4. `mandataire` (futur)

**Objectif** : Permettre à un bureau d'études ou consultant de saisir des données pour **plusieurs préleveurs**.

**Capacités prévues** :
- **Toutes les capacités de `preleveur`**
- Saisie pour **plusieurs préleveurs** (liste définie en base)
- Sélection du préleveur lors de la saisie
- Consultation multi-préleveurs (ceux dont il est mandataire)

**Différence avec `preleveur`** :
- `preleveur` : 1 utilisateur = 1 préleveur
- `mandataire` : 1 utilisateur = N préleveurs (relation many-to-many)

**Filtrage de données** :
- Backend filtre par liste de `id_preleveur` autorisés
- Vérification des relations en base (`user_mandataire_preleveurs`)

### Impact sur le middleware

**Nouvelle logique de protection** :

```javascript
// Routes publiques (inchangé)
'/', '/login', '/validateur'

// Routes reader minimum (inchangé)
'/dossiers', '/points-prelevement', '/statistiques', '/preleveurs', '/exploitations'

// Routes editor uniquement (inchangé)
'/:path*/new', '/:path*/edit', '/:path*/delete'

// NOUVELLES routes preleveur/mandataire
'/mes-donnees'           // Saisie données préleveur
'/mes-points'            // Points du préleveur
'/mes-exploitations'     // Exploitations du préleveur

// NOUVELLE route instructeur uniquement
'/dashboard'             // Dashboard instructeur (remplace /statistiques)
```

### Impact sur les composants

**Nouveaux composants de permission** :
- `<RequirePreleveur>` : nécessite `preleveur` ou `mandataire` ou `editor`
- `<RequireMandataire>` : nécessite `mandataire` ou `editor`
- `<RequireInstructeur>` : nécessite `editor` uniquement

**Hook `usePermissions()` étendu** :
```javascript
{
  canRead: boolean,
  canEdit: boolean,
  canSubmitData: boolean,     // NOUVEAU : preleveur/mandataire/editor
  isMandataire: boolean,      // NOUVEAU
  isPreleveur: boolean,       // NOUVEAU
  isInstructeur: boolean,     // NOUVEAU : alias de canEdit
  userRole: 'reader' | 'editor' | 'preleveur' | 'mandataire',
  territoire: {...},
  preleveurIds: string[],     // NOUVEAU : liste pour mandataires
  isLoading: boolean,
  isAuthenticated: boolean
}
```

## Diagramme d'authentification

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant NextAuth
    participant Backend

    User->>Frontend: Visite /login
    Frontend->>User: Affiche formulaire email
    
    User->>Frontend: Entre email + submit
    Frontend->>Backend: POST /api/auth/magic-link
    Backend->>Backend: Génère token + enregistre
    Backend->>User: Envoie email avec lien
    Backend->>Frontend: Retourne {success: true}
    Frontend->>User: Affiche "Email envoyé"

    User->>User: Clique lien dans email
    User->>Frontend: GET /auth/callback?token=xxx
    Frontend->>NextAuth: signIn('credentials', {token})
    NextAuth->>Backend: GET /api/auth/verify?token=xxx
    Backend->>Backend: Vérifie token valide
    Backend->>NextAuth: Retourne user + territoire + role
    NextAuth->>NextAuth: Crée JWT session (30j)
    NextAuth->>Frontend: Set cookies + session
    Frontend->>User: Redirect vers /dossiers

    User->>Frontend: Visite page protégée
    Frontend->>Frontend: Middleware vérifie session
    Frontend->>Frontend: Middleware vérifie role
    Frontend->>User: Affiche page ou redirect
```

## Diagramme des permissions (futur)

```mermaid
flowchart TD
    Start[Utilisateur] --> Auth{Authentifié ?}
    Auth -->|Non| Login[/login]
    Auth -->|Oui| Role{Rôle ?}
    
    Role -->|reader| Reader[Pages consultation]
    Reader --> ViewPoints[Points prélèvement]
    Reader --> ViewDossiers[Dossiers DS]
    Reader --> ViewStats[Statistiques territoire]
    
    Role -->|preleveur| Preleveur[Interface préleveur]
    Preleveur --> ViewMyPoints[Mes points]
    Preleveur --> SubmitData[Saisir données]
    Preleveur --> ViewMyExploitations[Mes exploitations]
    
    Role -->|mandataire| Mandataire[Interface mandataire]
    Mandataire --> SelectPreleveur[Sélectionner préleveur]
    SelectPreleveur --> SubmitDataMulti[Saisir données multi-préleveurs]
    
    Role -->|editor| Editor[Interface instructeur]
    Editor --> FullAccess[Accès complet]
    FullAccess --> Dashboard[Dashboard instructeur]
    FullAccess --> ValidateData[Valider données préleveurs]
    FullAccess --> ManageAll[CRUD tous objets]
    
    Reader -.->|Territoire| Filter1[Filtrage auto backend]
    Preleveur -.->|id_preleveur| Filter2[Filtrage auto backend]
    Mandataire -.->|preleveurIds[]| Filter3[Filtrage auto backend]
    Editor -.->|Territoire| Filter4[Filtrage auto backend]
```

## Sécurité et bonnes pratiques

### Côté frontend

- **Jamais de logique métier** : validation UX uniquement
- **Pas de filtrage client** : confiance au backend pour filtrer par territoire/préleveur
- **Affichage conditionnel** : masquer boutons selon permissions (UX)
- **Pas de secrets** : pas de clés API, tokens exposés

### Côté backend (recommandations)

- **Filtrage systématique** par territoire/préleveur sur TOUTES les requêtes
- **Vérification JWT** : signature, expiration, rôle
- **Pas de trust du header** : vérifier le rôle depuis le token, pas depuis un header modifiable
- **Logs d'accès** : tracer les actions sensibles (création, modification, suppression)

### Session et cookies

- **HTTP-only** : cookies inaccessibles en JavaScript (XSS protection)
- **Secure** : transmission HTTPS uniquement en production
- **SameSite=Lax** : protection CSRF
- **Durée limitée** : 30 jours max, renouvellement automatique

## Contexte d'authentification

**Fichier** : `src/contexts/auth-context.js`

**Rôle** : Wrapper React Context pour exposer la session NextAuth de manière réactive.

**Usage** :
```javascript
'use client'

import {useAuth} from '@/contexts/auth-context'

export function UserProfile() {
  const {session, status} = useAuth()
  
  if (status === 'loading') return <Spinner />
  if (status === 'unauthenticated') return <LoginPrompt />
  
  return (
    <div>
      <p>Utilisateur : {session.userInfo.nom}</p>
      <p>Territoire : {session.territoire.nom}</p>
      <p>Rôle : {session.role}</p>
    </div>
  )
}
```

**Provider** : Déjà configuré dans `src/app/layout.js` (global).

## Gestion des erreurs d'authentification

**Fichier** : `src/lib/auth-errors.js`

Messages d'erreur traduits pour affichage UX :

- `invalid_token` : "Le lien est invalide ou a expiré"
- `insufficient_permissions` : "Vous n'avez pas les permissions nécessaires"
- `session_expired` : "Votre session a expiré, veuillez vous reconnecter"

**Page d'erreur** : `/auth/error?reason=xxx`

## Testing des permissions (recommandations)

### Tests manuels

1. **Reader** : vérifier absence boutons modification
2. **Editor** : vérifier présence boutons + fonctionnalité
3. **Cross-territoire** : vérifier qu'un user territoire A ne voit pas données territoire B
4. **Routes directes** : tenter accès `/xxx/new` sans être editor → redirect

### Tests automatisés (à implémenter)

```javascript
// Example AVA test
test('reader cannot access edit route', async t => {
  const session = {role: 'reader'}
  const result = await middleware(req, session)
  t.is(result.status, 302)  // Redirect
  t.true(result.headers.get('Location').includes('/auth/error'))
})
```

## Ressources complémentaires

- **NextAuth.js docs** : https://next-auth.js.org/
- **`docs/PAGES.md`** : détails des pages et leurs niveaux d'accès
- **`docs/FUTURE_DEVELOPMENT.md`** : vision interface préleveur/mandataire
- **`src/server/auth.js`** : configuration complète NextAuth
