# 10 — Workflows Avancés & Tips d'Experts

[← Multi-Agents](09-multi-agents.md) | [← README](../README.md) | [→ Raccourcis Clavier](11-raccourcis-clavier.md)

---

## Workflows de Développement Pro

### Workflow 1 — TDD avec Claude

```bash
# 1. Décrire le comportement attendu
> Écris d'abord les tests pour une fonction validateEmail() :
> - Email valide → true
> - Email sans @ → false
> - Email avec domaine invalide → false
> - Email vide → false
> Utilise Vitest. Ne pas encore implémenter la fonction.

# 2. Vérifier que les tests échouent (Red)
> Lance les tests - ils doivent échouer

# 3. Implémenter pour faire passer les tests (Green)
> Implémente validateEmail() pour faire passer tous les tests.
> Solution la plus simple possible.

# 4. Refactoriser (Refactor)
> Les tests passent. Maintenant refactorise validateEmail()
> pour utiliser une regex plus robuste et gérer les cas edge.
> Les tests doivent toujours passer.
```

### Workflow 2 — Feature Branch Complete

```bash
# 1. Créer la branche
> git checkout -b feat/user-notifications

# 2. Explorer l'existant
> Analyse le système de notifications existant dans src/.
> Quels patterns sont utilisés ? Quelle est l'architecture actuelle ?

# 3. Planifier
> Avant de coder, décris comment tu vas implémenter les notifications
> push en temps réel. Je veux valider l'approche.

# 4. Implémenter par étapes
> Étape 1 : Crée le modèle Notification dans src/models/
> Étape 2 : Service NotificationService avec les méthodes CRUD
> Étape 3 : Endpoint REST /api/notifications
> Étape 4 : Tests unitaires pour chaque composant

# 5. Finaliser
> Lance tous les tests. Corrige les erreurs.
> Vérifie qu'il n'y a pas de console.log ou de TODOs.
> Fais un commit conventionnel.
```

### Workflow 3 — Debug Systématique

```bash
# 1. Décrire le bug précisément
> Bug : L'utilisateur est déconnecté aléatoirement toutes les 15 minutes.
> Dernière modification : ajout du middleware rate-limiter (PR #245).
> Environnement : production uniquement, pas en dev.

# 2. Analyser les logs
cat production.log | grep "auth" | tail -100 | claude -p "Analyse ces logs et identifie le pattern de déconnexion"

# 3. Hypothèses et vérifications
> Génère les 3 hypothèses les plus probables et comment les vérifier.

# 4. Bisection git
> git log --oneline --since="2 weeks ago" | head -20
> Aide-moi à faire une bisection git pour identifier le commit qui a introduit ce bug.

# 5. Fix et test
> Voici l'hypothèse confirmée : [...]
> Implémente le correctif et ajoute un test de régression.
```

### Workflow 4 — Code Review Avant PR

```bash
# Avant de créer une PR
> Fais une review complète de mes changements par rapport à main.
> Vérifie :
> 1. Logique correcte (pas de bugs évidents)
> 2. Sécurité (OWASP top 10)
> 3. Performance (requêtes N+1, memory leaks)
> 4. Respect des conventions CLAUDE.md
> 5. Tests suffisants
> 6. Pas de code mort ou de console.log
>
> Format : liste markdown, critique d'abord.
```

---

## Intégration Git Avancée

### Commits automatiques de qualité

```bash
> Analyse tous les fichiers modifiés et crée un commit conventionnel.
> Message en anglais. Corps du commit avec le "pourquoi" (pas le "quoi").
> Split en plusieurs commits si les changements sont thématiquement distincts.
```

### Gestion des PRs

```bash
# Récupérer les commentaires de review
/pr-comments
> Adresse tous les commentaires de review dans l'ordre de priorité.

# Créer une PR depuis Claude Code
> Crée une PR GitHub pour cette branche.
> Titre : [feat] User notifications via WebSocket
> Description :
> - Ce que ça fait
> - Comment tester
> - Screenshots si pertinent
```

### Merge / Rebase assisté

```bash
> J'ai des conflits de merge. Analyse les fichiers en conflit et résous-les
> en préservant les deux changements si possible, ou demande-moi si ambigu.
```

---

## Prompts Avancés

### Le Prompt "Expert Mode"

