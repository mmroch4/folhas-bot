# DECISIONS.md — Decision Log

Every project decision with owner, source, rationale, validation status, and revisit trigger.
Architecture-level decisions are elaborated in ADRs (this directory); this log is the index and
provenance record. The verbatim Q&A that produced most of these is in the appendix.

Status legend: **accepted** (in force) · **pending-validation** (in force, but an explicit check
is scheduled) · superseded/rejected (none yet).

| ID | Decision | Owner | Source | Date | Status | Validation | Revisit trigger |
|---|---|---|---|---|---|---|---|
| D0 | Two deliverables: an initial-population bot (built now, retired after population) and a separate maintenance operation (built later) | Miguel / treetree2 | Kickoff instruction | 2026-07-14 | accepted | Risks and mitigations in ADR-0001 | Bootstrap exceeds ~2 months; or reliance begins before any maintenance answer exists |
| D1 | No backend exists; the bot owns its database, which later seeds/becomes the Folhas catalogue | Miguel | Q&A r1-q1 | 2026-07-14 | accepted | Confirmed no existing system worth integrating (team statement) | Folhas DRF backend work starts during bootstrap |
| D2 | Catalogue scope: students of ensino básico + secundário in Portugal; national and international opportunities accessible to them | Miguel | Q&A r1-q2 | 2026-07-14 | pending-validation | Edge rulings table (PROBLEM.md §9) awaiting confirmation | Seed review reveals scope doesn't match team intent |
| D3 | LLM workers are `claude` (Claude Code) and/or `codex` CLI agents run locally under existing team subscriptions | Miguel | Q&A r1-q3 (verbatim in appendix) | 2026-07-14 | pending-validation | **Pilot must measure usage-limit consumption per programme.** Note: "near-zero marginal cost" was an author inference, NOT established — subscriptions have usage caps | Pilot shows limits block batch throughput; or subscription terms change |
| D4 | Seed input: a single file with < 50 known opportunities, provided by the team | Miguel | Q&A r1-q4 + r3-q2 | 2026-07-14 | pending-validation | Pending receipt of the actual file | File differs materially in size/shape |
| D5 | Shared state lives in a shared Postgres server all operators/agents use | Miguel | Q&A r2-q1 | 2026-07-14 | pending-validation | Hosting choice + backup regime undecided; restore drill required early (M9) | Operation turns out single-operator in practice; hosting unavailable |
| D6 | Review flow: per-programme file dossiers (rendered projections of DB truth); approval decisions recorded in the DB by humans | Miguel | Q&A r2-q2 | 2026-07-14 | pending-validation | Pilot batch must achieve median review ≤ 10 min/programme (M7) | Pilot review time blows the capacity budget → redesign dossier or build a review UI |
| D7 | Evidence depth: full snapshots (archived HTML, PDFs, screenshots + extracted text) linked per claim | Miguel | Q&A r2-q3 | 2026-07-14 | pending-validation | Storage volume measured in pilot; governed by retention/access matrix (REQUIREMENTS.md §4) | Storage/privacy burden outweighs verification value for a class of evidence |
| D8 | Harness stack: Python | Miguel | Q&A r2-q4 | 2026-07-14 | accepted | Low risk; aligns with future DRF ecosystem (SC1) | — |
| D9 | Population window ~1 month (August 2026); catalogue size bounded by review capacity (2–3 reviewers × few h/wk); work prioritized by upcoming-deadline relevance | Miguel | Q&A r3 (baseline) | 2026-07-14 | accepted | Capacity arithmetic in PROBLEM.md §12; August-vacation risk flagged in BOT1-PLAN | Reviewer availability collapses; timeline slips past September announcements wave |

**Author-inference corrections applied during the 2026-07-14 external review:** (a) the marginal-
cost claim under D3 downgraded to pending measurement; (b) named Python libraries removed from
problem/requirements documents — library choices belong to the implementation plan; (c) criteria
HC11/HC12 restored to mandatory with bootstrap-phase tests (they had been labeled "light").

---

## Appendix — verbatim Q&A record

Interactive Q&A between Claude (drafting collaborator) and Miguel (treetree2), 2026-07-14, in the
project's Claude Code session. Options offered are omitted for brevity; answers are verbatim.

### Round 1 (problem fundamentals)

1. **Q:** Where should the initial-population bot save its output — does the Folhas DRF backend
   (`/api/v1/*`) already exist?
   **A:** "No backend yet — bot owns its DB"
2. **Q:** Exactly which opportunities are in scope for the initial catalogue population?
   **A:** "PT school students, nat + intl"
3. **Q:** The brief says "locally run LLM agents" are first-class workers. What should this bot
   actually use for parsing, extraction, and Portuguese drafting?
   **A:** "since we have openai and claude subscription we want to use claude and codex locally on
   our machines (running `claude` and/or `codex` for instance)"
4. **Q:** What does the bot start from on day one?
   **A:** "Existing list you'll provide"

### Round 2 (operational decisions)

1. **Q:** Where should the bot's database live during the population phase, given several
   people/agents may work at once?
   **A:** "Shared Postgres server"
2. **Q:** How will Folhas staff review and approve what the bot produces?
   **A:** "File dossiers per programme"
3. **Q:** How much raw evidence should the bot archive for each record/fact?
   **A:** "Full snapshots"
4. **Q:** Language/stack preference for the bot harness (DB, fetching, orchestration)?
   **A:** "Python"

### Round 3 (empirical baseline, prompted by external review)

1. **Q:** Why is the catalogue thin today — what has actually been the constraint so far?
   **A (multi-select):** "Never systematically attempted, Research/extraction effort, Review
   capacity"
2. **Q:** Roughly how big is the seed list you'll provide, and in what shape?
   **A:** "< 50 entries, one file"
3. **Q:** Who will review the dossiers during population, and with roughly how much time?
   **A:** "2–3 people, a few hrs/week each"
4. **Q:** When should the initial population be finished (catalogue reviewed and usable)?
   **A:** "ASAP / ~1 month"
