# 07 — Serveurs MCP (Model Context Protocol)

[← Hooks](06-hooks.md) | [← README](../README.md) | [→ Permissions & Sécurité](08-permissions.md)

---

## Qu'est-ce que MCP ?

Le **Model Context Protocol (MCP)** est un standard ouvert développé par Anthropic qui permet à Claude Code de se connecter à des **serveurs d'outils externes**. C'est le système d'extension de Claude Code.

```
Claude Code ←──── MCP Protocol ────→ Serveur MCP
                                          │
                                    ┌─────┴─────┐
                                    │  Outils   │
                                    │  exposés  │
                                    └─────┬─────┘
                                          │
                              ┌───────────┼───────────┐
                         Filesystem   Database    API Externe
                         local        SQL         GitHub/Jira
```

### Avantages de MCP

- **Extensible** : Ajoutez n'importe quel outil à Claude
- **Standard ouvert** : Compatible avec d'autres clients MCP
- **Sécurisé** : Les serveurs tournent localement (généralement)
- **Composable** : Combinez plusieurs serveurs

---

## Gestion des Serveurs MCP

### Dans Claude Code

```bash
# Lister les serveurs MCP configurés
/mcp

# Afficher les détails d'un serveur
/mcp list

# Rafraîchir la connexion aux serveurs
/mcp refresh
```

### Configuration globale

Fichier : `~/.claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "nom-du-serveur": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/chemin/autorisé"],
      "env": {
        "VARIABLE": "valeur"
      }
    }
  }
}
```

### Configuration par projet

Fichier : `.claude/settings.json` du projet

```json
{
  "mcpServers": {
    "db-local": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"]
    }
  }
}
```

---

## Serveurs MCP Officiels Anthropic

### @modelcontextprotocol/server-filesystem

Donne accès au système de fichiers local avec contrôle des répertoires autorisés.

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/moi/projets",
        "/Users/moi/documents"
      ]
    }
  }
}
```

**Outils exposés :** `read_file`, `write_file`, `list_directory`, `create_directory`, `move_file`, `search_files`

### @modelcontextprotocol/server-postgres

Connexion directe à une base PostgreSQL.

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://user:password@localhost:5432/mabase"
      ]
    }
  }
}
```

**Outils exposés :** `query` (requêtes SQL en lecture), `execute` (écriture)

**Exemple d'utilisation :**
```
> Montre-moi les 10 utilisateurs les plus récents avec leurs commandes
> Quelles tables ont le plus de données ?
> Génère une migration pour ajouter un index sur users.email
```

### @modelcontextprotocol/server-sqlite

Pour les bases SQLite.

```json
{
  "mcpServers": {
    "sqlite": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sqlite", "/chemin/vers/base.db"]
    }
  }
}
```

### @modelcontextprotocol/server-github

Intégration GitHub complète.

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..."
      }
    }
  }
}
```

**Outils exposés :** Issues, PRs, repos, branches, commits, code search

**Exemple d'utilisation :**
```
> Quels sont les issues ouverts avec le label "bug" sur ce repo ?
> Crée une PR depuis ma branche feat/oauth vers main
> Quels fichiers ont été modifiés dans la dernière semaine ?
```

### @modelcontextprotocol/server-gitlab

Similaire à GitHub mais pour GitLab.

```json
{
  "mcpServers": {
    "gitlab": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-gitlab"],
      "env": {
        "GITLAB_PERSONAL_ACCESS_TOKEN": "glpat-...",
        "GITLAB_URL": "https://gitlab.com"
      }
    }
  }
}
```

### @modelcontextprotocol/server-slack

Interaction avec Slack.

```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-...",
        "SLACK_TEAM_ID": "T..."
      }
    }
  }
}
```

**Exemple :**
```
> Lis les 20 derniers messages du channel #engineering
> Envoie un résumé de ce que j'ai fait aujourd'hui dans #daily-standup
```

### @modelcontextprotocol/server-brave-search

Recherche web via Brave Search.

```json
{
  "mcpServers": {
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "BSA..."
      }
    }
  }
}
```

### @modelcontextprotocol/server-puppeteer

Contrôle de navigateur pour le scraping et les tests.

```json
{
  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-puppeteer"]
    }
  }
}
```

**Outils exposés :** `navigate`, `click`, `type`, `screenshot`, `evaluate`

---

## Serveurs MCP Communautaires Populaires

### Jira

```json
{
  "mcpServers": {
    "jira": {
      "command": "npx",
      "args": ["-y", "mcp-server-jira"],
      "env": {
        "JIRA_URL": "https://monequipe.atlassian.net",
        "JIRA_EMAIL": "moi@example.com",
        "JIRA_API_TOKEN": "..."
      }
    }
  }
}
```

### Notion

```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@notionhq/notion-mcp-server"],
      "env": {
        "NOTION_API_KEY": "secret_..."
      }
    }
  }
}
```

### Linear

```json
{
  "mcpServers": {
    "linear": {
      "command": "npx",
      "args": ["-y", "mcp-linear"],
      "env": {
        "LINEAR_API_KEY": "lin_api_..."
      }
    }
  }
}
```

### AWS

```json
{
  "mcpServers": {
    "aws": {
      "command": "npx",
      "args": ["-y", "aws-mcp-server"],
      "env": {
        "AWS_REGION": "us-east-1",
        "AWS_ACCESS_KEY_ID": "...",
        "AWS_SECRET_ACCESS_KEY": "..."
      }
    }
  }
}
```

---

## Créer un Serveur MCP Personnalisé

### Structure de base (TypeScript)

```typescript
// mon-serveur-mcp/src/index.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListToolsRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";

