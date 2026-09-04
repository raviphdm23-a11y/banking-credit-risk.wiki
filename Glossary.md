# Glossary

## Credit risk terms

| Term | Meaning |
|---|---|
| **PD** | Probability of Default — likelihood a borrower defaults within a horizon (usually 1 year). Produced by the ML model. |
| **LGD** | Loss Given Default — the fraction of exposure lost if default occurs, after recovery/collateral. |
| **EAD** | Exposure at Default — the outstanding amount expected to be owed at the moment of default. |
| **RWA** | Risk-Weighted Assets — exposure adjusted for its riskiness; capital requirements are a percentage of RWA. |
| **EL** | Expected Loss = PD × LGD × EAD. |
| **AIRB** | Advanced Internal Ratings-Based approach — banks use their own PD/LGD models to compute RWA (see `backend/calculations.py`). |
| **SA** | Standardized Approach — RWA computed from a supervisor-prescribed risk-weight table instead of internal models. |
| **Exposure class** | Basel segment a loan belongs to: `CORPORATE`, `SME`, `RETAIL_MORTGAGES`, `RETAIL_OTHER`, or `GENERIC` (a bank-wide fallback used when a portfolio doesn't map cleanly to the other four — see [[Datasets]]). |
| **Masterscale** | The AAA…D rating grade table a PD gets mapped onto (`backend/rating_masterscale.py`). |

## Bank capital & liquidity ratios

| Term | RBI minimum used in this app |
|---|---|
| **CRAR** (Capital to Risk-weighted Assets Ratio) | ≥ 11.5% |
| **Tier-1 capital ratio** | ≥ 9.5% |
| **CET1** (Common Equity Tier 1) | ≥ 8% |
| **LCR** (Liquidity Coverage Ratio) | ≥ 100% |
| **NSFR** (Net Stable Funding Ratio) | ≥ 100% |
| **CRR** (Cash Reserve Ratio) | ≥ 4.5% |
| **SLR** (Statutory Liquidity Ratio) | ≥ 18% |

Computed by `backend/regulatory_engine.py`, which is pure functions — no I/O, easy to unit test in isolation.

## Model governance / regulatory frameworks

| Term | What it actually requires |
|---|---|
| **SR 11-7** | US Federal Reserve / OCC guidance on model risk management: independent validation, documentation, and ongoing monitoring for any model used in a credit decision. |
| **Basel model-risk principles** | Sound methodology, data quality, and demonstrated stress-testing before a model can be trusted to size real regulatory capital. |
| **EU AI Act (high-risk systems)** | Credit scoring is explicitly named a high-risk AI use case — requires human oversight of every decision, transparency to the person being scored, and continuous post-deployment monitoring. |
| **Six-pillar validation** | This app's operationalization of SR 11-7 independent validation: Conceptual Soundness, Data Quality Assessment, Process Verification, Outcomes Analysis, Ongoing Monitoring, Governance Framework — each needs an independent sign-off. See [[Model Governance]]. |
| **PSI** | Population Stability Index — measures how much a model's input/output distribution has drifted from its training-time baseline. |
| **Champion/challenger promotion gate** | A newly trained model ("challenger") only replaces the live one ("champion") if its AUC doesn't regress beyond a tolerance — otherwise it's saved but not activated, and needs an explicit, audited *force-promote* override. |

## The M/H/O decision model (Relationship Management)

| Term | Meaning |
|---|---|
| **M — Machine** | `decision_orchestrator.py`'s composed recommendation: assessment findings + policy rules + out-of-distribution routing + sensitivity analysis + delegation-of-authority control. |
| **H — Human** | The Relationship Manager's own call. In this app, RMs have exactly two actions — **accept** or **reject** — each requiring a rationale of at least 20 characters. Both finalize the case immediately (no separate "maker-checker" step; `four_eyes` is stored but currently unused in the UI). |
| **O — Org decision** | The final governed outcome once H has acted on M. |
| **Provenance** | Every state change on a case is a hash-chained event in `rm_case_events`, the same tamper-evident pattern used for the governance audit trail (see [[Model Governance]]). |

## Abbreviations used throughout the codebase

- **RM** — Relationship Manager
- **NPA** — Non-Performing Asset
- **KYC** — Know Your Customer
- **HITL** — Human-in-the-loop (feeds `rm_outcomes` back for model/policy review via `/relationship/api/insights`)
