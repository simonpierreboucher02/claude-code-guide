# Exemple CLAUDE.md — Node.js / Express / TypeScript

> Copiez ce contenu dans `[racine-de-votre-projet]/CLAUDE.md` et adaptez-le.

---

```markdown
# [Nom du Projet] — API Node.js

API REST Express. Service de [description courte].
Node.js 20 LTS. Déployé sur Railway.

## Stack

- **Node.js 20 LTS** (ESM, `"type": "module"`)
- **Express 4** + TypeScript 5
- **PostgreSQL 15** via `node-postgres` (`pg`) avec connection pooling
- **Redis 7** via `ioredis` — sessions, cache, rate limiting
- **BullMQ** — queues de jobs (Redis)
- **Zod** — validation des entrées (runtime + TypeScript)
- **Pino** — logger JSON structuré
- **Jest** + **Supertest** — tests
- **ESLint** + **Prettier**
- **tsx** — exécution TypeScript directe
- **tsup** — build pour production

## Commandes

```bash
# Développement
npm run dev                 # tsx watch src/index.ts (hot reload)
npm run dev:debug           # avec --inspect pour Node debugger

# Build & Production
npm run build               # tsup → dist/
npm start                   # node dist/index.js

# Tests
npm test                    # jest
npm run test:watch          # jest --watch
npm run test:coverage       # avec rapport HTML
npm run test:integration    # tests d'intégration (DB requise)

# Qualité
npm run lint                # eslint
npm run lint:fix            # eslint --fix
npm run typecheck           # tsc --noEmit
npm run format              # prettier --check
npm run format:fix          # prettier --write

# Base de données
npm run db:migrate          # appliquer les migrations SQL
npm run db:rollback         # annuler la dernière migration
npm run db:seed             # seeder les données de dev
npm run db:reset            # reset + migrate + seed (DEV UNIQUEMENT)
```

## Structure du Projet

```
src/
  index.ts                  # Point d'entrée — wiring uniquement
  app.ts                    # Configuration Express (middlewares, routes)
  routes/                   # Routers Express, un fichier par ressource
    users.router.ts
    auth.router.ts
    products.router.ts
    index.ts                # Agrège tous les routers
  controllers/              # Handlers de requêtes (thin layer)
    users.controller.ts
    auth.controller.ts
  services/                 # Logique métier (aucune dépendance HTTP ou DB)
    users.service.ts
    auth.service.ts
    email.service.ts
  repositories/             # Accès DB (SQL pur, pas d'ORM)
    users.repository.ts
    products.repository.ts
  validators/               # Schémas Zod pour validation
    users.validator.ts
    auth.validator.ts
  middleware/
    auth.middleware.ts      # Vérification JWT
    rate-limit.middleware.ts
    error.middleware.ts     # Gestionnaire d'erreurs global
    validate.middleware.ts  # Factory pour la validation Zod
  db/
    pool.ts                 # Pool de connexions PostgreSQL
    migrations/             # Fichiers SQL numérotés : 001_init.sql, 002_...
    seeds/                  # Données de dev
  queues/
    email.queue.ts          # Queue BullMQ pour les emails
    analytics.queue.ts
  utils/
    errors.ts               # Classes AppError personnalisées
    logger.ts               # Instance Pino configurée
    crypto.ts               # Utilitaires de hachage/chiffrement
  types/
    express.d.ts            # Extension des types Express (req.user, etc.)
    index.ts                # Types partagés
  config/
    env.ts                  # Variables d'environnement validées par Zod
tests/
  unit/                     # Co-localisés dans src/ avec *.test.ts
  integration/
    api/                    # Tests Supertest contre l'app Express
  helpers/
    db.helper.ts            # Utilitaires DB pour les tests
  jest.config.ts
```

## Architecture

### Flux d'une requête

```
Request
   ↓
Middleware (auth, rate-limit, logging)
   ↓
Router
   ↓
Validate (Zod schema)
   ↓
Controller (thin — délègue au service)
   ↓
Service (logique métier)
   ↓
Repository (SQL)
   ↓
PostgreSQL
```

### Responsabilités strictes

| Couche | Fait | Ne fait PAS |
|--------|------|-------------|
| Router | Définit les routes | Logique, accès DB |
| Controller | Parse req, appelle service, retourne res | Logique métier |
| Service | Logique métier pure | HTTP knowledge, SQL |
| Repository | Exécute le SQL | Logique métier |
| Validator | Valide et type les inputs | Tout le reste |

## Conventions TypeScript

### Validation avec Zod

```typescript
// src/validators/users.validator.ts
import { z } from "zod";

export const CreateUserSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8).max(100),
  name: z.string().min(2).max(100).trim(),
});

export type CreateUserInput = z.infer<typeof CreateUserSchema>;
```

### Controller pattern

```typescript
// src/controllers/users.controller.ts
import { Request, Response, NextFunction } from "express";
import { UserService } from "@/services/users.service";
import { CreateUserInput } from "@/validators/users.validator";

export class UsersController {
  constructor(private readonly userService: UserService) {}

