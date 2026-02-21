# 08 — Permissions & Sécurité

[← Serveurs MCP](07-mcp-servers.md) | [← README](../README.md) | [→ Multi-Agents](09-multi-agents.md)

---

## Modèle de Sécurité

Claude Code adopte un modèle de sécurité **"confirmer avant d'agir"** pour toutes les opérations qui peuvent avoir des effets durables ou risqués.

```
Action demandée
      │
      ▼
Est-ce risqué ?
      │
   ┌──┴──┐
  Oui    Non
   │      │
   ▼      ▼
Demander  Exécuter
confirmation directement
   │
   ▼
Réponse utilisateur
   │
  ┌┴┐
 y  n  a  (toujours)
 │  │  │
Exec Refus Whitelist
```

---

## Niveaux de Permission

### Niveau 1 — Actions automatiques (jamais confirmées)

- Lire des fichiers (`Read`, `Glob`, `Grep`)
- Analyser du code
- Générer du texte

### Niveau 2 — Actions avec confirmation (par défaut)

- Modifier des fichiers (`Edit`, `Write`)
- Exécuter des commandes (`Bash`)
- Installer des paquets
- Opérations Git (commit, push)
- Opérations réseau

### Niveau 3 — Actions toujours bloquées par défaut

- Commandes avec `sudo`
- Opérations sur des chemins sensibles (`/etc`, `~/.ssh`)
- Connexions réseau non autorisées (selon config)

---

## Modes de Permission

### `default` — Mode standard

```bash
claude
# Demande confirmation pour toute action risquée
```

### `acceptEdits` — Auto-approuver les éditions de fichiers

```bash
claude --permission-mode acceptEdits
# Approuve automatiquement Read/Write/Edit
# Demande toujours confirmation pour Bash
```

**Cas d'usage :** Refactoring, génération de code, sans exécution de commandes.

### `bypassPermissions` — Tout autoriser

```bash
claude --permission-mode bypassPermissions
# DANGEREUX — réservé aux pipelines CI/CD isolés
```

**Cas d'usage :** Scripts automatisés dans des conteneurs isolés, CI/CD.

### `plan` — Mode planification uniquement

```bash
claude --permission-mode plan
# Claude planifie uniquement, n'exécute rien
```

**Cas d'usage :** Valider une approche avant de laisser Claude agir.

---

## Configuration des Permissions

### Dans `.claude/settings.json`

```json
{
  "permissions": {
    "allow": [
      "Bash(git:*)",
      "Bash(npm:*)",
      "Bash(pnpm:*)",
      "Bash(python:*)",
      "Bash(pytest:*)",
      "Edit",
      "Write"
    ],
    "deny": [
      "Bash(rm:*)",
      "Bash(sudo:*)",
      "Bash(curl:*)",
      "Bash(wget:*)"
    ]
  }
}
```

### Syntaxe des règles

| Syntaxe | Description | Exemple |
|---------|-------------|---------|
| `"Bash"` | Tout Bash | Autorise/bloque tout Bash |
| `"Bash(git:*)"` | Bash commençant par `git` | `git commit`, `git push` |
| `"Bash(npm:test)"` | Bash exact | Uniquement `npm test` |
| `"Bash(npm:run:*)"` | Bash avec préfixe | `npm run build`, `npm run dev` |
| `"Edit"` | Outil Edit | Toutes les modifications |
| `"Read"` | Outil Read | Toutes les lectures |
| `"WebFetch(domain:github.com)"` | Fetch limité à un domaine | |

### Exemples de configurations

#### Projet en lecture seule (analyse uniquement)

```json
{
  "permissions": {
    "allow": ["Read", "Glob", "Grep"],
    "deny": ["Bash", "Edit", "Write"]
  }
}
```

#### Projet avec tests seulement

```json
{
  "permissions": {
    "allow": [
      "Read", "Glob", "Grep",
      "Edit", "Write",
      "Bash(npm:test)",
      "Bash(npm:run:test:*)",
      "Bash(pnpm:test)",
      "Bash(pytest:*)",
      "Bash(go:test:*)"
    ],
    "deny": [
      "Bash(npm:install)",
      "Bash(rm:*)",
      "Bash(git:push)"
    ]
  }
}
```

#### Projet full autonome (développement actif)

```json
{
  "permissions": {
    "allow": [
      "Read", "Glob", "Grep",
      "Edit", "Write",
      "Bash(git:*)",
      "Bash(npm:*)",
      "Bash(pnpm:*)",
      "Bash(node:*)",
      "Bash(ts-node:*)"
    ],
    "deny": [
      "Bash(rm:-rf)",
      "Bash(sudo:*)",
      "Bash(chmod:*)"
    ]
  }
}
```

