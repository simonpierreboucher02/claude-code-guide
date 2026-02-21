# 05 — Système de Mémoire

[← Guide CLAUDE.md](04-claude-md-guide.md) | [← README](../README.md) | [→ Hooks](06-hooks.md)

---

## Vue d'Ensemble

Claude Code possède plusieurs niveaux de mémoire, chacun avec une portée et une persistance différentes.

```
┌─────────────────────────────────────────────────────┐
│                  Mémoire Claude Code                │
├─────────────────────┬───────────────────────────────┤
│ PERSISTANTE         │ TEMPORAIRE                    │
├─────────────────────┼───────────────────────────────┤
│ ~/.claude/CLAUDE.md │ Contexte de session active    │
│ [projet]/CLAUDE.md  │ Historique de conversation    │
│ ~/.claude/memory/   │ Cache de contexte compacté    │
│ .claude/settings.json│                              │
└─────────────────────┴───────────────────────────────┘
```

---

## Niveau 1 — Mémoire Globale Utilisateur

**Fichier :** `~/.claude/CLAUDE.md`

Chargé pour **toutes** les sessions, quel que soit le projet.

### Contenu idéal

```markdown
# Préférences Globales

## Style de Communication
- Réponses concises, pas de platitudes ("Super !", "Bien sûr !")
- Répondre directement à la question, explication ensuite
- Si ambigu : poser UNE seule question de clarification
- Pour les tâches complexes : décrire le plan avant d'exécuter

## Sortie de Code
- Afficher le fichier complet pour les petits fichiers (<150 lignes)
- Pour les grands fichiers : montrer seulement la fonction/bloc modifié
- Toujours inclure le chemin du fichier en commentaire
- Pas de troncature avec "// ... reste du code"

## Ce que j'évite
- Over-engineering
- Dépendances inutiles
- Abstractions prématurées
- Type `any` en TypeScript
- `console.log` en production

## Toujours
- TypeScript strict
- Tests avant de déclarer une tâche terminée
- Commits conventionnels (feat:, fix:, refactor:, etc.)
```

---

## Niveau 2 — Mémoire Projet

**Fichier :** `[racine-projet]/CLAUDE.md`

Chargé uniquement quand vous travaillez dans ce projet.

→ Voir le [Guide CLAUDE.md complet](04-claude-md-guide.md) pour tous les détails.

---

## Niveau 3 — Mémoire de Sous-Module

**Fichier :** `[sous-dossier]/CLAUDE.md`

Chargé en plus des parents quand Claude opère dans ce sous-dossier.

### Exemple pour un monorepo

```
/projet/
├── CLAUDE.md                    ← Contexte général du monorepo
├── apps/
│   ├── frontend/
│   │   └── CLAUDE.md            ← Règles React/Next.js spécifiques
│   └── backend/
│       └── CLAUDE.md            ← Règles Python/FastAPI spécifiques
└── packages/
    └── shared/
        └── CLAUDE.md            ← Conventions de la lib partagée
```

```markdown
# apps/frontend/CLAUDE.md

## Stack Frontend Spécifique
- Next.js 14 App Router (JAMAIS Pages Router)
- "use client" seulement si vraiment nécessaire (server components par défaut)
- Tous les data fetching via React Query (jamais fetch() direct)
- shadcn/ui pour les composants (ne pas réinventer)

## Structure Composants
- Co-localiser : Component.tsx + Component.test.tsx + Component.stories.tsx
- Props : interface explicite, jamais de types inline
- Exports nommés uniquement (pas de default export pour les composants)
```

---

## Niveau 4 — Mémoire Auto (Auto Memory)

Claude Code peut maintenir automatiquement un dossier de mémoire dans :
`~/.claude/projects/[hash-du-projet]/memory/`

Ce dossier est géré par Claude lui-même pour noter des informations importantes découvertes pendant le travail.

### Accéder à la mémoire automatique

```bash
# Dans Claude Code
/memory
# → Affiche et permet d'éditer les fichiers mémoire
```

### Structure typique

```
~/.claude/projects/[hash]/memory/
├── MEMORY.md          ← Notes principales (inclus dans le prompt système)
├── debugging.md       ← Solutions aux problèmes récurrents
├── patterns.md        ← Patterns architecturaux découverts
└── decisions.md       ← Décisions prises pendant les sessions
```

