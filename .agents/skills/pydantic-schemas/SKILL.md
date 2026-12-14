---
name: pydantic-schemas
description: Pydantic v2 rules for request/response schemas, domain models, and service types. Use when working with app/entrypoints/*/schemas/**, app/domain/models/**, and app/domain/services/*/types.py.
---

# Pydantic v2 Schemas

- Inherit from `BaseModel`; configuration — `model_config = ConfigDict(...)`.
- `orm_mode` is gone — use `from_attributes=True`.
- Separate by purpose: `UserCreate`, `UserUpdate`, `UserRead` (or `UserBaseData` + subclasses).
- Partial updates — `model_dump(exclude_unset=True)`.
- Validators — only `@field_validator` / `@model_validator` (v2 API).
- Serialization — `model_dump()` / `model_dump_json()`, not `.dict()` / `.json()`.
- Conversion from ORM — via `Model.model_validate(obj)`, not manually.
- `Any` is forbidden in schemas.
- Domain models live in `app/domain.models`.

Reference examples: `app/domain/models/user.py` (domain model) and `app/entrypoints/fastapi/schemas/request/user.py` (request schema). Open them via `@file` for context.
