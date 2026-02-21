# 04 — Guide Complet CLAUDE.md

[← Référence CLI](03-commandes-cli.md) | [← README](../README.md) | [→ Système de Mémoire](05-memoire.md)

---

## Qu'est-ce que CLAUDE.md ?

`CLAUDE.md` est **le fichier le plus puissant de Claude Code**. C'est la mémoire persistante de votre projet — un fichier Markdown lu automatiquement à chaque session, injecté directement dans le contexte de Claude.

Sans CLAUDE.md, Claude repart de zéro à chaque session.
Avec CLAUDE.md, Claude connaît déjà votre stack, vos conventions, vos commandes et vos règles.

---

## Hiérarchie des Fichiers CLAUDE.md

Claude Code charge les fichiers CLAUDE.md dans cet ordre, en les **cumulant** (pas en les remplaçant) :

```
~/.claude/CLAUDE.md                 ← 1. Préférences globales personnelles
    +
/projet/CLAUDE.md                   ← 2. Règles du projet
    +
/projet/frontend/CLAUDE.md          ← 3. Règles du sous-dossier (si applicable)
/projet/backend/CLAUDE.md           ← 3. Règles du sous-dossier (si applicable)
```

**Règle importante :** Les fichiers plus profonds s'ajoutent aux parents, ils ne les remplacent pas.

### Stratégie de hiérarchie

| Niveau | Fichier | Contenu |
|--------|---------|---------|
| Global | `~/.claude/CLAUDE.md` | Style de communication, préférences perso, jamais d'infos projet |
| Projet | `[racine]/CLAUDE.md` | Architecture, stack, commandes, conventions d'équipe |
| Module | `[sous-dossier]/CLAUDE.md` | Règles spécifiques au package/module |

---

## Générer un CLAUDE.md Automatiquement

```bash
cd mon-projet
claude
/init
```

Claude Code analyse votre projet et génère un CLAUDE.md de base. **Éditez-le ensuite** — le fichier généré est un point de départ, pas un produit fini.

---

## Anatomie d'un CLAUDE.md Efficace

### Structure recommandée

```markdown
# Nom du Projet

Phrase unique décrivant ce que fait ce projet et son état actuel.

## Architecture
[Vue d'ensemble en 5-10 lignes max]

## Stack Technique
[Technologies, versions, contraintes]

## Commandes
[Commandes exactes à copier-coller]

## Conventions de Code
[Règles de nommage, structure, patterns autorisés/interdits]

## Tests
[Comment lancer, où ils se trouvent, coverage requis]

## À NE PAS FAIRE
[Prohibitions explicites]

## Contexte Actif (mise à jour régulière)
[Ce sur quoi on travaille en ce moment]
```

---

## Principes de Rédaction

### 1. Impératif, pas descriptif

```markdown
❌ "Ce projet utilise généralement TypeScript quand c'est possible."
✅ "TypeScript strict obligatoire. Aucun `any`. Aucun `@ts-ignore` sans commentaire."
```

### 2. Les interdictions valent plus que les permissions

```markdown
✅ "Ne jamais installer lodash — utiliser les méthodes natives ES2023"
✅ "Ne pas ajouter Redux — on utilise Zustand, décision non-réversible"
✅ "Ne pas utiliser console.log en production — utiliser logger.ts"
```

### 3. Commandes exactes et copiables

```markdown
❌ "Lancer les tests avec npm"
✅ "npm run test:unit -- --watch --coverage"
✅ "npm run test:e2e -- --headed --project=chromium"
```

### 4. Versions explicites

```markdown
✅ "React 18.3 (PAS 19 — migration non planifiée)"
✅ "Node.js 20 LTS uniquement (pas 22 en prod)"
✅ "Python 3.12 — utilise les type hints modernes (X | Y, pas Union[X, Y])"
```

### 5. Contexte budget-aware

Gardez votre CLAUDE.md **sous 400 lignes** total (tous fichiers chargés cumulés).
Au-delà, vous gaspillez des tokens sur du contexte redondant.

---

## Sections Détaillées

### Section Architecture

