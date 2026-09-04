# Relationship Management

`/relationship/` — where a [[Credit Risk Calculator]] assessment turns into an actual loan decision, via the M/H/O model (see [[Glossary]]).

## The flow

```
borrower-info.html
  │  "Refer to Relationship Manager →"
  ▼
POST /relationship/api/cases
  │  creates an rm_case with the Machine (M) recommendation already attached
  ▼
RM reviews the case in the Relationship Management queue
  │
  ▼
POST /relationship/api/cases/<id>/action   {action: "accept" | "reject", rationale: "…" (≥20 chars)}
  │  this is the Human (H) decision — final, immediate, no separate approval step
  ▼
Org (O) outcome recorded
```

`decision_orchestrator.py` composes the Machine recommendation from: assessment findings + policy rules + out-of-distribution routing + sensitivity analysis + delegation-of-authority control. It runs once, when the case is created — an RM never re-runs the model, they only see what it already said.

## Provenance

Every state change on a case is written to `rm_case_events` as a hash-chained event — the same tamper-evident pattern as the governance audit trail in [[Model Governance]]. This means the full history of a case (created → assessed → accepted/rejected → outcome recorded) is independently verifiable, not just logged.

## Human-in-the-loop learning

`rm_outcomes` captures what actually happened to a booked loan (did it perform, did it default) and feeds `/relationship/api/insights`, which computes things like the RM override rate and whether overridden decisions actually perform better or worse than the model's own recommendation. This is also what [[Model Governance]]'s "Human Oversight" regulatory check looks for — see the Model Trust Ledger.

## Routes

| Route | Purpose |
|---|---|
| `POST /relationship/api/cases` | Create a case (from the credit calculator) |
| `GET /relationship/api/cases` / `cases/<id>` | List / fetch cases |
| `POST /relationship/api/cases/<id>/action` | Accept or reject — the RM's one decision point |
| `POST /relationship/api/cases/<id>/report` | Generate a PDF report for the case |
| `GET /relationship/api/cases/<id>/reports` | List generated reports (versioned) |
| `GET /relationship/api/reports/<case_id>/<version>/pdf` | Fetch a specific report PDF |
| `POST /relationship/api/cases/<id>/outcome` | Record what actually happened (for HITL learning) |
| `GET /relationship/api/insights` | Override rate, agreement rate, outcome-based learning |

## Reports

`backend/report_generator.py` produces case PDFs via matplotlib → LaTeX → `pdflatex`, versioned under `data/case_reports/{case_id}/{version}/`. This pipeline needs a working LaTeX install — see [[Local Dev Setup]] if PDF generation fails locally.

## A note on `four_eyes`

The schema still has a `four_eyes` field from an earlier design where a case might need two human approvals. It's retained in the data model but currently unused by the UI — the RM's single accept/reject is final. If a maker-checker requirement is reintroduced, this is where it plugs back in — see [[Decisions]].
