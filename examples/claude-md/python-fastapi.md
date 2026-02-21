# Exemple CLAUDE.md — Python / FastAPI

> Copiez ce contenu dans `[racine-de-votre-projet]/CLAUDE.md` et adaptez-le.

---

```markdown
# [Nom du Projet] — API Python

API REST FastAPI. Microservice de gestion [description courte].
Déployé sur AWS Lambda via Mangum + API Gateway.

## Stack

- **Python 3.12** — features modernes (type hints X|Y, match/case, etc.)
- **FastAPI 0.111** — framework web async
- **Pydantic v2** — validation et sérialisation (PAS v1)
- **SQLAlchemy 2.0** — ORM async avec `asyncpg`
- **Alembic** — migrations de base de données
- **PostgreSQL 15** via `asyncpg` (driver async)
- **Redis 7** via `redis-py[asyncio]` — cache et queues
- **Celery 5** — tâches asynchrones (workers séparés)
- **Pytest 8** + `pytest-asyncio` — tests
- **Ruff** — linter + formateur (remplace black + isort + flake8)
- **Mypy** — type checking strict
- **Mangum** — adapter AWS Lambda

## Commandes

```bash
# Développement
make dev                    # uvicorn --reload sur :8000
make dev-worker             # démarrer le worker Celery

# Tests
make test                   # pytest avec couverture
make test-unit              # uniquement tests unitaires
make test-integration       # uniquement tests d'intégration (nécessite DB)
make test-watch             # pytest-watch en mode continu

# Qualité
make lint                   # ruff check + mypy
make lint-fix               # ruff check --fix + ruff format
make typecheck              # mypy seul

# Base de données
make migrate                # alembic upgrade head
make rollback               # alembic downgrade -1
make migration name="description"  # créer une nouvelle migration
make db-seed                # seeder les données de dev
make db-reset               # drop + create + migrate + seed (DEV UNIQUEMENT)

# Infrastructure
make docker-build           # build l'image Docker
make docker-run             # run le conteneur localement
make deploy-staging         # déployer en staging via SAM
```

## Structure du Projet

```
src/
  main.py                   # Point d'entrée FastAPI, wiring des routers
  core/
    config.py               # Settings via pydantic-settings (UNIQUE source de config)
    security.py             # Utilitaires auth (JWT, hashing)
    database.py             # Engine SQLAlchemy, session factory
    redis.py                # Client Redis
    exceptions.py           # Exceptions HTTP personnalisées
    logging.py              # Configuration du logger structuré
  api/
    v1/
      routers/              # Un fichier par ressource
        users.py
        auth.py
        products.py
      deps.py               # Dépendances FastAPI communes (Depends())
  schemas/                  # Schémas Pydantic (request/response)
    user.py
    auth.py
    product.py
  models/                   # Modèles SQLAlchemy ORM
    user.py
    product.py
    base.py                 # Base déclarative commune
  repositories/             # Couche d'accès aux données
    base.py                 # BaseRepository avec CRUD générique
    user_repository.py
    product_repository.py
  services/                 # Logique métier
    user_service.py
    auth_service.py
    product_service.py
  tasks/                    # Tâches Celery
    email_tasks.py
    analytics_tasks.py
  migrations/               # Fichiers Alembic
    versions/
    env.py
tests/
  unit/
    services/               # Tests des services (DB mockée)
    utils/
  integration/
    api/                    # Tests des endpoints (DB réelle)
    repositories/           # Tests des repositories
  conftest.py               # Fixtures partagées (DB, client test, mocks)
```

## Architecture — Règles Strictes

### Responsabilités des couches

```
Request → Router → Service → Repository → DB
                ↕
             Schemas
          (validation)
```

| Couche | Responsabilité | Interdit |
|--------|---------------|---------|
| Router | HTTP : validation, routing, réponse | Logique métier, accès DB direct |
| Service | Logique métier | Accès DB direct, HTTP knowledge |
| Repository | Requêtes DB | Logique métier, HTTP knowledge |
| Schema | Validation I/O | Logique métier |

### Exemple de router correct

```python
# src/api/v1/routers/users.py
from fastapi import APIRouter, Depends, HTTPException, status
from src.schemas.user import UserCreate, UserResponse, UserUpdate
from src.services.user_service import UserService
from src.api.v1.deps import get_current_user, get_user_service

router = APIRouter(prefix="/users", tags=["users"])

