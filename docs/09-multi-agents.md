# 09 — Multi-Agents & Orchestration

[← Permissions & Sécurité](08-permissions.md) | [← README](../README.md) | [→ Workflows Avancés](10-workflows-avances.md)

---

## Concept d'Orchestration Multi-Agents

Claude Code peut orchestrer plusieurs **sous-agents** en parallèle — chaque agent étant une instance autonome de Claude avec ses propres outils et contexte.

```
Agent Orchestrateur (Claude Principal)
         │
    ┌────┼────┐
    │    │    │
    ▼    ▼    ▼
Agent A  Agent B  Agent C
(Tests)  (Docs)   (Lint)
    │    │    │
    └────┼────┘
         │
    Résultats agrégés
```

### Pourquoi utiliser des sous-agents ?

1. **Parallélisme** — Plusieurs tâches indépendantes en même temps
2. **Isolation** — Chaque agent a son propre contexte (pas de pollution)
3. **Spécialisation** — Chaque agent peut être configuré pour une tâche précise
4. **Protection du contexte** — Les recherches longues ne consomment pas le contexte principal

---

## L'Outil Task

L'outil `Task` est ce qui permet à Claude d'orchestrer des sous-agents. Claude peut l'appeler directement dans ses réponses.

### Dans vos prompts

```
> Lance en parallèle :
> 1. Un agent pour auditer la sécurité de src/api/
> 2. Un agent pour générer la documentation de src/models/
> 3. Un agent pour lancer les tests et récupérer les erreurs
```

### Sous-agents disponibles

