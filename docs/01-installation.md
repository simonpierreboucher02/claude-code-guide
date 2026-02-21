# 01 — Installation & Configuration

[← Retour au README](../README.md)

---

## Prérequis

| Prérequis | Version minimale | Notes |
|-----------|-----------------|-------|
| Node.js | 18.x LTS | Recommandé : 20.x ou 22.x |
| npm | 8.x | Inclus avec Node.js |
| Système d'exploitation | macOS 12+, Ubuntu 20.04+, Windows 11 (WSL2) | WSL2 recommandé sur Windows |
| Clé API Anthropic | — | Compte sur console.anthropic.com |

---

## Installation

### Via npm (recommandé)

```bash
npm install -g @anthropic-ai/claude-code
```

### Via Homebrew (macOS)

```bash
brew install claude-code
```

### Vérifier l'installation

```bash
claude --version
# Ex: claude-code 2.x.x

claude doctor
# Vérifie l'environnement complet
```

---

## Authentification

### Méthode 1 — Login interactif (recommandé)

```bash
claude login
```

Ouvre une fenêtre de navigateur pour s'authentifier avec votre compte Anthropic.

### Méthode 2 — Clé API directe

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
# Ou l'ajouter dans ~/.zshrc / ~/.bashrc
echo 'export ANTHROPIC_API_KEY="sk-ant-..."' >> ~/.zshrc
```

### Méthode 3 — Fichier de config

```bash
# Claude Code lit automatiquement depuis
~/.claude/config.json
```

```json
{
  "apiKey": "sk-ant-...",
  "defaultModel": "claude-opus-4-6"
}
```

---

## Configuration Initiale

### Lancer le setup interactif

```bash
claude
# Puis dans Claude Code :
/config
```

### Fichier de configuration principal

Claude Code stocke sa configuration dans `~/.claude/settings.json` :

```json
{
  "model": "claude-opus-4-6",
  "theme": "dark",
  "autoApprove": false,
  "trustedDirectories": ["/home/user/projets"],
  "env": {
    "ANTHROPIC_API_KEY": "sk-ant-..."
  }
}
```

### Configuration par projet

Créez `.claude/settings.json` à la racine de votre projet :

```json
{
  "model": "claude-sonnet-4-6",
  "permissions": {
    "allow": ["Bash(npm:*)", "Bash(git:*)"],
    "deny": ["Bash(rm:*)"]
  }
}
```

---

## Sélection du Modèle

Claude Code supporte plusieurs modèles Anthropic :

| Modèle | ID | Cas d'usage |
|--------|----|-------------|
| Claude Opus 4.6 | `claude-opus-4-6` | Tâches complexes, architecture, refactoring profond |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | Usage quotidien, bon équilibre perf/coût |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | Tâches simples, autocomplétion rapide |

```bash
# Changer de modèle pour la session courante
/model claude-opus-4-6

# Changer le modèle par défaut dans la config
claude --model claude-sonnet-4-6
```

---

## Intégrations IDE

### VS Code

```bash
# Installer l'extension Claude Code
# Dans VS Code : Extensions → Rechercher "Claude Code"
# Ou via CLI :
code --install-extension anthropic.claude-code
```

Configuration dans VS Code (`settings.json`) :

```json
{
  "claudeCode.model": "claude-sonnet-4-6",
  "claudeCode.autoApprove": false,
  "claudeCode.telemetry": false
}
```

### JetBrains (IntelliJ, PyCharm, WebStorm...)

Disponible via le plugin marketplace JetBrains.
Rechercher "Claude Code" dans `Settings → Plugins → Marketplace`.

### Neovim

```bash
# Plugin via lazy.nvim
{
  "anthropics/claude-code.nvim",
  config = function()
    require("claude-code").setup({
      model = "claude-sonnet-4-6"
    })
  end
}
```

---

## Configuration du Terminal

Pour une expérience optimale dans le terminal :

```bash
# Dans Claude Code
/terminal-setup
```

Cela configure :
- Les raccourcis clavier optimaux
- L'intégration shell (zsh/bash/fish)
- Le support des couleurs ANSI

### Alias utiles

Ajoutez dans votre `~/.zshrc` ou `~/.bashrc` :

```bash
# Lancer Claude Code dans le projet courant
alias cc="claude"

# Claude Code en mode non-interactif pour un prompt rapide
alias ccp="claude -p"

# Continuer la dernière session
alias ccr="claude --continue"
```

---

## Mise à Jour

```bash
# Via npm
npm update -g @anthropic-ai/claude-code

# Vérifier les notes de version
/release-notes
```

---

## Désinstallation

```bash
npm uninstall -g @anthropic-ai/claude-code

# Supprimer les données de configuration (optionnel)
rm -rf ~/.claude
```

---

## Dépannage

### Problème : commande `claude` introuvable

```bash
# Vérifier que npm global est dans le PATH
echo $PATH
npm config get prefix
# Ajouter à ~/.zshrc :
export PATH="$(npm config get prefix)/bin:$PATH"
```

### Problème : erreur d'authentification

```bash
# Relancer le login
claude logout
claude login

# Vérifier la clé API
echo $ANTHROPIC_API_KEY
```

### Problème : performances lentes

```bash
# Utiliser un modèle plus rapide
/model claude-haiku-4-5-20251001

# Vider le cache de contexte
/clear
```

### Diagnostics complets

```bash
claude doctor
# Affiche : version, authentification, config, réseau, dépendances
```

---

[→ Suivant : Premiers Pas](02-premiers-pas.md)
