# Runbooks

Step-by-step procedures for the operational tasks that come up repeatedly. All commands assume you're in the repo root with `venv310` set up (see [[Local Dev Setup]]).

**Always back up `bank.db` before any destructive operation** — see § Back up and restore below. Every procedure in this page that modifies data assumes you've done that first.

## Back up and restore `bank.db`

A plain file copy while the app is running risks an inconsistent snapshot. Use SQLite's online backup API instead:

```python
import sqlite3
src = sqlite3.connect('bank.db')
dst = sqlite3.connect('backups/bank_<timestamp>.db')
with dst:
    src.backup(dst)
src.close(); dst.close()
```

To restore fully, stop Flask, replace `bank.db` with the backup, restart. To restore just **one bank's** data from a backup without touching anything else currently in `bank.db` — see the next section.

## Restore a bank from backup

Useful when you've trimmed the dataset down (see [[Datasets]]) and want to bring one bank back without restoring everything.

```python
import sqlite3
conn = sqlite3.connect('bank.db')
conn.execute("ATTACH DATABASE 'backups/<your_backup>.db' AS orig")

# banks with no full ledger (reference/onboarded portfolios) only need these tables —
# check which tables actually have rows for your bank_id in the backup first:
#   SELECT COUNT(*) FROM <table> WHERE bank_id='<ID>'   -- for each table with a bank_id column
conn.execute("INSERT INTO banks SELECT * FROM orig.banks WHERE bank_id='<ID>'")
for t in ['bank_loan_metrics', 'reg_capital_reports', 'reg_liquidity_reports', 'regulatory_compliance']:
    cols = [r[1] for r in conn.execute(f'PRAGMA table_info({t})').fetchall()]
    collist = ', '.join(cols)
    conn.execute(f"INSERT INTO {t} ({collist}) SELECT {collist} FROM orig.{t} WHERE bank_id='<ID>'")
conn.commit()
```

For a **full-ledger** bank (customers/accounts/loans/branches/transactions), add those tables to the loop too — check the backup for which tables actually have that bank's `bank_id` before writing the insert list.

Restart Flask afterward so any in-process caches pick up the change.

## Seed a fresh bank end-to-end

For a brand-new **real-world** bank with a full ledger, in this order:

```powershell
.\venv310\Scripts\python.exe operations\scripts\seed_global.py
.\venv310\Scripts\python.exe operations\scripts\seed_real_bank.py
.\venv310\Scripts\python.exe operations\scripts\seed_bank_balance_sheet.py
.\venv310\Scripts\python.exe operations\scripts\seed_bank_profit_loss.py
.\venv310\Scripts\python.exe operations\scripts\reconcile_ledger.py
.\venv310\Scripts\python.exe operations\scripts\run_regulatory_batch.py
```

For a **reference/onboarded** portfolio from an external dataset instead, see § Onboard a new reference dataset below.

## Onboard a new reference dataset

1. Get the source CSV/dataset and write a mapping file under `operations/scripts/onboarding_maps/` (follow the pattern of `BANK011_taiwan_credit_card.json` or `BANK012_german_credit.json`)
2. Write `operations/scripts/onboard_<name>.py` following the pattern of `onboard_taiwan.py`/`onboard_german.py` — it should populate `banks` (one row) and `bank_loan_metrics` for the new `bank_id`
3. Decide the exposure class — almost always `GENERIC` unless the dataset cleanly segments into the four standard Basel classes (see [[Datasets]])
4. Run the script, then verify: `SELECT COUNT(*) FROM bank_loan_metrics WHERE bank_id='<ID>'`
5. Train a model for it: § Retrain a model, below

## Retrain a model

```powershell
.\venv310\Scripts\python.exe ml_models\trainer.py
```

Or via `/admin.html` (password `1234`) → Model Status tab → **Train Now**: pick model type, bank filter, exposure class (`GENERIC` for a single-bank reference portfolio), whether to include compliance-flagged fields. See [[Model Registry and Training]] for what happens next (the promotion gate).

After a promotion, a Model Trust Ledger snapshot is written automatically — no extra step needed (see [[Model Governance]]).

## Run the drift monitor on demand

Don't wait for the daily 03:00 job — trigger it right after training a new model so its Trust Ledger isn't showing stale KPIs:

```
POST /governance/api/run-monitor
```

Or the "▶ Run Monitor Now" button on `/governance/`.

## Roll the reporting clock forward

1. Edit `simulation_clock.json` at the repo root — update `sim_date`/`sim_period` (new current) and `prior_date`/`prior_period` (new prior-year comparison)
2. Rerun the balance sheet and P&L seeders:
   ```powershell
   .\venv310\Scripts\python.exe operations\scripts\seed_bank_balance_sheet.py
   .\venv310\Scripts\python.exe operations\scripts\seed_bank_profit_loss.py
   ```
3. Rerun the regulatory batch: `POST /regulatory/api/run-batch`
4. **Restart Flask** — the clock is loaded once at import time, so nothing above takes effect until you do. (On Cloud Run, this means redeploying/restarting the container.)

## Clean up runtime artifacts

`data/` subfolders (`reports/`, `case_reports/`, `financial_reports/`, `runs/`, `training/`, `synthetic/`, `archive/`, `governance_reports/`) all self-recreate via `os.makedirs(..., exist_ok=True)` — safe to delete their contents if disk space or a clean research environment matters. `audit_log.json` (the **admin** audit log — distinct from the governance audit chain) can be cleared too; it's plain JSON, not hash-chained. Back up first if any of it might be worth keeping.
