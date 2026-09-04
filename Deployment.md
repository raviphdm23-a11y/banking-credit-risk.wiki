# Deployment

The app runs on **Cloud Run**, migrated from an earlier App Engine deployment (some now-unused App Engine artifacts — `app.yaml`, `deploy_to_gcp.ps1` — still exist in the repo's git history for reference).

## How it actually works

See [[Architecture]] § Deployment for the full request-flow picture. In short:

- `Dockerfile` builds a `python:3.10-slim` image, installs `requirements.txt` plus `google-cloud-storage`/`certifi` (not in `requirements.txt` itself — installed separately in the Dockerfile), and runs gunicorn
- `.env.production` sets `READONLY_FS=true`, pointing `bank.db` and `ml_models/` at `/tmp` and naming the GCS buckets (`GCS_DATA_BUCKET`, `GCS_MODELS_BUCKET`, `GCS_REPORTS_BUCKET`, `GCS_AUDIT_BUCKET`)
- `backend/cloud_storage.py` downloads `bank.db`/`ml_models/` from GCS to `/tmp` asynchronously at container startup, and uploads reports/audit logs back to GCS as they're generated
- Locally, none of this runs — `READONLY_FS` is simply never set

## Deploying

**Don't hand-roll `gcloud`/`docker` commands.** Use the `gcp-deploy` Claude Code skill (or the equivalent manual gcloud workflow if you're not using Claude Code) — it re-derives the current project/service state rather than assuming stale values, which matters because project IDs and bucket names can drift between sessions.

## Tearing down

Similarly, use the `gcp-teardown` skill rather than manually deleting Cloud Run services/buckets, for the same reason.

## What doesn't work on Cloud Run

- **Selenium smoke tests** (`testing/smoke_tests.py`) — no Chrome in the container. Always run these locally before deploying, not as a post-deploy check.
- Anything that assumes a writable repo-root filesystem — if you add a new file-writing feature, make sure it writes under `data/` (which `cloud_storage.py` already round-trips to GCS) rather than an arbitrary path.

## Related

[[Runbooks]] § Roll the reporting clock forward has a Cloud Run–specific note about restarting the container after updating `simulation_clock.json`, since the clock is loaded once at import time.