```
> Tu es un ingénieur senior expert en [technologie].
> Tu as 15 ans d'expérience sur des systèmes à haute disponibilité.
>
> Voici le problème : [description]
>
> Analyse d'abord les contraintes, puis propose 2-3 approches différentes
> avec leurs trade-offs. Je choisirai ensuite l'approche.
```

### Le Prompt "Contraintes Strictes"

```
> Implémente [feature] avec ces contraintes non-négociables :
> 1. Pas de nouvelles dépendances npm
> 2. Rétrocompatible avec l'API existante
> 3. Tests unitaires obligatoires
> 4. Performance : <100ms sur 1000 requêtes
> 5. Maximum 50 lignes de code
```

### Le Prompt "Step by Step"

```
> Procède exactement dans cet ordre, étape par étape.
> Ne passe à l'étape suivante que si je valide.
>
> Étape 1 : Lis les fichiers concernés et décris ce que tu vois
> [Attendre validation]
> Étape 2 : Propose le plan d'implémentation
> [Attendre validation]
> Étape 3 : Implémente uniquement le code, pas les tests
> [Attendre validation]
> Étape 4 : Ajoute les tests
> [Attendre validation]
```

### Le Prompt "Rubber Duck"

```
> Je vais t'expliquer un problème. Ne propose pas de solution tout de suite.
> Pose-moi des questions pour m'aider à comprendre le problème moi-même.
> [Description du problème]
```

---

## Intégration CI/CD

### GitHub Actions — Review Automatique

```yaml
name: Claude Code Review
on:
  pull_request:

jobs:
  ai-review:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write

    steps:
    - uses: actions/checkout@v4
      with:
        fetch-depth: 0

    - name: Install Claude Code
      run: npm install -g @anthropic-ai/claude-code

    - name: Generate Review
      env:
        ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      run: |
        DIFF=$(git diff origin/main...HEAD)
        echo "$DIFF" | claude \
          --permission-mode bypassPermissions \
          --allowedTools "Read,Glob,Grep" \
          -p "$(cat .claude/review-prompt.md)" \
          --output-format text > ai-review.md

    - name: Post Review
      uses: actions/github-script@v7
      with:
        script: |
          const review = require('fs').readFileSync('ai-review.md', 'utf8');
          github.rest.pulls.createReview({
            owner: context.repo.owner,
            repo: context.repo.repo,
            pull_number: context.issue.number,
            body: review,
            event: 'COMMENT'
          });
```

### GitLab CI

```yaml
# .gitlab-ci.yml
ai-review:
  stage: review
  image: node:20
  script:
    - npm install -g @anthropic-ai/claude-code
    - git diff $CI_MERGE_REQUEST_TARGET_BRANCH_NAME..HEAD |
      claude --permission-mode bypassPermissions -p "Review ce diff" -o text > review.md
    - cat review.md
  artifacts:
    paths:
      - review.md
  rules:
    - if: $CI_MERGE_REQUEST_ID
```

### Script de CI personnalisé

```bash
#!/bin/bash
# scripts/claude-ci-check.sh

set -e

echo "🤖 Claude Code CI Check"

# 1. Tests
echo "--- Vérification des tests ---"
npm test || { echo "❌ Tests échoués"; exit 1; }

# 2. Review avec Claude
echo "--- Review Claude ---"
git diff origin/main...HEAD | claude \
  --permission-mode bypassPermissions \
  --allowedTools "Read,Glob,Grep" \
  -p "Y a-t-il des problèmes critiques de sécurité ou de logique dans ce diff ? Réponds uniquement 'OK' ou liste les problèmes." \
  --output-format text > /tmp/claude-review.txt

if grep -q "OK" /tmp/claude-review.txt; then
  echo "✅ Review Claude : OK"
else
  echo "⚠️ Claude a trouvé des problèmes potentiels :"
  cat /tmp/claude-review.txt
  # Pas de exit 1 — informatif uniquement
fi

echo "✅ CI Check terminé"
```

---

## Tips d'Experts

### Tip 1 — Contexte fenêtre efficace

```bash
# Au lieu de tout expliquer dans le chat...
# Mettez le contexte dans CLAUDE.md et référencez-le
> En te basant sur les conventions de CLAUDE.md, refactorise auth.ts
```

