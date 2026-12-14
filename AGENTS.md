# AGENTS.md

## Project Stack
Source of truth for dependencies and versions — `pyproject.toml` (Poetry).
Read it before generating code; do NOT hardcode versions in code.

Python 3.13 · FastAPI (async) · Pydantic v2 · SQLAlchemy 2.1 (async) · PostgreSQL (asyncpg) · Alembic · pytest.

## Logging
The logger is already configured. Do NOT create a new one, do NOT call
`logging.basicConfig()`, do NOT add handlers.

- Import: `from domain.logger import logger` — use THIS instance only
- Use `%`-placeholders (lazy formatting), not f-strings
- No `print()`
- Levels: debug/info/warning/error/exception (the last one — only inside `except`)

## Settings
All settings go through `pydantic-settings` in `app/config/`; the `settings`
instance is imported from `app.config`.
No `os.getenv()` / `os.environ[...]` in business code. Secrets — via `.env` only
(do NOT commit).
Structure details → skill `pydantic-settings`.

## Async
All I/O must be async (`async def` + `await`). Sync DB and HTTP calls are forbidden.
SQLAlchemy — 2.0 style only: `select()`, `Mapped[...]`, no `session.query()`.
Pydantic — v2 API only: `model_config`, `model_validate`, `model_dump`;
no `class Config`, no `.dict()`.

## Quality & Checks
Linter, formatter, type-checker: ruff + mypy (config lives in `pyproject.toml`,
do NOT duplicate).
A task is NOT done until all of these pass:
```
poetry run ruff check .
poetry run ruff format --check .
poetry run mypy app
poetry run pytest -q
```

## Skills (load when working with the matching files)
- `fastapi-endpoints` — routers in `app/entrypoints/fastapi/routers/**`
- `pydantic-schemas` — schemas in `app/entrypoints/*/schemas/**`, domain models in `app/domain/models/**`, service types in `app/domain/services/*/types.py`
- `pydantic-settings` — settings in `app/config/**`
- `sqlalchemy-models` — ORM models in `app/adapters/databases/sqlalchemy/models/**`
- `repositories` — repositories in `app/adapters/**/repositories/**` and interfaces in `app/domain/interfaces/repositories/**`
- `services` — business logic in `app/domain/services/**/service.py`
- `alembic-migrations` — migrations in `app/adapters/sqlalchemy/alembic/versions/**`
- `tests` — tests in `app/tests/**`
