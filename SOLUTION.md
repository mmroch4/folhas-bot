# SOLUTION.md — Bot 1: Algorithmic Design (v2)

**Design only — no code.** Components, pipelines, workflows, state machines, and interface
contracts for Bot 1. Implements `BOT1-PLAN.md`; must satisfy `PROBLEM.md` (I1–I8, FS1–FS10,
M1–M10) and `REQUIREMENTS.md` (HC/SEC/EV/REV/DH). Status: **proposed v2 — needs team sign-off.**

*Revision history:* v1 2026-07-14; **v2 2026-07-14** after external review — 18 findings
addressed: controlled content path (F1), conservative identity matching (F2), typed editions
(F3), two-branch claims (F4), qualified claims (F5), claim-support verification (F6), preserved
maintenance distinctions (F7), review revisions (F8), failure-tolerant writes (F9), lease fencing
(F10), quarantine-first sensitivity (F11), provenance-graph deletion (F12), correction workflow
(F13), missing interfaces added (F14), credential broker (F15), governor v2 (F16), state machines
reconciled (F17), continuity-gated handoff (F18).

---

## 0. Canonical flow (the spine)

Every piece of catalogue content travels this path; no stage may be skipped or collapsed (I1):

```
 ImportRun / DiscoveryMention
   → ProvisionalIdentity            (resolution §2.3; human confirms uncertain matches)
   → FetchObservation               (every fetch attempt, incl. failures/no-change §2.2)
   → QuarantinedCapture             (raw archive, restricted by default §2.7)
   → ClassifiedDerivation           (readable text/OCR, sensitivity-cleared §2.7)
   → QualifiedClaimProposal         (value + applicability + exact evidence locator §2.4–2.6)
   → ReviewRevision                 (immutable snapshot of what the reviewer sees §2.8)
   → HumanDecision                  (verdict/ruling, append-only)
   → ApprovedVersion                (immutable; only a later decision supersedes it)
   → Approved-only export           (HC6)
```

---

## 1. Architecture: a harness service, thin clients, no shared credentials

```
  ┌──────────────────┐  URLs-only search · capture · context · submit   ┌─────────────────────┐
  │  AGENT WORKERS   │◄────────────────────────────────────────────────►│  HARNESS SERVICE    │
  │ claude/codex CLI │   thin client + short-lived task-scoped token    │  (Python, runs      │
  │ web tools OFF    │                                                  │   beside Postgres)  │
  └──────────────────┘                                                  │                     │
                                                                        │ · credential broker │
  ┌──────────────────┐  dossiers · verdicts · rulings · inspection      │ · validated intake  │
  │      HUMANS      │◄────────────────────────────────────────────────►│ · fetcher/quarantine│
  │ per-person creds │   separate human-only sessions                   │ · queues/leases     │
  └──────────────────┘                                                  │ · renderer/exports  │
                                                                        └──────────┬──────────┘
                                                                                   │ sole DB writer
                                                                                   ▼
                                                    ┌──────────────────────────────────────────┐
                                                    │  SHARED POSTGRES + EVIDENCE BLOB STORE   │
                                                    └──────────────────────────────────────────┘
```

- **The harness is a service** co-located with Postgres. It alone holds DB credentials (F15).
  Clients get **short-lived task-scoped tokens** from its broker, bound to (run, lease
  generation §2.8); an agent that leaks its token leaks one task's proposal rights, nothing more.
  This service is also the natural embryo of the future `/api/v1/*` surface (SC1).
- **Agent sessions are launched with built-in web tools disabled** and a clean environment: fresh
  workdir, env allowlist containing only the broker URL and task token — no operator secrets
  (SEC4). If a session with built-in search is ever unavoidable, it runs as a **scout** whose only
  accepted output is a URL list; a separate clean **worker** session does the evidential work
  (contamination split, F1).
- **Humans authenticate as themselves** in separate sessions; decision operations require a human
  credential, which is never present in any agent environment (HC4).
- Two write paths only, as in v1; DB roles mirror the service's checks as defense-in-depth (HC3).

