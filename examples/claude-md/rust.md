# Exemple CLAUDE.md — Rust

> Copiez ce contenu dans `[racine-de-votre-projet]/CLAUDE.md` et adaptez-le.

---

```markdown
# [Nom du Projet] — Service Rust

Pipeline de traitement de données haute performance.
Rust stable (1.78+). Tokio async runtime. Axum HTTP.

## Stack

- **Rust stable 1.78+** (toolchain gérée par `rustup`)
- **Tokio** — runtime async multi-thread
- **Axum 0.7** — framework HTTP
- **SQLx 0.7** — async PostgreSQL avec vérification des requêtes à la compilation
- **Redis** via `fred 8` — cache async
- **Serde + serde_json** — sérialisation/désérialisation
- **tracing + tracing-subscriber** — logging structuré
- **thiserror** — définition d'erreurs de librairie
- **anyhow** — erreurs dans les binaires/handlers
- **validator** — validation des structs
- **cargo-nextest** — runner de tests (plus rapide que `cargo test`)
- **cargo-watch** — hot reload en dev

## Commandes

```bash
# Développement
cargo run                       # lancer en debug
cargo run --release             # lancer en release (optimisé)
cargo watch -x run              # hot reload (nécessite cargo-watch)
cargo watch -x "run -- --port 8080"

# Build
cargo build                     # debug build
cargo build --release           # release build (lent, optimisé)

# Tests
cargo nextest run               # PRÉFÉRÉ — runner rapide
cargo nextest run --nocapture   # avec output des tests
cargo nextest run -j 8          # 8 threads parallèles
cargo test                      # fallback si nextest non disponible
cargo test -- --nocapture       # avec output

# Qualité
cargo clippy -- -D warnings         # linter STRICT (doit passer sans warnings)
cargo clippy --fix                  # corrections automatiques
cargo fmt                           # formater
cargo fmt --check                   # vérifier le format (CI)
cargo doc --no-deps --open          # générer la doc

# SQLx (IMPORTANT : à faire avant tout commit qui change les requêtes SQL)
cargo sqlx prepare                  # mettre à jour .sqlx/
cargo sqlx prepare --check          # vérifier en CI

# Coverage
cargo llvm-cov nextest              # rapport de couverture

# Sécurité
cargo audit                         # vérifier les CVEs dans les dépendances
```

## Structure du Projet

```
src/
  main.rs                   # Point d'entrée — setup Tokio + wiring
  lib.rs                    # Racine de la librairie
  config.rs                 # Configuration (envy + serde)
  errors.rs                 # Types d'erreurs (thiserror)
  state.rs                  # AppState partagé (Arc<AppState>)
  handlers/                 # Axum route handlers
    mod.rs
    users.rs
    auth.rs
    health.rs
  services/                 # Logique métier
    mod.rs
    user_service.rs
    auth_service.rs
  repositories/             # Accès base de données (SQLx)
    mod.rs
    user_repository.rs
  models/                   # Types de domaine
    mod.rs
    user.rs
    auth.rs
  middleware/               # Middleware Axum
    auth.rs
    logging.rs
  utils/                    # Utilitaires purs
    crypto.rs
    pagination.rs
migrations/                 # Migrations SQLx (SQL pur)
  20240101000001_init.sql
  20240101000002_add_sessions.sql
tests/
  integration/              # Tests d'intégration (vrai PostgreSQL)
    users_test.rs
    auth_test.rs
  common/
    mod.rs                  # Setup partagé pour les tests
```

## Conventions Rust

### Gestion des erreurs — Pas de `unwrap()` en production

```rust
// ✅ Bon — propagation avec ?
async fn get_user(id: Uuid, pool: &PgPool) -> Result<User, AppError> {
    let user = sqlx::query_as!(User, "SELECT * FROM users WHERE id = $1", id)
        .fetch_one(pool)
        .await
        .map_err(|e| match e {
            sqlx::Error::RowNotFound => AppError::NotFound(format!("User {id} not found")),
            e => AppError::Database(e),
        })?;
    Ok(user)
}

// ✅ Bon — unwrap() avec commentaire de justification dans les tests
#[cfg(test)]
fn setup_test_pool() -> PgPool {
    PgPool::connect("postgresql://test:test@localhost/test")
        .await
        .expect("Connection de test doit réussir — vérifiez que la DB de test est démarrée")
}

// ❌ Mauvais en production
fn get_user(id: Uuid) -> User {
    query_user(id).unwrap() // Panic possible !
}
```

### Types d'erreurs avec thiserror

```rust
// src/errors.rs
use axum::http::StatusCode;
use axum::response::{IntoResponse, Response};
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("Ressource non trouvée: {0}")]
    NotFound(String),

    #[error("Accès non autorisé")]
    Unauthorized,

    #[error("Données invalides: {0}")]
    Validation(String),

    #[error("Erreur de base de données")]
    Database(#[from] sqlx::Error),

    #[error("Erreur interne")]
    Internal(#[from] anyhow::Error),
}

// Conversion automatique en réponse HTTP Axum
impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, message) = match &self {
            AppError::NotFound(msg) => (StatusCode::NOT_FOUND, msg.clone()),
            AppError::Unauthorized => (StatusCode::UNAUTHORIZED, "Non autorisé".to_string()),
            AppError::Validation(msg) => (StatusCode::BAD_REQUEST, msg.clone()),
            AppError::Database(_) | AppError::Internal(_) => {
                tracing::error!(error = %self, "Erreur interne");
                (StatusCode::INTERNAL_SERVER_ERROR, "Erreur interne".to_string())
            }
        };
        (status, message).into_response()
    }
}
```

### Handlers Axum

```rust
// src/handlers/users.rs
use axum::{extract::{Path, State}, Json, http::StatusCode};
use uuid::Uuid;
use crate::{state::AppState, models::user::{User, CreateUserRequest}, errors::AppError};

