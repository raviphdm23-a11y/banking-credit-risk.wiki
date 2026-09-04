# Banking Operations

`/operations/` — the operational view over `bank.db`: banks, customers, loans, transactions, per-bank dashboards.

## Pages

| Page | Purpose |
|---|---|
| `/operations/` | Single-bank operational dashboard |
| `/operations/multibank` | Cross-bank comparison view |
| `/operations/db-admin` | Live schema browser for `bank.db` (`templates/ops_admin.html`) — useful for a quick "what tables/columns actually exist" check without opening a SQLite client |

## Key routes

| Route | Purpose |
|---|---|
| `GET /operations/api/banks` | List all banks |
| `GET /operations/api/banks/<bank_id>` | One bank's summary |
| `GET /operations/api/banks/<bank_id>/customers` | That bank's customers |
| `GET /operations/api/banks/<bank_id>/dashboard` | Dashboard payload for one bank |
| `GET /operations/api/customers` / `customers/<cid>` / `customers/<cid>/detail` | Customer lookups |
| `GET /operations/api/system-dashboard` | Cross-bank system-wide dashboard |
| `GET /operations/api/bulk-summary`, `transactions-summary` | Aggregate views |
| `GET /operations/api/loans/<loan_id>/classify`, `resolve`, `resolution-history` | NPA workout/resolution workflow (`backend/npa_resolution.py`) |
| `POST /operations/api/npa-batch` | Batch NPA classification |
| `GET /operations/api/ml-training-viz` | Training-data visualization payload |

Full list: [[API Reference]].

## Important caveat for reference/onboarded banks

For a bank like Taiwan or Germany (see [[Datasets]]), most of these endpoints will legitimately return empty or zero: no branches, no customers, no transactions. That's correct — those banks only ever populated `bank_loan_metrics`, not the operational ledger. Don't debug this as a bug; check [[Datasets]] first.

## Underlying tables

`banks`, `branches`, `customers`, `accounts`, `loans`, `transactions`, `credit_risk_metrics`, `bank_loan_metrics` — see [[Data Model]] for the full schema.
