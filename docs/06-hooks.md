# 06 — Hooks

[← Système de Mémoire](05-memoire.md) | [← README](../README.md) | [→ Serveurs MCP](07-mcp-servers.md)

---

## Qu'est-ce que les Hooks ?

Les hooks Claude Code sont des **scripts shell qui s'exécutent automatiquement** à certains moments du cycle de vie de l'agent. Ils vous permettent d'automatiser des tâches, d'ajouter des validations, d'envoyer des notifications ou d'intégrer des outils externes.

```
Claude Code
     │
     ├── Avant un appel d'outil ──► PreToolUse hook
     │         │
     │         ▼
     │   [Outil s'exécute]
     │         │
     ├── Après un appel d'outil ──► PostToolUse hook
     │
     ├── Au démarrage ──────────── Startup hook
     ├── À l'arrêt ─────────────── Stop hook
     └── Sur notification ──────── Notification hook
```

---

## Types de Hooks

### 1. `PreToolUse`

S'exécute **avant** qu'un outil soit appelé. Peut bloquer l'exécution.

**Cas d'usage :**
- Valider qu'un fichier peut être modifié
- Bloquer certaines commandes dangereuses
- Logger les actions avant exécution
- Demander confirmation supplémentaire

### 2. `PostToolUse`

S'exécute **après** qu'un outil a été appelé.

**Cas d'usage :**
- Lancer les tests après modification de code
- Formater le code automatiquement
- Mettre à jour des métriques
- Envoyer des notifications

### 3. `Notification`

S'exécute lors d'événements d'état (Claude attend une réponse, erreur, etc.).

**Cas d'usage :**
- Notifications système (macOS, Linux)
- Alertes Slack/Discord
- Logs d'audit

### 4. `Stop`

S'exécute quand Claude arrête de travailler (fin de tâche ou interruption).

### 5. `PreCompact`

S'exécute avant que le contexte soit compacté avec `/compact`.

---

## Configuration des Hooks

### Fichier de configuration

Les hooks se configurent dans `~/.claude/settings.json` (global) ou `.claude/settings.json` (projet) :

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/chemin/vers/mon-hook.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npm run lint:fix"
          }
        ]
      }
    ]
  }
}
```

### Structure d'un hook

```json
{
  "type": "command",
  "command": "commande-shell",
  "timeout": 30000,
  "env": {
    "VAR": "valeur"
  }
}
```

---

## Communication Hook ↔ Claude Code

### Entrée du hook (stdin)

Le hook reçoit un JSON sur stdin avec le contexte de l'événement :

```json
{
  "session_id": "abc123",
  "tool_name": "Bash",
  "tool_input": {
    "command": "rm -rf /tmp/test"
  },
  "tool_response": null,
  "timestamp": "2026-02-20T10:30:00Z"
}
```

Pour `PostToolUse`, `tool_response` contient la réponse de l'outil.

### Sortie du hook (stdout)

Le hook peut répondre avec un JSON pour influencer le comportement :

```json
{
  "continue": true,
  "suppressOutput": false,
  "decision": "block",
  "reason": "Cette commande est dangereuse",
  "outputText": "Texte affiché à l'utilisateur"
}
```

| Champ | Type | Description |
|-------|------|-------------|
| `continue` | bool | Continuer l'exécution ? |
| `decision` | string | `"approve"`, `"block"`, `"ask"` |
| `reason` | string | Raison affichée à l'utilisateur |
| `suppressOutput` | bool | Masquer la sortie de l'outil |
| `outputText` | string | Texte à injecter dans le contexte Claude |

---

## Exemples de Hooks Pratiques

### Exemple 1 — Bloquer les commandes dangereuses

```bash
#!/bin/bash
# ~/.claude/hooks/block-dangerous.sh

# Lire le JSON d'entrée
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tool_input', {}).get('command', ''))")

# Patterns dangereux
DANGEROUS_PATTERNS=("rm -rf /" "DROP TABLE" "DELETE FROM" "> /dev/sda" "dd if=/dev/zero")

for pattern in "${DANGEROUS_PATTERNS[@]}"; do
  if echo "$COMMAND" | grep -q "$pattern"; then
    echo '{"decision": "block", "reason": "Commande potentiellement destructrice détectée"}'
    exit 0
  fi
done

# OK
echo '{"decision": "approve"}'
```

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/block-dangerous.sh"
          }
        ]
      }
    ]
  }
}
```

### Exemple 2 — Formatage automatique après édition

