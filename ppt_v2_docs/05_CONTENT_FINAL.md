# Final Content — DRISHTI / MetroMind Creative Deck
Phase E of `00_PLAN.md`: coordinator synthesis of `03_CONTENT_DRAFT_V1.md` (Hermes) +
`04_CONTENT_ADVERSARIAL_REVIEW.md` (Codex, adversarial pass). This is the copy the actual
build (Phase G) uses — locked unless something in Phase H's QA forces a change.

**What changed from v1, and why:** Codex's review found the deck's real differentiator — *new
tender checked against KMRL's own standard template, drift flagged automatically* — was true
but buried as one compressed bullet on slide 2, while slide 6 drifted into generic
infrastructure-label language that undercut the "not another PDF chatbot" claim. Fix applied:
the template-comparison fact is now the loud first line on slide 2, and slide 6 is rebuilt
around why the *approach* is credible (deterministic-first, real benchmark, risks found early)
rather than a list of library names.

## Slide 1 — Title
**HEADLINE:** Catch conflicting clauses before they cost you.
- Team DRISHTI
- MetroMind

*(Unchanged — Codex flagged this as the strongest hook in the deck; kept verbatim.)*

## Slide 2 — The Idea / Solution
**HEADLINE:** Not another PDF chatbot.
- Every new tender checked against KMRL's own standard template
- Conflicting clauses flagged — side-by-side, source highlighted
- Refuses to answer when the documents don't support it

*(Reordered so the template-comparison fact — the actual unique mechanism — leads, per Codex's
"the one thing missing" finding. Same three facts as v1, different emphasis.)*

## Slide 3 — Technical Approach
**HEADLINE:** Deterministic first. LLM only where it matters.

Process flow: Ingest → Extract → Compare → Cite → Refuse

Stack: React + FastAPI · Postgres + pgvector · FastEmbed · llama.cpp (3B)

*(Unchanged — not flagged as weak.)*

## Slide 4 — Feasibility and Risks
**HEADLINE:** Known risks. Named mitigations.

| Risk | Mitigation |
|---|---|
| Solo builder, single point of failure | Lean AI delegation, honest MVP scope |
| VPS compute, demo latency | Cloud fallback via 9router |
| PDF table extraction breaks retrieval | Table-aware parsing, curated corpus |
| Regex misses real clause conflicts | GLiNER + comparison prompt |

**Proof point:** 27.3s VPS benchmark — Qwen2.5-1.5B, realistic RAG prompt.

*(Unchanged — not flagged as weak.)*

## Slide 5 — Impact
**HEADLINE:** From tender pile to conflict view.

| Before | After |
|---|---|
| Hours of cross-reading | One comparison view |
| Missed clause conflicts | Flagged with source cited |
| Answers with no trace | Refused when unsupported |

*(Headline replaced per Codex's rewrite — "Less reading. Less risk." was generic; the new line
names the actual before/after mechanism.)*

## Slide 6 — References / Credibility
**HEADLINE:** Not a chatbot stack. A clause-comparison pipeline.
- Deterministic extraction first — the LLM only explains, never decides
- Risks found early: slow local LLMs, broken PDF tables, regex limits
- Real benchmark, not a guess — 27.3s measured on the team's own live infrastructure

Supporting evidence (small, credibility footnotes — not the headline act):
FastEmbed · pgvector · llama.cpp · GLiNER · `vault-rag-agent` production precedent

*(Headline and body rebuilt per Codex's finding that this slide read as generic infrastructure
labels. The same technical facts survive, but demoted to small supporting evidence — matching
the design brief's "evidence wall" layout for this slide — rather than leading the slide.)*

## Still deliberately excluded (per Hermes' v1 judgment call, upheld)

The blueprint's note that the four non-building team members have zero build-relevant skills
stays off every judged slide — it would undermine credibility and isn't the deck's job to
surface. Belongs in the team's internal Q&A-prep material instead, not here.
