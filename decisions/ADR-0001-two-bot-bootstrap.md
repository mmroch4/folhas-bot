# ADR-0001 — Two-phase acquisition architecture (population bot → maintenance operation)

- **Status:** Accepted 2026-07-14 (decisions D0, D1, D3, D5, D6, D7 bundled; see `DECISIONS.md`)
- **Owner:** Miguel / treetree2
- **Numbering note:** the Folhas main project has its own ADR series (its ADR-0007 fixes DRF);
  this repository numbers independently.

## Context

Folhas needs its catalogue populated within ~1 month (D9) by a team whose scarcest resource is
review time (24–45 h total), against a brief that demands durable evidence, human-owned
publication, attribution, and privacy protection from day one (`PROBLEM.md`, `REQUIREMENTS.md`).
No Folhas backend, API, or database exists yet (D1). Locally run LLM agents under existing
subscriptions are mandated first-class workers (SC2, D3).

## Decision

1. **Two-phase delivery (D0).** Build a population bot now: seed ingestion → research/evidence →
   extraction → PT drafting → human review. Retire it when exit criteria are met (`BOT1-PLAN.md`).
   Build the maintenance operation later as a separate deliverable. **Safeguards do not follow the
   bot lifecycle:** protections attach to reliance and risk (PROBLEM.md §5), so correction,
   privacy-deletion, concurrency, and freshness safeguards exist during bootstrap too.
2. **Bot-owned shared Postgres now; DRF-migratable by design (D1, D5).** One shared Postgres holds
   all staging state. Schema is designed to be adoptable by a future Django/DRF app (SC1):
   conventional relational modeling, no engine-exotic features load-bearing for correctness,
   permissions expressed as DB roles that map onto future API permission classes. Migration
   approach: the future backend **adopts** this database (or imports an export per HC9) — evidence
   and decisions are never re-derived.
3. **Dossier review flow (D6).** The DB is the single source of truth; per-programme dossiers are
   **rendered projections** for human review, regenerable at any time. Approvals are written back
   to the DB by humans holding reviewer credentials (HC4, REV1).
4. **Full-snapshot evidence (D7)** — raw captures + derived text, linked per claim — governed by
   the retention/access matrix (REQUIREMENTS.md §4), which resolves durability vs. minimization.
5. **Agent runtime = `claude`/`codex` CLIs (D3)** operating through a constrained write surface
   (HC3, SEC3), never raw DB access.

## Alternatives considered

- **Build the DRF backend first, API-first population.** Cleanest w.r.t. SC1, but weeks of backend
  work before the first record — incompatible with the ~1-month window and with "catalogue
  projections may still be rebuilt" freedom. Rejected for now; mitigated by DRF-migratable schema.
- **One long-lived bot that evolves into maintenance.** Avoids a rewrite, but blurs the
  bootstrap/durable boundary the brief stresses, and pressures us to carry bootstrap shortcuts
  into live operation. Rejected (user mandate D0); mitigated by making modules (fetch, archive,
  extract, validate, identity) reusable by the maintenance operation.
- **Lightweight scrape without evidence archive.** Fastest, but fails SC5/HC7 (durable evidence),
  makes verification and later correction impossible, and leaves the maintenance era with nothing
  to diff against. Rejected.
- **Commercial scraping/monitoring SaaS.** Poor fit: the Portuguese STEM long tail, per-claim
  provenance, sensitivity classes, and human-gated review are not what those tools sell; adds cost
  and an external data controller. Rejected.

## Consequences

**Positive:** value within days (agents can research while the harness matures); review effort is
the explicit bottleneck and is measured (M6/M7); the maintenance operation inherits an evidence
base, identities, and a source registry instead of starting cold.

**Negative / accepted costs:** a temporary write surface that later moves behind `/api/v1/*`;
dossier files that must never be mistaken for truth (mitigated: regenerable projections); Postgres
hosting/backup responsibility lands on the team now (M9).

## Risks and mitigations

| # | Risk | Mitigation |
|---|---|---|
| R1 | **Ownership gap:** content becomes stale or needs urgent/privacy correction after Bot 1 retires and before the maintenance operation exists — and the Sept–Nov announcement wave begins immediately after population (PROBLEM.md §2) | Reliance-triggered safeguards during bootstrap (HC12 fast path, EV4 deletion path); hard rule: **nothing is published for reliance without an active maintenance answer**; cutover conditions + interim manual staleness sweep defined in `BOT1-PLAN.md` |
| R2 | **Identity debt:** durable identities minted before the domain vocabulary is validated → rerun duplicates, recurring-edition drift (FS10) | P0 gate: vocabulary/identity model validated against 10–15 real seed records before batch runs (DH4) |
| R3 | **Usage limits:** subscription caps throttle batch throughput (D3 was optimistically costed) | P0 pilot measures consumption per programme; batch sizing derived from measurement |
| R4 | **Snapshot burden:** full captures accumulate storage and privacy liability | Retention/access matrix (EV2); classification at capture (EV1); storage measured in pilot |
| R5 | **Shared-DB failure:** hosting loss or corruption destroys durable work | Automated backups + restore drill before 100 records (M9, HC9) |
| R6 | **August capacity:** vacations reduce the already-scarce review hours | Rolling review from week 1 (no big-bang review at the end); published-set size flexes to actual reviewed throughput (I7 parking) |

## Revisit triggers

Any D0–D9 trigger in `DECISIONS.md`; most importantly — bootstrap exceeding ~2 months, reliance
beginning early, or the pilot invalidating review-time (D6) or usage-limit (D3) assumptions.
