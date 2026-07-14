# BOT1-PLAN.md — Initial Population: Plan, Exit Criteria, Cutover

Implementation plan for the population phase decided in `decisions/ADR-0001`. Everything here must
satisfy `PROBLEM.md` (invariants, scenarios, metrics) and `REQUIREMENTS.md` (HC/SEC/EV/REV/DH).
Detailed technical design (schema, write surface, dossier template, prompts) belongs to a
`SOLUTION.md` that follows this plan — not here.

## Mission

Within ~1 month (August 2026), take the seed list (< 50 entries) plus targeted discovery and
produce a **human-approved, evidence-backed, PT-first catalogue** sized to actual review capacity,
while leaving behind the assets the maintenance operation needs. Then retire the bot.

## Planning constraints (from the baseline, PROBLEM.md §2)

- **Review capacity is the bottleneck:** 24–45 total review hours ⇒ at the M7 target
  (≤ 10 min median/record) the approved set is bounded at roughly **145–270 records**, and less if
  August vacations bite. Everything else scales to this.
- **Strategy consequences:**
  1. Optimize **review-minutes-per-record** (dossier quality, uncertainty surfacing) over scrape
     volume.
  2. **Prioritize by deadline proximity and seed membership**: seed entries and opportunities with
     application windows opening Sept–Nov 2026 go through review first.
  3. **Discovery may over-collect internally** (I7): candidates beyond the review budget are
     recorded internally and parked — never silently dropped, never auto-published.
  4. Review runs **rolling from week 1**, not as a big bang at the end (FS8, R6).

## Deliverables (the handoff contract)

1. Populated shared Postgres: approved records + parked internal candidates, claims with evidence
   links, decisions, run history.
2. Evidence archive (raw captures + derived text) with sensitivity classes and provenance.
3. **Source registry** per programme: URLs/channels, role, observed per-fact authority hints,
   last-checked timestamps, observed health — the maintenance operation's starting worklist.
4. Stable identities + dedup keys, validated against real data (DH4).
5. Reusable Python modules: fetch/compliance layer (SEC5–SEC9), archiver, text extraction,
   validation, identity/dedup, controlled write surface.
6. Metrics report (M1–M10 actuals) + decision-log updates + retirement note.
7. Bot 2 cutover document (conditions below, with dates and owners filled in).

## Phases and gates

**P0 — Foundations & pilot** (days 1–5)
Postgres + automated backups; **restore drill passes (M9)**; schema draft; vocabulary/identity
validation against 10–15 representative seed records (gate: identity model signed off — R2);
controlled write surface with role separation (HC3/HC4/SEC3); sensitivity classification at intake
(EV1); urgent-work fast path exists (HC12); **pilot: 5 seed programmes end-to-end** including
dossier review by ≥ 2 reviewers.
*Gates:* restore drill ✓; median pilot review ≤ 10 min (else iterate dossier before scaling — D6
validation); usage consumption per programme measured (D3 validation); storage per programme
measured (D7 validation).

**P1 — Seed ingestion** (week 1)
All seed rows → candidates with identities; duplicates measured (M5).
*Gate:* M1 ingestion ≥ 95%; scope edge-rulings confirmed by scope owner (REV1).

**P2 — Research & evidence** (weeks 1–3, overlapping)
Agent runs per candidate, batched by priority class: capture → claims → PT draft → conflicts
surfaced. Edition-awareness enforced: claims dated to a cycle; "current" requires current-cycle
evidence (FS2).

**P3 — Discovery** (weeks 2–3)
Passes over organizer ecosystems and search; everything recorded internally; promoted into P2 only
within remaining review budget.
*Exit:* M2 saturation (2 consecutive passes < 3 new in-scope candidates) **or** review budget
exhausted — whichever first; log which one it was (no silent truncation).

**P4 — Rolling review** (weeks 1–4)
Dossier batches to reviewers; corrections tracked per field (M6); second-look sampling on
high-risk claims (REV3); session caps (REV4); approvals recorded by reviewer credentials.

**P5 — Handoff & retirement** (week 4–5)
Freshness gate: re-check high-risk claims whose evidence is older than 14 days (M8); export/
reimport drill (HC9); source-registry completeness check; metrics report; cutover document;
retire the bot (archive code, revoke agent credentials).

