# 03 — Référence CLI Complète

[← Premiers Pas](02-premiers-pas.md) | [← README](../README.md) | [→ Guide CLAUDE.md](04-claude-md-guide.md)

---

## Commande Principale

```bash
claude [options] [prompt]
```

---

## Flags de Lancement

### Options de session

| Flag | Alias | Description |
|------|-------|-------------|
| `--continue` | `-c` | Reprend la dernière conversation |
| `--resume <id>` | | Reprend une session spécifique par ID |
| `--new-session` | | Force une nouvelle session (même si `--continue` est configuré) |

### Options de modèle

| Flag | Description |
|------|-------------|
| `--model <id>` | Définit le modèle pour cette session |
| `--fallback-model <id>` | Modèle de secours si le principal est indisponible |

### Options de prompt

| Flag | Alias | Description |
|------|-------|-------------|
| `--prompt <text>` | `-p` | Exécute un prompt unique et quitte |
| `--input-file <path>` | | Lit le prompt depuis un fichier |
| `--system <text>` | | Ajoute un système prompt personnalisé |

### Options de sortie

| Flag | Description |
|------|-------------|
| `--output-format <format>` | Format de sortie : `text` (défaut), `json`, `stream-json` |
| `--output-file <path>` | Redirige la sortie dans un fichier |
| `--verbose` | Affiche les détails des appels d'outils |
| `--quiet` | Supprime les messages non essentiels |

### Options de permissions

| Flag | Description |
|------|-------------|
| `--allowedTools <liste>` | Liste d'outils autorisés (ex: `"Read,Glob,Bash"`) |
| `--disallowedTools <liste>` | Liste d'outils interdits |
| `--dangerously-skip-permissions` | Désactive toutes les confirmations (usage scripts/CI uniquement) |
| `--permission-mode <mode>` | Mode : `default`, `acceptEdits`, `bypassPermissions`, `plan` |

### Options de configuration

| Flag | Description |
|------|-------------|
| `--config <path>` | Chemin vers un fichier de config personnalisé |
| `--no-update-notification` | Désactive les notifications de mise à jour |
| `--mcp-server <path>` | Démarre avec un serveur MCP spécifique |

---

## Slash Commands (Mode Interactif)

Ces commandes s'utilisent directement dans la session Claude Code.

### Navigation & Session

| Commande | Description |
|----------|-------------|
| `/help` | Affiche l'aide et la liste des commandes |
| `/status` | Infos sur la session courante (modèle, coût, tokens) |
| `/cost` | Affiche le coût de la session en cours |
| `/exit` | Quitte Claude Code |
| `/clear` | Efface l'historique de la conversation |
| `/compact [instructions]` | Compacte la conversation pour libérer du contexte |
| `/release-notes` | Affiche les notes de la dernière version |

### Configuration

| Commande | Description |
|----------|-------------|
| `/config` | Ouvre le menu de configuration interactif |
| `/model [nom]` | Affiche ou change le modèle actif |
| `/theme [nom]` | Change le thème (dark/light/system) |
| `/permissions` | Gère les permissions et la liste blanche/noire |

### Authentification

| Commande | Description |
|----------|-------------|
| `/login` | Se connecter à Anthropic |
| `/logout` | Se déconnecter |
| `/doctor` | Diagnostic de l'environnement |

### Mémoire & Contexte

| Commande | Description |
|----------|-------------|
| `/memory` | Affiche et édite les fichiers mémoire |
| `/init` | Génère un CLAUDE.md pour le projet courant |

### Outils

| Commande | Description |
|----------|-------------|
| `/mcp` | Gestion des serveurs MCP (list, add, remove) |
| `/terminal-setup` | Configure l'intégration terminal |
| `/vim` | Active/désactive le mode Vim |

### Git & Code Review

| Commande | Description |
|----------|-------------|
| `/pr-comments` | Récupère les commentaires d'une PR GitHub |
| `/review` | Lance une revue de code du diff courant |
| `/migrate-installer` | Migre vers le nouvel installeur |

---

## Modes de Permission

### `--permission-mode default`

Comportement standard : Claude demande confirmation pour chaque action potentiellement dangereuse.

### `--permission-mode acceptEdits`

Autorise automatiquement les modifications de fichiers, demande confirmation pour les commandes shell.

```bash
claude --permission-mode acceptEdits
```

### `--permission-mode plan`

Claude planifie uniquement sans exécuter. Utile pour valider une approche.

