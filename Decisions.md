# Decisions

Short write-ups of judgment calls made along the way — not a formal ADR template, just enough context that a future reader (including a future you) understands *why*, not just *what*.

## Trim the environment to a small number of reference banks

**What:** Removed 15 of the original 16 banks from `bank.db`, keeping only Taiwan (BANK011), later adding Germany (BANK012) back from backup.

**Why:** The full 16-bank environment (real-world banks with full ledgers + several reference/onboarded portfolios) is large and mixes two very different kinds of data (see [[Datasets]]). For focused ML/governance research work, a small number of training-data-only reference portfolios is easier to reason about — no ledger noise, fast to retrain, fast to iterate on the [[Model Governance]] tooling.

**Reversible?** Yes — every bank's data still exists in `backups/`. See [[Runbooks]] § Restore a bank from backup.

## Governance tables cleaned to the live model only, audit chain manually reset

**What:** After the bank trim, also cleaned `model_registry`, wiki, validation, KPI, and alert tables down to just the current model — and, since that broke the hash chain, manually renumbered the remaining audit events and recomputed their hashes from `GENESIS`.

**Why:** Otherwise the Model Governance dashboard would show a dozen phantom entries for banks that no longer exist. Manually resetting the chain (rather than leaving it "broken") was a deliberate choice to keep `audit/verify` meaningful going forward — a permanently broken chain trains people to ignore the intact/broken signal entirely.

**Caveat:** This is *not* how the chain is meant to be maintained in normal operation — it's meant to be append-only and tamper-evident. Doing this once, deliberately, during an environment reset is different from doing it routinely. Don't build a habit or a tool around resetting the chain casually.

## Per-run governance snapshots, not just a live dashboard

**What:** Every model promotion now writes a frozen `story.json` snapshot (see [[Model Governance]] § Per-run snapshot history), rather than the Trust Ledger only ever showing "right now."

**Why:** The first version of the Trust Ledger was purely live — reload the page, see current state. That meant retraining a model silently erased the ability to see what the *previous* model's compliance picture looked like. A regulator/reviewer asking "what did this look like after the July 12th training run" had no answer. Snapshotting on every promotion (cheap — a few KB of JSON) fixes that permanently, going forward.

## GitHub Wiki instead of an in-repo `documentation/` folder

**What:** Documentation for this project lives in the GitHub Wiki (what you're reading now), not a `documentation/` folder in the main repo.

**Why:** A `documentation/` folder needs a hand-built table of contents and has no native navigation; the Wiki gets a sidebar, page history, and native `[[Page Name]]` interlinking for free. The trade-off: Wiki edits aren't reviewed in the same PR as the code change that made them stale — worth remembering to update docs deliberately rather than expecting a PR review to catch it.

**Consequence:** Making the repository public was required to enable the Wiki feature on this GitHub plan. A secret scan was run first (see the PR/commit history around when this happened) — no real credentials were found committed, only the known demo admin password (`1234`, already documented as such) and non-sensitive GCP project/bucket names.

## One monolithic `app.py`, no Flask blueprints

See [[Architecture]] § Why one monolithic app.py — kept here as a decision entry because it's the kind of thing a new contributor might reasonably want to "fix" without knowing it was deliberate.

## `four_eyes` field kept but unused

The RM decision schema (`rm_cases.four_eyes`, and the `H` step in [[Relationship Management]]) was originally designed for two-person approval. The field is kept in the schema rather than removed, in case a maker-checker requirement comes back, but the current UI only exposes a single accept/reject action per case.