---

## Répertoires de Confiance

Les répertoires de confiance permettent à Claude d'opérer sans certaines confirmations.

### Configurer les répertoires de confiance

```json
{
  "trustedDirectories": [
    "/home/utilisateur/projets",
    "/home/utilisateur/sandbox"
  ]
}
```

### Via la commande

```bash
# Dans Claude Code
/permissions
# → Menu interactif pour gérer la liste de confiance
```

---

## Gestion Interactive des Permissions

### Pendant une session

Quand Claude demande une confirmation, vous avez plusieurs options :

```
╭────────────────────────────────────────────────────╮
│  Claude souhaite exécuter :                        │
│  $ npm install express                             │
│                                                    │
│  [y] Oui, cette fois   │  Raccourci: y             │
│  [n] Non               │  Raccourci: n             │
│  [a] Toujours autoriser│  Raccourci: a             │
│      (pour cette session)                          │
│  [N] Toujours refuser  │  Raccourci: Shift+N       │
│      (pour cette session)                          │
╰────────────────────────────────────────────────────╯
```

| Option | Comportement |
|--------|-------------|
| `y` | Autorise cette exécution uniquement |
| `n` | Refuse cette exécution |
| `a` | Autorise toutes les exécutions similaires pour cette session |
| `N` (maj) | Refuse toutes les exécutions similaires pour cette session |

---

## Sécurité des Projets

### Fichiers sensibles à protéger

Ajoutez dans `.gitignore` ET vérifiez que Claude ne les commit pas :

```bash
# .gitignore
.env
.env.local
.env.production
*.key
*.pem
*.p12
credentials.json
secrets.json
config/secrets.yml
```

### Règle de permission pour éviter les fuites

```json
{
  "permissions": {
    "deny": [
      "Bash(git:add:.env*)",
      "Bash(git:add:*.key)",
      "Bash(git:add:*.pem)"
    ]
  }
}
```

### Hook de sécurité anti-fuite

```bash
#!/bin/bash
# ~/.claude/hooks/prevent-secret-commit.sh

INPUT=$(cat)
COMMAND=$(echo "$INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tool_input', {}).get('command', ''))")

# Bloquer git add sur des fichiers sensibles
if echo "$COMMAND" | grep -qE "git add .*(\.env|\.key|\.pem|credentials|secrets)"; then
  echo '{"decision": "block", "reason": "Tentative dajout dun fichier potentiellement sensible. Vérifiez manuellement."}'
  exit 0
fi

echo '{"decision": "approve"}'
```

---

## Isolation par Projet

### Settings locaux vs globaux

Les settings sont fusionnés avec cette priorité :
1. Settings de projet (`.claude/settings.json`) — plus spécifique
2. Settings globaux (`~/.claude/settings.json`) — fallback

```json
// .claude/settings.json — settings de projet (priorité haute)
{
  "permissions": {
    "allow": ["Bash(docker:*)"]
  }
}
```

```json
// ~/.claude/settings.json — settings globaux (fallback)
{
  "permissions": {
    "deny": ["Bash(rm:-rf)"]
  }
}
```

### Sandboxing pour les tests

```bash
# Lancer Claude dans un contexte isolé pour tester
claude --allowedTools "Read,Glob,Grep,Bash(npm:test)"
```

---

## Permissions pour CI/CD

### GitHub Actions

```yaml
# .github/workflows/claude-review.yml
name: Claude Code Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Run Claude Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          git diff origin/main...HEAD | claude \
            --permission-mode bypassPermissions \
            --allowedTools "Read,Glob,Grep" \
            -p "Fais une review de ce diff. Focus: sécurité, logique, performance." \
            --output-format text > review.md

      - name: Post Review Comment
        uses: actions/github-script@v7
        with:
          script: |
            const review = require('fs').readFileSync('review.md', 'utf8');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: review
            });
```

---

## Audit et Monitoring

### Logger toutes les actions

Via les hooks d'audit (voir [Guide Hooks](06-hooks.md)) :

```bash
# Visualiser le log d'audit
tail -f ~/.claude/audit.log

# Chercher des actions spécifiques
grep "Bash" ~/.claude/audit.log | grep "rm"
```

### Rapport de session

```bash
/status
# Affiche : actions effectuées, fichiers modifiés, commandes exécutées
```

---

[→ Suivant : Multi-Agents](09-multi-agents.md)