#[tracing::instrument(skip(state))]
pub async fn create_user(
    State(state): State<AppState>,
    Json(req): Json<CreateUserRequest>,
) -> Result<(StatusCode, Json<User>), AppError> {
    let user = state.user_service.create_user(req).await?;
    Ok((StatusCode::CREATED, Json(user)))
}

#[tracing::instrument(skip(state))]
pub async fn get_user(
    State(state): State<AppState>,
    Path(id): Path<Uuid>,
) -> Result<Json<User>, AppError> {
    let user = state.user_service.get_user(id).await?;
    Ok(Json(user))
}
```

### SQLx — Requêtes vérifiées à la compilation

```rust
// src/repositories/user_repository.rs
use sqlx::PgPool;
use uuid::Uuid;
use crate::models::user::User;
use crate::errors::AppError;

pub struct UserRepository {
    pool: PgPool,
}

impl UserRepository {
    pub fn new(pool: PgPool) -> Self {
        Self { pool }
    }

    pub async fn find_by_id(&self, id: Uuid) -> Result<Option<User>, AppError> {
        // query_as! vérifie le SQL à la compilation — cargo sqlx prepare requis
        let user = sqlx::query_as!(
            User,
            "SELECT id, email, name, created_at FROM users WHERE id = $1",
            id
        )
        .fetch_optional(&self.pool)
        .await?;

        Ok(user)
    }

    pub async fn create(&self, email: &str, name: &str, password_hash: &str) -> Result<User, AppError> {
        let user = sqlx::query_as!(
            User,
            r#"
            INSERT INTO users (email, name, password_hash)
            VALUES ($1, $2, $3)
            RETURNING id, email, name, created_at
            "#,
            email,
            name,
            password_hash
        )
        .fetch_one(&self.pool)
        .await?;

        Ok(user)
    }
}
```

### State partagé avec Arc

```rust
// src/state.rs
use std::sync::Arc;
use sqlx::PgPool;
use crate::services::{UserService, AuthService};

#[derive(Clone)]
pub struct AppState {
    pub user_service: Arc<UserService>,
    pub auth_service: Arc<AuthService>,
}

impl AppState {
    pub fn new(pool: PgPool) -> Self {
        let user_repo = Arc::new(UserRepository::new(pool.clone()));
        Self {
            user_service: Arc::new(UserService::new(user_repo.clone())),
            auth_service: Arc::new(AuthService::new(user_repo)),
        }
    }
}
```

### Configuration

```rust
// src/config.rs
use serde::Deserialize;

#[derive(Deserialize, Debug, Clone)]
pub struct Config {
    pub database_url: String,
    pub redis_url: String,
    pub jwt_secret: String,
    pub host: String,
    pub port: u16,
    #[serde(default = "default_log_level")]
    pub log_level: String,
}

fn default_log_level() -> String { "info".to_string() }

impl Config {
    pub fn from_env() -> Result<Self, envy::Error> {
        envy::from_env::<Config>()
    }
}
```

## Tests d'Intégration

```rust
// tests/integration/users_test.rs
use axum::http::StatusCode;
use axum_test::TestServer;
use serde_json::json;

#[sqlx::test]
async fn test_create_user_returns_201(pool: PgPool) {
    let state = AppState::new(pool);
    let app = create_router(state);
    let server = TestServer::new(app).unwrap();

    let response = server
        .post("/api/v1/users")
        .json(&json!({
            "email": "test@example.com",
            "name": "Test User",
            "password": "SecurePassword123!"
        }))
        .await;

    assert_eq!(response.status_code(), StatusCode::CREATED);
    let body: serde_json::Value = response.json();
    assert_eq!(body["email"], "test@example.com");
    assert!(body.get("password").is_none()); // Ne pas exposer le mot de passe
}
```

Le macro `#[sqlx::test]` crée automatiquement une base de données de test propre pour chaque test.

## Variables d'Environnement

```bash
DATABASE_URL=postgresql://user:password@localhost/mydb
REDIS_URL=redis://localhost:6379
JWT_SECRET=<minimum-32-chars>
HOST=0.0.0.0
PORT=8080
LOG_LEVEL=info   # debug, info, warn, error
```

## À NE PAS FAIRE

- `unwrap()` / `expect()` en dehors des tests — utiliser `?` et gérer les erreurs
- `unsafe {}` sans bloc de commentaire `// Safety: explication détaillée`
- `std::sync::Mutex` dans du code async — utiliser `tokio::sync::Mutex`
- Clone() dans les hot paths sans commentaire `// perf: justification`
- Requêtes SQL par interpolation de chaîne — utiliser les paramètres `$1`, `$2`
- `eprintln!` / `println!` — utiliser `tracing::error!` / `tracing::info!`
- Committer avec les fichiers `.sqlx/` non à jour — faire `cargo sqlx prepare` avant
- Nouvelles dépendances sans vérifier la compatibilité MSRV (Minimum Supported Rust Version)
- `Box<dyn Error>` dans les APIs publiques — utiliser des types d'erreurs concrets

## Contexte Actif

**Feature :** Rate limiting par utilisateur (Issue #45)
**Branche :** `feat/rate-limiting`
**En cours :** Middleware Axum + compteur Redis avec fenêtre glissante
```
