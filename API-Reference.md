# API Reference

The full route list, by department. Each department's page has commentary on *why*; this page is just the map. All routes live in the single `app.py` (see [[Architecture]] for why there's no blueprint split).

## Consumer `/api/`
`POST predict-pd-ml` · `assess-borrower` · `assess-borrower-with-shap` · `calculate-pd` · `calculate-lgd` · `calculate-correlation` · `calculate-maturity-adjustment` · `calculate-risk-weight-airb` · `calculate-rwa-airb` · `calculate-rwa-sa` · `calculate-adjusted-exposure` · `generate-report`
`GET model-info` · `model-availability` · `bank-model-schema/<bank_id>` · `exposure-classes` · `masterscale` · `get-report/<id>` · `customer-lookup/<cid>` · `customer-export/<cid>` · `customer-bulk-export` · `customer-export-filters` · `training-data-preview` · `transaction-risk/<txn_id>` · `get-risk-weight-sa` · `portfolio-summary` · `health` · `info`

→ [[Credit Risk Calculator]]

## Admin `/admin/api/` — header `X-Admin-Password: 1234`
`status` · `data-sources` · `hyperparameters` (GET/POST) · `schedule` (GET/POST) · `runs` · `runs/<id>` · `train` · `charts/<run_id>` · `charts/<run_id>/<chart_name>` · `rollback` · `smoke-tests` · `smoke-tests/status` · `cases` · `cases/<id>/override` · `audit-log` · `models` · `models/<type>/<bank_key>` · `models/<type>/activate` · `model-lab/runs` · `model-lab/shap`

## Operations `/operations/api/` — no auth
`banks` · `banks/<id>` · `banks/<id>/customers` · `banks/<id>/dashboard` · `customers` · `customers/<cid>` · `customers/<cid>/detail` · `system-dashboard` · `bulk-summary` · `transactions-summary` · `ml-training-viz` · `loans/<id>/classify` · `loans/<id>/resolve` · `loans/<id>/resolution-history` · `npa-batch` (POST)
Pages: `/operations/` · `/operations/multibank` · `/operations/db-admin`

→ [[Banking Operations]]

## Regulatory `/regulatory/api/` — no auth
`system` · `banks/<id>` · `banks/<id>/exposures` · `banks/<id>/balance-sheet` · `banks/<id>/alm` · `clients/<cid>` · `run-batch` (POST)
Page: `/regulatory/`

→ [[Regulatory Reporting]]

## Relationship `/relationship/api/` — no auth
`cases` (GET/POST) · `cases/<id>` · `cases/<id>/action` (POST) · `cases/<id>/approve` · `cases/<id>/report` (POST) · `cases/<id>/reports` · `cases/<id>/outcome` (POST) · `reports/<case_id>/<version>/pdf` · `insights`
Page: `/relationship/`

→ [[Relationship Management]]

## Financials `/financials/api/` — no auth
`system` · `banks/<id>` · `region/<region>` · `country/<code>` · `consolidated` · `reports/<scope>` (GET/POST) · `reports/<scope>/<version>/pdf`
Page: `/financials/`

→ [[Financial Reporting]]

## Reference `/reference/api/` — no auth
`countries` · `countries/<code>`
Page: `/reference/`

→ [[Global Reference Data]]

## Analytics `/analytics/api/` — no auth
`banks` · `timeseries`
Page: `/analytics/`

→ [[Performance Analytics]]

## Governance `/governance/api/` — no auth (except `force-promote`, admin-authed)
`summary` · `models` · `models/<slot>/kpis` · `models/<slot>/regulatory` · `models/<slot>/validation` (GET/POST) · `models/<slot>/wiki` (GET/POST) · `models/<slot>/wiki/versions/<n>` · `models/<slot>/dataset` · `reports` · `reports/<run_id>` · `alerts` · `alerts/<id>/ack` (POST) · `audit` · `audit/verify` · `run-monitor` (POST) · `force-promote` (POST, admin-authed)
Pages: `/governance/` · `/governance/story`

→ [[Model Governance]]

---

Route lists drift as the app evolves faster than any doc can be kept perfectly in sync. To regenerate this list from the actual code:

```powershell
grep -oE "@app\.route\('[^']*'(, methods=\[[^]]*\])?\)" app.py | sort -u
```
