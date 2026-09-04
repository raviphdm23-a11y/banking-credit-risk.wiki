# Financial Reporting

`/financials/` — Balance Sheet, P&L, Key Ratios, and Pillar 3 disclosure, for a single bank or rolled up to region/country/group level.

## One function, four scopes

`backend/financial_reports.py`'s `consolidate()` is generic — the *same function* produces the bank-level, region-level, country-level, and full-group roll-up. There's no separate "consolidated reports" code path to keep in sync; consolidation is just aggregation over whichever set of banks the scope selects.

`bank_profit_loss` and `bank_balance_sheet` self-seed the first time their API is hit for a bank that doesn't have them yet, anchored to the [[Data Model|reporting clock]] in `simulation_clock.json`.

## Foreign banks without a full ledger

Reference/onboarded portfolios (see [[Datasets]]) have no loan-level data to compute RWA from directly. For those, `financial_reports.py` falls back to `FOREIGN_AVG_RISK_WEIGHT = 0.75` — a flat average risk weight — rather than leaving the figure blank.

## Routes

| Route | Purpose |
|---|---|
| `GET /financials/api/system` | System-wide summary |
| `GET /financials/api/banks/<bank_id>` | One bank's statements |
| `GET /financials/api/region/<region>` | Region roll-up |
| `GET /financials/api/country/<code>` | Country roll-up |
| `GET /financials/api/consolidated` | Full group roll-up |
| `GET`/`POST /financials/api/reports/<scope>` | Fetch or generate a report for any scope |
| `GET /financials/api/reports/<scope>/<version>/pdf` | Fetch a specific PDF version |

## Reports

`backend/financial_report_pdf.py` builds a combined annual-report-style PDF per scope, versioned under `data/financial_reports/{scope}/{version}/` — same versioning pattern as [[Relationship Management]]'s case reports.

## Related

[[Regulatory Reporting]] uses the same underlying `bank_balance_sheet`/`bank_profit_loss` tables — the difference is presentation and purpose (a financial statement vs. a Basel capital/liquidity ratio), not the source data.
