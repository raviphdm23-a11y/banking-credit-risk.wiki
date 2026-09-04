# Model Registry and Training

## There's no single "the model" — there's a registry

`ml_models/active_model.json` maps a **slot key** to the currently active model:

```json
{
  "GENERIC::BANK011": { "model_type": "random_forest", "bank_key": "BANK011", "exposure_class": "GENERIC", "activated_at": "..." },
  "GENERIC::BANK012": { "model_type": "xgboost",       "bank_key": "BANK012", "exposure_class": "GENERIC", "activated_at": "..." }
}
```

A slot key is either just an exposure class (`"CORPORATE"` — trained across all banks with that segment) or `<EXPOSURE_CLASS>::<BANK_ID>` for a bank-specific override. `backend/model_registry.py` resolves, for any given assessment, which model file actually serves it.

Model files on disk: `pd_model_<CLASS>.pkl` (and `pd_model_<CLASS>_<BANK>.pkl` for bank-scoped ones), each with a `pd_model_metadata_<CLASS>.json` sidecar, plus a `pd_model_backup_<CLASS>.pkl` / `_backup_metadata_` pair holding the *previous* promoted model for that slot (rollback target).

`ml_models/models/` holds candidate model-type implementations — `extra_trees`, `gradient_boosting`, `logistic_regression`, `random_forest`, `xgboost` — the training pipeline can produce any of these; `xgboost` is typical but not exclusive (BANK011's live model is currently `random_forest`).

## The training pipeline (`ml_models/trainer.py`)

```
scan data sources (bank_loan_metrics + any CSVs in data/training/)
        │
        ▼
validate & merge
        │
        ▼
80/20 train/test split, 5-fold cross-validation
        │
        ▼
evaluate (AUC-ROC, PR-AUC, accuracy, precision, recall, F1, Brier score)
        │
        ▼
┌───────────────────────────────────────────┐
│  PROMOTION GATE                            │
│  challenger AUC < champion AUC − tolerance?│
└───────────────────────────────────────────┘
        │                    │
      passes               fails
        │                    │
        ▼                    ▼
  activate + promote    save model, but DON'T activate
  archive old as backup  (status_detail: trained_not_promoted)
  snapshot PSI baseline  requires force_promote() override
  write governance          (admin-authed, rationale required,
  snapshot & audit event      logged as FORCE_PROMOTE)
```

This gate exists so a routine retrain can never silently make live predictions worse — a regression has to be *explicitly* overridden by a human, with a reason, and that override is itself an audited event. See [[Model Governance]] for what happens on the governance side of a promotion.

## `feature_meta.model_feature_frame()`

Whatever input dict an assessment provides, this function aligns it to the exact schema the resolved model expects — filling any genuinely missing feature with a neutral default. `feature_schema.py` defines the schema itself. This is what lets the same `/api/assess-borrower` endpoint serve wildly different bank datasets (a full Indian corporate ledger vs. a 43-column Taiwan credit-card slice) without a per-bank branch in the assessment code.

## Retraining, in practice

```powershell
.\venv310\Scripts\python.exe ml_models\trainer.py
```

Or via the admin dashboard (`/admin.html`, password `1234`) → **Train Now**: pick model type, bank filter (leave empty for "all banks"), exposure class (`GENERIC` for a single-bank reference portfolio with no Basel segmentation — see [[Datasets]]), and whether to include compliance-flagged fields (gender/marital-status — off by default; opting in is recorded permanently in that model's metadata).

Full step-by-step: [[Runbooks]] § Retrain a model.

## Synthetic data generators

`synthetic_data.py` / `synthetic_data_realistic.py` under `ml_models/` generate synthetic training rows. They're run manually — there's no admin-panel button for them, by design, since synthetic data shouldn't be one click away from accidentally polluting a real training run.