```markdown
## Architecture

Monorepo pnpm avec 3 packages :
- `apps/web` — Next.js 14 frontend (App Router)
- `apps/api` — FastAPI backend Python
- `packages/shared` — Types TypeScript partagés

Communication : REST + WebSocket. Pas de GraphQL (décision Q3 2024).
Base de données : PostgreSQL 15 via Prisma ORM.
Cache : Redis 7 pour sessions et queues (BullMQ).
Auth : Clerk (gère SSO, MFA, webhooks).
```

### Section Stack

```markdown
## Stack

### Frontend
- Next.js 14 (App Router UNIQUEMENT — pas de Pages Router)
- TypeScript 5.4 strict
- Tailwind CSS + shadcn/ui
- React Query v5 pour le state serveur
- Zustand pour le state client (pas de Redux)

### Backend
- Python 3.12 + FastAPI 0.111
- Pydantic v2 (pas v1)
- SQLAlchemy 2.0 async
- Alembic pour les migrations

### Outils
- pnpm 9.x (pas npm, pas yarn)
- Vitest pour les tests unitaires
- Playwright pour les tests E2E
- Ruff pour Python (remplace black + isort + flake8)
```

### Section Commandes

```markdown
## Commandes

### Développement
```bash
pnpm dev              # démarre tous les services (turbo dev)
pnpm dev --filter=web # uniquement le frontend
pnpm dev --filter=api # uniquement le backend
```

### Tests
```bash
pnpm test             # tous les tests
pnpm test:unit        # uniquement les tests unitaires (Vitest)
pnpm test:e2e         # Playwright (nécessite le dev server)
pnpm test:coverage    # avec rapport de couverture
# Lancer un seul test :
pnpm test -- src/auth/login.test.ts
```

### Base de données
```bash
pnpm db:migrate       # appliquer les migrations en attente
pnpm db:rollback      # annuler la dernière migration
pnpm db:seed          # seeder les données de dev
pnpm db:studio        # ouvrir Prisma Studio (port 5555)
pnpm db:reset         # reset + migrate + seed (dev uniquement)
```

### Qualité
```bash
pnpm lint             # ESLint + Prettier check
pnpm lint:fix         # correction automatique
pnpm typecheck        # tsc --noEmit sur tout le monorepo
```
```

### Section Conventions

```markdown
## Conventions de Code

### TypeScript / JavaScript
- Composants React : PascalCase, fichier = composant
- Hooks : préfixe `use`, dans `src/hooks/`
- Stores Zustand : dans `src/stores/`, suffix `Store`
- Types : interfaces pour les objets, `type` pour les unions/intersections
- Imports : React en premier, puis libs externes, puis `@/` aliases, puis relatifs
- `const` par défaut, `let` si nécessaire, `var` jamais

### Nommage des fichiers
- Composants : `UserCard.tsx`
- Tests : `UserCard.test.tsx` (co-localisé)
- Stories : `UserCard.stories.tsx` (co-localisé)
- Hooks : `useUserData.ts`
- Utilitaires : `formatDate.ts`
- Types : `user.types.ts`

### Structure des dossiers
- Chaque feature dans `src/features/[nom]/`
- Composants partagés dans `src/components/ui/`
- Pages Next.js dans `src/app/`
- API routes dans `src/app/api/`

### Git
- Commits conventionnels : `feat:`, `fix:`, `refactor:`, `test:`, `docs:`
- Branches : `feat/description`, `fix/description`, `chore/description`
- PR : maximum 400 lignes modifiées (sinon découper)
```

### Section Tests

```markdown
## Tests

### Règles
- Toute nouvelle fonction publique = test unitaire obligatoire
- Tout nouveau endpoint = test d'intégration obligatoire
- Coverage minimum : 80% (enforced en CI)
- Les tests ne doivent pas dépendre d'un état externe (no order dependency)

### Organisation
```
src/
  features/
    auth/
      AuthService.ts
      AuthService.test.ts    ← co-localisé
tests/
  e2e/
    login.spec.ts            ← tests Playwright
  integration/
    api/
      auth.test.ts           ← tests API complets
```

### Commandes de test
```bash
# Tests unitaires en watch mode
pnpm test -- --watch

# Un seul fichier
pnpm test -- AuthService.test.ts

# Avec coverage
pnpm test:coverage

# E2E headless
pnpm test:e2e

# E2E avec navigateur visible
pnpm test:e2e -- --headed
```
```

### Section À NE PAS FAIRE

