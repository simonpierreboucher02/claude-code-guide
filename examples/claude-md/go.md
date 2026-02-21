# Exemple CLAUDE.md — Go

> Copiez ce contenu dans `[racine-de-votre-projet]/CLAUDE.md` et adaptez-le.

---

```markdown
# [Nom du Projet] — Service Go

Microservice gRPC pour [description courte].
Go 1.22. Déployé sur GKE (Google Kubernetes Engine).

## Stack

- **Go 1.22** — dernière stable
- **gRPC** + Protocol Buffers 3 (`protoc-gen-go v1.34`)
- **PostgreSQL 15** via `pgx/v5` (driver Go le plus performant)
- **Redis 7** via `go-redis/v9`
- **Uber Zap** — logging structuré haute performance
- **Viper** — configuration
- **golang-migrate** — migrations de base de données
- **testify** + `testcontainers-go` — tests
- **golangci-lint** — linter
- **Docker** + **Kubernetes** + **Helm** — infrastructure

## Commandes

```bash
# Développement
make run                    # go run cmd/server/main.go
make run-worker             # go run cmd/worker/main.go
make build                  # go build ./...
make build-server           # go build -o bin/server cmd/server/main.go

# Tests
make test                   # go test ./... -race -count=1
make test-unit              # go test ./internal/... -short
make test-integration       # go test ./tests/integration/... (nécessite Docker)
make test-coverage          # avec rapport HTML
make bench                  # go test -bench=. ./...

# Qualité
make lint                   # golangci-lint run
make lint-fix               # golangci-lint run --fix
make fmt                    # gofmt -w .
make vet                    # go vet ./...

# Protobuf
make proto                  # regénérer TOUT le code protobuf
make proto-lint             # buf lint (validate .proto files)

# Base de données
make migrate-up             # appliquer les migrations
make migrate-down           # annuler la dernière migration
make migrate-create name=   # créer une migration : make migrate-create name=add_users

# Docker
make docker-build           # build l'image
make docker-run             # run localement
make docker-push            # push vers le registry
```

## Structure du Projet (Standard Go Layout)

```
cmd/
  server/
    main.go                 # Entrée gRPC server — wiring UNIQUEMENT
  worker/
    main.go                 # Entrée worker — wiring UNIQUEMENT
internal/
  domain/                   # Types de domaine et interfaces (AUCUNE dépendance externe)
    user.go                 # type User struct + interfaces
    product.go
    errors.go               # Erreurs de domaine
  service/                  # Logique métier — implémente les interfaces domain
    user_service.go
    user_service_test.go
    product_service.go
  repository/               # Implémentations PostgreSQL des interfaces
    postgres/
      user_repository.go
      product_repository.go
      db.go                 # Connexion et pool pgx
  grpchandler/              # Handlers gRPC (comme des controllers)
    user_handler.go
    product_handler.go
  middleware/               # Intercepteurs gRPC
    auth.go
    logging.go
    recovery.go
  worker/                   # Workers de background jobs
    email_worker.go
pkg/
  logger/                   # Wrapper Zap
    logger.go
  config/
    config.go               # Chargement config Viper
    config.yaml
  grpcutil/                 # Helpers gRPC
api/
  proto/                    # Fichiers .proto source — ÉDITER ICI
    v1/
      user.proto
      product.proto
  gen/                      # Code généré — NE PAS ÉDITER MANUELLEMENT
    v1/
      user.pb.go
      user_grpc.pb.go
migrations/                 # Fichiers SQL de migration (golang-migrate)
  000001_init.up.sql
  000001_init.down.sql
tests/
  integration/              # Tests d'intégration avec testcontainers
    user_test.go
  fixtures/                 # Données de test
```

## Conventions Go Idiomatiques

### Erreurs — Wrapper obligatoire

```go
// ✅ Bon — toujours wrapper avec contexte
func (s *UserService) GetUser(ctx context.Context, id int64) (*domain.User, error) {
    user, err := s.repo.FindByID(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("UserService.GetUser: %w", err)
    }
    return user, nil
}

// ❌ Mauvais — erreur sans contexte
func (s *UserService) GetUser(ctx context.Context, id int64) (*domain.User, error) {
    return s.repo.FindByID(ctx, id) // On perd le contexte d'où vient l'erreur
}
```

### Interfaces — Dans le package consommateur

```go
// ✅ Bon — interface définie là où elle est utilisée
// internal/service/user_service.go
type UserRepository interface {
    FindByID(ctx context.Context, id int64) (*domain.User, error)
    Create(ctx context.Context, user *domain.User) error
    Update(ctx context.Context, user *domain.User) error
}

type UserService struct {
    repo UserRepository // Dépend de l'interface, pas de l'implémentation
}

// ❌ Mauvais — interface dans le package qui l'implémente
// internal/repository/postgres/user_repository.go
type UserRepositoryInterface interface { // Anti-pattern Go
    ...
}
```

### Context — Premier paramètre partout

```go
// ✅ Bon
func (r *UserRepository) FindByID(ctx context.Context, id int64) (*domain.User, error) {
    row := r.pool.QueryRow(ctx, "SELECT id, email FROM users WHERE id = $1", id)
    // ...
}

