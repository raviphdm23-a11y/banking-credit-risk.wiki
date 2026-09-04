# Credit Risk Calculator

The home department (`/`) and the core of the whole platform — everything else (Relationship Management, Model Governance) builds on top of the single assessment engine described here.

## What it produces

`backend/assessment_engine.py` turns one borrower's data into a single findings object, computed in this order:

```
PD (ML model)
  → rating grade (masterscale, AAA…D)
    → reason codes (why this PD/grade)
      → LGD (loss given default, seniority-adjusted)
        → RWA (risk-weighted assets, AIRB or SA)
          → EL (expected loss = PD × LGD × EAD)
            → risk-based pricing
              → Five C's assessment (Character, Capacity, Capital, Collateral, Conditions)
                → policy knockouts (backend/policy_engine.py — deterministic, model-independent)
                  → recommendation: Approve / Refer / Decline
```

`backend/shap_explainer.py` adds SHAP-based feature attribution on top, via `/api/assess-borrower-with-shap` — this is what powers the "why did the model say this" explanations, and satisfies the EU AI Act transparency requirement tracked in [[Model Governance]].

## Two views of the same assessment

- **`report-underwriter.html`** — the internal view, full detail
- **`report-applicant.html`** — the adverse-action view shown to the applicant, with reason codes but no internal model internals

When loaded with `?case=<id>`, the underwriter view pulls its data from the RM case's stored `machine_json` instead of re-running the assessment — so a report always reflects exactly what the model said *at the time the case was created*, even if the model has since been retrained.

## The single origination channel

Borrower data is collected in exactly one place: `borrower-info.html`. There is no second form. The "Refer to Relationship Manager →" button on that page POSTs to `/relationship/api/cases`, handing off to [[Relationship Management]]. An RM's "+ New Customer" button just navigates back to this same calculator — it doesn't have its own separate intake form.

`GET /api/customer-lookup/<cid>` autofills the form from existing bank records when a returning customer's ID is entered.

## Key routes

| Route | Purpose |
|---|---|
| `POST /api/assess-borrower` | Full findings object, not persisted |
| `POST /api/assess-borrower-with-shap` | Same, plus SHAP attribution |
| `POST /api/predict-pd-ml` | Raw PD prediction only |
| `POST /api/calculate-pd` / `calculate-lgd` / `calculate-rwa-airb` / `calculate-rwa-sa` | Individual formula steps, exposed separately for the standalone calculator/reference pages (`pd-calculator.html`, `standardized-approach.html`) |
| `GET /api/model-info` / `model-availability` / `bank-model-schema/<bank_id>` | What model would serve this bank/exposure class, and what fields it expects |
| `POST /api/generate-report` | Persists a report to `data/reports/` |
| `GET /api/get-report/<report_id>` | Retrieve a previously generated report |

Full list: [[API Reference]].

## Where the numbers come from

- **PD**: the resolved model for the borrower's exposure class + bank (see [[Model Registry and Training]]), always ML — there's a rule-based fallback but no manual toggle
- **LGD/RWA/EL formulas**: `backend/calculations.py` (AIRB) and the SA risk-weight table (Standardized Approach)
- **Rating masterscale**: `backend/rating_masterscale.py`
- **Policy knockouts**: `backend/policy_engine.py` — pure rules, deliberately independent of the ML model, so a policy violation can never be silently overridden by a favorable PD
