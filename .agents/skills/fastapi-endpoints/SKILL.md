---
name: fastapi-endpoints
description: Rules for writing FastAPI routers in app/entrypoints/fastapi/routers. Use when creating, modifying, or reviewing endpoints, dependencies, and router registration.
---

# FastAPI Endpoints

- Routers are collected in `app/entrypoints/fastapi/routers/__init__.py` and registered in `app/entrypoints/fastapi/main.py` under the `/api/v1` prefix.
- Dependencies — via `Depends(...)` or `Annotated[...]` (e.g. `CurrentUser = Annotated[User, Depends(get_current_user)]`).
- No business logic in endpoints: only request data conversion, use case invocation, and response conversion.
- `response_model` is required on every endpoint.
- Errors — `HTTPException(status_code=..., detail=...)`, not `return {"error": ...}`.
- There is a centralized error handler in `app/entrypoints/fastapi/exception_handlers.py`.
- All endpoints are `async def`.
- Tags and `summary` are set on `APIRouter`.
- Logging — via `logger` from `app.domain.logger`, not `print`.

Reference router for structure example — `app/entrypoints/fastapi/routers/user.py`. Do NOT copy code from it into your answer unless necessary; prefer opening the file via `@file` if you need exact context.