@router.post("/", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(
    user_in: UserCreate,
    service: UserService = Depends(get_user_service),
) -> UserResponse:
    """Crée un nouvel utilisateur."""
    try:
        user = await service.create_user(user_in)
        return UserResponse.model_validate(user)
    except UserAlreadyExistsError as e:
        raise HTTPException(status_code=status.HTTP_409_CONFLICT, detail=str(e))
```

### Exemple de service correct

```python
# src/services/user_service.py
from src.repositories.user_repository import UserRepository
from src.schemas.user import UserCreate
from src.models.user import User
from src.core.security import hash_password

class UserService:
    def __init__(self, repository: UserRepository) -> None:
        self._repo = repository  # Injection de dépendances

    async def create_user(self, data: UserCreate) -> User:
        existing = await self._repo.find_by_email(data.email)
        if existing:
            raise UserAlreadyExistsError(f"Email {data.email} déjà utilisé")

        hashed_pw = hash_password(data.password)
        return await self._repo.create(
            email=data.email,
            hashed_password=hashed_pw,
            full_name=data.full_name,
        )
```

## Conventions Python

### Type Hints — Obligatoires Partout

```python
# ✅ Bon — Python 3.12+ style
async def get_user(user_id: int, db: AsyncSession) -> User | None:
    ...

def parse_config(data: dict[str, str | int]) -> Config:
    ...

# ❌ Mauvais — pas de type hints
def get_user(user_id, db):
    ...
```

### Gestion des Erreurs

```python
# ✅ Bon — exceptions de domaine dans les services
class UserAlreadyExistsError(Exception):
    """L'utilisateur existe déjà."""
    pass

# Les HTTPException ne sont levées QUE dans les routers
# Les services lèvent des exceptions de domaine

# ✅ Bon — wrapped avec contexte
async def find_user(user_id: int) -> User:
    try:
        return await self._repo.get(user_id)
    except DatabaseError as e:
        raise UserServiceError(f"Erreur DB pour user {user_id}") from e
```

### Configuration

```python
# ✅ Bon — pydantic-settings, une seule source de vérité
# src/core/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    redis_url: str
    secret_key: str
    debug: bool = False
    allowed_origins: list[str] = ["http://localhost:3000"]

    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")

settings = Settings()

# ❌ Mauvais — os.environ partout
import os
DB_URL = os.environ.get("DATABASE_URL")
```

### Async — Partout

```python
# ✅ Bon — tout async
async def get_users(session: AsyncSession) -> list[User]:
    result = await session.execute(select(User))
    return list(result.scalars().all())

# ❌ Mauvais — sync dans du code async
def get_users(session: Session) -> list[User]:  # Session sync dans app async = blocage
    return session.query(User).all()
```

### Logging

```python
# ✅ Bon — logger structuré
import structlog
logger = structlog.get_logger(__name__)

async def create_user(data: UserCreate) -> User:
    logger.info("Creating user", email=data.email)
    user = await self._repo.create(...)
    logger.info("User created", user_id=user.id, email=user.email)
    return user

# ❌ Mauvais
print(f"Creating user {data.email}")
```

## Tests

### Organisation

```python
# tests/unit/services/test_user_service.py
import pytest
from unittest.mock import AsyncMock, patch
from src.services.user_service import UserService, UserAlreadyExistsError
from src.schemas.user import UserCreate

@pytest.fixture
def mock_repo():
    repo = AsyncMock()
    repo.find_by_email.return_value = None  # Pas d'utilisateur existant par défaut
    return repo

@pytest.fixture
def user_service(mock_repo):
    return UserService(repository=mock_repo)

class TestCreateUser:
    async def test_creates_user_successfully(self, user_service, mock_repo):
        data = UserCreate(email="alice@example.com", password="Secure123!")
        mock_repo.create.return_value = User(id=1, email="alice@example.com")

        user = await user_service.create_user(data)

        assert user.id == 1
        mock_repo.create.assert_called_once()

    async def test_raises_if_email_exists(self, user_service, mock_repo):
        mock_repo.find_by_email.return_value = User(id=1, email="alice@example.com")
        data = UserCreate(email="alice@example.com", password="Secure123!")

        with pytest.raises(UserAlreadyExistsError):
            await user_service.create_user(data)
```

### Fixtures d'intégration (conftest.py)

```python
# tests/conftest.py
import pytest
import pytest_asyncio
from httpx import AsyncClient, ASGITransport
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from src.main import app
from src.core.database import Base

TEST_DB_URL = "postgresql+asyncpg://test:test@localhost/test_db"

@pytest_asyncio.fixture
async def db_session():
    engine = create_async_engine(TEST_DB_URL)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    async with AsyncSession(engine) as session:
        yield session
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)

@pytest_asyncio.fixture
async def client():
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
        yield c
```

## Variables d'Environnement

Voir `.env.example` pour la liste complète.

Variables requises :
- `DATABASE_URL` — `postgresql+asyncpg://user:pass@host/db`
- `REDIS_URL` — `redis://localhost:6379/0`
- `SECRET_KEY` — minimum 32 caractères aléatoires
- `ALLOWED_ORIGINS` — JSON array (ex: `["http://localhost:3000"]`)

## À NE PAS FAIRE

- `os.environ` direct — utiliser `src.core.config.settings`
- `requests` — utiliser `httpx` (async)
- Logique dans les routers — passer par les services
- Requêtes SQL dans les services — passer par les repositories
- `Session` synchrone — `AsyncSession` uniquement
- `import *`
- Variables globales mutables
- `.unwrap()` ou `.get()` sans valeur par défaut sur des dicts potentiellement vides
- Tâches longues dans les requêtes — passer par Celery
- `print()` — utiliser `structlog`

## Contexte Actif

**Sprint :** 8
**Feature :** Système de notifications email (Issue #89)
**Branche :** `feat/email-notifications`

**En cours :**
- [x] Modèle `EmailNotification` + migration
- [x] `NotificationRepository`
- [ ] `NotificationService` (en cours)
- [ ] Tâche Celery `send_email_task`
- [ ] Tests
```
