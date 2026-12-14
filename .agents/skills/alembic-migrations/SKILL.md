---
name: alembic-migrations
description: Rules for working with Alembic migrations. Use when creating, reviewing, or modifying migration files in app/adapters/sqlalchemy/alembic/versions/.
---

# Alembic Migrations

- Migration files live in `app/adapters/databases/sqlalchemy/alembic/versions/` and are committed together with the code.
- Example command: `poetry run alembic revision --autogenerate -m "add users table"`.
- Always review the generated file manually: autogenerate does not catch renames and some constraints.
- Do NOT edit already applied migrations — create new ones instead.
- `downgrade()` must be a working rollback, not `pass`.
- Define indexes and foreign keys explicitly; do NOT rely on autogenerate.
