# Datasets

## What's in the environment right now

| Bank ID | Name | Country | Rows in `bank_loan_metrics` | Live model |
|---|---|---|---|---|
| BANK011 | Taiwan Composite Bank | Taiwan (TWN) | 30,000 | `GENERIC` (random_forest) |
| BANK012 | German Composite Bank | Germany (DEU) | 1,000 | `GENERIC` (xgboost) |

This is a deliberately trimmed research environment (see [[Decisions]] for why), not the platform's full designed scope. The full design supports 16 banks across two categories:

## Two kinds of bank in this platform

**Real-world banks** — grounded in actual FY2025 annual reports, with a *full ledger*: customers, accounts, loans, branches, transactions, the works. Originally: HDFC Bank, ICICI Bank, Bank of Baroda, Punjab National Bank (India); JPMorgan Chase, Barclays, DBS, Emirates NBD, Commonwealth Bank of Australia (international).

**Reference/onboarded portfolios** — public credit-risk datasets loaded via a bank-specific `operations/scripts/onboard_*.py` script, each paired with a mapping file under `operations/scripts/onboarding_maps/`. These banks have **no full ledger** — no customers, loans, or transactions tables populated — only `bank_loan_metrics` (the ML training feature store) plus whatever regulatory report rows the seeders happened to generate. **Taiwan and Germany, currently in the environment, are both this type.**

| Bank ID | Portfolio | Source |
|---|---|---|
| BANK010 | Banco Bradesco (Brazil) | `onboard_banco_bradesco.py` |
| **BANK011** | **Taiwan Composite Bank** | `onboard_taiwan.py` — the UCI "Default of Credit Card Clients" dataset (30,000 rows: credit limit, 6 months of repayment status/bill/payment amounts, demographics) |
| **BANK012** | **German Composite Bank** | `onboard_german.py` — the UCI German Credit dataset (1,000 rows) |
| BANK013 | US HELOC Reference Bank | `onboard_heloc.py` |
| BANK014 | US Personal Loan Reference Bank | `onboard_hmeq.py` |
| BANK015 | US Home Equity Reference Bank | (HMEQ-derived) |
| BANK016 | UK Consumer Credit Reference Bank | `onboard_th02.py` |

This distinction matters when you're reading the app: don't be surprised that Taiwan/Germany show `customer_count: 0` and `branch_count: 0` on the Banking Operations dashboard — that's correct, not a bug. They were never meant to have a ledger; they exist purely to give the ML pipeline (and, downstream, Model Governance) a real dataset with genuine default outcomes to train and monitor against.

## Why `GENERIC` exposure class

The four standard Basel exposure classes (`CORPORATE`, `SME`, `RETAIL_MORTGAGES`, `RETAIL_OTHER`) assume a segmentable, real-world commercial loan book. Public reference datasets like Taiwan's credit-card-default set don't map cleanly onto that segmentation — so onboarded reference portfolios get a single bank-wide `GENERIC` model instead of four segmented ones. `backend/model_registry.py` resolves `GENERIC::<bank_id>` as the fallback whenever a bank has no cleaner segmentation.

## The `bank_loan_metrics` table is a shared, wide schema

It's one physical table backing every onboarded dataset — German credit fields, HELOC fields, mortgage fields, and Taiwan's credit-card fields all live in the same 138-column table. For any single bank, **most columns are `NULL`** — only the columns relevant to that dataset are populated. For Taiwan specifically, only 43 of 138 columns have any data (demographics, credit limit, 6 months of repayment status/bill/payment amounts, behavioral ratios, and macro constants). Before training on a new bank's slice of this table, check which columns are actually non-null for it — see [[Model Registry and Training]].

## Adding a bank back, or adding a new one

- **Restoring a bank from the original backup**: see [[Runbooks]] § Restore a bank from backup.
- **Onboarding a brand-new external dataset**: write a new `operations/scripts/onboard_<name>.py` + mapping file under `operations/scripts/onboarding_maps/`, following the pattern of the existing `onboard_*.py` scripts.