### Tip 2 — Utiliser les fichiers comme contexte

```bash
# Passer un fichier de specs directement
cat specs/user-authentication.md | claude -p "Implémente cette spec"
```

### Tip 3 — Nommer vos sessions

```bash
# Utiliser --continue avec un contexte nommé
# Décrire au début de chaque session nouvelle ce sur quoi vous travaillez
> Contexte : Sprint 15, feature #456 (authentication).
> J'ai travaillé hier sur le provider OAuth. Aujourd'hui on finit les tests.
```

### Tip 4 — Exploiter le mode Plan

```bash
# Avant toute grosse tâche
claude --permission-mode plan
> Refactorise toute l'architecture d'authentification pour passer de JWT à sessions Redis

# → Claude décrit exactement ce qu'il va faire sans rien modifier
# → Vous validez ou ajustez le plan
```

### Tip 5 — Templates de prompts

Créez un dossier `~/.claude/prompts/` avec des templates :

```bash
# ~/.claude/prompts/security-audit.md
Fais un audit de sécurité complet. Vérifie :
- Injection SQL / NoSQL
- XSS (Cross-Site Scripting)
- CSRF
- Exposition de données sensibles
- Authentification et autorisation
- Dépendances vulnérables
Format : Markdown, trié par criticité (CRITIQUE > MAJEUR > MINEUR)

# Utilisation
cat ~/.claude/prompts/security-audit.md | claude -p "$(cat)" --allowedTools "Read,Glob,Grep"
```

### Tip 6 — Compaction stratégique

```bash
# Quand la session devient longue
/compact "Garde le contexte sur : (1) l'architecture auth, (2) les tests en cours, (3) les fichiers modifiés"
```

### Tip 7 — Multi-fichiers efficace

```bash
# Mauvais : expliquer verbalement les fichiers
> Je travaille sur un système d'auth, il y a un service, un contrôleur...

# Bon : laisser Claude lire
> Lis src/auth/ en entier puis dis-moi ce que tu comprends de l'architecture
```

### Tip 8 — Feedback loop

```bash
> Lance les tests après chaque modification. Si un test échoue, corrige
> immédiatement avant de passer à la modification suivante.
```

### Tip 9 — Utiliser les issues/PR comme contexte

```bash
/pr-comments
> Voici les commentaires de review. Adresse-les tous dans l'ordre.
> Pour chaque commentaire : explique ta solution avant d'implémenter.
```

### Tip 10 — Snapshot du projet

```bash
# En début de sprint, créez un snapshot dans CLAUDE.md
> Mets à jour la section "Contexte Actif" de CLAUDE.md avec :
> - La feature sur laquelle on travaille
> - Les fichiers principaux concernés
> - L'état actuel d'avancement
> - Ce qui est bloquant
```

---

## Anti-Patterns à Éviter

### ❌ Le Prompt Vague

```
❌ "Améliore ce code"
✅ "Optimise fetchUsers() pour réduire les appels DB avec un cache de 5 minutes"
```

### ❌ Le Prompt Trop Long Sans Structure

```
❌ "Je veux que tu regardes le fichier auth.ts et que tu corriges les bugs
    mais fais attention aux tests et aussi peut-être que tu pourrais ajouter
    des commentaires et aussi il y a un problème avec les sessions et..."

✅ "Dans auth.ts :
    1. Corrige le bug de session expiration (ligne ~45)
    2. Ajoute des tests pour la fonction refreshToken()
    Ne touche pas au reste."
```

### ❌ Ignorer les Confirmations

```
❌ Approuver toutes les confirmations sans lire
✅ Lire chaque commande shell avant d'approuver — Claude peut faire des erreurs
```

### ❌ Sessions Ultra-Longues Sans Compaction

```
❌ Session de 4h sans compaction → tokens gaspillés, contexte dégradé
✅ /compact toutes les 45-60 minutes de travail intensif
```

### ❌ CLAUDE.md Statique

```
❌ Un CLAUDE.md créé une fois et jamais mis à jour
✅ Mise à jour du "Contexte Actif" à chaque sprint
✅ Ajouter les nouvelles conventions découvertes
✅ Documenter les décisions architecturales
```

---

[→ Suivant : Raccourcis Clavier](11-raccourcis-clavier.md)
