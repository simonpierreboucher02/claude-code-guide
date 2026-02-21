# Exemple CLAUDE.md — Monorepo

> Fichier principal pour un monorepo. Chaque app/package a son propre CLAUDE.md.

---

## Fichier Racine : `/CLAUDE.md`

```markdown
# [Nom du Projet] — Monorepo

Monorepo pnpm pour une application SaaS complète.
Production depuis 2024. ~3 équipes, ~15 développeurs.

## Architecture du Monorepo

```
apps/
  web/          → Next.js 14 (frontend client)
  admin/        → Next.js 14 (panel admin interne)
  api/          → FastAPI Python (REST API)
  workers/      → Node.js (jobs asynchrones)
packages/
  ui/           → Librairie de composants partagés (React)
  shared/       → Types TypeScript partagés
  config/       → Configurations partagées (ESLint, TypeScript, etc.)
  database/     → Schémas Prisma et migrations
infra/
  docker/       → Dockerfiles et docker-compose
  k8s/          → Manifestes Kubernetes
  terraform/    → Infrastructure as Code
```

## Gestionnaire de Paquets

**pnpm 9** avec workspaces. JAMAIS npm ni yarn dans ce projet.

```bash
# Installer toutes les dépendances
pnpm install

# Ajouter une dépendance à un workspace spécifique
pnpm add axios --filter=@acme/api

# Ajouter une dépendance partagée (devDependency racine)
pnpm add -D typescript -w
```

## Commandes Globales (Turborepo)

```bash
# Développement — tous les services en parallèle
pnpm dev

# Développement — un service spécifique
pnpm dev --filter=@acme/web
pnpm dev --filter=@acme/api

# Build — tous les packages (avec cache Turborepo)
pnpm build

# Tests — tous les packages
pnpm test

# Lint — tous les packages
pnpm lint

# Typecheck — tous les packages TypeScript
pnpm typecheck

# Nettoyer les builds
pnpm clean
```

## Règles du Monorepo

### Dépendances
- Les dépendances communes (React, TypeScript) → dans le package qui les utilise
- Les devtools communs (ESLint config, TS config) → dans `packages/config`
- Ne jamais dupliquer une dépendance entre packages frères

### Packages partagés
- Types partagés → uniquement dans `packages/shared`
- Composants UI partagés → uniquement dans `packages/ui`
- Ne pas importer entre `apps/` directement

### Versioning
- Monorepo avec versioning unifié (tous les packages ont la même version)
- Utiliser `pnpm changeset` pour créer des changelogs
- Les tags de release sont au format `v1.2.3`

### CI/CD
- PR : Turborepo détecte automatiquement les packages affectés
- Seuls les packages avec des changements sont buildés/testés
- Déploiement automatique depuis `main` vers staging

## Règles par Workspace

Pour les règles détaillées de chaque workspace, voir :

- **apps/web** → `apps/web/CLAUDE.md` (Next.js, React, TypeScript)
- **apps/admin** → `apps/admin/CLAUDE.md` (Next.js, admin-specific rules)
- **apps/api** → `apps/api/CLAUDE.md` (FastAPI, Python)
- **apps/workers** → `apps/workers/CLAUDE.md` (Node.js, BullMQ)
- **packages/ui** → `packages/ui/CLAUDE.md` (React components, Storybook)
- **packages/shared** → `packages/shared/CLAUDE.md` (Types TypeScript)

## Base de Données

Gérée dans `packages/database/` avec Prisma.

```bash
# Depuis la racine
pnpm db:migrate        # appliquer les migrations
pnpm db:generate       # regénérer le client Prisma
pnpm db:studio         # ouvrir Prisma Studio
pnpm db:seed           # seeder les données de dev
```

**Règle :** Tout changement de schéma = migration Prisma obligatoire.

## Variables d'Environnement

Chaque app a son propre `.env.local`. Voir `.env.example` dans chaque app.

Variables communes disponibles dans tous les workspaces :
- `NODE_ENV` — `development`, `test`, `production`
- `DATABASE_URL` — URL PostgreSQL

## À NE PAS FAIRE (règles monorepo)

- Importer directement entre `apps/` : `import from '../../api/...'` — passer par les packages partagés
- Publier les packages privés sur npm — ils sont `"private": true`
- Modifier `pnpm-lock.yaml` manuellement
- Committer dans `main` — toujours une PR
- Bypass les hooks pre-commit
```

