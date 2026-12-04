# Content Draft v1 — DRISHTI / MetroMind Creative Deck
Delegated to Hermes. Phase C of `00_PLAN.md`. Every line traces to a specific blueprint
section — grounding notes preserved below, not summarized away, since that traceability is
the whole point of drafting this way.

## Slide 1 — Title
**HEADLINE:** Catch conflicting clauses before they cost you.
- Team DRISHTI
- MetroMind

## Slide 2 — The Idea / Solution
**HEADLINE:** Not another PDF chatbot.
- Flags clause conflicts in new tenders
- Side-by-side vs. KMRL template
- Cites the source clause
- Refuses when docs don't support it

## Slide 3 — Technical Approach
**HEADLINE:** Deterministic first. LLM only where it matters.

Process flow: Ingest → Extract → Compare → Cite → Refuse

Stack: React + FastAPI · Postgres + pgvector · FastEmbed · llama.cpp (3B)

## Slide 4 — Feasibility and Risks
**HEADLINE:** Known risks. Named mitigations.

| Risk | Mitigation |
|---|---|
| Solo builder, single point of failure | Lean AI delegation, honest MVP scope |
| VPS compute, demo latency | Cloud fallback via 9router |
| PDF table extraction breaks retrieval | Table-aware parsing, curated corpus |
| Regex misses real clause conflicts | GLiNER + comparison prompt |

**Proof point:** 27.3s VPS benchmark — Qwen2.5-1.5B, realistic RAG prompt.

## Slide 5 — Impact
**HEADLINE:** Less reading. Less risk.

| Before | After |
|---|---|
| Hours of cross-reading | One comparison view |
| Missed clause conflicts | Flagged with source cited |
| Answers with no trace | Refused when unsupported |

## Slide 6 — References / Credibility
**HEADLINE:** Built on proven foundations.
- FastEmbed
- pgvector
- llama.cpp
- GLiNER
- `vault-rag-agent` production precedent
- Adversarial-reviewed architecture

## Grounding notes (Hermes' own cross-check, preserved verbatim)

- Slide 1 tagline: §3's one-line pitch + §6's "presentation-vs-product imbalance" risk.
- Slide 2: all four labels trace directly to §3's mechanism.
- Slide 3: process flow maps to §3+§4; stack is the locked set from §4.
- Slide 4: risks/mitigations from §6 and §10 findings 2/3/4, plus the §1 single-point-of-failure
  risk. The 27.3s number is the literal figure from §10's benchmark-supersession note.
- Slide 5: phrased as concrete before/after states grounded in §3's mechanism — no invented
  KPIs.
- Slide 6: FastEmbed/pgvector/llama.cpp/GLiNER are named in §3/§4; the production precedent and
  adversarial-review reference are the literal §4/§9/§10 material.

## Two judgment calls Hermes flagged, not resolved yet

1. **Left off slide 4 deliberately:** the blueprint's §1 note that the four non-building team
   members have zero build-relevant skills. Hermes' reasoning: it would undermine credibility
   with judges, and the deck's job is to present the product, not team capacity gaps. Agreed —
   this belongs in the team's own internal Q&A-prep material (see project_blueprint.md §6's
   "stage-presentation risk"), not on a judged slide. Not carrying it into the deck.
2. **"Adversarial-reviewed architecture" on slide 6** — Hermes flagged this could read as
   overclaimed jargon to a non-technical judge. Softening to something like "reviewed by
   multiple independent AI analyses" in the final pass (Phase E).
