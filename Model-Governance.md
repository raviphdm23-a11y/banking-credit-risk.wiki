# Model Governance

`/governance/` — SR 11-7 / Basel / EU AI Act controls wrapped around the ML pipeline. See [[Glossary]] first if these frameworks are unfamiliar.

## The two pages

1. **Model Risk Dashboard** (`/governance/`) — the operational view: inventory, open alerts, KPI grid, per-model drill-in (wiki, six-pillar validation, KPI history, regulatory mapping), audit chain status
2. **Model Trust Ledger** (`/governance/story`) — a narrative page that translates the dashboard into "here's what's expected, here's what's actually true, here's exactly what to do about the gap" for each requirement. Built specifically because the dashboard's raw badges/KPIs weren't self-explanatory to someone who isn't already fluent in model-risk jargon.

The dashboard's Model Inventory table and each model's drill-in panel both link directly to that model's own Trust Ledger (📒). You can also reach any model's ledger directly at `/governance/story?slot=<slot_key>`, e.g. `/governance/story?slot=GENERIC::BANK011`.

## What the Trust Ledger actually shows

For the live model in a given slot:

- A **regulatory scorecard** (e.g. "5/7 satisfied") — computed live by `backend/governance_store.regulatory_mapping()`, never hand-asserted
- Seven requirements, each mapped to SR 11-7 / Basel / EU AI Act, with plain evidence text and — for anything not satisfied — the exact next step to close it
- The **six-pillar independent validation** checklist (Conceptual Soundness, Data Quality, Process Verification, Outcomes Analysis, Ongoing Monitoring, Governance Framework — see [[Glossary]])
- **Drift monitor KPIs** explained in plain terms (population shift, accuracy stability, fairness gap, prediction volume)
- **Run details**: which bank/dataset it was trained on, row counts, default rate, and both trained-at and promoted-at timestamps — rendered in IST
- The **audit trail**, shown as a literal hash chain
- A **"Save as PDF"** button (native browser print, no extra dependency)

## Per-run snapshot history

Every time a model is promoted — through the normal gate or via `force_promote()` — `backend/governance_store.snapshot_story()` freezes everything above to `data/governance_reports/<run_id>/story.json`. The Trust Ledger's **"Past reports"** list reads this index (`GET /governance/api/reports`) so you can compare how a slot's compliance picture looked after any specific training run, not just right now. This is wired into `ml_models/trainer.py` at both promotion call sites — it's automatic, not something you trigger manually.

## The hash-chained audit trail

`gov_audit_events` is a **single global chain** (unlike [[Relationship Management]]'s per-case chains) covering the entire model lifecycle: training runs, promotions, blocks, force-promotes, alerts, sign-offs, wiki edits, monitor runs. Each event's hash depends on the previous event's hash — editing or deleting a past event breaks verification from that point forward. `GET /governance/api/audit/verify` re-walks the whole chain and reports whether it's intact.

**If you ever need to purge stale audit history** (e.g. after removing banks that no longer exist), be aware this *will* break the chain — you then need to manually renumber the remaining events and recompute their hashes from `GENESIS` forward to make it verify again. There's no built-in "reset" button for this; it's a deliberate one-off maintenance operation, not a supported workflow.

## Drift monitoring

`backend/drift_monitor.py` checks three things against thresholds in `hyperparameters.json["governance"]`:

| KPI | Alert threshold | What it means |
|---|---|---|
| PSI (population/feature) | > 0.25 | The population being scored has shifted materially from training time |
| AUC stability | drop > 5% | The model isn't as accurate as it used to be |
| Fairness gap | > 0.05 | Predicted outcomes differ too much across a protected group |

Runs automatically daily at 03:00 (APScheduler) or on demand: `POST /governance/api/run-monitor`. A model promoted before a monitor run will show "no data" or stale KPIs until the monitor runs at least once against it — this is expected, not broken.

## The promotion gate

Covered in detail in [[Model Registry and Training]] — the short version: a challenger model only goes live if it doesn't regress the champion's AUC beyond tolerance. A blocked promotion can only go live via `force_promote()`, which requires an actor, a rationale (≥20 characters), and lands on the audit chain as `FORCE_PROMOTE` — so a deliberately-overridden regression is always traceable to who did it and why.

## Routes

| Route | Purpose |
|---|---|
| `GET /governance/api/summary` | Dashboard payload — inventory, KPIs, alerts, audit chain |
| `GET /governance/api/models` | Bare model list |
| `GET /governance/api/models/<slot>/kpis` | KPI history for one slot |
| `GET /governance/api/models/<slot>/regulatory` | The seven-requirement regulatory mapping |
| `GET`/`POST /governance/api/models/<slot>/validation` | Six-pillar checklist / sign off a pillar |
| `GET`/`POST /governance/api/models/<slot>/wiki` | Per-model governance wiki |
| `GET /governance/api/models/<slot>/wiki/versions/<n>` | A specific wiki version |
| `GET /governance/api/models/<slot>/dataset` | Bank/dataset run details for the Trust Ledger |
| `GET /governance/api/reports` / `reports/<run_id>` | Past-report index / one snapshot |
| `GET /governance/api/alerts` / `POST alerts/<id>/ack` | Threshold-breach alerts and acknowledgement (≥20-char action taken, also audited) |
| `GET /governance/api/audit` / `audit/verify` | Raw audit events / chain integrity check |
| `POST /governance/api/run-monitor` | Trigger drift monitor on demand |
| `POST /governance/api/force-promote` | Admin-authed override of a blocked promotion |