---

## Fichier : `apps/web/CLAUDE.md`

```markdown
# [Projet] — apps/web

Frontend principal Next.js 14 (App Router).
Voir aussi le CLAUDE.md racine pour les règles générales du monorepo.

## Stack Spécifique
- Next.js 14 App Router
- TypeScript strict
- Tailwind CSS + shadcn/ui
- React Query v5 + tRPC

## Commandes Locales
```bash
pnpm dev --filter=@acme/web   # depuis la racine
# OU depuis apps/web/ :
pnpm dev                       # dev server :3000
pnpm test                      # Vitest
pnpm test:e2e                  # Playwright
pnpm build                     # next build
```

## Règles Spécifiques au Frontend
- Server Components par défaut, "use client" seulement si nécessaire
- Imports locaux via `@/` (configuré dans tsconfig.json)
- Composants dans `src/components/`, features dans `src/features/`
- Données via tRPC uniquement (jamais fetch() direct)
- Tests : co-localisés avec les composants
```

---

## Fichier : `apps/api/CLAUDE.md`

```markdown
# [Projet] — apps/api

API FastAPI Python.
Voir aussi le CLAUDE.md racine pour les règles générales.

## Stack Spécifique
- Python 3.12 + FastAPI
- SQLAlchemy async + Alembic
- pytest + pytest-asyncio

## Commandes Locales
```bash
# Depuis la racine :
pnpm dev --filter=@acme/api

# Depuis apps/api/ :
make dev              # uvicorn --reload :8000
make test             # pytest
make lint             # ruff + mypy
```

## Architecture
- Routers → Services → Repositories
- Jamais de logique dans les routers
- Tous les accès DB dans les repositories

## Notes Importantes
- La DB est partagée avec `apps/workers` — ne pas modifier le schéma sans coordination
- Les migrations sont dans `packages/database/migrations/`
- NE PAS créer de migrations dans ce package
```

---

## Fichier : `packages/ui/CLAUDE.md`

```markdown
# [Projet] — packages/ui

Librairie de composants React partagés.

## Règles Spéciales pour une Librairie

### Rétrocompatibilité
- Les props existantes ne doivent JAMAIS être supprimées sans version majeure
- Toujours ajouter de nouvelles props comme optionnelles
- Documenter les breaking changes dans CHANGELOG.md

### Build
```bash
pnpm build           # tsup → dist/
pnpm dev             # tsup --watch (pour le développement)
pnpm storybook       # Storybook :6006 (documentation interactive)
pnpm build-storybook # Build statique de Storybook
pnpm test            # Vitest + Testing Library
```

### Chaque nouveau composant DOIT avoir :
1. Une story Storybook (`.stories.tsx`)
2. Des tests (`.test.tsx`)
3. Des types exportés
4. Un export dans `src/index.ts`

### Pas de dépendances externes non-essentielles
La librairie doit rester légère. Toute nouvelle dépendance doit être discutée.
React et ses types sont des peerDependencies (pas des dependencies directes).

## Structure
```
src/
  components/
    Button/
      Button.tsx
      Button.test.tsx
      Button.stories.tsx
      index.ts          ← exporte Button + types
  hooks/
  utils/
  index.ts              ← export barrel de TOUT
```
```

---

## Fichier : `packages/shared/CLAUDE.md`

```markdown
# [Projet] — packages/shared

Types TypeScript et utilitaires partagés entre toutes les apps.

## Règles STRICTES

### Ce qui appartient ici
- Types TypeScript partagés entre frontend et backend
- Schémas Zod utilisés dans plusieurs apps
- Constantes partagées (ex: limites, enums)
- Fonctions utilitaires pures (pas d'accès réseau, pas de dépendances lourdes)

### Ce qui N'appartient PAS ici
- Composants React → dans `packages/ui`
- Logique métier → dans les apps
- Configuration de build → dans `packages/config`

### Rétrocompatibilité
Même règle que `packages/ui` — pas de breaking changes sans version majeure.

## Commandes
```bash
pnpm build           # tsc → dist/
pnpm test            # Vitest
pnpm typecheck       # tsc --noEmit
```

## Exports
Chaque nouveau type/fonction doit être exporté depuis `src/index.ts`.
Utiliser des exports nommés uniquement (pas de `export default`).
```
