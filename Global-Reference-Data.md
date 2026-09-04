# Global Reference Data

`/reference/` — the smallest department, and the one everything else quietly depends on: country and macroeconomic reference data.

## Tables

- **`countries`** — ISO-3 code, region, Basel minimums, sovereign rating
- **`country_macro`** — GDP growth, CPI, policy rate, FX, two periods per country (current + prior, matching the [[Data Model|reporting clock]] pattern used elsewhere)

All foreign bank figures across the whole platform are expressed in group reporting currency (₹), and macro figures from this table feed into PD model features (`gdp_growth_pct`, `inflation_cpi_pct`, `policy_rate_pct`, `unemployment_pct`, and their period-over-period deltas — see [[Datasets]] for how these show up as near-constant columns for a single-country bank like Taiwan or Germany).

## Seeding

`operations/scripts/seed_global.py` is idempotent — safe to rerun. It's called automatically by `_ensure_global` before the balance sheet/P&L seeders run, so a fresh bank always has its country's reference data available before anything tries to compute against it.

## Routes

| Route | Purpose |
|---|---|
| `GET /reference/api/countries` | All countries |
| `GET /reference/api/countries/<code>` | One country's detail |

## Related

[[Model Governance]]'s drift monitor and [[Regulatory Reporting]] both read from this data indirectly, via the bank-level tables it feeds — there's no direct dependency to worry about when adding a new country.