| Type | Description | Outils |
|------|-------------|--------|
| `Bash` | Exécution de commandes shell | Bash uniquement |
| `general-purpose` | Agent polyvalent | Tous les outils |
| `Explore` | Exploration et recherche dans le code | Lecture + recherche (pas d'écriture) |
| `Plan` | Architecte logiciel, planification | Lecture (pas d'écriture ni d'exécution) |
| `claude-code-guide` | Questions sur Claude Code | Lecture + web |

---

## Patterns d'Orchestration

### Pattern 1 — Parallélisation Totale

Plusieurs tâches indépendantes en parallèle :

```
> Exécute ces 4 tâches en parallèle :
> 1. Lance tous les tests unitaires et retourne le résumé
> 2. Vérifie tous les imports inutilisés dans src/
> 3. Analyse les dépendances npm pour les vulnérabilités
> 4. Génère un rapport de couverture de code
>
> Agrège les résultats à la fin.
```

### Pattern 2 — Pipeline Séquentiel

Des tâches qui dépendent les unes des autres :

```
> Étape 1 : Analyse src/api/auth.ts et identifie tous les problèmes
> (Attend que l'analyse soit terminée)
> Étape 2 : Pour chaque problème identifié, propose et applique un correctif
> Étape 3 : Lance les tests pour vérifier que tout fonctionne encore
```

### Pattern 3 — Fan-out / Fan-in

Diviser pour mieux régner sur un grand codebase :

```
> Divise le répertoire src/ en 4 parties égales et analyse chaque partie
> en parallèle pour détecter les patterns de code dupliqué.
> Compile ensuite tous les résultats en un rapport unique.
```

### Pattern 4 — Agent de Validation

Un agent qui valide le travail d'un autre :

```
> Agent 1 : Implémente la fonction de hachage de mots de passe
> Agent 2 : Fais une review de sécurité du code produit par Agent 1
>           et identifie tout problème de sécurité
```

---

## Orchestration Avancée

### Donner des contextes différents à chaque agent

```
> Lance ces agents en parallèle :
>
> Agent A (Senior Frontend) : Analyse les composants React dans src/components/
>   - Focus : performance, accessibilité, meilleures pratiques React 18
>   - Pas de modification, rapport uniquement
>
> Agent B (Backend Expert) : Analyse src/api/
>   - Focus : sécurité, validation des entrées, gestion des erreurs
>   - Pas de modification, rapport uniquement
>
> Agent C (DevOps) : Analyse docker-compose.yml et les Dockerfiles
>   - Focus : sécurité, optimisation d'image, best practices
```

### Agents en cascade

```
> Phase 1 — Exploration (en parallèle) :
>   - Agent A : Cartographie tous les endpoints API
>   - Agent B : Liste toutes les entités de la base de données
>   - Agent C : Identifie tous les services externe utilisés
>
> Phase 2 — Génération (basé sur les résultats de Phase 1) :
>   - Génère une documentation d'architecture complète
```

---

## Modes Spéciaux des Sous-Agents

### Agent `Explore` — Exploration rapide

Optimisé pour la recherche dans le code, n'écrit pas de fichiers :

```
> Utilise un agent Explore pour cartographier toutes les dépendances
> de la fonction authenticate() dans src/auth/service.ts
```

### Agent `Plan` — Architecte

Pour planifier sans exécuter :

```
> Utilise un agent Plan pour concevoir l'architecture
> d'un système de cache Redis pour les sessions utilisateur.
> Je veux voir le plan complet avant d'implémenter quoi que ce soit.
```

### Agent `Bash` — Exécution pure

Pour des tâches shell simples :

```
> Lance ces 3 commandes en parallèle via des agents Bash :
> 1. npm run test:unit 2>&1 | tail -20
> 2. npm run test:e2e 2>&1 | tail -20
> 3. npm run lint 2>&1 | tail -20
```

---

## Cas d'Usage Concrets

### 1. Audit de sécurité complet

```
> Fais un audit de sécurité complet de ce projet en parallèle :
>
> - Agent SQL Injection : Cherche toutes les requêtes SQL non paramétrées
> - Agent XSS : Cherche tous les endroits où du HTML est rendu sans sanitisation
> - Agent CSRF : Vérifie que tous les formulaires ont une protection CSRF
> - Agent Dépendances : Vérifie npm audit pour les CVE connues
> - Agent Secrets : Cherche des clés API ou mots de passe en dur dans le code
>
> Produis un rapport priorisé (Critique / Majeur / Mineur).
```

### 2. Migration de bibliothèque

```
> Je veux migrer de axios vers fetch natif.
>
> Phase 1 (Explore) : Trouve tous les usages d'axios dans le projet
> Phase 2 (Plan) : Propose une stratégie de migration
> Phase 3 (Implémentation) : Migre les 5 fichiers les plus simples en premier
> Phase 4 (Validation) : Lance les tests après chaque migration
```

### 3. Génération de tests en masse

```
> Analyse les fichiers dans src/services/ et génère des tests unitaires
> pour chaque service en parallèle.
> Un agent par fichier service.
> Les tests doivent avoir minimum 80% de couverture.
```

### 4. Refactoring à grande échelle

```
> Refactorise toutes les classes en src/models/ pour utiliser
> les decorators TypeScript au lieu des annotations manuelles.
>
> - Explore d'abord tous les modèles pour identifier le pattern exact
> - Crée un plan de migration
> - Migre 3 modèles en parallèle, vérifie que les tests passent
> - Répète jusqu'à completion
```

### 5. Code Review automatique

```
> Fais une review du diff entre main et cette branche.
>
> Lance en parallèle :
> - Un agent pour la review de logique métier
> - Un agent pour la review de sécurité
> - Un agent pour la review de performance
> - Un agent pour vérifier la cohérence avec les conventions CLAUDE.md
>
> Syntaxe: format markdown avec niveau de priorité pour chaque commentaire.
```

---

## Limites et Bonnes Pratiques

### Limites actuelles

- Chaque sous-agent consomme des tokens (multiplié par le nombre d'agents)
- Les sous-agents ne partagent pas de contexte entre eux (isolation totale)
- Résultats asynchrones — l'orchestrateur attend la fin de tous les agents
- Pas de communication directe entre agents parallèles

### Bonnes pratiques

1. **Décomposez bien les tâches** — Chaque agent doit avoir une mission claire et délimitée
2. **Spécifiez les sorties attendues** — Dites exactement ce que chaque agent doit retourner
3. **Utilisez pour les tâches longues** — Ne parallélisez que ce qui prend du temps
4. **Limitez le nombre d'agents** — 5-10 agents max simultanément recommandé
5. **Plan avant exécution** — Pour les tâches critiques, utilisez un agent Plan d'abord

### Coût vs Bénéfice

```
Tâches idéales pour les sous-agents :
✅ Analyse de N fichiers indépendants
✅ Exécution de tests en parallèle
✅ Génération de documentation en masse
✅ Audits multi-dimensionnels (sécu + perf + qualité)

Tâches à NE PAS paralléliser :
❌ Modifications d'un même fichier (conflits)
❌ Tâches séquentielles dépendantes
❌ Tâches très courtes (<30 secondes) — overhead non justifié
```

---

[→ Suivant : Workflows Avancés](10-workflows-avances.md)
