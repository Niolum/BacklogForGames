---
name: tests
description: Rules for writing tests in app/tests/**. Use when creating or modifying tests, fixtures, and test scenarios.
---

# Tests

- `pytest` + `pytest-asyncio` + `pytest-cov` (`asyncio_mode = "auto"`).
- HTTP tests — via `httpx.AsyncClient(app=app, base_url="http://test")`.
- `client` fixture for HTTP requests.
- Tests run against in-memory repositories; no real databases.
- Each test is independent: its own transaction, no shared data.
- No `time.sleep` — use `await asyncio.sleep` or `time-machine`.
- Test names: `test_<what>_<condition>_<expected>`.
- Logs in tests — via `caplog`, not via the `app.log` file.
- Do NOT patch `settings` directly — use `monkeypatch.setenv` + a new `Settings()` in the fixture.
- No need to test third-party library code.

Reference test — `app/tests/units/test_user_profile_counts.py` (or an equivalent file in your project). Open via `@file` when needed.