```bash
claude --permission-mode plan -p "Refactorise la couche d'authentification"
```

### `--permission-mode bypassPermissions`

Bypass toutes les permissions — **réservé aux environnements CI/CD isolés**.

```bash
# Dans un pipeline CI (dans un conteneur isolé)
claude --permission-mode bypassPermissions -p "Lance les tests et commit les résultats"
```

---

## Mode Non-Interactif (Scripts & CI)

### Prompt simple

```bash
# Exécuter et récupérer la réponse
RESULT=$(claude -p "Génère un changelog depuis ce git log" --output-format text)
echo "$RESULT"
```

### Sortie JSON

```bash
# Récupérer la réponse structurée
claude -p "Analyse les imports inutilisés" --output-format json | jq '.result'
```

### Stream JSON (pour les interfaces)

```bash
# Stream d'événements JSON (pour intégrations custom)
claude -p "Explique ce code" --output-format stream-json
# Retourne des événements: { type: "text", content: "..." }
```

### Depuis un fichier

```bash
# Lire le prompt depuis un fichier
echo "Refactorise le fichier src/utils.ts" > /tmp/prompt.txt
claude --input-file /tmp/prompt.txt
```

### Pipelining

```bash
# Passer du contenu via stdin (avec -p)
cat error.log | claude -p "Analyse ces erreurs et propose des corrections"

# Combiner avec d'autres outils
git diff HEAD~1 | claude -p "Génère un message de commit conventionnel pour ce diff"
```

---

## Outils Disponibles pour Claude

Claude Code utilise ces outils en interne (configurables via `--allowedTools`) :

| Outil | Description |
|-------|-------------|
| `Read` | Lit le contenu d'un fichier |
| `Write` | Crée ou écrit un fichier |
| `Edit` | Modifie une portion d'un fichier existant |
| `Glob` | Recherche des fichiers par pattern glob |
| `Grep` | Recherche dans le contenu des fichiers (ripgrep) |
| `Bash` | Exécute des commandes shell |
| `Task` | Lance un sous-agent (agent IA) |
| `WebFetch` | Récupère du contenu web |
| `WebSearch` | Effectue une recherche web |
| `NotebookEdit` | Édite des notebooks Jupyter |

### Restreindre les outils

```bash
# Autoriser uniquement la lecture (mode analyse)
claude --allowedTools "Read,Glob,Grep"

# Tout autoriser sauf Bash (pas d'exécution)
claude --disallowedTools "Bash"

# Restreindre Bash à certaines commandes
# Dans settings.json :
{
  "permissions": {
    "allow": ["Bash(git:*)", "Bash(npm:test)", "Bash(npm:run:*)"],
    "deny": ["Bash(rm:*)", "Bash(sudo:*)"]
  }
}
```

---

## Variables d'Environnement

| Variable | Description |
|----------|-------------|
| `ANTHROPIC_API_KEY` | Clé API Anthropic |
| `ANTHROPIC_BASE_URL` | URL de base personnalisée (proxies, etc.) |
| `CLAUDE_CODE_MODEL` | Modèle par défaut |
| `CLAUDE_CODE_MAX_TOKENS` | Limite de tokens par réponse |
| `CLAUDE_CODE_DISABLE_TELEMETRY` | Désactiver la télémétrie (`1` ou `true`) |
| `CLAUDE_CODE_LOG_LEVEL` | Niveau de log : `debug`, `info`, `warn`, `error` |
| `NO_COLOR` | Désactiver les couleurs ANSI |

---

## Exemples Pratiques

### Analyse de sécurité

```bash
claude -p "Fais un audit de sécurité complet du code dans src/ et liste les vulnérabilités OWASP trouvées" \
  --allowedTools "Read,Glob,Grep" \
  --output-format json
```

### Génération de documentation

```bash
claude -p "Génère la documentation JSDoc pour toutes les fonctions publiques de src/api/" \
  --permission-mode acceptEdits
```

### Review de PR automatique

```bash
# Dans un hook de CI
git diff origin/main...HEAD | claude -p "
  Fais une review de ce diff.
  Vérifie : logique métier, sécurité, performances, conventions de code.
  Format: liste markdown avec priorité (critique/majeur/mineur)
" --output-format text > review.md
```

### Debug assisté

```bash
# Passer les logs d'erreur directement
npm test 2>&1 | claude -p "Ces tests échouent. Identifie les causes racines et propose les corrections."
```

---

[→ Suivant : Guide CLAUDE.md](04-claude-md-guide.md)