const server = new Server(
  { name: "mon-serveur", version: "1.0.0" },
  { capabilities: { tools: {} } }
);

// Déclarer les outils disponibles
server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [
    {
      name: "get_weather",
      description: "Obtient la météo actuelle pour une ville",
      inputSchema: {
        type: "object",
        properties: {
          city: { type: "string", description: "Nom de la ville" },
        },
        required: ["city"],
      },
    },
  ],
}));

// Implémenter les outils
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  if (request.params.name === "get_weather") {
    const city = request.params.arguments?.city as string;

    // Votre logique ici
    const weather = await fetchWeather(city);

    return {
      content: [{ type: "text", text: `Météo à ${city}: ${weather}` }],
    };
  }

  throw new Error(`Outil inconnu: ${request.params.name}`);
});

// Démarrer le serveur
const transport = new StdioServerTransport();
await server.connect(transport);
```

### Package.json

```json
{
  "name": "mon-serveur-mcp",
  "type": "module",
  "bin": { "mon-serveur-mcp": "dist/index.js" },
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.0"
  }
}
```

### Configuration dans Claude Code

```json
{
  "mcpServers": {
    "mon-serveur": {
      "command": "node",
      "args": ["/chemin/vers/mon-serveur-mcp/dist/index.js"]
    }
  }
}
```

---

## Serveur MCP en Python

```python
# mon_serveur/server.py
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp import types

app = Server("mon-serveur-python")

@app.list_tools()
async def list_tools():
    return [
        types.Tool(
            name="analyser_fichier",
            description="Analyse un fichier Python et retourne des métriques",
            inputSchema={
                "type": "object",
                "properties": {
                    "chemin": {"type": "string"}
                },
                "required": ["chemin"]
            }
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "analyser_fichier":
        chemin = arguments["chemin"]
        # Votre logique d'analyse
        return [types.TextContent(type="text", text=f"Analyse de {chemin}...")]

async def main():
    async with stdio_server() as (read_stream, write_stream):
        await app.run(read_stream, write_stream, app.create_initialization_options())

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

---

## Configuration Avancée

### Serveur avec transport HTTP (SSE)

```json
{
  "mcpServers": {
    "serveur-distant": {
      "type": "sse",
      "url": "https://mon-serveur-mcp.example.com/sse",
      "headers": {
        "Authorization": "Bearer token123"
      }
    }
  }
}
```

### Timeout et retry

```json
{
  "mcpServers": {
    "serveur-lent": {
      "command": "node",
      "args": ["serveur.js"],
      "timeout": 60000,
      "retryDelay": 1000,
      "maxRetries": 3
    }
  }
}
```

---

## Debugger les Serveurs MCP

```bash
# Voir les logs MCP
CLAUDE_CODE_LOG_LEVEL=debug claude

# Tester un serveur MCP directement
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | node dist/index.js

# Dans Claude Code
/mcp
# → Affiche l'état de chaque serveur
```

---

[→ Suivant : Permissions & Sécurité](08-permissions.md)