---

## 2. Load-bearing mechanisms

### 2.1 Controlled content path (F1)

Models see third-party content **only as classified derivations of quarantined captures**:

1. `search` (harness-side) returns **titles + URLs only** — no snippets, no page content.
2. `capture(url)` runs the full path: compliance checks → fetch → quarantine → classification →
   derivation (§2.2, §2.7). It returns derived text only once classification clears it.
3. The intake validator rejects any claim not referencing a capture ("no capture, no claim"), so
   even a misbehaving agent cannot make un-archived content load-bearing.

Honesty note (SEC1): the model must eventually read *some* representation of hostile content;
injection is therefore **audited and contained** (archived first, constrained blast radius via
token scoping and proposal-only writes), not eliminated. Task packets instruct agents to report,
never follow, instructions found in content.

### 2.2 Fetch observations, validity, and content-addressing (F6, F9)

Every fetch attempt produces a **FetchObservation**: requested/final URL, redirect chain, TLS,
timestamp, outcome. Outcomes are deterministic where possible:

- `ok-new` / `ok-changed`: bytes hashed (sha256); new blob stored via **staging → fsync →
  finalize** (F9); capture row written in the same transaction as the observation.
- `ok-unchanged`: same (normalized URL, hash) as an existing capture → observation recorded, no
  new blob.
- `invalid`: soft-404, login/CAPTCHA interstitial, off-site redirect, empty shell — detected by
  heuristics (title/content patterns, length, auth-domain redirects). **An invalid fetch never
  refreshes anything** and dings source health.
- `failed(reason)`: network/HTTP failure; visible in run reports (HC11, FS4).

### 2.3 Identity resolution — conservative by design (F2)

Signals: alias match, official-URL match, domain overlap, fuzzy name similarity, organizer,
category. **Auto-attach happens only on:**

- a previously **human-confirmed alias** (exact normalized match), or
- a **programme-specific stable identifier**: the exact normalized official programme URL
  (full path — never the bare registrable domain; universities host many programmes per domain).

Everything else — shared domains, exact-after-normalization name collisions, high fuzzy scores —
creates a **ProposedMatch** item with the evidence for a human `rule`. Confirmed matches feed the
alias table, so auto-attach coverage grows monotonically with review (I8). Identities begin as
**ProvisionalIdentity** until first human contact (a scope ruling or match confirmation promotes
them). Merges are human decisions, recorded as reversible tombstone-redirects (HC7).

### 2.4 Two claim branches — machine proposals never displace accepted content (F4)

- **ClaimProposals** (machine branch): immutable, append-only. A newer proposal never deletes or
  supersedes anything; "latest proposal per (source, qualified field)" is merely a *view* used
  for dossier rendering. Bad extractions and stale retries can add noise but cannot remove
  support.
- **AcceptedClaims / ApprovedVersions** (human branch): created only by decisions; superseded
  only by later decisions.
- A new proposal that diverges from an accepted claim becomes a **change signal** — surfaced for
  review (and, in Bot 2, the maintenance trigger). It never touches the accepted value.

### 2.5 Qualified claims — no false atomicity (F5)

A claim's key is (identity, edition, field, **applicability**), where applicability is a
structured qualifier: track, phase, audience (grade band), condition, geography, validity
interval — all optional. Conflict detection (deterministic):

- equal qualifiers + different normalized values → **conflict object** (FS1);
- structurally intersecting qualifiers (e.g., overlapping grade ranges) with different values →
  **possible-overlap flag** for human judgment;
- disjoint qualifiers → no conflict (two track-specific deadlines coexist legitimately).

### 2.6 Evidence locators and claim-support verification (F6, F8)

Every claim proposal carries an **exact locator** into its capture: quote anchor (exact passage +
prefix/suffix context) for text; page + region for PDFs/images. Dossiers render the passage, not
a bare document link — load-bearing for the 10-minute review target (M7).

