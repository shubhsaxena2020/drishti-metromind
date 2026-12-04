# Design Research — DRISHTI / MetroMind Creative Deck
Delegated to Codex (real web search used — verified against actual Kochi Metro identity
sources, not invented). Phase A of `00_PLAN.md`.

## 1. Color palette — "metro authority + document forensics," not startup blue

- **Primary — `#02B0AF` KMRL Aquamarine.** Main rail-line, underline, section divider,
  active-state color. Close to Kochi Metro's own documented Line 1 identity color — direct
  Kochi specificity without literally reproducing the logo everywhere.
- **Secondary — `#4B2E83` Metro Signal Violet.** Used sparingly for the AI/semantic layer
  (vector search, NLI comparison, explanation) — reads as premium rather than generic
  "AI electric blue."
- **Accent — `#E87523` Conflict Saffron.** Only for conflict flags, risk markers, "changed
  clause" highlights. A nod to SIH/national-color energy without literal Tricolor graphics.
- **Background — `#F6F1E5` Tender Paper.** Warm off-white, evoking scanned tender paper —
  keeps the bureaucratic-document context visible while feeling editorial, not clinical.
- **Text — `#14272B` Rail Ink.** Deep blue-green black; stronger than gray, less corporate
  than navy.
- **Avoid:** flat royal blue, neon AI gradients, government-portal white/blue tables, full
  Indian-flag color bands.

## 2. Typography

- **Header:** Anek Malayalam SemiCondensed ExtraBold — a Kerala-specific undertone without
  needing Malayalam text on every slide; reads as transport signage / civic identity rather
  than a generic startup deck.
- **Body:** IBM Plex Sans — precise, engineered, reads cleanly in dense labels/diagrams.
- **Mono (clause IDs, dates, confidence scores only):** IBM Plex Mono — e.g. `Clause 7.4`,
  `EMD: 2%`, `NLI: Conflict`.

## 3. Visual motif — the "Clause Trackline"

A thin metro-route line, repeated on every slide, that behaves like a document-processing
path. It starts as two parallel tracks labeled `STANDARD TEMPLATE` and `NEW TENDER`. Where
clauses match, the tracks run parallel in aquamarine. Where they conflict, the tracks diverge
through a saffron diamond signal. Citations render as small station markers; clause numbers
read like station names. Fuses three things specific to this idea in one element: metro rail,
side-by-side tender comparison, and deterministic-before-AI checkpoints.

## 4. Image concepts per slide (real, searchable queries — not generic terms)

| Slide | Search queries |
|---|---|
| Title | "Kochi Metro train at Aluva station Wikimedia Commons"; "Kochi Metro train entering JLN Stadium station Wikimedia Commons"; "Kochi Metro elevated viaduct train Kochi Kerala Wikimedia Commons" |
| Idea / Solution | "Kochi Metro Rail Limited tender document PDF EMD clause"; "Indian government tender document BOQ eligibility criteria PDF"; "contract document redline comparison highlighted clauses close up" |
| Technical Approach | "document OCR scanning highlighted text close up"; "metro route map lines junction close up"; "server rack document processing workflow screen close up" |
| Feasibility and Risks | "Indian tender bill of quantities table PDF scanned"; "Kerala eTendering system tender covers EMD PDF screenshot"; "PDF table extraction OCR columns document close up" |
| Impact and Benefits | "Kochi Metro commuters platform train station Wikimedia Commons"; "Kochi Metro station ticket gate commuters Wikimedia Commons"; "Indian metro operations control room dashboard" |
| References | "KMRL logo Wikimedia Commons"; "Kochi Metro Rail Limited tenders official website"; "Smart India Hackathon logo official" |

## 5. Layout pattern per slide

- **Title:** full-bleed Kochi Metro train/station photo, dark teal overlay at 35% opacity,
  "Team DRISHTI presents MetroMind" large in the lower-left. Clause Trackline begins at the
  train nose, ends at a saffron conflict signal near the title.
- **Idea/Solution:** two large document panels side by side — "Standard Template" left,
  "New Tender" right — a single saffron conflict diamond between them aligned to highlighted
  clause rows. One sentence of text at the bottom, nothing more.
- **Technical Approach:** metro-map pipeline layout — Ingest → Extract → Retrieve → Compare →
  Cite → Explain — one icon and one short label per stop. Deterministic steps in aquamarine,
  the AI/NLI step in violet.
- **Feasibility and Risks:** signal-control-board layout — four horizontal tracks (PDF tables,
  LLM latency, hallucination, single-builder risk), each with a saffron risk signal followed
  by an aquamarine mitigation signal.
- **Impact and Benefits:** large central outcome phrase (e.g. "Clause conflicts found before
  approval") surrounded by three stakeholder lanes — Procurement, Legal, Engineering — each
  with one icon and one benefit line.
- **References:** "evidence wall" layout — 5-6 small source thumbnails as pinned exhibits
  (KMRL tender page, Kerala eTendering page, KMRL logo, SIH logo, metro photo source), with
  the Clause Trackline running vertically as a source spine on the left.

## Sources actually checked (real web search, not asserted)

Kochi Metro identity/color reporting, KMRL logo source pages, the KMRL tenders page, Kochi
Metro photo availability on Wikimedia Commons, and the official SIH site — cited inline by the
delegate; full URLs preserved in the raw log at
`../../../../AppData/Local/Temp/claude/c--Users-shubh/165f175b-1ca1-484f-9565-e01135908d56/scratchpad/sih_ppt/design_research.log`
for traceability.
