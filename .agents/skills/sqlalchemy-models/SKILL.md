---
name: sqlalchemy-models
description: SQLAlchemy 2.0 rules for ORM models in app/adapters/databases/sqlalchemy/models/**. Use when creating or modifying ORM models, relationships, and mappings.
---

# SQLAlchemy 2.0 Models

- Declarative style with `Mapped[...]` and `mapped_column(...)`.
- Base class — `Base` from `adapters.databases.sqlalchemy.db` (`DeclarativeBase`).
- `__tablename__` — explicit, snake_case, plural.
- `__domain_model__` — reference to the domain model from `domain.models`.
- Primary key: `id: Mapped[int] = mapped_column(primary_key=True)`.
- Timestamps: `created_at`, `updated_at` with `server_default=func.now()`.
- Relationships — via `relationship(..., back_populates=...)`; both sides are required.
- Lazy loading — `lazy="raise"` to catch N+1 in async.
- Do NOT use `logger` inside models — this is a passive layer.

Reference model — `app/adapters/databases/sqlalchemy/models/users/user.py`. Open via `@file` for exact context.