```bash
#!/bin/bash
# ~/.claude/hooks/auto-format.sh

INPUT=$(cat)
TOOL=$(echo "$INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tool_name', ''))")
FILE=$(echo "$INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tool_input', {}).get('file_path', ''))")

if [[ "$TOOL" == "Write" || "$TOOL" == "Edit" ]]; then
  case "$FILE" in
    *.ts|*.tsx|*.js|*.jsx)
      npx prettier --write "$FILE" 2>/dev/null
      ;;
    *.py)
      ruff format "$FILE" 2>/dev/null
      ;;
    *.go)
      gofmt -w "$FILE" 2>/dev/null
      ;;
    *.rs)
      rustfmt "$FILE" 2>/dev/null
      ;;
  esac
fi
```

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/auto-format.sh"
          }
        ]
      }
    ]
  }
}
```

### Exemple 3 — Notification macOS

```bash
#!/bin/bash
# ~/.claude/hooks/notify-done.sh

INPUT=$(cat)
SESSION=$(echo "$INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('session_id', 'session')[:8])")

osascript -e "display notification \"Claude Code a terminé\" with title \"Claude Code\" subtitle \"Session $SESSION\" sound name \"Glass\""
```

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": ".*",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/notify-done.sh"
          }
        ]
      }
    ]
  }
}
```

### Exemple 4 — Log d'audit complet

```bash
#!/bin/bash
# ~/.claude/hooks/audit-log.sh

LOG_FILE="$HOME/.claude/audit.log"
INPUT=$(cat)
TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
TOOL=$(echo "$INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tool_name', 'unknown'))")
PROJECT=$(basename $(pwd))

echo "$TIMESTAMP | $PROJECT | $TOOL | $(echo $INPUT | python3 -c "import sys,json; d=json.load(sys.stdin); cmd=d.get('tool_input',{}); print(str(cmd)[:100])")" >> "$LOG_FILE"
```

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": ".*",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/audit-log.sh"
          }
        ]
      }
    ]
  }
}
```

### Exemple 5 — Lancer les tests après modification

```bash
#!/bin/bash
# ~/.claude/hooks/run-tests-on-change.sh

INPUT=$(cat)
FILE=$(echo "$INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tool_input', {}).get('file_path', ''))")

# Seulement pour les fichiers source (pas les tests eux-mêmes)
if [[ "$FILE" =~ src/.*\.(ts|js)$ ]] && [[ ! "$FILE" =~ \.test\. ]]; then
  # Trouver le fichier de test correspondant
  TEST_FILE="${FILE/src\//src/}".replace(".ts", ".test.ts")

  if [ -f "$TEST_FILE" ]; then
    echo "{\"outputText\": \"Tests lancés automatiquement...\"}"
    npx vitest run "$TEST_FILE" 2>&1 | tail -20
  fi
fi
```

### Exemple 6 — Notification Slack

```bash
#!/bin/bash
# ~/.claude/hooks/slack-notify.sh

INPUT=$(cat)
SLACK_WEBHOOK="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"

# Envoyer seulement pour les événements Stop (tâche terminée)
MESSAGE="✅ Claude Code a terminé une tâche dans $(basename $(pwd))"

curl -s -X POST "$SLACK_WEBHOOK" \
  -H "Content-Type: application/json" \
  -d "{\"text\": \"$MESSAGE\"}" > /dev/null
```

---

## Matchers de Hooks

Le champ `matcher` accepte des expressions régulières pour cibler des outils spécifiques :

| Matcher | Outils ciblés |
|---------|--------------|
| `"Bash"` | Uniquement Bash |
| `"Edit\|Write"` | Edit OU Write |
| `".*"` | Tous les outils |
| `"Bash\|Edit\|Write"` | Bash, Edit et Write |
| `"^(?!Bash).*"` | Tous sauf Bash |

---

## Variables Disponibles dans les Hooks

Les hooks reçoivent ces informations dans le JSON stdin :

```json
{
  "session_id": "string",
  "tool_name": "Bash|Edit|Write|Read|Glob|Grep|Task|...",
  "tool_input": {
    // Dépend de l'outil
    // Pour Bash: { "command": "..." }
    // Pour Edit: { "file_path": "...", "old_string": "...", "new_string": "..." }
    // Pour Write: { "file_path": "...", "content": "..." }
  },
  "tool_response": {
    // Présent uniquement pour PostToolUse
    // Contient la réponse de l'outil
  }
}
```

---

## Debugger les Hooks

```bash
# Tester un hook manuellement
echo '{"tool_name":"Bash","tool_input":{"command":"rm -rf /"}}' | ~/.claude/hooks/block-dangerous.sh

# Voir les logs de Claude Code
claude --verbose

# Log level debug
CLAUDE_CODE_LOG_LEVEL=debug claude
```

---

## Bonnes Pratiques

1. **Timeout court** — Les hooks ne doivent pas bloquer longtemps (défaut : 30s)
2. **Idempotent** — Le hook peut être appelé plusieurs fois
3. **Sortir proprement** — Code de sortie 0 = succès, autre = erreur
4. **Pas d'interactions utilisateur** — Les hooks ne doivent pas lire stdin (déjà utilisé)
5. **Logs séparés** — Écrire dans un fichier de log, pas sur stdout (réservé au JSON)

---

[→ Suivant : Serveurs MCP](07-mcp-servers.md)
