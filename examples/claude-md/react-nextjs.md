# Exemple CLAUDE.md — React / Next.js / TypeScript

> Copiez ce contenu dans `[racine-de-votre-projet]/CLAUDE.md` et adaptez-le.

---

```markdown
# [Nom du Projet] — Frontend

Application Next.js 14 (App Router). SaaS de gestion [description courte].
État : production actif, ~50k utilisateurs.

## Stack

### Core
- **Next.js 14** — App Router UNIQUEMENT. Jamais de patterns Pages Router.
- **TypeScript 5.4** — strict mode, `noImplicitAny: true`
- **React 18.3** — PAS React 19 (migration non planifiée avant Q3 2026)

### UI
- **Tailwind CSS 3.4** — utilitaires uniquement, pas d'inline styles, pas de CSS Modules
- **shadcn/ui** — composants de base (ne pas réinventer la roue)
- **Radix UI** — pour les composants headless complexes
- **Lucide React** — icônes (pas react-icons, pas heroicons)

### State & Data
- **Zustand** — state client (PAS Redux, PAS Jotai — décision définitive)
- **React Query v5** — state serveur (données asynchrones, cache, mutations)
- **tRPC v11** — appels API type-safe (pas fetch() direct depuis les clients)

### Backend (dans ce monorepo)
- **Prisma 5** — ORM, PostgreSQL
- **NextAuth.js v5** — authentification
- **Resend** — emails transactionnels

### Tests
- **Vitest** — tests unitaires (pas Jest)
- **React Testing Library** — test des composants
- **Playwright** — tests E2E

### Qualité
- **ESLint** avec `@typescript-eslint` strict
- **Prettier** pour le formatage
- **pnpm 9** — gestionnaire de paquets (jamais npm ni yarn dans ce projet)

## Commandes

```bash
# Développement
pnpm dev                    # dev server sur :3000 (turbopack)
pnpm build                  # build production
pnpm start                  # démarrer en production

# Tests
pnpm test                   # tests unitaires (vitest)
pnpm test:watch             # tests en watch mode
pnpm test:ui                # interface Vitest UI
pnpm test:e2e               # Playwright (nécessite dev server)
pnpm test:e2e:headed        # Playwright avec navigateur visible
pnpm test:coverage          # rapport de couverture

# Qualité
pnpm lint                   # ESLint
pnpm lint:fix               # ESLint avec correction auto
pnpm typecheck              # tsc --noEmit
pnpm format                 # Prettier check
pnpm format:fix             # Prettier correction

# Base de données
pnpm db:migrate             # appliquer les migrations Prisma
pnpm db:generate            # générer le client Prisma
pnpm db:studio              # Prisma Studio (port 5555)
pnpm db:seed                # seeder les données de dev
pnpm db:reset               # reset + migrate + seed (DEV UNIQUEMENT)

# Pour lancer un seul test
pnpm test -- src/features/auth/AuthService.test.ts
```

## Structure du Projet

```
src/
  app/                    # Next.js App Router
    (auth)/               # Route group : pages auth (login, register)
    (dashboard)/          # Route group : pages après connexion
    api/                  # API Routes Next.js
      auth/               # NextAuth endpoints
      trpc/               # tRPC handler
    layout.tsx            # Layout racine
    page.tsx              # Page d'accueil
  components/
    ui/                   # Composants shadcn (ne pas modifier)
    [feature]/            # Composants par feature
  features/               # Modules fonctionnels
    auth/                 # Authentification
    dashboard/            # Dashboard
    [feature]/
      components/         # Composants de la feature
      hooks/              # Hooks spécifiques
      stores/             # Stores Zustand spécifiques
      [feature].service.ts
      [feature].queries.ts  # React Query hooks
  server/
    api/
      routers/            # tRPC routers
      root.ts             # tRPC root router
    db.ts                 # Client Prisma
    auth.ts               # Configuration NextAuth
  lib/
    utils.ts              # cn() et autres utilities
    constants.ts          # Constantes globales
  types/                  # Types TypeScript partagés
  hooks/                  # Hooks globaux réutilisables
  stores/                 # Stores Zustand globaux
```

## Conventions de Code

### Composants React
```tsx
// ✅ Bon : interface explicite, named export, co-location des types
interface UserCardProps {
  user: User;
  onEdit?: (id: string) => void;
  className?: string;
}

export function UserCard({ user, onEdit, className }: UserCardProps) {
  return (
    <div className={cn("rounded-lg border p-4", className)}>
      {/* ... */}
    </div>
  );
}

// ❌ Mauvais
export default function UserCard(props: any) { ... }
```

### Hooks Personnalisés
```tsx
// src/features/auth/hooks/useCurrentUser.ts
export function useCurrentUser() {
  const session = useSession();
  return {
    user: session.data?.user,
    isLoading: session.status === "loading",
    isAuthenticated: session.status === "authenticated",
  };
}
```

### Server Components vs Client Components
```tsx
// Par défaut : Server Component (pas de "use client")
// → fetch de données, accès DB, pas d'interactivité

