---
name: services
description: Rules for business logic in domain/services. Use when creating or modifying services in app/domain/services/**/service.py.
---

# Services

- **Service** — business logic; works with repositories, raises domain exceptions.
- `commit` — at the service level (`await session.commit()`); the repository only calls `flush()`.
- Logging — via `logger` from `app.domain.logger`.
- Domain exceptions are imported from `domain.exceptions`; do NOT create `HTTPException` in services.

Reference service — `app/domain/services/users/service.py`. Open via `@file`.
