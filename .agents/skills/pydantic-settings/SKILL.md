---
name: pydantic-settings
description: Rules for working with pydantic-settings in app/config/. Use when creating or modifying settings, BaseSettings groups, and environment variables.
---

# Pydantic Settings

- Each settings group is a separate `BaseSettings` subclass in its own file inside `app/config/`.
- All instances are collected and exported in `app/config/__init__.py`; `settings` is imported from there.
- Environment variable prefix — via `env_prefix` on the group class (`APP_CONFIG__`, `EMAIL_CONFIG__`, `STORAGE_CONFIG__`), not by hardcoding field names.
- Nested groups do not inherit from each other; they are imported only in `app/config/__init__.py`.
- No `os.getenv` / `os.environ` outside `app/config/`.
- Do NOT commit `.env`; commit only `.env.example`.
- Do NOT read `.env` anywhere except `app/config/`.
- Do NOT create a second `Settings()` instance.
- Do NOT log the entire `settings` object — it contains secrets.
- Do NOT use `Field(..., alias="...")` for environment variables — use `env_prefix` only.

Example directory structure and reference settings file — `app/config/settings.py`. Open via `@file` if you need an exact example.