// "use client" uniquement si :
// → useState, useEffect, event handlers, browser APIs
"use client";
```

### Data Fetching
```tsx
// ✅ Bon : React Query pour le state serveur
export function useUsers() {
  return trpc.users.list.useQuery({ limit: 20 });
}

// ❌ Mauvais : fetch() direct dans un client component
useEffect(() => {
  fetch('/api/users').then(r => r.json()).then(setUsers);
}, []);
```

### Formulaires
```tsx
// Utiliser react-hook-form + Zod pour TOUS les formulaires
const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

const form = useForm<z.infer<typeof schema>>({
  resolver: zodResolver(schema),
});
```

### Gestion des Erreurs
```tsx
// Utiliser les Error Boundaries pour les composants critiques
// Utiliser toast (via shadcn/ui) pour les notifications utilisateur
toast.error("Une erreur s'est produite");

// Jamais d'alert() ou de console.error seul
```

### Imports
```ts
// Ordre : React → libs externes → imports internes → relatifs
import { useState, useCallback } from "react";
import { useQuery } from "@tanstack/react-query";
import { trpc } from "@/lib/trpc";
import { UserCard } from "./UserCard";
```

## Conventions de Nommage

| Élément | Convention | Exemple |
|---------|-----------|---------|
| Composants | PascalCase | `UserProfileCard.tsx` |
| Hooks | camelCase + `use` | `useUserProfile.ts` |
| Stores | camelCase + `Store` | `authStore.ts` |
| Types/Interfaces | PascalCase | `UserProfile`, `ApiResponse` |
| Constantes | UPPER_SNAKE_CASE | `MAX_UPLOAD_SIZE` |
| Fichiers utilitaires | camelCase | `formatDate.ts` |
| Tests | Même nom + `.test` | `UserCard.test.tsx` |

## Tests

### Règles
- Tout nouveau composant partagé → test React Testing Library obligatoire
- Tout nouveau hook → test Vitest obligatoire
- Tout nouveau tRPC router → test d'intégration obligatoire
- Coverage minimum : 75% (enforced en CI)

### Exemple de test composant
```tsx
import { render, screen, userEvent } from "@testing-library/react";
import { UserCard } from "./UserCard";

describe("UserCard", () => {
  it("affiche le nom de l'utilisateur", () => {
    const user = { id: "1", name: "Alice", email: "alice@example.com" };
    render(<UserCard user={user} />);
    expect(screen.getByText("Alice")).toBeInTheDocument();
  });
});
```

### Exemple de test E2E
```ts
// tests/e2e/auth.spec.ts
test("connexion réussie redirige vers le dashboard", async ({ page }) => {
  await page.goto("/login");
  await page.fill('[name="email"]', "test@example.com");
  await page.fill('[name="password"]', "password123");
  await page.click('[type="submit"]');
  await expect(page).toHaveURL("/dashboard");
});
```

## Variables d'Environnement

Voir `.env.example` pour toutes les variables requises.

Variables critiques :
- `DATABASE_URL` — PostgreSQL connection string
- `NEXTAUTH_SECRET` — Secret JWT NextAuth (minimum 32 chars)
- `NEXTAUTH_URL` — URL de l'app (ex: http://localhost:3000)
- `RESEND_API_KEY` — Pour les emails

**Ne jamais committer** `.env.local` ni `.env.production`.

## À NE PAS FAIRE

### Libraries interdites (avec remplacements)
| ❌ Interdit | ✅ Alternative |
|------------|--------------|
| `axios` | `fetch` natif ou tRPC |
| `moment.js` | `date-fns` ou `Temporal API` |
| `lodash` | méthodes natives ES2023 |
| `styled-components` | Tailwind CSS |
| `Redux/Redux Toolkit` | Zustand |
| `Jest` | Vitest |
| `react-router` | Next.js App Router |

### Patterns interdits
- `useEffect` pour du data fetching → utiliser React Query
- `any` en TypeScript → utiliser `unknown` + type guard
- `default export` pour les composants → named exports uniquement
- CSS inline : `style={{ color: 'red' }}` → classes Tailwind
- `console.log` → supprimer avant commit
- Mutations directes de state → immutabilité obligatoire

## Contexte Actif (mise à jour chaque sprint)

**Sprint :** 24
**Feature :** Tableau de bord analytique (Issue #567)
**Branche :** `feat/analytics-dashboard`

**En cours :**
- [ ] Composants de graphiques (Recharts)
- [ ] API tRPC pour les métriques
- [ ] Filtres par date range

**Décisions récentes :**
- Recharts choisi pour les graphiques (pas Chart.js — bundle trop lourd)
- Données calculées côté serveur (pas côté client)
```
