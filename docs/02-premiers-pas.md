# 02 — Premiers Pas

[← Installation](01-installation.md) | [← README](../README.md) | [→ Référence CLI](03-commandes-cli.md)

---

## Lancer Claude Code

### Mode interactif (principal)

```bash
cd mon-projet
claude
```

Démarre une session interactive dans votre terminal. Claude Code lit automatiquement votre arborescence de fichiers et les fichiers `CLAUDE.md` présents.

### Mode prompt unique (non-interactif)

```bash
# Exécuter un prompt et quitter
claude -p "Explique l'architecture de ce projet"

# Utile pour les scripts et CI
claude -p "Lance les tests et résume les erreurs" --output-format json
```

### Continuer une session précédente

```bash
# Continuer la dernière session
claude --continue
# ou
claude -c

# Continuer une session spécifique
claude --resume <session-id>
```

---

## Interface Interactive

### Anatomie de l'interface

```
╭──────────────────────────────────────────────────╮
│  Claude Code  v2.x  [claude-sonnet-4-6]          │
│  Projet: mon-projet  |  Coût session: $0.042     │
╰──────────────────────────────────────────────────╯

> Votre message ici...

[Entrée] Envoyer   [Shift+Entrée] Nouvelle ligne
[Ctrl+C] Interrompre   [/help] Aide
```

### Modes d'entrée

| Action | Raccourci |
|--------|-----------|
| Envoyer le message | `Entrée` |
| Nouvelle ligne dans le message | `Shift+Entrée` |
| Interrompre Claude | `Ctrl+C` |
| Quitter | `Ctrl+D` ou `/exit` |
| Historique précédent | `↑` |
| Historique suivant | `↓` |

---

## Votre Première Interaction

### Étape 1 — Initialiser le projet

```bash
cd mon-projet
claude
# Dans Claude Code :
/init
```

`/init` analyse votre projet et génère un fichier `CLAUDE.md` avec :
- La structure du projet
- Les commandes détectées (npm scripts, Makefile, etc.)
- Les technologies identifiées

### Étape 2 — Explorer le projet

```
> Décris l'architecture de ce projet et les fichiers principaux
```

Claude Code va lire les fichiers, comprendre la structure et vous donner une vue d'ensemble.

### Étape 3 — Première tâche de code

```
> Trouve tous les bugs potentiels dans src/auth/login.ts
```

```
> Ajoute des tests unitaires pour la fonction calculateTotal dans utils/math.js
```

```
> Refactorise ce composant React pour utiliser les hooks modernes
```

---

## Types de Tâches

### Lecture et analyse

```
> Lis src/api/routes.js et explique comment le routing fonctionne
> Quelles sont toutes les dépendances utilisées dans ce projet ?
> Y a-t-il des failles de sécurité potentielles dans ce code ?
```

### Édition de fichiers

```
> Ajoute la validation des entrées dans la fonction createUser
> Corrige le bug dans la ligne 45 de src/db/connection.js
> Renomme toutes les variables camelCase en snake_case dans utils.py
```

### Exécution de commandes

```
> Lance les tests et dis-moi lesquels échouent
> Installe les dépendances manquantes et configure le projet
> Fais un git commit avec un message approprié
```

### Recherche dans le code

```
> Trouve tous les endroits où on utilise localStorage
> Quelles fonctions appellent l'API externe ?
> Y a-t-il des imports inutilisés dans ce projet ?
```

### Refactoring

```
> Extrait la logique métier de ce contrôleur dans un service séparé
> Convertis cette classe en composant fonctionnel React
> Migre ces callbacks en async/await
```

---

## Comportement des Autorisations

Claude Code vous demande confirmation avant les actions risquées :

### Actions automatiques (pas de confirmation)
- Lire des fichiers
- Rechercher dans le code
- Analyser la structure

### Actions avec confirmation
- Modifier des fichiers
- Exécuter des commandes shell
- Installer des paquets
- Commits Git

### Exemple de prompt de confirmation