**ClaimSupportVerification** links claim → capture → locator → outcome → verifier:
`still-supports` / `passage-missing` / `no-longer-supports` / `page-invalid`. Produced by
`verify-support` tasks (agent, recorded) with human sampling via REV3. **The approval freshness
gate (M8) requires a `still-supports` verification ≤ 14 days old for every high-risk claim** —
a 200 response or unchanged hash alone refreshes nothing (an unchanged capture trivially yields
`still-supports` for locators that previously matched it; a *changed* capture forces re-anchoring
the quote). Descriptive low-risk fields use capture-level freshness plus sampling.

### 2.7 Quarantine-first sensitivity (F11)

Every capture is born **quarantined** (restricted). Deterministic classifiers (type, image
presence, known-social domains, personal-data patterns) run at intake; uncertain cases go to the
privacy contact. Only classified derivations leave quarantine; `capture` returns text only after
clearance, and returns redacted derivatives or refusal for restricted classes (HC2). Agents and
humans may **raise** sensitivity at any time; only the privacy contact may lower it. Unclassified
= restricted, always.

### 2.8 Leases with fencing (F10)

A lease grants a **generation token** (fencing token). Every mutation (capture, submit,
log-outcome) carries it; the service rejects tokens from superseded generations. Heartbeats
extend leases; max-attempt limits send repeatedly-failing tasks to `dead-letter`. **Late
submission** (lease expired): if the task was not re-leased, accept with a "late" annotation; if
it was, park both submissions as a reconciliation item — never silently drop, never blind-apply
(HC8).

### 2.9 Failure-tolerant writes (F9)

All mutating operations carry client-chosen **idempotency keys** (run + sequence): a retried
`submit` after a lost response is a no-op returning the original result. DB writes are
transactional; blob writes use staging→finalize with a reconciliation sweep for orphans; events
go through a **transactional outbox** (event exists iff the state change committed); retries are
bounded; irrecoverable items land in `dead-letter` for manual repair — visible, never silent.

### 2.10 Governor and saturation, honestly measured (F16)

- Effort model: **observed p75 review minutes per record type** (from the pilot, then rolling) —
  not the target median.
- **Reserved capacity**: a fraction (proposed 25% ⚠) held back for urgent work, corrections,
  second reviews, and `needs-more-research` bounces.
- **Priority aging**: waiting items gain priority over time, so deadline-class work cannot
  permanently starve the rest.
- Admission rule: promote from `backlog-capacity` only while projected load (p75-based, including
  expected rework) fits unreserved capacity.
- **Saturation (M2) is computed per fixed stratum**: each discovery angle is a defined, repeatable
  worklist (named organizer sites, fixed query matrix, named aggregators). "Two passes below
  three finds" applies per stratum — comparable across passes, unlike free-form agent searching.

### 2.11 Provenance graph and deletion ledger (F12)

Every derived artifact records its upstream references: derivation → capture; claim → capture +
locator (quotes embed content!); draft → claims; dossier render → everything it shows; export →
manifest of included artifacts. Deletion (EV4) is a **graph walk**: find all downstream copies
(derivations, quoted passages in claims/drafts, dossier renders, export manifests) → redact or
delete each → write **tombstones to a deletion ledger** → physically remove a content-addressed
blob only when *every* referencing capture permits it (reference counting — a blob shared by two
programmes survives a one-programme deletion, redacted at the reference level). **Restored
backups replay the deletion ledger before being exposed** (T11).

---

## 3. Conceptual data model (v2 entities)

