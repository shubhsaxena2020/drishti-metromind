# Adversarial Creative Review — Content Draft v1
Delegated first to OpenCode, which failed on relay account exhaustion ("insufficient tokens" —
an infra failure, not a content problem). Reassigned to Codex per the multi-AI framework's
failure-recovery rule (escalate to a different tool rather than retry a dead relay). Phase D
of `00_PLAN.md`.

## 1. Weakest slide for differentiation

**Slide 6 — "Built on proven foundations."** Reads as infrastructure labels (FastEmbed,
pgvector, llama.cpp, GLiNER, "adversarial-reviewed architecture"), not product differentiation
— a judge mentally files it as "vector DB, embeddings, local LLM, citations," the exact generic
RAG-pitch pattern this deck is trying to avoid. Worst single offender: "vault-rag-agent
production precedent" — true, but it frames MetroMind as descended from a generic RAG agent
rather than proving it's specifically about tender clause conflict checking.

## 2. Strongest hook

**"Catch conflicting clauses before they cost you."** Names the action, implies real
institutional risk, and avoids the "ask questions over PDFs" frame — reads as a product with a
job, not a chat interface with documents attached.

## 3. Three concrete rewrites (each still traceable to the blueprint)

| Weak line | Sharper replacement | Why |
|---|---|---|
| "Built on proven foundations." | "Not a chatbot stack. A clause-comparison pipeline." | Blueprint's actual mechanism: ingest → extract → compare → cite → refuse, deterministic first, LLM only for explanation. |
| "Less reading. Less risk." | "From tender pile to conflict view." | Grounds the core workflow concretely: new tender vs. stored KMRL standard template, side-by-side highlighted clauses. |
| "Adversarial-reviewed architecture." | "Risks found early: slow local LLMs, broken PDF tables, regex limits." | Directly grounded in §10's actual findings — concrete instead of self-congratulatory review-process language. |

## 4. The one thing missing

The deck never says loudly enough that MetroMind compares a **new tender against a stored KMRL
standard template**. It's present but compressed on slide 2 ("Side-by-side vs. KMRL template").
Without emphasis, judges hear "AI reads tenders" (generic). With emphasis, they hear "this
checks whether a tender silently deviates from the standard contract baseline" (specific,
memorable, exactly the unique angle). This needs to be louder — likely the deck's central
through-line, not one bullet among several.

## 5. Verdict

**Differentiated in concept, not yet differentiated enough in the current slide language.**
The underlying idea is genuinely specific — tender clause conflict checking against KMRL
templates, source-highlighted evidence, refusal when unsupported — but the draft keeps
retreating into generic RAG-deck vocabulary ("proven foundations," "less reading," "citations,"
"refuses," a stack-name list). Fix: tighten everything around one memorable throughline —
*MetroMind catches tender clauses that drift from KMRL's standard template before humans miss
them* — and make every slide serve that line rather than describing the stack.

## Disposition

All three rewrites and the "make the KMRL-template-comparison the throughline" note carry
directly into Phase E (`05_CONTENT_FINAL.md`). Slide 6 gets rebuilt around what makes the
*approach* credible (deterministic-first, real benchmark, adversarial review process framed
concretely) rather than a stack-name list.