// ❌ Mauvais — pas de context
func (r *UserRepository) FindByID(id int64) (*domain.User, error) {
    // Impossible d'annuler, pas de propagation de deadline
}
```

### Pas de `init()`, pas de variables globales

```go
// ✅ Bon — injection de dépendances explicite
func NewUserService(repo UserRepository, logger *zap.Logger) *UserService {
    return &UserService{repo: repo, logger: logger}
}

// ❌ Mauvais — variable globale
var globalDB *pgx.Pool // Anti-pattern — difficile à tester, couplage fort

func init() {
    globalDB = connectDB() // Ne pas faire ça
}
```

### Goroutines — Toujours gérer le lifecycle

```go
// ✅ Bon — lifecycle contrôlé avec context
func (w *EmailWorker) Start(ctx context.Context) error {
    g, ctx := errgroup.WithContext(ctx)

    for i := 0; i < w.concurrency; i++ {
        g.Go(func() error {
            return w.processLoop(ctx)
        })
    }

    return g.Wait()
}

// ❌ Mauvais — goroutine qui fuit
go func() {
    for {
        processEmail() // Pas de façon de l'arrêter
    }
}()
```

### Tests — Table-driven

```go
// ✅ Bon — table-driven tests idiomatiques
func TestValidateEmail(t *testing.T) {
    tests := []struct {
        name  string
        email string
        valid bool
    }{
        {"email valide", "alice@example.com", true},
        {"sans @", "aliceexample.com", false},
        {"domaine invalide", "alice@.com", false},
        {"vide", "", false},
    }

    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) {
            got := ValidateEmail(tc.email)
            assert.Equal(t, tc.valid, got)
        })
    }
}
```

### gRPC Handlers

```go
// internal/grpchandler/user_handler.go
type UserHandler struct {
    v1.UnimplementedUserServiceServer
    service UserService
    logger  *zap.Logger
}

func (h *UserHandler) GetUser(ctx context.Context, req *v1.GetUserRequest) (*v1.GetUserResponse, error) {
    user, err := h.service.GetUser(ctx, req.GetId())
    if err != nil {
        if errors.Is(err, domain.ErrUserNotFound) {
            return nil, status.Errorf(codes.NotFound, "user %d not found", req.GetId())
        }
        h.logger.Error("GetUser failed", zap.Error(err), zap.Int64("user_id", req.GetId()))
        return nil, status.Error(codes.Internal, "internal error")
    }
    return &v1.GetUserResponse{User: toProto(user)}, nil
}
```

## Tests d'Intégration avec testcontainers

```go
// tests/integration/user_test.go
func TestUserRepository_Integration(t *testing.T) {
    if testing.Short() {
        t.Skip("Tests d'intégration ignorés avec -short")
    }

    ctx := context.Background()

    // Lance un container PostgreSQL pour le test
    container, err := postgres.RunContainer(ctx,
        postgres.WithDatabase("testdb"),
        postgres.WithUsername("test"),
        postgres.WithPassword("test"),
    )
    require.NoError(t, err)
    defer container.Terminate(ctx)

    connStr, err := container.ConnectionString(ctx)
    require.NoError(t, err)

    pool, err := pgxpool.New(ctx, connStr)
    require.NoError(t, err)

    // Appliquer les migrations
    runMigrations(t, connStr)

    repo := postgres.NewUserRepository(pool)

    t.Run("CreateAndFind", func(t *testing.T) {
        user := &domain.User{Email: "test@example.com", Name: "Test User"}
        created, err := repo.Create(ctx, user)
        require.NoError(t, err)
        assert.NotZero(t, created.ID)

        found, err := repo.FindByID(ctx, created.ID)
        require.NoError(t, err)
        assert.Equal(t, created.Email, found.Email)
    })
}
```

## Protobuf — Workflow

```bash
# 1. Éditer les fichiers dans api/proto/v1/
vim api/proto/v1/user.proto

# 2. Regénérer le code
make proto

# 3. Implémenter les nouveaux handlers
# Les fichiers dans api/gen/ sont auto-générés — NE JAMAIS LES ÉDITER
```

## Variables d'Environnement

Via `config/config.yaml` (local) ou variables d'environnement en prod :

```yaml
server:
  host: "0.0.0.0"
  port: 50051
  reflection: true   # activer gRPC reflection pour le dev

database:
  url: "postgresql://user:pass@localhost/mydb"
  max_conns: 10
  min_conns: 2

redis:
  url: "redis://localhost:6379"

log:
  level: "info"       # debug, info, warn, error
  format: "json"      # json (prod) ou console (dev)
```

## À NE PAS FAIRE

- `panic()` en dehors du `main()` — retourner des erreurs
- `os.Exit()` en dehors du `main()` — erreurs remontantes
- Variables globales mutables — injection de dépendances
- `interface{}` ou `any` quand un type concret est possible
- Ignorer les erreurs retournées — `_ =` seulement avec commentaire explicatif
- Goroutines sans lifecycle management
- Éditer les fichiers dans `api/gen/` — utiliser `make proto`
- SQL par interpolation de chaîne — paramètres positionnels (`$1`, `$2`)
- `log.Println` — utiliser `zap.Logger` injecté

## Contexte Actif

**Feature :** Cache Redis pour les profils utilisateurs (Issue #34)
**Branche :** `feat/user-profile-cache`
**En cours :** Couche de cache dans `UserService` avec TTL de 5 minutes
```
