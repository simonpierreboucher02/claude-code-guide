# Guide Complet Claude Code

<div align="center">

[![Auteur](https://img.shields.io/badge/Auteur-Simon--Pierre%20Boucher-blue?style=flat-square&logo=gmail&logoColor=white)](mailto:spbou4@protonmail.com)
[![Site Web](https://img.shields.io/badge/Site%20Web-spboucher.ai-0A66C2?style=flat-square&logo=safari&logoColor=white)](https://www.spboucher.ai)
[![Built with Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-D97706?style=flat-square&logo=anthropic&logoColor=white)](https://docs.anthropic.com/en/docs/claude-code/overview)
[![Fichiers](https://img.shields.io/badge/Fichiers-19%20guides%20MD-green?style=flat-square&logo=markdown&logoColor=white)](#navigation-du-guide)
[![Lignes](https://img.shields.io/badge/Contenu-6%2C248%20lignes-purple?style=flat-square&logo=files&logoColor=white)](#navigation-du-guide)
[![Licence](https://img.shields.io/badge/Licence-MIT-lightgrey?style=flat-square)](LICENSE)

</div>

> Le guide de référence ultime pour maîtriser Claude Code — l'outil CLI d'Anthropic propulsé par Claude.

---

## Qu'est-ce que Claude Code ?

Claude Code est un agent de développement en ligne de commande qui s'intègre directement dans votre terminal. Il comprend le contexte de votre codebase, exécute des commandes, édite des fichiers, lance des tests et interagit avec Git — tout en vous demandant confirmation pour les actions risquées.

**Ce n'est pas un simple outil d'autocomplétion.** Claude Code est un agent autonome capable de planifier, d'exécuter et d'itérer sur des tâches complexes de développement logiciel.

---

## Navigation du Guide

### Fondamentaux

| # | Document | Description |
|---|----------|-------------|
| 01 | [Installation & Configuration](docs/01-installation.md) | Installer Claude Code, configurer l'environnement, premiers réglages |
| 02 | [Premiers Pas](docs/02-premiers-pas.md) | Premier lancement, interface, modes d'interaction, flux de travail de base |
| 03 | [Référence CLI](docs/03-commandes-cli.md) | Toutes les commandes, flags, options et slash commands |

### Configuration & Mémoire

| # | Document | Description |
|---|----------|-------------|
| 04 | [Guide CLAUDE.md](docs/04-claude-md-guide.md) | Système de mémoire projet — le fichier le plus important à maîtriser |
| 05 | [Système de Mémoire](docs/05-memoire.md) | Mémoire globale, projet, session, hiérarchie et stratégies |

### Fonctionnalités Avancées

| # | Document | Description |
|---|----------|-------------|
| 06 | [Hooks](docs/06-hooks.md) | Automatiser des actions autour des appels d'outils |
| 07 | [Serveurs MCP](docs/07-mcp-servers.md) | Model Context Protocol — étendre Claude avec des outils externes |
| 08 | [Permissions & Sécurité](docs/08-permissions.md) | Niveaux de confiance, liste blanche/noire, modes d'autorisation |
| 09 | [Multi-Agents](docs/09-multi-agents.md) | Orchestration d'agents parallèles, patterns avancés |

### Maîtrise & Productivité

| # | Document | Description |
|---|----------|-------------|
| 10 | [Workflows Avancés](docs/10-workflows-avances.md) | Techniques pro, patterns, intégration CI/CD, tips d'experts |
| 11 | [Raccourcis Clavier](docs/11-raccourcis-clavier.md) | Keybindings par défaut et personnalisation |

---

## Exemples CLAUDE.md par Stack

Des fichiers CLAUDE.md prêts à l'emploi, adaptés à chaque technologie.

| Stack | Fichier |
|-------|---------|
| Global (préférences personnelles) | [global.md](examples/claude-md/global.md) |
| React / Next.js / TypeScript | [react-nextjs.md](examples/claude-md/react-nextjs.md) |
| Python / FastAPI | [python-fastapi.md](examples/claude-md/python-fastapi.md) |
| Node.js / Express | [nodejs.md](examples/claude-md/nodejs.md) |
| Go | [go.md](examples/claude-md/go.md) |
| Rust | [rust.md](examples/claude-md/rust.md) |
| Monorepo | [monorepo.md](examples/claude-md/monorepo.md) |

---

## Démarrage Rapide

```bash
# 1. Installer Claude Code
npm install -g @anthropic-ai/claude-code

# 2. S'authentifier
claude login

# 3. Lancer dans votre projet
cd mon-projet
claude

# 4. Initialiser un CLAUDE.md
/init
```

---

## Philosophie de Claude Code

Claude Code repose sur trois principes :

1. **Autonomie guidée** — Il peut agir seul, mais vous confirmez les actions risquées
2. **Contexte persistant** — Via CLAUDE.md, il connaît votre projet à chaque session
3. **Outils natifs** — Il lit vos fichiers, lance vos tests, commit votre code

---

## Liens Officiels

- [Documentation Anthropic](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Référence CLI officielle](https://docs.anthropic.com/en/docs/claude-code/cli-reference)
- [GitHub — claude-code](https://github.com/anthropics/claude-code)
- [Signaler un bug](https://github.com/anthropics/claude-code/issues)

---

*Guide maintenu à jour pour Claude Code v2.x — Février 2026*