```markdown
## À NE PAS FAIRE

### Jamais dans ce projet
- Ne pas utiliser `any` en TypeScript — utiliser `unknown` + type guards
- Ne pas committer dans `main` directement — passer par des PR
- Ne pas ajouter de dépendances sans mettre à jour `CLAUDE.md`
- Ne pas utiliser `console.log` — utiliser `logger` de `src/lib/logger.ts`
- Ne pas créer de fichiers `.env` avec de vraies clés — utiliser `.env.example`
- Ne pas utiliser `useEffect` pour du data fetching — utiliser React Query
- Ne pas accéder directement aux colonnes DB dans les controllers — passer par les repositories

### Technologies exclues (décisions d'architecture)
- Redux / MobX — on utilise Zustand (décision 2024)
- GraphQL — REST uniquement (décision Q3 2024)
- Prisma Client Extensions — trop expérimental
- Styled Components / Emotion — Tailwind uniquement
- Jest — Vitest uniquement
```

### Section Contexte Actif

```markdown
## Contexte Actif

**Sprint actuel :** Sprint 23 — Authentification OAuth
**Branche active :** `feat/oauth-google`

**En cours :**
- [ ] Provider Google OAuth dans `apps/api/src/auth/providers/`
- [ ] Route callback dans Next.js App Router
- [ ] Tests d'intégration pour le flow complet

**Bloqué par :**
- Migration `user_sessions` (PR #234 — en review)

**Prochaine étape :**
- Page de connexion avec bouton Google
```

---

## Patterns Avancés

### Pattern "Decision Log"

Documentez pourquoi certains choix ont été faits pour éviter que Claude ne les remette en question :

```markdown
## Décisions d'Architecture (ne pas remettre en cause)

| Décision | Raison | Date |
|----------|--------|------|
| Zustand (pas Redux) | Trop verbose pour notre cas, décision unanime | Q3 2024 |
| Pas d'ORM en Go | Control total des requêtes SQL | Nov 2024 |
| pnpm (pas npm) | Espaces disque, hoisting prévisible | Jan 2025 |
```

### Pattern "Known Issues"

Évite que Claude "corrige" des choses intentionnelles :

```markdown
## Problèmes Connus — Ne Pas "Corriger"

- `eslint-disable` ligne 42 de `src/legacy/parser.ts` — compatibilité lib tierce non typée
- `setTimeout(0)` dans `Modal.tsx` — hack nécessaire pour le cycle de rendu du navigateur
- Le type `any` dans `src/types/vendor.d.ts` — lib externe sans types
- `// @ts-ignore` dans `src/compat/` — code legacy en cours de migration
```

### Pattern "Quick Start for Claude"

Pour les sessions où Claude doit agir rapidement :

```markdown
## Onboarding Rapide pour Claude

1. Ce projet est un SaaS de gestion d'inventaire
2. Stack : Next.js 14 + FastAPI + PostgreSQL
3. Auth via Clerk (tokens JWT, pas de sessions)
4. Tests : `pnpm test` (Vitest) + `pnpm test:e2e` (Playwright)
5. Tous les changements de DB = migration Prisma obligatoire
6. Voir `docs/ARCHITECTURE.md` pour les diagrammes détaillés
```

---

## Limites et Bonnes Pratiques

### Ce qu'il faut inclure ✅

- Commandes exactes de dev/test/build
- Technologies et versions précises
- Interdictions explicites
- Structure de dossiers clé
- Contexte du sprint actuel

### Ce qu'il ne faut PAS inclure ❌

- Clés API, secrets, mots de passe
- Documentation longue narrative (lien vers `docs/` à la place)
- Contenu redondant avec le README
- Changelog complet
- Instructions pour les humains (README) vs pour Claude (CLAUDE.md)

---

## Exemples Complets par Stack

Voir les exemples dans le dossier `examples/claude-md/` :

- [Préférences globales](../examples/claude-md/global.md)
- [React / Next.js](../examples/claude-md/react-nextjs.md)
- [Python / FastAPI](../examples/claude-md/python-fastapi.md)
- [Node.js / Express](../examples/claude-md/nodejs.md)
- [Go](../examples/claude-md/go.md)
- [Rust](../examples/claude-md/rust.md)
- [Monorepo](../examples/claude-md/monorepo.md)

---

[→ Suivant : Système de Mémoire](05-memoire.md)