---

## Gestion du Contexte de Session

### Voir l'état du contexte

```bash
/status
# Affiche : tokens utilisés, tokens restants, modèle, coût
```

### Compacter le contexte

Quand la conversation devient longue, compactez-la pour libérer des tokens tout en gardant le contexte essentiel :

```bash
/compact
# Claude résume la conversation et continue avec le résumé

# Avec instructions spécifiques
/compact "Garde surtout le contexte sur l'authentification JWT"
```

### Effacer complètement

```bash
/clear
# Efface tout l'historique de session (le CLAUDE.md reste)
```

### Nouveau vs Continuer

```bash
# Nouvelle session (contexte vide)
claude

# Continuer la dernière session
claude --continue
# ou
claude -c

# Continuer une session spécifique
claude --resume <session-id>
```

---

## Stratégies de Gestion de la Mémoire

### Stratégie 1 — Contexte Actif dans CLAUDE.md

Mettez à jour une section "Contexte Actif" dans votre CLAUDE.md au début/fin de chaque sprint :

```markdown
## Contexte Actif (mis à jour le 2026-02-20)

**Feature en cours :** Authentification OAuth 2.0 (Issue #456)
**Branche :** feat/oauth-google

**Fichiers principaux :**
- `src/auth/providers/GoogleProvider.ts` — Provider OAuth
- `src/auth/callbacks/oauth.ts` — Gestion du callback
- `src/app/api/auth/[...nextauth]/route.ts` — Route Next.js

**État :**
- [x] Schéma DB pour user_oauth_accounts
- [x] Migration Prisma
- [ ] Provider Google (en cours)
- [ ] Tests d'intégration
- [ ] Page de login mise à jour

**Problèmes connus :**
- Le refresh token expire après 1h — solution: stocker dans Redis avec TTL
```

### Stratégie 2 — Sessions Thématiques

Organisez vos sessions par thème et utilisez `--continue` pour reprendre :

```bash
# Session A : Feature auth
claude -c  # continue la session auth

# Quand vous changez de sujet :
/clear
> On travaille maintenant sur le module de paiement...
```

### Stratégie 3 — Mémoire Distribuée dans les Sous-Modules

Pour les grands projets, décomposez la mémoire :

```markdown
# CLAUDE.md (racine — léger, overview seulement)
Voir `apps/frontend/CLAUDE.md` pour les règles React.
Voir `apps/backend/CLAUDE.md` pour les règles Python.
Voir `packages/shared/CLAUDE.md` pour les types partagés.

## Commandes Globales
- `pnpm dev` : démarre tout
- `pnpm test` : tous les tests
- `pnpm build` : build de production
```

### Stratégie 4 — Fichiers de Référence

Pour les longs documents (specs, décisions), référencez-les plutôt que de les copier :

```markdown
## Documentation
- Architecture : `docs/ARCHITECTURE.md`
- API Reference : `docs/API.md`
- Décisions : `docs/ADR/` (Architecture Decision Records)
- Onboarding : `docs/ONBOARDING.md`

Ne pas dupliquer le contenu ici — lire les fichiers directement.
```

---

## Import de Fichiers dans CLAUDE.md

Claude Code supporte la syntaxe `@fichier` pour inclure d'autres fichiers :

```markdown
# CLAUDE.md

## Conventions de Code
@docs/CONVENTIONS.md

## Architecture
@docs/ARCHITECTURE.md
```

Cela importe le contenu du fichier référencé directement dans le contexte.

---

## Mémoire et Coûts

### Optimiser les tokens

| Technique | Économie de tokens |
|-----------|-------------------|
| CLAUDE.md sous 400 lignes total | ~20-40% |
| `/compact` régulier | ~30-50% par session longue |
| Références vers fichiers (pas copie) | Dépend du contenu |
| Sous-CLAUDE.md par module | Contexte chargé seulement si pertinent |

### Surveiller les coûts

```bash
/cost
# Exemple de sortie :
# Session courante : $0.127
# Tokens d'entrée : 48,234
# Tokens de sortie : 12,891
# Modèle : claude-sonnet-4-6
```

---

[→ Suivant : Hooks](06-hooks.md)
