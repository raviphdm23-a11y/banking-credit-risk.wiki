# Architecture

## Stack

| Layer | Technology |
|---|---|
| Web server | Flask 3.x + gunicorn — a single monolithic `app.py` (no blueprints) |
| ML | XGBoost / RandomForest / etc. — one model per exposure-class × bank combination (see [[Model Registry and Training]]) |
| Scheduler | APScheduler (`BackgroundScheduler`), in-process |
| Database | SQLite (`bank.db`), raw `sqlite3` — no ORM |
| Frontend | Vanilla HTML/CSS/JS, no build step, no framework |
| Deployment | Docker + gunicorn → Cloud Run, with GCS for persistence |
| Python | 3.10 |

There is deliberately no SQLAlchemy, no bundler, no frontend framework. Every page in `public/` is a static HTML file that calls its department's JSON API via `fetch()`.

## Why raw SQLite instead of a "real" database

This is a single-process demo/research platform, not a multi-writer production system. SQLite avoids running a separate DB server, keeps `bank.db` trivially copyable for backup/restore (see [[Runbooks]]), and every department's tables self-create on first use — there's no migration step to run before a fresh clone works.

## Request flow

```
Browser
  │
  ▼
public/<dept>/index.html  (static HTML/JS, no server-side rendering)
  │  fetch()
  ▼
/<dept>/api/...  (Flask route in app.py)
  │
  ▼
backend/<module>.py  (pure business logic — calculations, policy, regulatory formulas)
  │
  ▼
bank.db  (raw sqlite3, one connection per request)
```

Nothing is server-side rendered. `app.py` either serves a static file (`send_from_directory`) or returns JSON. All page logic — rendering, tab-switching, form validation — lives in inline `<script>` blocks or `.js` files under `public/`.

## Deployment: Cloud Run + GCS

Cloud Run's filesystem is **read-only and ephemeral** between container restarts. This app was built for that constraint from day one:

- `app.py` detects a read-only filesystem at startup (`READONLY_FS=true` env var) and, if set, spins up `backend/cloud_storage.CloudStorageManager`
- On startup, it asynchronously downloads `bank.db` and the `ml_models/` directory from GCS into `/tmp`
- Reports and audit logs generated at runtime get uploaded back to GCS so they survive the next container restart
- **Locally**, `READONLY_FS` is never set — the app reads/writes `bank.db` and `ml_models/` directly from the repo root, and all the GCS code paths are simply skipped

This means the exact same `app.py` runs identically in both environments; the only difference is which env vars are present. See [[Deployment]] for the full picture, and `.env.production` in the repo for the actual variable names (`GCS_DATA_BUCKET`, `GCS_MODELS_BUCKET`, `GCS_REPORTS_BUCKET`, `GCS_AUDIT_BUCKET`).

## Scheduler

APScheduler starts only in the main Werkzeug process (guarded by `WERKZEUG_RUN_MAIN` to avoid double-starting under the debug reloader). Three jobs run automatically:

| Job | Schedule | What it does |
|---|---|---|
| `pd_training` | configurable | Retrains PD models |
| `regulatory_batch` | daily 01:00 | Recomputes `reg_*` tables from the live ledger |
| drift monitor | daily 03:00 | PSI/AUC/fairness checks — see [[Model Governance]] |

## Why one monolithic `app.py`

Eight departments, dozens of routes, no blueprints. This was a deliberate simplicity trade-off for a project built and iterated on rapidly by a small team (effectively one person + an AI pair-programmer) — Flask blueprints add indirection that only pays off once multiple people are working in parallel across department boundaries. If that changes, splitting `app.py` into blueprints per department (`operations_bp`, `governance_bp`, etc.) is a mechanical refactor, not a redesign — see [[Decisions]].