  async create(req: Request<{}, {}, CreateUserInput>, res: Response, next: NextFunction) {
    try {
      const user = await this.userService.create(req.body);
      res.status(201).json(user);
    } catch (err) {
      next(err); // Toujours passer au middleware d'erreurs
    }
  }
}
```

### Gestion des erreurs

```typescript
// src/utils/errors.ts
export class AppError extends Error {
  constructor(
    public readonly statusCode: number,
    message: string,
    public readonly code?: string
  ) {
    super(message);
    this.name = this.constructor.name;
  }
}

export class NotFoundError extends AppError {
  constructor(resource: string) {
    super(404, `${resource} introuvable`, "NOT_FOUND");
  }
}

export class ValidationError extends AppError {
  constructor(message: string) {
    super(400, message, "VALIDATION_ERROR");
  }
}

// Middleware d'erreurs global (toujours en dernier dans app.ts)
export function errorMiddleware(err: Error, req: Request, res: Response, _next: NextFunction) {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({ error: err.message, code: err.code });
  }
  logger.error({ err }, "Erreur non gérée");
  res.status(500).json({ error: "Erreur interne du serveur" });
}
```

### Repository avec SQL pur

```typescript
// src/repositories/users.repository.ts
import { Pool } from "pg";
import { User } from "@/types";

export class UsersRepository {
  constructor(private readonly pool: Pool) {}

  async findById(id: number): Promise<User | null> {
    const { rows } = await this.pool.query<User>(
      "SELECT id, email, name, created_at FROM users WHERE id = $1",
      [id]
    );
    return rows[0] ?? null;
  }

  async create(email: string, hashedPassword: string, name: string): Promise<User> {
    const { rows } = await this.pool.query<User>(
      "INSERT INTO users (email, password_hash, name) VALUES ($1, $2, $3) RETURNING id, email, name, created_at",
      [email, hashedPassword, name]
    );
    return rows[0];
  }
}
```

### Configuration d'environnement

```typescript
// src/config/env.ts
import { z } from "zod";

const EnvSchema = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]).default("development"),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  CORS_ORIGINS: z.string().transform(s => s.split(",")),
});

const result = EnvSchema.safeParse(process.env);
if (!result.success) {
  console.error("Variables d'environnement invalides:", result.error.format());
  process.exit(1);
}

export const env = result.data;
// Utilisation : import { env } from "@/config/env"
// JAMAIS : process.env.DATABASE_URL directement
```

## Tests

### Test unitaire de service

```typescript
// src/services/users.service.test.ts
import { UsersService } from "./users.service";
import { UsersRepository } from "@/repositories/users.repository";

jest.mock("@/repositories/users.repository");

describe("UsersService", () => {
  let service: UsersService;
  let mockRepo: jest.Mocked<UsersRepository>;

  beforeEach(() => {
    mockRepo = new UsersRepository(null as any) as jest.Mocked<UsersRepository>;
    service = new UsersService(mockRepo);
  });

  describe("create", () => {
    it("crée un utilisateur et hache le mot de passe", async () => {
      mockRepo.findByEmail.mockResolvedValue(null);
      mockRepo.create.mockResolvedValue({ id: 1, email: "alice@test.com", name: "Alice", created_at: new Date() });

      const user = await service.create({ email: "alice@test.com", password: "Password1!", name: "Alice" });

      expect(user.id).toBe(1);
      expect(mockRepo.create).toHaveBeenCalledWith("alice@test.com", expect.any(String), "Alice");
    });
  });
});
```

### Test d'intégration avec Supertest

```typescript
// tests/integration/api/users.test.ts
import request from "supertest";
import { app } from "@/app";
import { cleanDatabase, seedUsers } from "../helpers/db.helper";

describe("POST /api/v1/users", () => {
  beforeEach(async () => {
    await cleanDatabase();
  });

  it("crée un utilisateur et retourne 201", async () => {
    const res = await request(app)
      .post("/api/v1/users")
      .send({ email: "alice@test.com", password: "Password1!", name: "Alice" })
      .expect(201);

    expect(res.body).toMatchObject({ email: "alice@test.com", name: "Alice" });
    expect(res.body).not.toHaveProperty("password");
  });

  it("retourne 409 si l'email existe déjà", async () => {
    await seedUsers([{ email: "alice@test.com" }]);
    await request(app)
      .post("/api/v1/users")
      .send({ email: "alice@test.com", password: "Password1!", name: "Alice" })
      .expect(409);
  });
});
```

## Variables d'Environnement

Voir `.env.example`. Variables critiques :

```bash
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
REDIS_URL=redis://localhost:6379
JWT_SECRET=<minimum-32-caractères-aléatoires>
NODE_ENV=development
PORT=3000
CORS_ORIGINS=http://localhost:3000,http://localhost:5173
```

## À NE PAS FAIRE

- `process.env.X` direct — utiliser `env.X` de `src/config/env.ts`
- `var` — `const` par défaut, `let` si réassignation nécessaire
- `require()` — ESM uniquement (`import`)
- `any` TypeScript — `unknown` + type guard
- `console.log` — utiliser `logger` de `src/utils/logger.ts`
- `bcrypt` synchrone dans des handlers — async uniquement
- SQL avec interpolation de chaîne — paramètres préparés uniquement (`$1`, `$2`)
- Callbacks style Node.js classique — `async/await` ou promesses
- Logique dans les routes/controllers — dans les services

## Contexte Actif

**Feature :** Système de notifications push (Issue #78)
**Branche :** `feat/push-notifications`
**En cours :** Service WebSocket + queue de notifications
```
