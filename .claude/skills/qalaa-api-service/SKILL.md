---
name: qalaa-api-service
description: Rules for Qalaa's backend (services/api) - FastAPI routes, SQLAlchemy models, Alembic migrations, Celery workers, the parser sandbox, auth and rate limiting. Load when adding or changing an API route, model, migration, background task or setting.
---

# Qalaa API service

## Shape
- `app/main.py`: app factory, `/api/v1` prefix, security headers. Register new routers here.
- `app/api/`: one router per feature. `deps.py` holds shared dependencies.
- `app/core/`: `config.py` (settings, `SENTINEL_` env prefix), `db.py`, `errors.py`,
  `security.py`, `crypto.py`, `rate_limit.py`, `cache.py`, `private_paths.py`.
- `app/analyzers/`: detectors. `verdict.py` decides the four verdicts.
- `app/intel/`: threat feeds, lookups, hash prefixes, STIX.
- `app/workers/`: Celery (`celery_app.py`, `tasks.py`).
- `app/sandbox/`: parsers for untrusted input run in a jailed child process.
- `app/models/`, `alembic/versions/`: data model and migrations.

## Must
- Verdicts are only: known threat, suspicious, no known threat detected,
  inconclusive. A check that could not run makes the result inconclusive,
  never clean. Nothing is "safe".
- Server-side fetches go through `analyzers/safe_fetch.py` (SSRF protection).
- Privacy lookup routes take no account token, store nothing, and are listed in
  `core/private_paths.py` so they stay out of access logs.
- Parse untrusted files in the sandbox, not in the API process.
- Scan workers use the restricted database role
  (`infrastructure/database/worker-role.sql`); check grants when adding tables.
- Migrations are hand-written, numbered after the latest one, and follow the
  naming convention in `app/models/base.py`.
- Put a new setting in `core/config.py` and document it in `.env.example`.

## Checks
```sh
cd services/api
ruff check . && ruff format --check . && mypy app && pytest
alembic upgrade head && alembic check   # needs PostgreSQL
pip-audit --skip-editable
```
