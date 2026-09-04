# Banking Credit Risk Calculator — Wiki

This wiki documents what's actually built in this repository: a Basel III–aligned credit risk platform with ML-powered PD, banking operations, regulatory reporting, relationship-manager decision support, financial reporting, and model governance.

It's written for humans (engineers, reviewers, examiners) — for the terse, always-current reference used by AI coding assistants, see [`CLAUDE.md`](https://github.com/raviphdm23-a11y/banking-credit-risk/blob/master/CLAUDE.md) in the repo root.

## Start here

- **[[Architecture]]** — stack, deployment model, how a request flows through the app
- **[[Glossary]]** — PD/LGD/EAD/RWA/EL, SR 11-7, Basel, exposure classes, the M/H/O decision model

## Data & ML

- **[[Data Model]]** — the Group → Region → Country → Bank hierarchy and `bank.db` schema
- **[[Datasets]]** — which banks exist right now, where their data actually came from, what's real vs. reference/synthetic
- **[[Model Registry and Training]]** — how PD models are trained, scored, and promoted per exposure-class/bank

## The eight departments

Each department is a self-contained page + API namespace under `public/<dept>/` and `/<dept>/api/`:

1. **[[Credit Risk Calculator]]** — the core assessment engine (PD → rating → LGD → RWA → EL → pricing → recommendation)
2. **[[Banking Operations]]** — per-bank/customer operational views
3. **[[Regulatory Reporting]]** — Basel III/RBI capital & liquidity reporting
4. **[[Relationship Management]]** — the Machine/Human/Org decision workflow for loan applications
5. **[[Financial Reporting]]** — balance sheet, P&L, ratios, Pillar 3
6. **[[Global Reference Data]]** — country/macro reference tables
7. **[[Performance Analytics]]** — cross-bank analytics
8. **[[Model Governance]]** — SR 11-7 / Basel / EU AI Act controls, including the **Model Trust Ledger**

## Running it

- **[[Local Dev Setup]]** — get it running on your machine
- **[[Deployment]]** — how it actually runs on Cloud Run
- **[[Runbooks]]** — the step-by-step procedures for common operational tasks (seed a bank, retrain a model, back up/restore, onboard a new portfolio)

## Reference

- **[[API Reference]]** — every route, grouped by department
- **[[Decisions]]** — short write-ups of judgment calls made along the way, and why

---
*Current environment (as of this writing): 2 banks — **BANK011 Taiwan Composite Bank** (30,000 training rows) and **BANK012 German Composite Bank** (1,000 training rows) — each with a live `GENERIC` exposure-class model. See [[Datasets]] for how that came to be.*
