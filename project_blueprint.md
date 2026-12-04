# DRISHTI / MetroMind — Project Blueprint
Consolidated 20 Aug 2026, from the team's handoff report, independent analysis by two
separate delegate AIs (Codex and Hermes, cross-checked against each other and the report),
and decisions confirmed by Shubh on 20 Aug 2026.

This is the single reference document for what's locked, what's still open, and why.
Living document — update it as more decisions land rather than starting a new one.

---

## 1. What just changed — read this first

The report assumed the 36-hour hackathon build window and the internal screening
(31 Aug – 2 Sep 2026) were the same event. **They are not.** The internal screening is a
**pitch/deck round — no live demo required.** The 36-hour build window is a later, separate
phase (presumably the real SIH hackathon stage, contingent on clearing this internal round).

**Second major update (20 Aug, after talking to the full team):** Real team capacity is much
lower than the report assumed. Shlok, Sugandhi, Vaishnavi, and Sunami have no build-relevant
skills. Shubh is doing 100% of the actual work — code, pitch content, corpus sourcing — solo.
The other four contribute zero build capacity. Their job is to understand the project well
enough to present it credibly on stage, since SIH requires the whole team to present, not
just the leader. This is not a bad situation — a solo builder with full context and no
coordination overhead can move faster than a team of mismatched skill levels pretending to
collaborate — but it does mean every effort estimate needs to assume 1 effective builder, and
it makes heavy use of AI delegation (multiple AI CLIs handling research/drafting/build legwork
under Shubh's direction) load-bearing rather than optional.

---

## 2. Locked decisions

| Decision | Locked answer |
|---|---|
| Screening format (31 Aug–2 Sep) | Pitch/deck only, no live demo |
| MVP flagship differentiator | Tender Clause Conflict Checker (see §3) |
| AI runtime | Hybrid, re-revised 21 Aug (see §10 for the real benchmark that settled it): **local model on the VPS** is primary for the core RAG pipeline. **Cloud Gemini via `9router`** (already self-hosted on the `firecrawl-host` VPS — confirmed running, not new infra) handles a separate "chat and tools" layer. Exact scope of that second layer is still being clarified with Shubh — see §7 item 6. |
| Demo document corpus | Mix of real public KMRL/Kerala govt documents + synthetic documents for the planted-conflict pair the flagship feature needs |
| Existing code | None. Confirmed from scratch — team registered for SIH on 19 Aug 2026 and had done zero prior work on this problem statement. |
| Build hardware | **Re-revised 21 Aug 2026 — back to the VPS, laptop excluded.** After a brief pivot to the laptop earlier the same day, Shubh flagged two things that settle it: (1) his laptop is his actual working machine for other projects, and loading it with heavy local-model inference during development has a real cost; (2) 31 Aug is pitch/screening/interview only — no code or live demo needed before then — so there's no time pressure forcing a hardware choice right now. Development happens on the VPS `firecrawl-host` (6 vCPU, 22 GiB RAM, no GPU). Real benchmark run live against its existing `qwen-llm` service (§10) shows this is meaningfully more usable than earlier worst-case estimates suggested — not fast, but workable. The laptop is not used for MetroMind development. |
| Corpus sourcing ownership | Shubh personally reviews/approves every document — he does not trust the other four members to get this right unsupervised. (AI-delegated research can still do the actual finding/drafting under his direction — see §7 item 4.) |
| Team role in build | Shlok, Sugandhi, Vaishnavi, Sunami: zero build role. Their sole responsibility is learning the project deeply enough to present competently and field judge questions on stage. |

## 3. The flagship feature — Tender Clause Conflict Checker

**One-line pitch for judges:** *"KMRL staff drown in tenders and circulars. This isn't
another PDF chatbot — it finds the clause in a new tender that conflicts with KMRL's
standard template, shows both clauses side by side with the source highlighted, and refuses
to answer when the documents don't support an answer."*

Why this one: it's mostly deterministic (regex/rule-based date, amount, and clause
extraction — not LLM-dependent for the core logic), so it survives demo pressure; it directly
answers the problem statement's own title ("...An Automated Solution") instead of landing as
generic document Q&A; and it's genuinely buildable inside a 36-hour window because most of
the mechanism doesn't require model calls — which matters even more now that there's only one
builder.

