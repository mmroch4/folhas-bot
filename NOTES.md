SOLUTION.md is written — the compode. Here's what this turnproduced, starting with the direct answer to your question.

What YOU should do before development starts

Blocking (P0 can't start without these):
1. Send the seed file — even a pad entries unblocks thevocabulary/identity validation gate. Its columns also calibrate the record schema.
2. Choose where the shared Postgres lives and who administers it (small VPS, office machine, or managed hosting like Supabase — if managed, pick an EU region for GDPR). Automated backups must
be possible from day one.
3. Read and sign off SOLUTION.md — especially §13's flagged proposals (CLI transport, 90-day
deadline window, dossier orderingtly this.
4. Assign the four roles (REQUIREMENTS §5): scope owner, privacy contact, reviewers, operation owner — needed before the first approval batch, and the pilot in week 1 already needs 2 reviewers.

Needed during week 1 (not blockin

5. Confirm the ⚠ items: scope edge rulings (PROBLEM.md §9 — commercial courses, econ/logic olympiads, PT students abroad), the proposed numbers (14-day freshness, 30-day deletion SLA,
1-in-5 sampling, review session cct policy.
6. Book August review slots now —operational risk; the pilot reviewsession and weekly rolling slots should be on calendars before anything runs.
7. Prepare the operator machines: confirm claude/codex are installed and subscriptions active on whichever 1–3 machines will run agents, and note who operates each (that's the "operator" in
attribution).
8. Let me git init this repo — thersioned before code lands.

The design in four ideas (full detail in SOLUTION.md)

1. Three parties, two write pathsess is the only thing touching thedatabase. Agents (claude/codex) can only propose through a validated intake; humans can only decide through a separate credentialed path. DB permissions mirror this underneath, so even a prompt-injected agent physically cannot approve or publish anything.
2. "No capture, no claim." Agents the validator rejects any claimnot backed by a capture ID from the harness's own fetch-and-archive tool. Trust moves from agent
honesty to a deterministic gate —k to an archived source state.
3. Idempotency as arithmetic. Captures are content-addressed (same URL + same hash = a "no change" check outcome, not new evidence); claims are append-only with supersession; identities resolve through an alias table that learns from every human-confirmed match. Reruns converge instead of duplicating.
4. The review-budget governor. Since your 24–45 review hours are the bottleneck, a queue governor
admits candidates into research oad fits remaining capacity —discovery over-collects into an internal parking lot instead of flooding reviewers, and priority goes to seed entries and anything with deadlines in the Sept–Nov window.

The six pipelines (seed ingestion → research → discovery → rolling review → urgent fast path →
handoff) are each specified as nument IDs they enforce, plus statemachines, the dossier blueprint (uncertainties before the record, so rubber-stamping is harder than reviewing), and §12's explicit list of what Bot 2 inherits.

★ Insight ───────────────────────
- The single most load-bearing choice is making the capture tool the only door to evidence: it collapses five requirements (archival, politeness, SSRF defense, attribution, claim auditability)
into one chokepoint. Chokepoints t your scale (~hundreds offetches) they're pure win.
- Notice the governor rate-limitseue admission rule is the capacityarithmetic from PROBLEM.md §12 running continuously. Most scraping projects die by drowning their
reviewers; this one structurally
─────────────────────────────────────────────────

Once you've done items 1–4 (seed gn-off, roles), say the word andI'll start implementing P0 — founilot.