## Exit criteria (population is "done" when all hold)

1. M1 ≥ 95% seed coverage; M3 ≥ 90% critical-field completeness; M4 = 100% claim–evidence
   coverage on approved records.
2. M2 discovery saturation reached or budget-capped (explicitly logged which).
3. M5 < 2 duplicates/100 at review; M6 correction rate reported (target < 20% post-calibration).
4. M8 freshness gate passed for every approved record at handoff.
5. M9 restore **and** export/reimport drills passed; M10 = 100% classified / 0 default-path
   sensitive reads (audited).
6. Handoff deliverables 1–7 accepted by the operation owner (REV1).

## Bot 2 cutover conditions

The maintenance gap is this plan's biggest risk (ADR-0001 R1): the Sept–Nov announcement wave
starts immediately after population. Rules:

- **Hard rule:** nothing is shared beyond the team ("published for reliance") unless an active
  maintenance answer covers it.
- **Interim cover (Bot 1.5):** until the maintenance operation exists, a scheduled **manual
  staleness sweep** (weekly, prioritized by deadline proximity, using the source registry) is the
  maintenance answer of record. It reuses the fetch/archive modules; results land as check
  outcomes (DH5).
- **Cutover triggers — whichever comes first:**
  (a) any real tester/user reliance on published content;
  (b) > 50 approved records with deadlines inside the next 60 days;
  (c) 1 September 2026 (calendar backstop, before the wave);
  (d) population exit criteria met.
  On trigger: maintenance MVP design starts, scoped first to **staleness detection + correction
  intake** for approved records (the two workflows the wave stresses).

## Design checklist (brief's collaborator questions → where answered)

| Brief question | Answered in |
|---|---|
| 1 dividing evidence / working / approved / operational history | SOLUTION.md schema (per I1, DH1, DH5) |
| 2 tightening from bootstrap to reliance | PROBLEM.md §5 triggers + REQUIREMENTS phase columns |
| 3 workflows differing operationally | This plan (P1–P4) + maintenance design later |
| 4 sources expressing authority/cadence/health/relevance | Source-registry design in SOLUTION.md (deliverable 3) |
| 5 deterministic / AI / human boundary | SOLUTION.md, under PROBLEM.md §10 and M6/M7 measurement |
| 6 source changes → reviewable changes without threatening reviewed content | Maintenance design (enabled by claim-level evidence links) |
| 7 urgent changes, conflicts, monitor failures, automation bias | HC12 path now; REV2; full treatment in maintenance design |
| 8 honest-but-usable provenance granularity | Dossier template + claim model in SOLUTION.md, validated by M7 |
| 9 recurring/absent editions, translation staleness | DH4/DH6 now; behavior in maintenance design |
| 10 concepts needed now vs. later | This plan's not-building list + ADR revisit triggers |

## Not building in this phase

Public website; admin UI beyond dossier mechanics; monitoring/alerting system (beyond run reports
and the manual sweep); EN translation pipeline; organizer self-service (Folhas D071); workflow/
queue machinery beyond the urgent fast path (QC: no premature CMS).

## Risks (operational)

| Risk | Mitigation |
|---|---|
| August reviewer availability | Rolling review; published-set flexes (park, don't rush) |
| Usage limits under batch load (D3) | P0 measurement; batch sizing; two subscriptions spread load |
| Seed file late or messier than expected (D4) | P0 uses any 10–15 confirmed entries; consolidation counted as work |
| Dossier review > 10 min (D6) | P0 gate forces dossier iteration before scale |
| Hostile content / injection (FS7) | SEC1–SEC8 enforced by the write surface + capture-first |
| Storage/privacy burden of snapshots (D7) | P0 measurement + EV matrix |

## Open engineering questions → SOLUTION.md

Schema details; write-surface mechanism (constrained CLI vs. MCP server vs. DB roles — must
satisfy HC3/SEC3 regardless); dossier template; identity-key construction; evidence storage layout
(Postgres + filesystem/object store); dedup similarity method; agent task templates; Postgres
hosting choice.
