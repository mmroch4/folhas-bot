# PROBLEM.md — Folhas Catalogue: Problem Definition

**This document states the problem only** — current state, stakeholders, harms, workflows, scope,
invariants, failure scenarios, and measurable outcomes. It is deliberately neutral about
architecture and tooling.

| Companion document | Contents |
|---|---|
| `REQUIREMENTS.md` | Settled constraints and testable acceptance scenarios |
| `decisions/DECISIONS.md` | Decision log with owner, source, rationale, validation status, revisit triggers (includes the verbatim team Q&A) |
| `decisions/ADR-0001-two-bot-bootstrap.md` | The decided two-phase architecture, alternatives, risks |
| `BOT1-PLAN.md` | Population-phase implementation plan, exit criteria, cutover conditions |

Primary source: `editorial-operations-collaborator-brief.pdf` ("Folhas Editorial Operations —
Neutral Collaborator Brief", 11 July 2026). Baseline facts: team Q&A of 14 July 2026
(recorded verbatim in the decision log).

---

## 1. Problem statement

> How can Folhas publish and then maintain a broad catalogue of **accurate** STEM opportunities for
> students in Portugal — **per editor hour available** — when the underlying facts are fragmented
> across third-party channels, mutable on third-party schedules, sometimes contradictory, and never
> reliably announced when they change?

Acquiring data ("a bot that searches and scrapes") is one component. The full problem is an
**editorial trust operation**: discovery, evidence collection, verification, publication,
maintenance, lifecycle changes, and urgent correction — with human accountability over what the
public sees. A solution is judged by trustworthy coverage per editor hour, not by volume scraped.

---

## 2. Current state (baseline, 14 July 2026)

- **The catalogue is thin because population was never systematically attempted**, and when tried
  manually, **research/extraction effort** and **review capacity** are the constraints (team
  statement). Missing infrastructure exists as a fact (no backend, no API, no database — see
  decision D1) but was not named as the reason the catalogue is thin.
- **Seed list:** a single file with **fewer than ~50 known opportunities**, to be provided by the
  team. Everything beyond it must be discovered.
- **Review capacity:** **2–3 people, a few hours per week each**. Over a ~1-month population
  window that is roughly **24–45 total review hours** — the scarcest resource in the whole
  operation.
- **Timeline:** population finished **ASAP, target ~1 month (August 2026)**. Note: August is the
  main Portuguese vacation month; effective reviewer availability may be lower than nominal.
- **Team/workers:** a small treetree2 team; locally run LLM agents (existing `claude`/`codex`
  subscriptions) are available as workers (decision D3; usage limits unmeasured).
- **No public users yet.** Editors, collaborators, and testers may begin relying on shared working
  content during population.

### Temporal context (drives urgency and risk)

- The Portuguese school year runs September–June. **Most olympiad registrations and programme
  announcements for 2026/27 are published September–November 2026** — immediately after the
  population window.
- Consequently, during population most sources will still describe the **2025/26 (finished)
  edition**. The "old edition looks authoritative" trap is not an edge case here; it is the
  default condition of the data.
- Also consequently, the catalogue's facts will start changing **at the highest rate of the year
  right after population ends**. A maintenance answer must exist by September (see `BOT1-PLAN.md`
  cutover conditions).

---

## 3. Stakeholders and harms

| Stakeholder | Stake | Harm if the operation fails |
|---|---|---|
| Students & families | Act on deadlines, eligibility, locations, links | Missed application (opportunity lost for a year), wasted travel, ineligible applications, eroded trust |
| Folhas editors/staff | Own publication and public trust | Burnout from noise, rubber-stamped errors attributed to them, unmanageable correction load |
| treetree2 | Mission and reputation | A public catalogue that is wrong is worse than none |
| Organizers (third parties) | Their programmes represented correctly | Misrepresentation damages relationships; future self-service (Folhas decision D071) poisoned |
| Testers / early users | Rely on staging content pre-launch | Silent breakage of content they already depend on |
| Data subjects (incl. minors) | Personal data inside captured evidence | Privacy violations, GDPR exposure, images of minors mishandled |
| Agent operators | Run LLM agents on personal machines | Security exposure: hostile web content meets local credentials |

---

## 4. The six editorial workflows

Different urgency, evidence standards, and automation potential — *"a newly discovered internal
candidate can tolerate uncertainty; a reported wrong application deadline cannot."*

| Workflow | Purpose | Principal difficulty |
|---|---|---|
| Discovery | Find opportunities Folhas doesn't yet know about, incl. weak signals | Unknown denominator, duplicates, uncertain scope |
| Initial onboarding | Turn heterogeneous sources into a first credible structured record | Breadth of research, inconsistent formats |
| Verification | Decide whether important claims are supported well enough for publication | Authority is contextual; sources conflict |
| Maintenance | Detect and apply relevant changes to existing records | Meaningful change vs. noise and old editions |
| Lifecycle management | New edition vs. skipped year vs. pause/retirement/reactivation | Absence is ambiguous; recurring identities drift |
| Correction | Respond to wrong info, broken links, rights/privacy or user reports | Urgency and possible harm require faster handling |

The population phase concentrates on the first three; the rest dominate once content exists — but
**all six can occur in any phase** (a privacy correction can be needed on day 3 of bootstrap).

---

## 5. Reliance, and what triggers protections

The brief defines two horizons ("before public reliance" / "once users rely on Folhas") and warns
the transition **is not one launch-day switch**. The operational rule that follows:

> **Protections attach to reliance and risk, not to phases, tools, or which bot is running.**

Illustrative trigger events, each of which activates specific protections regardless of calendar:

| Event | Protection it activates |
|---|---|
| A tester bookmarks a deadline from staging content | That record needs staleness handling and a correction path |
| Two people/agents work the same programme | Concurrency safety (no silent overwrites) |
| First evidence blob with personal data captured | Sensitive-by-default access control, deletion path |
| Any content shared outside the team | "Published-for-reliance" rules: freshness gate + active maintenance answer |
| First approval recorded | Durability of decisions; recoverability |

Already durable **during** population (per the brief): evidence, accepted editorial work,
identifiers, privacy controls, recovery paths. Catalogue *projections* may still be rebuilt.

---

## 6. Source landscape

Channels a programme may depend on: official programme/organizer pages; rules documents, forms,
PDFs; RSS/ICS/APIs/structured markup/calendars; Instagram/Facebook and visual announcements
(posters); newsletters and mailing lists; search/discovery aggregator lists; manual checks,
correspondence, user or organizer reports.

Structural properties any solution must respect:

1. **Authority is contextual.** It is a property of a *(source, fact-type)* pair, further
   conditioned on edition and time — an organizer's official page can be the strongest source for
   eligibility rules and simultaneously the weakest for a deadline that was extended yesterday on
   Instagram. Official ⇒ authoritative-but-possibly-stale; social/email ⇒ timely-but-incomplete.
2. **Three kinds of record must not be conflated:**
   - *routine check outcomes* — "checked successfully, no change", "changed but irrelevant";
     valuable as evidence **that a check happened** and of **source health**;
   - *captured source states* — what a source actually said at time T;
   - *programme evidence* — captures/derivations that support specific claims about a programme.
   Check outcomes must remain available and queryable **without** every routine check becoming
   permanent programme evidence, and without being silently discarded.
3. **Monitoring itself fails.** URLs move, detectors break, and *absence of a detected change is
   not proof that public facts remain correct*. Periodic safety-net review against the live source
   is part of the problem, not an optimization.

---

## 7. Invariants (properties any acceptable solution preserves)

Distilled from the brief; formalized as testable requirements in `REQUIREMENTS.md`.

- **I1 — Non-collapse.** Observation (a fetch), captured source state, detected change, relevance
  assessment, durable evidence, proposed content, human decision, and approved public content are
  distinguishable states. Exact objects are a design choice; collapsing them is not.
- **I2 — Claims are not facts.** An extracted value is a **claim** with provenance: a capture
  proves *what a source said at a moment*, never truth or currency. Only a human decision promotes
  claims into approved content. Compound realities (conditional deadlines, multi-track eligibility,
  conflicting sources) must be representable without forcing false atomicity.
- **I3 — Humans own publication.** Machine output cannot reach approved/public state under machine
  authority, and the human gate must be *effective*, not ceremonial (see §10).
- **I4 — Attribution.** Machine-originated work is attributable to run, operator, tool/model, time,
  and supporting sources.
- **I5 — Durability.** Evidence and accepted decisions survive rebuilds, migrations, and broad
  operations, from the first day of population.
- **I6 — Sensitive-by-default.** Evidence containing personal data, images of minors, private
  correspondence, or copyrighted material is structurally protected, including from machine read
  paths, by default.
- **I7 — Internal ≠ publishable.** Duplicates, weak candidates, out-of-scope findings, unpublished
  programmes remain internally recorded without ever being publishable by accident.
- **I8 — Stable identity under repetition.** Re-running acquisition/checks against the same reality
  must converge on the same identities (no duplicate programmes from reruns), while recurring
  editions remain distinct from their parent programme.

---

## 8. Freshness model

- **Freshness is per-fact, not per-record.** A programme name holds for years; a wrong application
  deadline harms within days. High-risk facts (deadlines, dates, eligibility, registration links)
  need tighter staleness budgets than descriptive text.
- **Two timestamps, never conflated:** *last changed* (content) vs. *last checked against sources*.
  "Last updated" must not imply verification that did not happen.
- **Review staleness exists.** An approval reflects sources *as of its evidence*. If sources change
  after review but before publication (or after publication), the approval's freshness degrades —
  detectable only by re-checking (see FS8).
- **Edition staleness is the dominant hazard in this domain** (see §2): most sources show last
  year's edition most of the time.
- **Translation staleness** (PT→EN, later): a translation lags its PT original; deferred but must
  not be made impossible.

---

## 9. Catalogue scope (operational boundary)

Decided scope (decision D2): **opportunities accessible to students of Portuguese ensino básico
and secundário, national and international.** Operational definitions:

- **STEM:** mathematics, informatics/CS, physics, chemistry, biology, geology, astronomy,
  engineering/robotics/technology; strongly analytic adjacent competitions (economics, logic)
  included but labeled "adjacent". ⚠ confirm
- **Student in Portugal:** enrolled in ensino básico (2.º/3.º ciclo) or secundário — including
  professional/vocational tracks — in mainland Portugal, Açores, or Madeira, any school type
  (public, private, international schools located in Portugal). Portuguese students studying
  abroad: out of scope v1. ⚠ confirm
- **Accessible:** eligibility admits these students directly, via school nomination, or via a
  national selection pipeline. Events conducted in English or other languages remain in scope if
  eligibility allows PT students (language labeled).
- **Opportunity:** has a defined participation/application mechanism (dates, application, selection,
  or enrolment). Passive content (recorded courses without cohort or application) is not an
  opportunity.

### Edge rulings (proposed defaults — each ⚠ confirm)

| Case | Ruling | Note |
|---|---|---|
| Paid programmes (incl. international summer schools) | In | Cost is a labeled field, no price ceiling in v1 |
| Commercial for-profit courses | Out, unless selective admission (competitions/academies with selection) | Prevents catalogue becoming an ads board |
| School-nomination-only events | In | Labeled "via school nomination" |
| National selection pipelines (e.g., olympiad stages → international) | In | Stages belong to the parent programme's structure |
| One-off events (non-recurring) | In | Identity model must not assume recurrence |
| Rolling/always-open programmes | In | Different freshness class than deadline-driven |
| Travel/visa-required international events | In | Labeled |
| University summer schools accepting secundário students | In | Eligibility is the test, not the venue |
| University-only opportunities | Out | Recorded internally as out-of-scope (I7) |
| Portuguese students abroad as audience | Out v1 | Revisit after v1 |

**Uncertainty rule:** anything uncertain is recorded internally with an explicit scope status; a
human makes the ruling. Nothing uncertain is silently dropped or silently published.

---

## 10. Division of work (an open design question, with one warning)

For every stage the design must answer: what is **deterministic software** (fetch, parse, compare,
validate, schedule, enforce), what is **AI-assisted interpretation** (irregular text, PDFs, images,
conflict candidates), and what is **accountable human judgment** (uncertainty, authority, approval,
correction, publication)?

The objective is **not maximum automation** but more meaningful, safe updates per editor hour.
Standing warning from the brief: *plausible AI output encourages rubber-stamping; a human gate is
not automatically effective merely because it exists.* Given the baseline (24–45 review hours
total), **review-minutes-per-programme is the binding metric**: interpretation quality matters
mostly insofar as it reduces verification effort without hiding uncertainty.

Work items also differ in priority class: routine onboarding can queue; a reported wrong deadline
or a privacy complaint cannot. Prioritization must be risk-aware; whether that is one queue or many
is a design choice — the requirement is that **urgent work demonstrably preempts routine work**.

---

## 11. Failure scenarios (must be handled, not hoped away)

| # | Scenario | Typical trigger | Harm if mishandled | Required observable behavior |
|---|---|---|---|---|
| FS1 | Conflicting deadlines | Official page says X; Instagram says extended to Y | Students trust the wrong one | Both claims recorded with sources + authorities; conflict surfaced for human ruling; no silent auto-pick |
| FS2 | Stale official page | Organizer never updated last year's page | Old edition published as current | Edition-awareness: claims dated to an edition; "current" requires evidence for the current cycle |
| FS3 | Skipped edition / silent absence | No announcement by the usual month | Catalogue promises a programme that won't run | Absence is representable ("expected, unconfirmed"), distinguishable from "confirmed not running" |
| FS4 | Moved/dead URL | Site restructure | Broken links published; checks silently pass on nothing | Fetch failures recorded and visible; a failed check never counts as a successful one (I1, HC11) |
| FS5 | Privacy/deletion request | Archived poster contains a minor's photo; parent requests removal | GDPR exposure; harm to a minor | Sensitive classification at capture; deletion/redaction path incl. derivatives and backups, within SLA |
| FS6 | Concurrent edits | Two operators/agents touch the same programme | Silent overwrite of newer work | Conflict detected and surfaced; no last-write-wins on reviewed content (HC8) |
| FS7 | Hostile content | Fetched page/PDF contains prompt-injection or malformed payload | Agent exfiltrates data, corrupts records, or executes attacker intent | Fetched content treated as data, never instructions; constrained write surface; capture-before-interpretation for audit (SEC-*) |
| FS8 | Review goes stale | Source changes between approval and publication/reliance | "Verified" content is wrong at the moment of use | Freshness gate: high-risk claims re-checked if approval older than staleness budget (M8) |
| FS9 | Urgent correction during bootstrap | Tester spots a wrong deadline in week 2 | "We'll fix it when the maintenance system exists" | A correction fast path exists from day one and preempts routine work (HC12) |
| FS10 | Duplicate identities across reruns | Same programme found via two names/URLs, or batch rerun | Catalogue full of near-duplicates; maintenance inherits a swamp | Stable identity keys; reruns attach to existing identities; duplicate rate measured (M5, HC10) |

---

## 12. Measurable outcomes

Population is **successful** when these are met (targets proposed from the baseline in §2 —
tune after the pilot batch):

| # | Metric | Definition | Target |
|---|---|---|---|
| M1 | Seed coverage | % of seed entries brought to a reviewed terminal state (approved, or explicitly rejected/parked with reason) | ≥ 95% |
| M2 | Discovery saturation | New in-scope candidates per discovery pass | Exit when 2 consecutive passes each yield < 3 new in-scope candidates, or review budget is exhausted |
| M3 | Critical-field completeness | % of approved records with all critical fields populated (name, organizer, category, eligibility incl. grade bands, dates/recurrence status, official URL, cost, location/format) | ≥ 90% |
| M4 | Claim–evidence coverage | % of critical claims in approved records linked to ≥1 evidence item | 100% (hard gate, not a target) |
| M5 | Duplicate rate | Duplicates per 100 proposed records, found at review | < 2 |
| M6 | Reviewer correction rate | % of critical fields corrected by humans during review | < 20% after the calibration batch (measure first, then hold) |
| M7 | Review throughput | Median reviewer minutes per programme | ≤ 10 min (this is the binding constraint: 24–45 h of total review capacity) |
| M8 | Pre-reliance freshness | Age of the newest source check behind each high-risk claim at approval/publication | ≤ 14 days, else re-check gate fires |
| M9 | Recoverability | Full restore drill (binary evidence + relational data) and export/reimport drill | 1 successful restore before 100 records exist; export/reimport proven before handoff |
| M10 | Sensitive handling | % of captures classified for sensitivity; sensitive blobs readable via default/agent paths | 100% classified; 0 readable (audited) |

Capacity arithmetic making M7 binding: 2–3 reviewers × ~3 h/week × 4–5 weeks ≈ 24–45 h. At
10 min/record that reviews ~145–270 records; at 20 min, ~70–135. **The approved catalogue size is
bounded by review throughput, not by scraping capacity** — discovery beyond the budget is recorded
internally (I7), not pushed through review.

---

## 13. Working vocabulary (provisional)

⚠ To be validated against 10–15 representative seed records **before identities become durable**
(names may change; distinctions may not). One-off, rolling, multi-track, and pipeline-shaped
opportunities must fit the model — recurrence is common, not assumed.

| Term | Meaning |
|---|---|
| Programme | A recurring or standing identity ("Olimpíadas Portuguesas de Matemática") |
| Edition | One cycle's instance ("OPM 2026/27"); absent/skipped editions representable |
| Event | A dated occurrence within an edition (regional final, deadline, ceremony) |
| Candidate | A potential entry, not yet onboarded; may be weak/duplicate/out-of-scope; internal |
| Source | A channel (URL/feed/page) linked to programme(s), with role and contextual authority |
| Capture | Archived state of a source at time T (raw) |
| Evidence | Capture or derived artifact (text extraction, OCR, note) supporting claims; carries provenance and sensitivity class |
| Claim | An extracted value with provenance — what a source said, not established truth (I2) |
| Verified fact / approved content | A claim (or human synthesis of claims) promoted by human decision |
| Check outcome | Operational record of a completed check and its result; not programme evidence (§6.2) |
| Run | One machine execution with full attribution (I4) |

---

## 14. Open unknowns

1. Seed file contents (arrives from team) — will recalibrate scale and vocabulary.
2. Edge rulings in §9 — need explicit confirmation.
3. Role assignments (who is scope owner, privacy contact, reviewers) — required before first
   approval batch (`REQUIREMENTS.md` §5).
4. Hosting for shared storage and its backup regime (decision D5 validation).
5. Real usage-limit headroom of `claude`/`codex` subscriptions under batch load (decision D3
   validation — measured in pilot).
6. Storage volume of full-snapshot evidence (measured in pilot; interacts with retention matrix).
7. Organizer contact policy: agents never email/contact organizers; whether and how humans do is
   an editorial policy decision, out of the bots' scope. ⚠ confirm
8. English translation timing (deferred; must not be precluded).

---

## 15. Non-goals of this document

Prescribing tables, endpoints, versioning, queue objects, prompts, UI, or build order (the brief's
non-goals apply here too). The decided delivery approach lives in `decisions/ADR-0001`; the
population plan and its exit criteria live in `BOT1-PLAN.md`; both must satisfy this document and
`REQUIREMENTS.md` — not the other way around.
