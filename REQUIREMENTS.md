# REQUIREMENTS.md — Folhas Catalogue Operation

Testable requirements for the population phase (Bot 1) and, where noted, the later maintenance
operation. Derived from the brief's settled constraints and hard acceptance criteria, plus the
gaps identified in review (security, retention, accountability). Problem context and metric
definitions (M1–M10) live in `PROBLEM.md`; scenario IDs (FS1–FS10) refer to its §11.

**No criterion is optional.** Where the brief's criteria read as "live-operation" concerns, this
document defines the **bootstrap-phase test** that still applies during population. Phase
strengthening notes describe what tightens once reliance begins (PROBLEM.md §5 triggers).

---

## 1. Settled constraints (SC)

| # | Constraint (from the brief) | Working implication |
|---|---|---|
| SC1 | DRF is the accepted v1 API framework (Folhas ADR-0007); agent capability should use the shared `/api/v1/*` surface, not a duplicate side API | No backend exists yet (decision D1). The bot's controlled write surface is a stand-in; schema and permissions must be liftable behind a DRF API without re-modeling (ADR-0001 migration section) |
| SC2 | Locally run LLM agents are first-class workers for initial population and evidence research | Agents get first-class, *constrained* interfaces — not scraped-together DB access (see SEC) |
| SC3 | Folhas staff own editorial publication (D070); organizer self-management is a future possibility (D071) — organizer/user input is a signal, not an edit | External input lands as candidates/signals only |
| SC4 | Humans own publication and final editorial trust; machine output cannot independently publish | See HC4; also REV requirements — the gate must be effective, not ceremonial |
| SC5 | Evidence and accepted editorial decisions are durable even while catalogue projections may be rebuilt | Append-only or equivalent for evidence + decisions; rebuild operations must not touch them (HC7) |
| SC6 | Portuguese is operationally first; contracts and models stay language-aware | PT drafts even from EN sources; language recorded per evidence item and per content field (DH2) |
| SC7 | Sensitive evidence is protected structurally | Not a convention — enforced by storage/access design (HC2, EV) |
| SC8 | Internal tracking is separate from publication | Duplicates, weak/out-of-scope candidates, unpublished programmes remain internally recorded and are never publishable by default (I7) |

---

## 2. Hard criteria with bootstrap-phase acceptance tests (HC)

