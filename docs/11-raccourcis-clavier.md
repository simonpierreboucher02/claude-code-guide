# 11 — Raccourcis Clavier & Keybindings

[← Workflows Avancés](10-workflows-avances.md) | [← README](../README.md)

---

## Raccourcis par Défaut

### Navigation & Contrôle

| Raccourci | Action |
|-----------|--------|
| `Entrée` | Envoyer le message |
| `Shift+Entrée` | Nouvelle ligne dans le message |
| `Ctrl+C` | Interrompre Claude (arrêt en cours d'exécution) |
| `Ctrl+D` | Quitter Claude Code |
| `Ctrl+Z` | Annuler la dernière action (si supporté) |
| `↑` / `↓` | Naviguer dans l'historique des prompts |
| `Ctrl+R` | Recherche dans l'historique (comme bash) |

### Édition du Message

| Raccourci | Action |
|-----------|--------|
| `Ctrl+A` | Aller au début de la ligne |
| `Ctrl+E` | Aller à la fin de la ligne |
| `Ctrl+U` | Effacer la ligne courante |
| `Ctrl+K` | Effacer du curseur à la fin |
| `Ctrl+W` | Effacer le mot précédent |
| `Alt+←` | Mot précédent |
| `Alt+→` | Mot suivant |

### Mode Vim (si activé avec `/vim`)

| Raccourci | Action |
|-----------|--------|
| `Esc` | Passer en mode Normal |
| `i` | Passer en mode Insertion |
| `a` | Insérer après le curseur |
| `dd` | Effacer la ligne |
| `yy` | Copier la ligne |
| `p` | Coller |
| `/` | Recherche |
| `u` | Annuler |

---

## Personnalisation des Keybindings

### Fichier de configuration

`~/.claude/keybindings.json`

```json
[
  {
    "key": "ctrl+shift+c",
    "command": "compact",
    "description": "Compacter le contexte"
  },
  {
    "key": "ctrl+shift+r",
    "command": "clear",
    "description": "Effacer la conversation"
  }
]
```

### Structure d'un keybinding

```json
{
  "key": "modificateur+touche",
  "command": "commande-claude",
  "description": "Description optionnelle",
  "when": "condition-optionnelle"
}
```

### Modificateurs disponibles

| Modificateur | macOS | Linux/Windows |
|--------------|-------|---------------|
| `ctrl` | `Ctrl` | `Ctrl` |
| `cmd` | `Cmd (⌘)` | (non disponible) |
| `alt` | `Option (⌥)` | `Alt` |
| `shift` | `Shift (⇧)` | `Shift` |

### Touches spéciales

`enter`, `tab`, `escape`, `space`, `backspace`, `delete`,
`up`, `down`, `left`, `right`,
`f1`-`f12`, `pageup`, `pagedown`, `home`, `end`

---

## Commandes Disponibles pour les Keybindings

| Commande | Équivalent slash | Description |
|----------|-----------------|-------------|
| `compact` | `/compact` | Compacter la conversation |
| `clear` | `/clear` | Effacer la conversation |
| `exit` | `/exit` | Quitter Claude Code |
| `help` | `/help` | Afficher l'aide |
| `status` | `/status` | Afficher le statut |
| `cost` | `/cost` | Afficher le coût |
| `model` | `/model` | Changer de modèle |
| `memory` | `/memory` | Gérer la mémoire |
| `vim-toggle` | `/vim` | Activer/désactiver vim mode |
| `new-session` | — | Démarrer une nouvelle session |
| `cancel` | `Ctrl+C` | Annuler l'action en cours |

---

## Configurations Populaires

### Configuration "Power User"

```json
[
  {
    "key": "ctrl+l",
    "command": "clear",
    "description": "Clear (comme dans bash)"
  },
  {
    "key": "ctrl+shift+enter",
    "command": "compact",
    "description": "Compacter rapidement"
  },
  {
    "key": "ctrl+n",
    "command": "new-session",
    "description": "Nouvelle session"
  },
  {
    "key": "escape",
    "command": "cancel",
    "description": "Annuler l'action en cours"
  },
  {
    "key": "ctrl+shift+m",
    "command": "memory",
    "description": "Ouvrir la mémoire"
  },
  {
    "key": "ctrl+shift+s",
    "command": "status",
    "description": "Voir le statut et les coûts"
  }
]
```

### Configuration "Vim Mode"

```json
[
  {
    "key": "ctrl+[",
    "command": "vim-toggle",
    "description": "Toggle Vim mode"
  },
  {
    "key": "ctrl+c ctrl+c",
    "command": "cancel",
    "description": "Double Ctrl+C pour annuler (style vim)"
  }
]
```

### Configuration "Minimal"

```json
[
  {
    "key": "ctrl+space",
    "command": "compact",
    "description": "Compact"
  },
  {
    "key": "ctrl+shift+q",
    "command": "exit",
    "description": "Quitter"
  }
]
```

---

## Chord Bindings (Séquences de Touches)

Vous pouvez créer des raccourcis avec des séquences (comme Emacs ou VS Code) :

```json
[
  {
    "key": "ctrl+x ctrl+c",
    "command": "exit",
    "description": "Quitter (style Emacs)"
  },
  {
    "key": "ctrl+x ctrl+s",
    "command": "memory",
    "description": "Sauvegarder la mémoire (style Emacs)"
  },
  {
    "key": "space space",
    "command": "compact",
    "description": "Double espace pour compacter (mode vim uniquement)"
  }
]
```

---

## Configurer les Keybindings via Claude Code

```bash
# Méthode 1 : Éditer directement
code ~/.claude/keybindings.json

# Méthode 2 : Via Claude Code
> Modifie ~/.claude/keybindings.json pour ajouter Ctrl+L comme commande clear

# Méthode 3 : Via la skill keybindings
/keybindings-help
```

---

## Raccourcis Spécifiques aux Intégrations IDE

### VS Code

| Raccourci | Action |
|-----------|--------|
| `Ctrl+Shift+P` (⌘⇧P) | Ouvrir la palette de commandes Claude |
| `Ctrl+Shift+L` (⌘⇧L) | Envoyer la sélection à Claude |
| `Ctrl+Shift+K` (⌘⇧K) | Ouvrir le chat Claude dans le panel |

### JetBrains

| Raccourci | Action |
|-----------|--------|
| `Ctrl+Alt+C` (⌘⌥C) | Ouvrir Claude Code |
| `Ctrl+Alt+S` (⌘⌥S) | Envoyer la sélection à Claude |

---

## Astuces Terminal

### Intégration Shell (zsh/bash)

Après `/terminal-setup`, ces raccourcis supplémentaires sont disponibles :

```bash
# Dans votre shell, pas dans Claude Code
# Lance Claude avec le contexte du fichier courant
alias cce='claude -p "Explique ce fichier" < "$(ls -t | head -1)"'

# Review rapide du dernier diff
alias ccr='git diff HEAD~1 | claude -p "Review rapide de ce diff"'

# Lance Claude avec le message d'erreur
alias ccd='claude -p "Debug cette erreur : $(cat /tmp/last-error.txt)"'
```

### Oh My Zsh Plugin

Si vous utilisez Oh My Zsh, créez un plugin custom :

```bash
# ~/.oh-my-zsh/custom/plugins/claude-code/claude-code.plugin.zsh

alias cc='claude'
alias ccc='claude --continue'
alias ccp='claude -p'

# Fonction pour analyser un fichier rapidement
ccf() {
  claude -p "Analyse ce fichier et résume ce qu'il fait" < "$1"
}

# Fonction pour debugger une commande
ccrun() {
  output=$("$@" 2>&1)
  echo "$output" | claude -p "Cette commande a produit cette sortie. Y a-t-il des erreurs ? Que dois-je faire ?"
}
```

---

[← Retour au README](../README.md)