Mechanism: pick any tender → compare against a stored KMRL standard template → extract
dates/amounts/deadlines deterministically → flag changed or conflicting clauses → show
side-by-side highlights with a short LLM-generated explanation, fully cited back to the
source document.

**Refined per §10 finding 3:** regex alone extracts numbers and dates but can't recognize that
two differently-worded clauses (e.g. "damages up to 10%" vs. "penalty shall not exceed 5%")
refer to the same liability ceiling and constitute a conflict. Pipeline now adds GLiNER (small
zero-shot NER, ~150 MB, CPU-fast) for messy entity extraction regex misses, and routes the
actual conflict *comparison* between paired clauses through a short NLI-style prompt to the
generation model — regex stays as the first, high-precision pass, this is additive.

## 4. MVP scope (for the eventual 36-hour build, not the pitch round)

**Locked-in features, in build order:**
1. Curated corpus + real ingestion pipeline (chunk → embed → index), re-run and re-verified
   before any demo — not a fake pre-baked index.
2. Grounded Q&A with mandatory citations and a "not found in the corpus" refusal below a
   retrieval-confidence threshold (this is the direct fix for the report's own "AI must stay
   grounded, not hallucinate" risk).
3. **Tender Clause Conflict Checker** (§3) — the flagship, demo-anchoring feature.
4. Side-by-side document comparison (reuses #3's extraction machinery).
5. Smart search + related-documents (vector similarity + metadata filters).
6. Live system-status screen (corpus size, chunk count, index freshness, last-query latency,
   model loaded) — this is what makes the backend visibly real instead of decorative, per the
   report's own "UI should reflect real backend state" requirement.

**Explicitly OUT of MVP** (each becomes one roadmap slide, not code):
OCR pipeline, knowledge graph, agentic multi-step orchestration, workflow-automation engine,
full auth/RBAC, multi-user support, cloud deployment, live ingestion during a demo, mobile.

**Tech stack — revised 20 Aug 2026 after architecture Q&A with Shubh (see §9 for the reasoning
behind each swap):**
- Frontend: React 18 + Vite + Tailwind, single SPA (~5 views: chat, doc viewer, compare,
  search, status)
- Backend: Python 3.11 + FastAPI — one language across ingestion, retrieval, and API
- Database: **self-hosted plain Postgres + pgvector** (`pgvector/pgvector:pg17`, a single
  lightweight container) on the `firecrawl-host` VPS — replaces both the earlier ChromaDB +
  SQLite split *and* the briefly-proposed full self-hosted Supabase stack, corrected per §10
  finding 1 (full Supabase's 9-12 containers — auth, realtime, REST layer — are unused
  overhead since FastAPI is the only database consumer). One datastore for both document
  metadata and vector similarity search, self-hosted to avoid a network dependency at demo
  time, same SQL Shubh already knows from Supabase, under 100 MB idle footprint.
- Embeddings: **FastEmbed** (Qdrant, ONNX-based) — replaces sentence-transformers. No PyTorch
  dependency, ships its own fast Rust-based HF tokenizer, and is already proven in Shubh's own
  `vault-rag-agent` RAG system. Chunking is token-aware (chunk by token count via FastEmbed's
  tokenizer, not character count) rather than naive character splitting.
- LLM (generation only — grounded answers + conflict explanations, the one step that actually
  needs an LLM): a **dedicated 3B-class instruct model** (Qwen2.5-3B-Instruct or
  Llama-3.2-3B-Instruct, candidates to benchmark) served via llama.cpp, cloned from the same
  docker-compose pattern Shubh already runs in production for `vault-rag-agent`'s
  Qwen2.5-1.5B-Instruct service — but as a **separate instance**, not sharing that endpoint, to
  avoid resource contention with the existing production RAG traffic. Cloud API fallback (e.g.
  Gemini) if local underperforms. Real precedent from Shubh's own notes: calls through the
  *existing 1.5B* model on this same VPS already take "tens of seconds" under shared load — a
  7B model would be meaningfully worse, so staying at 3B and benchmarking for real (not
  guessing) is the right call.
- Specialized-model split, not one generalist model for everything (mirrors the same pattern
  Shubh's own `vault-rag-agent` already uses — separate embedding/reranker/LLM services):
  embedding → FastEmbed (not an LLM at all); clause/date/amount extraction → regex/rule-based
  (not an LLM at all); generation → the single 3B instruct model above, used only where actual
  language generation is needed.
- No LangChain/LlamaIndex — raw Python + Postgres/pgvector, to minimize integration-risk
  surface. (Shubh flagged he isn't actually familiar with LangChain and only suggested it
  because he'd heard good things — not a strong preference, so this stays as originally
  recommended.)
- Repo: single monorepo (`backend/`, `frontend/`, `corpus/`, `scripts/`), README with a demo
  checklist, "main always runs"

**Still open, and bigger than originally framed (see §10 finding 2):** whether generation
during an actual live demo runs local at all. Adversarial review projects 45-90+ second
time-to-first-token for a local 3B model on this shared VPS under realistic RAG load —
recommended fix is cloud-API-primary (e.g. Gemini Flash) for live-demo reliability, with a
smaller local model (1.5-1.7B) kept only as an offline fallback if SIH rules require it. This
reverses the earlier "local primary" lock and needs Shubh's explicit call, not an assumed one.

## 5. Roadmap (for the pitch deck's "where this goes" slide — not built now)

Enterprise OCR pipeline, automated classification, semantic enterprise search, multi-document
RAG at scale, knowledge graphs, agentic research, cross-document reasoning, contract/policy
intelligence, compliance assistance, workflow automation, role-based access control, document
version intelligence, advanced analytics, enterprise deployment, AI-assisted decision support.

## 6. Named risks (report's own list + what the delegate analysis added + the team-capacity update)

**From the report:** scope creep, overengineering, integration risk, AI hallucination risk,
uneven team experience, presentation-vs-product imbalance, generic-AI perception risk.

**Added by independent analysis, not in the original report:**
- **Demo/venue environment risk** (Hermes): once the 36-hour build phase does happen, nobody
  has verified the build machine's specs, venue power, or venue Wi-Fi. Partially de-risked now
  that the VPS specs are confirmed (§2), but venue network/power for reaching that VPS is
  still unverified.
- **Corpus sourcing gap** (Codex + Hermes, independently): the report never named where demo
  documents come from. Now locked as "mix of real public docs + synthetic" (§2), owned by
  Shubh personally.
- **Work distribution ran ahead of skill mapping** (Hermes) — resolved by the 20 Aug team
  conversation: skills are now mapped, and the answer is that the four other members have none
  relevant to building. Superseded by the new risk below.

**New risk from the 20 Aug update, not previously named anywhere:**
- **Single point of failure.** Every piece of this project — code, corpus, pitch content — now
  runs through one person. There is no capacity buffer if Shubh gets sick, runs out of time, or
  hits a hard technical blocker close to a deadline. Mitigations worth considering: lean harder
  on AI delegation for anything that doesn't strictly require his judgment (see §7 item 4);
  keep the MVP scope in §4 honest rather than creeping it back up now that "the team" isn't a
  constraint anymore — solo-builder time is still the scarcest resource in the room; and make
  sure the four presenting members' prep (§7 item 1) starts early enough that a bad week for
  Shubh doesn't also tank the presentation.
- **Stage-presentation risk for the four non-building members.** SIH requires the whole team on
  stage. Four members with no hands-on build experience will field judge questions about a
  system they didn't build. This needs a deliberate prep plan (talking points, a rehearsed Q&A
  pass, clear ownership of which person explains which slide) rather than assuming they'll
  absorb enough by osmosis.

## 7. Open items — still needed

1. ~~Skill mapping~~ — **Resolved 20 Aug.** No build-relevant skills among Shlok, Sugandhi,
   Vaishnavi, Sunami. Next action: a presentation-prep plan for these four (talking points per
   section, rehearsed Q&A, clear stage roles) — not yet built. Flag if you want this drafted
   next.
2. ~~Existing code~~ — **Resolved.** None; from scratch.
3. ~~Laptop specs~~ — **Resolved 21 Aug, then superseded same day.** Verified live: Intel Core
   Ultra 5 225H, 14 cores, 47.44 GiB RAM, Intel Arc 130T integrated GPU. Briefly considered as
   the primary host, but re-revised back to the VPS later the same day — see §2's "Build
   hardware" row and §10's benchmark supersession note for why. The laptop is not used for
   MetroMind development.
4. **Corpus sourcing execution** — locked as Shubh-owned (§2), but note: the actual finding of
   real public KMRL/Kerala-govt documents (e-procurement portals, public notices) and drafting
   of the synthetic conflict pair are exactly the kind of legwork that can be delegated to AI
   research tools under Shubh's review, rather than done by hand — worth discussing whether
   "I own it" means "I do it manually" or "I direct and approve it while AI tools do the
   finding/drafting." The latter is far faster and still keeps Shubh as the sole approver.
5. **Product branding (DRISHTI vs MetroMind)** — see explanation below. Still pending a
   decision on timing.
6. **Scope of the cloud-Gemini "chat and tools" layer (§2's AI runtime row)** — Shubh wants
   local (laptop) for the core RAG pipeline and cloud Gemini via `9router` for "chat and tools
   stuff," but it's not yet confirmed whether that means a separate general-purpose
   conversational layer beyond the grounded Q&A, or internal tool/function-calling used by the
   pipeline. Matters because it decides whether this is a new MVP-facing feature or an internal
   plumbing choice. Not yet answered — parked mid-discussion, not resolved.

## 8. Branding explainer: DRISHTI vs MetroMind

**DRISHTI** is the team's official, already-registered name — locked, can't change, and has
existing logo/visual-identity work behind it.

**MetroMind** was the internal codename the team used while brainstorming the *product*
concept, before this report existed — it was never registered anywhere and has no branding
work of its own.

The open question is what to actually call the deliverable in the pitch deck, on any slide
titles, in a demo README, etc.: keep them as two separate names (team = DRISHTI, product =
MetroMind, like "Team DRISHTI presents MetroMind"), or collapse them into one brand where
DRISHTI is both the team and the product.

**Recommendation:** collapse to a single brand — call the product DRISHTI too, and drop
MetroMind to, at most, a subtitle or internal engine name if you want to keep it somewhere
("DRISHTI — powered by the MetroMind engine"). Reasoning: all existing logo/branding work was
done for DRISHTI specifically, not MetroMind; a single name is one less thing for the four
non-building presenters to keep straight on stage; and Hermes' independent review flagged two
competing names in front of judges as a real, avoidable failure mode. This is low-urgency —
fine to lock now or after the pitch content itself is solid, whichever you prefer.

**Decided 20 Aug 2026:** Shubh chose to keep MetroMind as the product name (overriding the
above recommendation) — team = DRISHTI, product = MetroMind, presented as "Team DRISHTI
presents MetroMind." Locked.

## 9. Architecture Q&A — reasoning behind the 20 Aug stack swaps

Shubh pushed back on four points in the original stack recommendation. All four were fair;
one (model size) was a real correction, not just a preference call. Captured here so the
reasoning isn't lost, and so a future re-read of this doc doesn't have to reconstruct it.

**Why Supabase (pgvector) instead of ChromaDB?** The original Chroma pick optimized for
"zero-ops, nothing to babysit" under an assumed live-demo-under-time-pressure scenario. Two
things changed that: the near-term deliverable is a pitch deck, not a live demo, and Shubh
already has Supabase experience — a known tool beats a theoretically-simpler unknown one for a
solo builder. There's also a real simplification: the original plan had two datastores
(Chroma for vectors, SQLite for metadata); Supabase/pgvector collapses that to one Postgres
instance. Self-hosting it on the existing VPS (rather than Supabase's cloud) keeps the
zero-network-dependency property Chroma offered.

**Why drop LangChain/LlamaIndex?** Not "frameworks are bad" — specifically about
debuggability under solo-builder time pressure. A hand-rolled RAG pipeline (chunk → embed →
store → retrieve → prompt) is a few hundred lines Shubh fully understands and can fix live.
Framework internals failing 30 minutes before a demo are a much worse position to debug from —
exactly the "integration risk" the original report itself named. Shubh confirmed he isn't
actually familiar with LangChain and only suggested it because he'd heard good things, so this
stays as originally recommended — the risk calculus would flip if he already knew it well, but
he doesn't.

**What tokenizer?** Traced via Second Brain search to `fastembed` (Qdrant, ONNX-based) — found
in Shubh's own `vault-rag-agent` RAG system notes, where the retrieval service already runs on
`fastembed` + `lancedb`, not `sentence-transformers`. FastEmbed ships its own fast Rust-based
HuggingFace tokenizer and runs on ONNX Runtime, avoiding the heavy PyTorch dependency
`sentence-transformers` pulls in. Already proven working in Shubh's own stack, so it replaces
`sentence-transformers` here too, and chunking becomes token-aware (via FastEmbed's tokenizer)
rather than naive character-count splitting.

**Why 3B instead of 7B — and why not just one Qwen model for everything?** This was a genuine
correction on my part, not a judgment call. I'd conflated a RAM concern with a speed concern:
the VPS's 22 GiB RAM comfortably fits a quantized 7B model, so RAM was never the real
constraint. The real constraint is CPU-only inference latency, and there's now real evidence
for it: Shubh's own notes show his *existing production* Qwen2.5-1.5B-Instruct service, on
this same VPS, already takes "tens of seconds" per call under shared load. A 7B model would be
meaningfully worse. Staying at 3B and benchmarking for real before locking a final size (per
the original report's own "verification-first" principle) is the right call. On the
"specialized models, not one generalist" point — this turns out to already be Shubh's own
architecture pattern: his `vault-rag-agent` notes describe deliberately separate
embedding/reranker/LLM services rather than one model doing everything. MetroMind's stack now
mirrors that: FastEmbed handles embedding (not an LLM), regex/rules handle extraction (not an
LLM), and the 3B model is used only for the one step that actually needs language generation.

## 10. Adversarial review findings (Antigravity, 20 Aug 2026) — real corrections, not a rubber stamp

The stack in §4/§9 got an independent adversarial pass from a fourth delegate (Antigravity),
specifically hunting for what would break it. Three findings changed the plan; one surfaced a
risk nobody had named yet. None of this contradicts Codex/Hermes' earlier scope work — it's a
level deeper, on implementation details neither of them examined this closely.

**1. Self-hosted Supabase was over-engineered — corrected to plain Postgres + pgvector.**
Self-hosting the *full* Supabase stack means running 9-12 Docker containers (kong, gotrue,
postgrest, realtime, storage-api, imgproxy, meta, postgres, supavisor, studio) — auth,
realtime sync, and an auto-REST layer this project never needed, since FastAPI is the only
thing that talks to the database. A single `pgvector/pgvector:pg17` container gets the exact
same "one datastore for metadata + vectors" benefit, the same SQL Shubh already knows, at
under 100 MB idle instead of ~2.5 GiB and zero Kong/JWT/CORS configuration to debug mid-build.
**Corrected: plain self-hosted Postgres + pgvector, not full Supabase.** This doesn't give up
anything the MVP actually uses.

**2. Local 3B generation on this VPS is very likely too slow for a live demo — needs a decision.**
*(Fact-checked against Google's own docs — one technical detail here needed correcting: the
6 vCPU custom-E2 size gets dedicated, not fractional/time-shared, vCPU allocation — true
"shared-core" oversubscription is only the e2-micro/small/medium tier. That correction doesn't
change the conclusion, though: E2 still bursts rather than guaranteeing sustained performance
the way premium tiers like N2/C2 do, and six CPU-hungry workloads — Firecrawl's Chromium, two
llama.cpp model servers, FastEmbed, Postgres, FastAPI — competing for just 6 total vCPUs will
see real contention once combined demand exceeds capacity. That's ordinary oversubscription
math, independent of the shared-core question, and it still holds.)* Under realistic RAG load
(1,500-4,000 prompt tokens per query) with Firecrawl and the existing 1.5B service also on the
box, projected time-to-first-token for a 3B model is **45-90+ seconds** — these are estimates,
not a benchmark, but the direction is consistent with the earlier "existing 1.5B already takes
tens of seconds" evidence, just worse. **This is a real reversal of the earlier "local
primary" lock, not a minor tweak — flagging it rather than silently changing it.** Recommended
new split: **cloud API (e.g. Gemini Flash) as primary** for anything running near an actual
live demo — sub-second latency, no local contention — with a **small local model (1.5-1.7B,
not 3B) kept only as an air-gapped fallback** for the specific case where SIH rules require
fully offline operation, at which point Firecrawl and the other local model would need to be
paused and context tightly capped (~700 tokens) to keep it usable at all. **Open decision for
Shubh:** does this flip (cloud-primary instead of local-primary) go against the report's
original "avoid API-key dependence where practical" preference enough to matter, or is a
working live demo worth more than that preference? Needs an explicit answer, not an assumed
one.

**Superseded 21 Aug — real benchmark, not an estimate.** Shubh asked directly whether the VPS
could hit 100-200 tokens/sec, since if so the VPS (not the laptop) would be the better
development home — his laptop is his actual working machine, and loading it with heavy local
inference during development has a real cost, separate from any demo-day question. Rather than
debate it, this got tested live: this VPS has direct Tailscale connectivity, and its existing
`qwen-llm` service (Qwen2.5-1.5B-Instruct Q4_K_M) was hit with two real timed requests.
**Short prompt (33 tokens):** 22 tok/s prefill, 27 tok/s generation. **Realistic RAG-length
prompt (1,537 tokens, matching the range a real retrieved-context query would send):**
20.7s prefill + 5.9s generation = **27.3 seconds total**, at 74 tok/s prefill / 19.4 tok/s
generation. Two conclusions from real data, not projection: (a) 100-200 tok/s is not
realistic on this hardware — actual is roughly 5-10x slower than that, even for the smallest
model in play; (b) the real number is meaningfully better than the 45-90+ second estimate
above — 27 seconds for a full realistic query-response on the *existing* 1.5B model is
workable, not broken. A 3B model would run somewhat slower than this baseline; that's the
next thing worth benchmarking once actual build work starts, not before. **Given 31 Aug is
pitch/screening only — no code or live demo required before then — there is no time pressure
forcing a hardware decision now.** Net result: development moves to the VPS (protects the
laptop for other work), the local-vs-cloud-primary question from finding #2 above stays open
for a real decision once build work actually starts, informed by real 3B-specific benchmarks
rather than either estimate on this page.

**3. Pure regex won't catch real clause conflicts — needs a lightweight NER + NLI step added.**
Regex extracts numbers and dates cleanly (tender IDs, EMD percentages) but can't do the actual
job the flagship feature promises: recognizing that "liquidated damages up to 10%" in a new
tender conflicts with "penalty shall not exceed 5%" in the standard template requires
understanding both clauses refer to the same liability ceiling, not just extracting two
numbers. Real government-tender text also breaks naive regex outright — mixed date formats,
Indian numbering (lakhs/crores, "₹15 Lakhs" vs "1,50,00,000"), and OCR noise if any scanned
pages sneak in. **Added to the mechanism (§3):** GLiNER (a small ~150 MB zero-shot NER model,
CPU-fast) for messy entity extraction beyond what regex can pattern-match, and the actual
conflict *comparison* between paired clauses goes through a short NLI-style prompt to the
generation model rather than a numeric threshold check. Regex stays as the first pass for
clean, high-precision fields — this is additive, not a replacement.

**4. New risk, not named anywhere before this: PDF table/layout destruction during ingestion.**
KMRL-style tenders lean heavily on multi-column tables (BOQ, eligibility criteria, milestone
schedules). Naive linear PDF text extraction (plain `pypdf`/basic `pdfplumber` text dumps)
interleaves table columns into scrambled, meaningless text — which then corrupts embeddings
and breaks every downstream extraction/retrieval step before the pipeline even starts.
**Mitigation:** use PyMuPDF or pdfplumber with explicit table-extraction heuristics (not plain
text dumps), preserve clause-number hierarchy in chunk metadata during structural chunking,
and — most actionable — **pre-process and curate the demo corpus well before build day**
rather than relying on live raw-PDF parsing during judging. This folds directly into the
already-open corpus-sourcing item (§7 item 4): whoever sources the real documents should also
be pre-cleaning them, not handing over raw PDFs to parse live.