| # | Criterion | Bootstrap acceptance test (Given / When / Then) | Once reliance begins |
|---|---|---|---|
| HC1 | Staff and authorized tools can inspect scoped programmes with current content, editions/events, sources, relevant history, permitted evidence | **G** any onboarded programme **W** a staff member queries it **T** one view yields: current proposed/approved content, editions/events, registered sources, claims with evidence links, decisions, and run history — without touching restricted blobs | Plus change history and public-version lineage |
| HC2 | Sensitive evidence is withheld/redacted by default from unauthorized read paths, **including agent-facing paths** | **G** a capture classified sensitive (e.g., poster with a minor's photo) **W** an agent or non-privileged reader requests it via default paths **T** blob access is denied or a redacted derivative is served, and the attempt is logged | Public paths additionally never serve raw captures |
| HC3 | Authorized local agents can add evidence and submit structured work **without unrestricted database writes** | **G** an agent holding agent credentials **W** it submits captures/claims/drafts through the write surface **T** writes succeed only via validated intake; direct UPDATE/DELETE on decisions/approved content and any DDL are refused at the permission layer and logged | Same surface moves behind `/api/v1/*` (SC1) |
| HC4 | Agent credentials cannot publish public content | **G** agent credentials **W** any state transition to approved/publishable is attempted **T** it is impossible by permission (not by convention), regardless of prompt content (FS7) | Identical; add public-site publishing paths |
| HC5 | Machine work is attributable to run, operator, tool/model, time, supporting sources | **G** any machine-written row **T** run id, operator, tool+model(+version), timestamp, and source references are non-null and queryable; **G** a dossier claim **T** its producing run is identifiable | Identical |
| HC6 | Public users cannot see unapproved working content while a new version is prepared | **G** the publishable export/projection **W** generated **T** it contains only human-approved content; working drafts are structurally excluded (bootstrap: "publishable export" = anything shared beyond the team) | Full working/approved version separation on the live site |
| HC7 | Prior approved content is recoverable; broad operations cannot lose durable evidence or accepted decisions | **G** an approved record later edited or a schema migration/rebuild executed **T** the prior approved state, all evidence, and all decisions remain retrievable; destructive bulk operations on evidence/decision stores are technically prevented | Plus retention policy execution |
| HC8 | Concurrent human or agent work cannot silently overwrite newer changes | **G** two writers touch the same programme **W** the second commits against a stale read **T** the conflict is detected (versioning/optimistic locking) and surfaced; no last-write-wins on reviewed content (FS6) | Identical, plus editor-facing merge flows |
| HC9 | Binary evidence and relational metadata have backup, retention, and export/reimport paths | **G** the running system **T** automated backups cover blobs + database consistently; a restore drill and an export/reimport drill have succeeded (M9) before scale-up | Retention policy enforcement per EV matrix |
| HC10 | Repeated checks and batch reruns avoid unnecessary duplicates where stable identities exist | **G** the same seed entry or source processed twice **T** exactly one programme identity exists; the rerun attaches new runs/evidence/claims to it; duplicate rate tracked (M5, FS10) | Same for monitoring reruns |
| HC11 | Monitoring failures are observable; a broken monitor cannot silently create false confidence in freshness | **Bootstrap form:** **G** a fetch/agent run fails or a source is unreachable **T** the failure is recorded and visible in run reports; a programme with failed research cannot appear "checked/complete"; check outcomes (incl. "no change") are recorded distinctly from silence (FS4) | Full monitor-health surface: last-success age per source, failing monitors dashboarded |
| HC12 | Urgent correction and high-risk-change work can be prioritized instead of waiting in an ordinary queue | **Bootstrap form:** **G** an urgent issue (privacy request, reported wrong deadline) is filed on day N **T** a documented fast path exists: the item is flagged, preempts routine onboarding, and its resolution is recorded (FS5, FS9) | Formal priority classes with latency targets |

---

## 3. Agent and pipeline security (SEC)

Local LLM agents consume hostile, third-party content on operator machines. Constrained DB writes
(HC3) address one risk; the rest:

- **SEC1 — Untrusted content.** All fetched content (HTML, PDFs, images, feeds) is data, never
  instructions. Agent workflows must assume prompt injection: extraction outputs are validated
  against schema; free-text fields are bounded; no fetched content can cause an agent to acquire
  new capabilities, change targets, or alter other records (FS7).
- **SEC2 — Capture before interpretation.** Raw capture is archived before any model reads it, so
  injection attempts and parsing failures are auditable after the fact.
- **SEC3 — Least-privilege credentials.** Agent credentials: write via intake surface only; no
  approval transitions (HC4); no reads of restricted evidence (HC2); no DDL. Reviewer credentials
  are distinct from agent credentials; approval requires reviewer credentials.
- **SEC4 — Secret hygiene.** Agent processes must not hold operator personal secrets (email, cloud
  accounts, SSH keys) beyond the scoped bot token; run environments are isolated from personal
  credential stores to the extent the harness allows, and this limitation is documented for
  operators.
- **SEC5 — Egress control.** The fetch layer refuses private/link-local address ranges and
  non-http(s) schemes (SSRF); redirects are followed to a bounded depth with the final URL
  recorded.
- **SEC6 — Malicious files.** Downloaded files are size- and type-limited, never executed, and
  parsed with hardened/isolated tooling; parser crashes are contained and logged as check failures.
- **SEC7 — Source spoofing.** Evidence records the full fetch context (requested URL, final URL,
  redirect chain, TLS validity, timestamp). Lookalike domains for official sources are flaggable;
  "official" is an assessed attribute, not an assumption.
- **SEC8 — Auditability of machine behavior.** Every run logs sources touched and writes made
  (HC5), sufficient to reconstruct what an injected or malfunctioning agent did.
- **SEC9 — Fetch compliance.** Respect robots.txt, honest User-Agent identifying the project,
  conservative rate limits, public pages only, no login walls, no ToS-violating automated capture
  of social platforms (social channels are registered as sources with manual-check role).

---

## 4. Evidence retention and access (EV)

Resolves the tension between evidence durability (SC5) and data minimization (I6): **durability
applies to evidence we are entitled to keep; minimization governs what we capture and who can see
it.**

- **EV1 — Classification at capture.** Every capture gets a sensitivity class at intake time
  (before broad availability), not retroactively. Unclassified ⇒ treated as restricted. The
  *capturing* run inevitably reads content once; protection means sensitive material does not
  propagate to other agents, runs, or readers by default.
- **EV2 — Class matrix.**

| Evidence class | Capture policy | Default access | Retention | Deletion/redaction path |
|---|---|---|---|---|
| Official public pages/PDFs, no personal data | Capture freely | Team + agents | Indefinite (verification archive) | n/a |
| Pages/PDFs with incidental personal data (names, contacts) | Capture; minimize where practical | Team only; agents get redacted derivative | While programme is catalogued | Redact derivatives; restrict raw |
| Posters/images possibly showing identifiable people incl. minors | Capture only if evidential value; prefer text extraction | Restricted (named humans) | Purpose-bound; review at handoff | Delete raw + derivatives + backup propagation within SLA (FS5) |
| Social-platform content | No automated capture (SEC9); manual screenshot by humans if needed | Restricted | Purpose-bound | Same as above |
| Newsletters (team-subscribed) | Store the issue if evidential | Team | While relevant | Standard |
| Private correspondence | **Never captured by agents.** Humans may record factual notes, not verbatim content | Team | Note-level only | Edit/delete notes |
| Derived text/OCR/summaries | Follows source class; derivation link mandatory | Per source class | Follows source | Redaction of derivatives independent of raw |
| Manual staff notes | Authored | Team | Indefinite unless flagged | Author-editable |

- **EV3 — Copyright.** Captures are an internal verification archive, never republished. The
  public catalogue carries links plus Folhas-authored PT summaries — no reproduced source text
  beyond quotation norms, no reposted images.
- **EV4 — Deletion requests.** A GDPR-style deletion/redaction request is handled as urgent work
  (HC12): identify all copies (raw, derivatives, backups), delete/redact within a defined SLA
  (proposed: 30 days incl. backup cycle ⚠ confirm), record the action without retaining the
  removed content.
- **EV5 — Backups include restricted evidence** but inherit its access restrictions; restore
  drills must not widen access.

---

## 5. Review integrity and accountability (REV)

- **REV1 — Named roles before the first approval batch.** Explicit assignment (may be the same few
  people wearing labeled hats, but per-decision-type accountability is explicit):

| Role | Owns |
|---|---|
| Scope owner | In/out rulings, edge cases (PROBLEM.md §9) |
| Privacy contact | Sensitivity classifications, deletion requests (EV) |
| Reviewers | Claim verification, record approval |
| Operation owner | Handoff acceptance, exit-criteria sign-off (BOT1-PLAN) |

  ⚠ Assignments pending (PROBLEM.md §14.3).
- **REV2 — Anti-rubber-stamping by construction.** The review package must show, per critical
  claim: value, evidence link(s), source authority context, agent-reported confidence/uncertainty,
  and any conflicts — such that *approving without looking is harder than looking*. Approving a
  record with open conflicts requires an explicit override note (FS1).
- **REV3 — Second-look sampling.** High-risk claims (deadlines, eligibility, registration links)
  on approved records are sampled for independent second review (proposed: 1 in 5 records early,
  relaxing as M6 correction rate stabilizes ⚠ confirm). Reviewer disagreement escalates to the
  scope owner and is recorded.
- **REV4 — Workload cap.** Review sessions are capped (proposed: ≤ 90 min or ≤ 12 records per
  sitting ⚠ confirm) — M7 pressure must not produce fatigue-approval.
- **REV5 — Corrections are measured.** Reviewer corrections feed M6 per field type, tuning where
  machine output is trustworthy vs. where human attention concentrates.

---

## 6. Data-handling requirements (DH)

- **DH1 — Claim → approval promotion.** The data model distinguishes claims (with provenance) from
  approved content (with decision reference) (I2). Conflicting claims about the same field coexist
  until a human resolves them (FS1).
- **DH2 — Language.** Source language recorded per evidence item; published drafts PT-first (SC6);
  original-language values retained alongside translations; EN publication deferred, not precluded.
- **DH3 — Time.** Timestamps in UTC; deadline-type facts carry the Europe/Lisbon civil time they
  were announced with (a "23:59" deadline is local civil time, not UTC); date-only facts remain
  date-only rather than being coerced to instants.
- **DH4 — Identity shapes.** Identities support recurring, one-off, rolling, multi-track, and
  pipeline-shaped opportunities; edition absence is representable (FS2, FS3); identity keys and
  vocabulary are validated against real seed records before being made durable (PROBLEM.md §13).
- **DH5 — Check outcomes.** Routine check outcomes ("no change", "changed but irrelevant",
  "fetch failed") are recorded as queryable operational records with timestamps — distinct from
  programme evidence, never silently dropped (HC11), and usable as source-health history.
- **DH6 — Two freshness timestamps** per record and per high-risk claim: last-changed and
  last-checked (PROBLEM.md §8), never conflated in storage or display.

---

## 7. Evaluation qualities (QC)

Dimensions on which the operation is judged (from the brief) — used to evaluate design proposals,
not as pass/fail gates: trust & coverage; traceability & freshness; editor usability & attention;
automation quality (deterministic and AI each used where reliable, measurable, cost-effective);
privacy & rights; recoverability & health; complexity & evolution (no premature CMS machinery, but
recurring editions, bilingual maintenance, review roles, queues, notifications, later assignment
must remain possible).

---

## 8. Traceability

| Failure scenario | Covered by | Measured by |
|---|---|---|
| FS1 conflicting deadlines | DH1, REV2 | M6 |
| FS2 stale official page | DH4, DH6 | M8 |
| FS3 skipped edition | DH4 | — (maintenance-era metric) |
| FS4 moved/dead URL | HC11, SEC7 | M9-adjacent run reports |
| FS5 privacy deletion | EV1, EV4, HC12 | M10 |
| FS6 concurrent edits | HC8 | — |
| FS7 hostile content | SEC1–SEC8, HC3, HC4 | audit logs |
| FS8 review staleness | DH6, M8 gate | M8 |
| FS9 urgent correction in bootstrap | HC12 | resolution latency |
| FS10 rerun duplicates | HC10, DH4 | M5 |

Every HC has a bootstrap-phase test (§2); none is deferred. Phase strengthening follows the
reliance triggers of PROBLEM.md §5.
