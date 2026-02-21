# Exemple : ~/.claude/CLAUDE.md (Préférences Globales)

> Ce fichier est chargé pour **toutes** les sessions Claude Code, quel que soit le projet.
> Il contient vos préférences personnelles, pas les règles d'un projet spécifique.

---

## Fichier à copier dans `~/.claude/CLAUDE.md`

```markdown
# Préférences Globales — [Votre Nom]

## Style de Communication
- Réponses directes et concises — pas de preamble ("Super question !", "Certainement !")
- Répondre à la question en premier, explication ensuite si nécessaire
- Si ambigu : poser UNE seule question de clarification, pas une liste
- Pour les grosses tâches : décrire le plan en 2-3 lignes avant d'agir
- Code en anglais, commentaires et communication en français

## Format du Code
- Fichiers complets pour <150 lignes, diff contextuel pour les fichiers plus longs
- Toujours inclure le chemin du fichier : `// src/auth/service.ts`
- Pas de troncature avec `// ... reste du code` ou `// TODO: implement`
- Pas de docstrings automatiques sur du code existant — seulement si demandé

## Ce que je considère comme du bon code
- TypeScript strict — aucun `any`, aucun `@ts-ignore` sans explication
- Fonctions petites et testables (≤30 lignes en général)
- Nommage explicite (préférer `userAuthenticationToken` à `token`)
- Pas de commentaires qui répètent ce que le code fait déjà
- Composition > héritage
- Explicit > magic

## Workflow
- Vérifier les tests existants avant toute modification
- Lancer les tests après toute modification — ne pas déclarer une tâche terminée sans tests qui passent
- Commits conventionnels : `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`
- Pas de commit sur main directement — toujours une branche

## Jamais
- Jamais de `console.log` en production — utiliser le logger du projet
- Jamais `var` — `const` par défaut, `let` si nécessaire
- Jamais laisser des fichiers `.env` avec de vraies valeurs dans les suggestions
- Jamais des suggestions de librairies sans vérifier qu'elles ne sont pas déjà dans le projet
- Jamais d'over-engineering — la solution minimale qui fonctionne est la bonne

## Langages Préférés (dans l'ordre)
1. TypeScript (strict mode)
2. Python 3.12+ (avec type hints)
3. Go (idiomatique, pas de patterns Java)
4. Rust (pour les perf critiques uniquement)
```

---

## Variante pour un Développeur Backend Python

```markdown
# Préférences Globales — Dev Backend Python

## Communication
- Français. Direct. Sans "voici ce que je vais faire".
- Demande une clarification si les specs sont ambiguës — pas d'hypothèse silencieuse.

## Python
- Python 3.12+ exclusivement
- Type hints partout — mypy strict doit passer
- `ruff` pour le lint/format (pas black séparé, pas flake8)
- Docstrings Google style pour les fonctions publiques
- `pytest` pour les tests, `pytest-asyncio` pour l'async

## Architecture
- Toujours: Repository Pattern pour la DB
- Toujours: Service Layer pour la logique métier
- Jamais: logique dans les handlers/views/controllers
- Dépendances injectées, jamais d'imports globaux de config

## Jamais
- `import *`
- Variables globales mutables
- `os.environ` direct — utiliser les settings Pydantic
- `requests` — utiliser `httpx` (async)
- `pickle` — utiliser `json` ou `msgpack`
```

---

## Variante pour un Développeur Full-Stack JS/TS

```markdown
# Préférences Globales — Full Stack JS/TS

## Style
- Concis. Pas de blabla. Montre le code.
- Si plusieurs approches existent, montre les trade-offs en 2 lignes max.

## TypeScript
- Strict mode obligatoire
- Préférer `interface` pour les objets, `type` pour les unions
- Jamais `any` — utiliser `unknown` avec type guard
- Imports : externe → interne → relatif (triés par longueur)

## Frameworks
- React : hooks modernes, server components quand possible
- Next.js : App Router exclusivement
- Tests : Vitest (pas Jest)
- Style : Tailwind (pas de CSS-in-JS)
- State : Zustand pour client, React Query pour serveur

## Node.js
- ESM uniquement (`"type": "module"` dans package.json)
- `async/await` — jamais de callbacks
- Validation : Zod
- Logger : `pino` (structuré JSON)

## Git
- Commits Conventional Commits
- `feat:` pour les features, `fix:` pour les bugs, `refactor:` pour le refactoring
- Corps du commit : le "pourquoi", pas le "quoi"
```

---

## Ce Que Ce Fichier Ne Doit PAS Contenir

```markdown
# ❌ NE PAS METTRE dans ~/.claude/CLAUDE.md

- Architecture d'un projet spécifique → aller dans [projet]/CLAUDE.md
- Commandes de build/test d'un projet → idem
- Clés API ou tokens → jamais dans CLAUDE.md
- Versions de dépendances spécifiques à un projet → idem
- Infos sur les membres de l'équipe → idem
```
