# Wiki - Application de Gestion des Prélèvements d'Eau

Bienvenue dans la documentation technique de l'application de gestion des prélèvements d'eau du Ministère de la Transition Écologique et de la Cohésion des Territoires (MTES-MCT).

## 🎯 À propos

Cette application Next.js permet de gérer, visualiser et analyser les données de prélèvements d'eau sur le territoire français, avec un système de permissions par territoire et par rôle utilisateur.

**Stack technique** : Next.js 15, React 18, NextAuth.js, MapLibre GL, Design System de l'État (DSFR)

---

## 📚 Documentation

### Pour commencer

#### Architecture
Vue d'ensemble technique de l'application : stack, structure du projet, conventions de code et patterns architecturaux.

**Contenu** :
- Stack technique complète (Next.js, React, DSFR, MapLibre)
- Structure des dossiers et organisation du code
- Conventions de nommage et règles d'import (XO)
- Patterns : Server Actions, formulaires, gestion d'erreurs
- Variables d'environnement et commandes essentielles

**À lire en premier** pour comprendre les fondamentaux du projet.

---

### Authentification & Sécurité

#### Authentification
Système complet d'authentification et de gestion des permissions.

**Contenu** :
- **Authentification par magic link** (NextAuth.js)
- **Rôles actuels** : `reader` (lecture seule) et `editor` (lecture/écriture)
- **Rôles futurs** : `preleveur` et `mandataire` (saisie de données)
- Middleware de protection des routes
- Filtrage par territoire
- API wrapper avec gestion automatique des tokens
- Diagrammes de flux d'authentification

**Essentiel** pour comprendre la sécurité et les niveaux d'accès.

---

### Interface Utilisateur

#### Pages
Catalogue exhaustif de toutes les pages de l'application.

**Contenu** :
- **Pages publiques** : landing page, login, validateur
- **Pages protégées (Reader)** : carte des points, détails, dossiers DS, statistiques
- **Pages éditeur** : formulaires de création/édition
- Objectifs métier et fonctionnalités de chaque page
- Server Actions utilisées
- Permissions requises

**Note importante** : `/statistiques` sera supprimée et remplacée par `/dashboard` (voir Développement Futur).

---

#### Composants
Documentation détaillée des composants complexes et critiques.

**Composants documentés** :
- **`PrelevementsSeriesExplorer`** : exploration interactive de séries temporelles avec calendrier et graphiques
- **`AggregatedSeriesExplorer`** : variante pour données agrégées (exploitations)
- **`TimeSeriesChart`** : graphique avancé avec dual Y-axis, seuils, gap detection et decimation
- **MapLibre GL** : carte interactive avec clustering, popup et styles multiples
- **`CalendarGrid`** : calendrier mensuel de disponibilité des données
- **`FileValidationResult`** : validateur de fichiers Excel/CSV

**Utilisation** : Référence technique pour comprendre les capacités et l'utilisation de chaque composant.

---

### Vision Produit

#### Développement Futur
Roadmap complète des évolutions prévues sur 12-18 mois.

**Phase 1 : Gestion des seuils** (2-3 mois)
- Intégration automatique règles → graphiques
- Dashboard instructeur avec alertes
- Système de détection des dépassements

**Phase 2 : Interface préleveur** (3-4 mois)
- Nouveaux rôles : `preleveur` et `mandataire`
- Saisie simplifiée (calendrier) et import de fichiers
- Correction et complétion de données
- Workflow de validation instructeur

**Phase 3 : Notifications et migration DS** (2-3 mois)
- Système d'emails automatisés (alertes, rappels)
- Migration complète hors Démarches Simplifiées
- Archivage données historiques

**Inclut** : Diagrammes de workflows, estimations de charge, risques et recommandations.

## 🗺️ Navigation dans la documentation

### Par rôle

**Nouveau développeur** :
1. [Architecture](./ARCHITECTURE.md) - Comprendre la structure
2. [Authentification](./AUTHENTICATION.md) - Système de permissions
3. [Pages](./PAGES.md) - Vue d'ensemble des pages
4. [Composants](./COMPONENTS.md) - Composants réutilisables

**Product Owner / Chef de projet** :
1. [Développement Futur](./FUTURE_DEVELOPMENT.md) - Roadmap et vision
2. [Pages](./PAGES.md) - Fonctionnalités par page
3. [Authentification](./AUTHENTICATION.md) - Rôles et permissions

**Designer / UX** :
1. [Pages](./PAGES.md) - Parcours utilisateur
2. [Composants](./COMPONENTS.md) - Composants UI
3. Storybook (documentation visuelle)

### Par besoin

**Comprendre l'authentification** → Authentification

**Ajouter une nouvelle page** → Architecture + Pages

**Modifier un graphique** → Composants (section TimeSeriesChart)

**Planifier une évolution** → Développement Futur

**Débugger la carte** → Composants (section MapLibre GL)

**Valider un fichier** → Composants (section FileValidationResult)

---

## 🔗 Ressources complémentaires

### Documentation externe

- **[Next.js 15](https://nextjs.org/docs)** - Framework React
- **[NextAuth.js](https://next-auth.js.org/)** - Authentification
- **[DSFR](https://www.systeme-de-design.gouv.fr/)** - Design System de l'État
- **[MapLibre GL JS](https://maplibre.org/)** - Cartographie
- **[MUI X Charts](https://mui.com/x/react-charts/)** - Graphiques

### Outils de développement

- **Storybook** - Documentation visuelle des composants
- **React DevTools** - Inspection des composants React
- **MapLibre Inspect** - Debug de la carte

### Fichiers de configuration

- `.github/copilot-instructions.md` - Instructions pour agents IA
- `.github/instructions/chat.instructions.md` - Style de documentation
- `package.json` - Dépendances et scripts
- `next.config.mjs` - Configuration Next.js

---

## 🤝 Contribution

### Standards de code

- **Commentaires et code** : Anglais (US)
- **PR et textes UI** : Français (langue du README)
- **Linting** : XO avec règles strictes d'import
- **Tests** : AVA (structure en place)

Voir Architecture](./ARCHITECTURE.md) pour les conventions détaillées.

---

## 📊 État du projet

### Fonctionnalités actuelles

✅ Authentification par magic link  
✅ Gestion des points de prélèvement  
✅ Gestion des préleveurs et exploitations  
✅ Visualisation des séries temporelles  
✅ Carte interactive avec clustering  
✅ Import de dossiers Démarches Simplifiées  
✅ Validateur de fichiers Excel/CSV  
✅ Statistiques par territoire  

### En développement

🚧 Dashboard instructeur  
🚧 Intégration des seuils réglementaires  

### Planifié

📋 Interface de saisie pour préleveurs  
📋 Système d'alertes automatisées  
📋 Notifications email  
📋 Migration hors Démarches Simplifiées  

Voir Développement Futur pour la roadmap complète.
