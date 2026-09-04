# Data Model

## The group hierarchy

```
Group
 └── Region
      └── Country
           └── Bank
                ├── Branches
                ├── Customers
                │    └── Accounts, Loans
                └── Transactions
```

Every bank is grounded in a real ledger where the invariants actually hold:

- `banks.advances_net == SUM(loans.outstanding)` for that bank
- `banks.deposits == SUM(accounts.balance)` for that bank
- CAR, LCR, GNPA, and P&L all roll up from the per-loan/per-account ledger — nothing is a hardcoded summary number

Foreign banks are denominated in the group's reporting currency (₹) throughout.

## Core tables in `bank.db`

| Table | Purpose |
|---|---|
| `banks` | Master row per bank — id, name, country, code, status |
| `bank_balance_sheet`, `bank_profit_loss` | RBI Schedule III statements, self-seeded, fiscal-clock anchored (see below) |
| `branches` | Physical branches per bank |
| `customers`, `customer_kyc` | Customer master + KYC status |
| `accounts`, `loans` | The actual ledger |
| `transactions` | Transaction history |
| `credit_risk_metrics`, `bank_loan_metrics` | Per-loan risk features and the ML training feature store (see [[Datasets]]) |
| `regulatory_bodies`, `regulatory_requirements`, `regulatory_compliance` | Regulatory framework metadata |
| `reg_capital_reports`, `reg_liquidity_reports`, `reg_client_exposures` | Output of the daily regulatory batch |
| `rm_cases`, `rm_case_events`, `rm_outcomes` | Relationship Management case queue + hash-chained provenance + outcome tracking |
| `collateral_register` | Collateral held against loans |
| `fact_credit_risk` | Assembled credit-risk fact table |
| `countries`, `country_macro` | Global reference data (ISO-3, Basel minimums, GDP/CPI/policy rate/FX) |
| `gov_audit_events`, `gov_alerts`, `gov_kpi_snapshots`, `gov_wiki_entries`, `gov_wiki_versions`, `gov_validation_signoffs`, `gov_baseline_distributions` | Model Governance tables — see [[Model Governance]] |
| `model_registry` | Every promoted training run, across all exposure-class/bank slots |
| `prediction_store` | Persisted PD predictions |

All of these self-create on first use — there's no separate migration step. Standalone scripts under `operations/scripts/` seed and maintain them (see [[Runbooks]]).

## The reporting clock

Balance sheet, P&L, and regulatory reports are anchored to the most recently closed fiscal year — not "today." `simulation_clock.json` at the repo root holds:

```json
{ "sim_date": "...", "sim_period": "...", "prior_date": "...", "prior_period": "..." }
```

`sim_date`/`sim_period` is the current reporting period; `prior_date`/`prior_period` is the prior-year comparison column shown alongside it. This clock is loaded **once**, at Flask import time — rolling it forward requires editing the JSON file, rerunning the balance sheet/P&L seeders and the regulatory batch, and restarting Flask (see [[Runbooks]]).

## Why SQLite and not Postgres/MySQL

See [[Architecture]] — short version: single-process app, trivially backupable as one file, self-initializing schema, no separate DB server to run in local dev or in the Cloud Run container.