```
╭──────────────────────────────────────────────────╮
│  Claude souhaite exécuter :                      │
│  npm install axios                               │
│                                                  │
│  [y] Autoriser  [n] Refuser  [a] Toujours        │
╰──────────────────────────────────────────────────╯
```

### Modes d'autorisation

```bash
# Mode défaut : demande confirmation
claude

# Mode autonome : autorise tout (danger !)
claude --dangerously-skip-permissions

# Mode lecture seule
claude --allowedTools "Read,Glob,Grep"
```

---

## Comprendre le Contexte

### Ce que Claude Code voit automatiquement

1. **Fichiers CLAUDE.md** — Mémoire projet (global + projet + sous-dossiers)
2. **Arborescence du projet** — Structure des fichiers et dossiers
3. **Git status** — Fichiers modifiés, branch courante
4. **Variables d'environnement** — Via `.env` si présent

### Donner du contexte supplémentaire

```
> @src/components/Header.tsx Modifie ce composant pour...
> Voici le message d'erreur : [colle l'erreur]
> Contexte : nous migrons de React 17 à 18, tout doit utiliser les concurrent features
```

### Partager des fichiers spécifiques

```
> Lis d'abord ces trois fichiers avant de répondre :
> - src/models/User.ts
> - src/services/auth.ts
> - src/controllers/userController.ts
```

---

## Workflow Typique de Développement

```bash
# 1. Ouvrir Claude Code au début de la journée
claude --continue   # reprend le contexte d'hier

# 2. Décrire la tâche en cours
> Je travaille sur la feature #123 : ajout de l'authentification OAuth
> Commence par analyser le code d'auth existant

# 3. Travailler de manière itérative
> Bien. Maintenant crée le provider OAuth Google dans src/auth/providers/
> Les tests passent ? Lance npm test

# 4. Vérifier avant de commit
> Vérifie qu'il n'y a pas de console.log oubliés et que les types sont corrects
> Fais un commit avec un message conventionnel
```

---

## Bonnes Pratiques pour les Prompts

### Soyez spécifique

```
❌ "Améliore ce code"
✅ "Optimise la fonction fetchUserData pour réduire les appels API en utilisant un cache en mémoire de 5 minutes"
```

### Donnez le contexte de contraintes

```
✅ "Ajoute la pagination à la liste des produits.
    Contraintes : utilise le composant Pagination existant dans src/ui/,
    les données viennent de l'API /products?page=N&limit=20,
    garde la compatibilité avec le filtre existant."
```

### Demandez un plan avant l'exécution

```
✅ "Avant de coder, décris comment tu vas implémenter l'authentification JWT.
    Je veux valider l'approche avant."
```

### Itérez en petites étapes

```
✅ Étape 1 : "Crée juste l'interface TypeScript pour l'utilisateur"
✅ Étape 2 : "Maintenant le service avec les méthodes CRUD"
✅ Étape 3 : "Ajoute les tests pour chaque méthode"
✅ Étape 4 : "Intègre dans le contrôleur existant"
```

---

## Gestion de l'Historique

```bash
# Voir le coût de la session courante
/cost

# Compacter le contexte (résume la conversation pour libérer des tokens)
/compact

# Effacer et recommencer
/clear

# Voir le statut de la session
/status
```

---

## Résolution des Problèmes Courants

### Claude fait des changements non voulus

→ Soyez plus précis dans votre prompt. Dites **exactement** ce qui doit changer et ce qui ne doit pas changer.

### Claude ne comprend pas la structure du projet

→ Lancez `/init` pour générer un `CLAUDE.md`, ou expliquez manuellement l'architecture dans votre message.

### Contexte perdu entre sessions

→ Utilisez `CLAUDE.md` pour stocker les informations importantes. Voir le [Guide CLAUDE.md](04-claude-md-guide.md).

### Claude propose des solutions trop complexes

→ Dites-lui explicitement : *"Solution simple uniquement, pas d'over-engineering"*

---

[→ Suivant : Référence CLI](03-commandes-cli.md)