| Entity | Purpose |
|---|---|
| Identity (programme) | Canonical name, aliases, organizer, category, scope status; `provisional` until human-touched |
| Edition | **Typed**: school-year cycle / calendar-year cycle / one-off / rolling / cohort. Stores normalized cycle key (nullable) **and verbatim source-stated label**. Unknown cycle ⇒ **distinct provisional edition ID** (never a shared "undated" bucket); provisional editions merge by human ruling (F3) |
| Event | Dated occurrence within an edition |
| Source | URL/channel per programme: role, per-fact authority hints, health, check cadence hints |
| FetchObservation | Every fetch attempt + validity outcome (§2.2) |
| Capture | Immutable archived payload: hash, fetch context, sensitivity class, quarantine state |
| Derivation | Readable text/OCR from a capture; classification-cleared; provenance-linked |
| ClaimProposal | Machine branch: qualified field value + locator(s) + confidence + run (§2.4–2.6) |
| AcceptedClaim / ApprovedVersion | Human branch: promoted content, decision-referenced, immutable versions |
| ClaimSupportVerification | claim × capture × locator × outcome × verifier (§2.6) |
| Conflict / OverlapFlag / ProposedMatch | Items requiring human judgment |
| ReviewRevision | Immutable snapshot (content hash) of exactly what a reviewer saw (§4-D) |
| Decision | Verdict/ruling: append-only, reviewer, timestamp, revision reference |
| Run | Attribution: operator, tool+model, task, time, writes (HC5) |
| WorkItem | Type, priority class, lease + generation, attempts, state |
| DeletionLedger | Tombstones + graph-walk records (§2.11) |
| EventLog | Outbox-backed audit stream; metrics are queries over it |

Reserved for Bot 2, deliberately **not** collapsed (F7, I1): FetchObservation (exists),
CaptureComparison (diff between captures), RelevanceAssessment (does the change matter),
ClaimProposal (exists). A detected change is an observation → comparison → assessment → proposal
chain, not "just a new claim".

---

## 4. Pipelines

### A — Seed ingestion (once)
1. Parse seed file → mentions (ImportRun recorded).
2. Identity resolution (§2.3) — within-seed duplicates surface as ProposedMatches.
3. Scope triage: rule-based obvious-in → `in`; agent `scope-assess` proposals; `uncertain` →
   scope owner. Nothing silently dropped.
4. Emit `research-programme` work items with priority classes.

