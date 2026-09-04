# Regulatory Reporting

`/regulatory/` — Basel III / RBI capital and liquidity reporting, computed from the live ledger rather than hand-entered.

## Where the numbers come from

`backend/regulatory_engine.py` is a set of **pure functions** — no database access inside them — that take a bank's balance sheet/exposure data and return client-level RWA and bank-level CAR/LCR/NSFR. `bank_balance_sheet` feeds the real capital base and HQLA figures where available; a proxy fallback kicks in if a bank has no balance sheet row yet (see [[Datasets]] for which banks that applies to).

RBI minimums enforced/checked: CRAR ≥ 11.5%, Tier-1 ≥ 9.5%, CET1 ≥ 8%, LCR ≥ 100%, NSFR ≥ 100%, CRR ≥ 4.5%, SLR ≥ 18% — see [[Glossary]] for what each means.

## The daily batch

`operations/scripts/run_regulatory_batch.py` recomputes `reg_capital_reports`, `reg_liquidity_reports`, and `reg_client_exposures` for every bank. It runs:

- Automatically via APScheduler at **01:00 daily** (see [[Architecture]])
- On demand: `POST /regulatory/api/run-batch`
- Manually: `.\venv310\Scripts\python.exe operations\scripts\run_regulatory_batch.py`

Run it manually any time the underlying ledger changes materially — a new bank onboarded, a big batch of loans booked, or the [[Data Model|reporting clock]] rolled forward — rather than waiting for the next 01:00 run.

## Routes

| Route | Purpose |
|---|---|
| `GET /regulatory/api/system` | System-wide regulatory summary |
| `GET /regulatory/api/banks/<bank_id>` | One bank's capital/liquidity position |
| `GET /regulatory/api/banks/<bank_id>/exposures` | Client-level exposures for that bank |
| `GET /regulatory/api/banks/<bank_id>/balance-sheet` | Balance sheet feeding the calculation |
| `GET /regulatory/api/banks/<bank_id>/alm` | Asset-liability management view (`backend/alm_engine.py`) |
| `GET /regulatory/api/clients/<cid>` | One client's regulatory exposure |
| `POST /regulatory/api/run-batch` | Trigger the batch on demand |

## Related

- [[Financial Reporting]] shares the same `bank_balance_sheet`/`bank_profit_loss` tables but presents them as a financial statement rather than a regulatory ratio
- [[Model Governance]] has its own, separate regulatory framing (SR 11-7 / Basel model-risk / EU AI Act) — don't confuse "regulatory reporting" (capital/liquidity) with "model governance" (is the *model itself* compliant)
