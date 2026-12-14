---
name: repositories
description: Rules for repositories (SQLAlchemy and in-memory) and their interfaces. Use when working with app/adapters/**/repositories/** and app/domain/interfaces/repositories/**.
---

# Repositories

- **Repository** — data access only (read, store, write, update). No business logic, no `HTTPException`.
- Interfaces — in `app/domain/interfaces/repositories/**/*.py`.
- In-memory implementations — in `app/adapters/databases/im_memory/repositories/**/*.py`.
- SQLAlchemy implementations — in `app/adapters/databases/sqlalchemy/repositories/**/*.py`.
- Transactions are invoked in use cases (`app/domain/use_cases/**/*.py`) via `UnitOfWork` injection.
- SQLAlchemy Core/ORM only — no raw SQL strings (except service calls like `nextval`, when justified).
- Queries — `select()` + `await session.execute(...)`, result via `.scalars().all()` / `.scalar_one_or_none()`.
- `commit` — at the service level (`await session.commit()`); the repository only calls `flush()`.

Reference implementations: `app/adapters/databases/sqlalchemy/repositories/users/user.py` and `app/adapters/databases/im_memory/repositories/users/user.py`. Transaction usage — `app/domain/use_cases/users.py`. Open via `@file`.