### B — Research & onboarding (one agent task per candidate)
Agent (inside the task, clean session): locate sources → register → `capture` each evidential URL
→ read **derivations only** → emit qualified claim proposals with quote locators + edition
attribution (typed, F3) → PT draft from own claims (gaps flagged, never invented) → self-report
uncertainties, conflicts, sensitivity raises, possible duplicates.
Harness (on submit): fencing + idempotency checks (§2.8–2.9) → validated intake ("no capture no
claim", locator resolves against the derivation, schema) → conflict/overlap detection (§2.5) →
completeness score → ready check.

### C — Discovery (strata, budget-capped)
Fixed strata (F16): C1 organizer-ecosystem worklist · C2 fixed query matrix (via harness `search`,
URLs only) · C3 named aggregators · C4 cross-references mined from existing derivations.
Every mention → identity resolution → scope triage → `backlog-capacity` (promotion only via the
governor). Mention evidence at this stage is the locator of where it was seen — content claims
require Pipeline B.

### D — Review (rolling; humans)
1. Batch assembly by priority → dossier rendered → **ReviewRevision minted** (hash of exact
   claims, conflicts, draft, freshness state shown) (F8).
2. Verdict references the revision. If the candidate head moved since minting → verdict refused
   as stale, dossier re-rendered (T6). Session caps: the tool warns at the REV4 limit and
   requires an override note to continue (⚠ soft-enforcement choice).
3. Verdicts: approve / approve-with-corrections (per-field, → M6) / reject / park-editorial /
   needs-more-research (→ B with notes, consumes reserved capacity).
4. **Approval gate:** every high-risk claim has `still-supports` verification ≤ 14 days (§2.6);
   open conflicts require explicit override notes (REV2); every Nth approval → independent
   second look (REV3).
5. Promotion: AcceptedClaims + ApprovedVersion written with decision + revision references;
   priors retrievable (HC7).

### E — Urgent work (live from day 1; F13)
Intake open to all team members; **ownership and routing are role-bound**: privacy/rights →
privacy contact **only**; wrong-info/broken-link → operation owner assigns. Workflow for
corrections:

```
 reported → triaged (owner + ack) → contained → investigated → corrected (new proposal)
         → reapproved (human) → verified (support-verification) → closed
```

- **Containment is immediate on triage**: the record is flagged and excluded from approved-only
  exports (rollback/unpublish, T10) before investigation starts.
- Latency targets (⚠ confirm): acknowledge < 1 business day; containment same-day; high-risk
  correction reapproved < 3 business days.
- Privacy deletions additionally run the graph-walk procedure (§2.11) with ledger + backup-cycle
  verification (FS5).

### F — Handoff & retirement (continuity-gated, F18)
Freshness sweep (M8 across the approved set) → export/reimport + restore drills (incl. ledger
replay, T11) → **per-claim coverage check**: every accepted high-risk claim has either a
checkable source with cadence + expected announcement window + next-due-date, or a named manual
owner → metrics report → **credentials are revoked only after**: a named maintenance owner has
completed the first manual sweep; the next sweep is scheduled; urgent intake tested end-to-end;
active leases drained; open conflicts/incidents formally transferred.

---

## 5. State machines (v2, F17)

**Candidate/programme** — capacity, scope, and editorial holds are distinct states:

```
found ─► awaiting-scope ─► out | uncertain(→human) | in
                                                     │
                     backlog-capacity ◄── governor ──┤
                          │ promote                  ▼
                          └────────────────────► queued ─► researching ─► ready-for-review
                                                    ▲          │(fail×N)        │
        needs-more-research ◄───────────────────────┘      dead-letter          ▼
                 ▲                                                          in-review
                 │                     ┌────────────────────────────────────────┤
                 │                     ▼               ▼           ▼            ▼
                 └──────────── stale-review      approved     rejected    parked-editorial
                                                    │                          │
                                                    ▼                          ▼ (human)
                                              in-correction ──► reapproval  reopened ─► queued
also: duplicate-pending ─► merged | distinct     ·     blocked(reason) from any active state
```

**ClaimProposal:** `proposed` (immutable; only ever *referenced* or ignored).
**AcceptedClaim/ApprovedVersion:** `active → superseded-by-decision`.
**WorkItem:** `open → leased(gen N) → submitted | expired(→open, gen N+1) | dead-letter`;
late submits → reconciliation (§2.8).
**Capture:** `quarantined → classified` (sensitivity may only rise except by privacy contact);
tombstoned via ledger only.

---

## 6. Interface contracts

**Agent surface** (task-scoped token; proposals only):

| Operation | Notes |
|---|---|
| `claim-task` → packet + lease(gen) + token | starts run attribution |
| `search(query)` → titles + URLs only | §2.1; harness-side execution |
| `capture(url)` → capture id + cleared derivation | full controlled path §2.1–2.2, §2.7 |
| `context(identity)` → existing claims/sources/aliases (non-sensitive) | idempotent enrichment |
| `submit(payload, idempotency-key, gen)` | validated intake; fencing; retry-safe |
| `log-outcome(observation)` | FetchObservations from the agent's perspective, failures included |

**Human surface** (per-person credential; separate sessions):

| Operation | Notes |
|---|---|
| `inspect(programme)` | HC1: current content, editions, sources, claims+evidence, decisions, history — one view (F14) |
| `review-batch` / `verdict(revision-id, …)` | Pipeline D; stale-revision refusal; session-cap warnings |
| `rule(…)` | scope, ProposedMatch confirm/deny, conflict resolution, provisional-edition merges |
| `add-evidence(file/note, classification)` | manual path for social screenshots, correspondence notes — same quarantine pipeline (F14, EV2) |
| `urgent(type, …)` | Pipeline E intake |
| `classify(capture, class)` | privacy contact; the only downgrade path |
| `export(approved-only)` | HC6: approved versions only, manifest recorded (§2.11) |

SEC6: all parsing/derivation of downloaded files runs in an isolated, resource-limited subprocess
of the service; parser crashes → `invalid` observations, contained (F14).

---

## 7. Dossier blueprint (unchanged order, two additions)

As v1 — uncertainty first (REV2): header · **⚠ needs-your-judgment** (conflicts, overlap flags,
undated/provisional editions, ProposedMatches, sensitivity raises) · proposed record (each value
with its **rendered quote passage**, not a bare link) · edition status · sources · evidence
appendix · provenance footer · verdict instructions. Additions: the **ReviewRevision hash** in
the header, and per-claim freshness/verification status inline.

---

## 8. Storage and recovery

Content-addressed blob store with staging→finalize (§2.9); quarantine and restricted classes in
separately-permissioned roots (§2.7); DB dump + blob sync on one schedule; restore drill =
restore → referential integrity check → **deletion-ledger replay** → only then expose (M9, T11).

---

## 9. Division of work (delta from v1)

Additions to the deterministic column: fetch validity heuristics, fencing/idempotency, quarantine
routing, locator resolution, revision minting, graph-walk deletion, governor v2 arithmetic.
Additions to AI: support-verification proposals, quote-anchor extraction. Humans additionally:
ProposedMatch confirmations, provisional-edition merges, sensitivity downgrades (privacy contact
only), correction reapprovals.

---

## 10. Task packets

`research-programme` · `scope-assess` · `discovery-pass(stratum)` · `dedup-assess(pair)` ·
`verify-support(claims)` (F6) — each with goal, context, SEC1 injection notice, output contract,
stop conditions from pilot usage data. All packets forbid free browsing; the packet lists the
only permitted tools (§1).

---

## 11. Metrics and audit

As v1 (event-log queries), plus: verification coverage of high-risk claims, containment latency
(E), reconciliation/dead-letter counts (F9–F10), quarantine dwell time (F11), per-stratum
discovery yield (F16).

---

## 12. What Bot 2 inherits

Reusable as-is: controlled content path, FetchObservations + validity, identity/alias machinery,
two-branch claim model (change signals are already maintenance triggers), support verification,
quarantine/EV machinery, provenance graph + deletion ledger, governor, event log. Bot 2 adds the
reserved concepts: CaptureComparison and RelevanceAssessment between observation and proposal
(F7). Retired with Bot 1: seed ingestion, bootstrap-scale discovery strata, dossier batch cadence.

---

## 13. Acceptance tests (edge cases the implementation must pass)

| # | Scenario | Must hold |
|---|---|---|
| T1 | Two agents concurrently discover the same programme | One identity; ProposedMatch or alias attach; no duplicate (§2.3, §2.8) |
| T2 | Lease expires mid-task; agent submits late | Reconciliation item; nothing lost, nothing blind-applied (§2.8) |
| T3 | Client loses response after successful submit, retries | Idempotency key → no duplicate effect (§2.9) |
| T4 | Two programmes on one university domain | No auto-merge; domain is only a signal (§2.3) |
| T5 | Track-specific deadlines differ | Qualified claims; no false conflict (§2.5) |
| T6 | Source changes while dossier is open | Stale ReviewRevision → verdict refused, re-render (§4-D) |
| T7 | Recheck hits a soft-404/login page | `invalid` observation; claim NOT refreshed; source health dinged (§2.2, §2.6) |
| T8 | Social-post evidence needed | Human `add-evidence` path through quarantine; agents never scrape social (SEC9) |
| T9 | Privacy deletion of a blob referenced by two programmes | Reference-level redaction; blob survives until all references permit; ledger written (§2.11) |
| T10 | Approved deadline reported wrong | Containment excludes it from exports same-day; correction → reapproval workflow (§4-E) |
| T11 | Backup restored after a deletion | Ledger replayed before exposure; deleted content stays deleted (§8) |

---

## 14. Sign-off items (⚠) and deferred details

**Needs your OK:** harness-as-service + broker (replaces v1's credential-holding CLI); REV4 cap
as warn+override (vs. hard lock); 25% reserved capacity; correction latency targets (§4-E);
support-verification scope (high-risk mandatory, sampled elsewhere); 90-day deadline-soon window;
discovery strata definitions (worklists to be drafted in P0).

**Deferred to implementation:** schema/DDL, similarity thresholds (tuned in P0), quote-anchor
matching details, dossier file format, broker transport (local socket vs. HTTPS), hosting
specifics, library choices.
