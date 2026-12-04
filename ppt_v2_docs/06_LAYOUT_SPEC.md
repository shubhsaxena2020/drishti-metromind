# Layout Spec — DRISHTI / MetroMind Creative Deck
Phase F of `00_PLAN.md`. Coordinator synthesis of `01_DESIGN_RESEARCH.md` (palette, typography,
motif, layout patterns) + `05_CONTENT_FINAL.md` (locked copy). This is the concrete,
slide-by-slide build blueprint — the actual build (Phase G) should be mechanical against this,
not another round of creative decisions. Image filenames are the naming convention given to
the image-sourcing task; exact files get reconciled against `02_IMAGE_SOURCING_LOG.md` once
that lands.

## Global system (every slide)

- **Palette:** primary `#02B0AF` (aquamarine), secondary `#4B2E83` (violet, AI/semantic layer
  only), accent `#E87523` (saffron, conflict/risk markers only), background `#F6F1E5` (warm
  off-white), text `#14272B` (deep blue-green black).
- **Typography:** headers in a bold condensed sans (Anek Malayalam SemiCondensed ExtraBold if
  available in the PowerPoint font list at build time; fallback: Arial Black, since the target
  machine's exact font availability isn't confirmed — flagged for the build step to check and
  substitute cleanly rather than silently falling back to a mismatched default). Body in IBM
  Plex Sans (fallback: Calibri). Mono labels (clause IDs, dates, benchmark numbers) in IBM Plex
  Mono (fallback: Consolas).
- **Motif — the Clause Trackline:** a thin horizontal line element present on every slide,
  aquamarine by default, breaking into a saffron diamond wherever the slide's content involves
  a conflict/risk. Implemented as a simple SVG-style shape drawn directly in pptxgenjs
  (line + diamond polygon), not an imported image — keeps it crisp at any resolution and
  trivially recolorable per slide.
- **No accent line directly under any title** (explicit anti-pattern per the pptx skill's own
  guidance) — the Trackline is the recurring element, not a title underline.

## Slide 1 — Title

- **Layout:** full-bleed background photo (Kochi Metro train/station), dark teal (`#14272B`
  at ~40% opacity via a solid overlay rectangle, not a true alpha gradient, for reliable
  rendering across PowerPoint/LibreOffice) over the lower two-thirds so text stays legible.
- **Image slot:** `slide1_title_*.jpg` — best of the 2-3 Kochi Metro train/station candidates
  from sourcing (Aluva station, JLN Stadium station, or elevated viaduct — pick whichever
  actually downloaded cleanly and reads well cropped to 16:9).
- **Text:** "Team DRISHTI presents MetroMind" mid-large, lower-left. Below it, the headline
  "Catch conflicting clauses before they cost you" in the header font, aquamarine or white
  depending on photo contrast at build time (verify in visual QA, don't assume).
- **Trackline:** begins near the train's leading edge, runs toward the headline, ends in a
  saffron diamond positioned just before "before they cost you."

## Slide 2 — The Idea / Solution

- **Layout:** two large document-panel shapes side by side — "STANDARD TEMPLATE" (left,
  aquamarine border) and "NEW TENDER" (right, content identical in structure but with one
  highlighted row in saffron to visualize a live conflict). A saffron diamond sits between the
  panels at the highlighted row's height — the Trackline literally diverges here.
- **Image slot:** background texture only if it reads clean — `slide2_idea_*.jpg` (tender/BOQ
  document photo) used as a subtle, low-opacity background texture behind the two panels, not
  a competing focal image. If no sourced image reads well this way, skip the photo entirely for
  this slide and let the two-panel diagram carry it — the diagram is the actual content, the
  photo is optional texture.
- **Text:** headline "Not another PDF chatbot" top. The three final bullets from
  `05_CONTENT_FINAL.md` as short labels beneath/around the diagram, not a bullet list block.

## Slide 3 — Technical Approach

- **Layout:** horizontal metro-map pipeline across the slide — five stops (Ingest, Extract,
  Compare, Cite, Refuse), each a small circular "station" node connected by the Trackline, one
  icon and one word per stop. Deterministic stops (Ingest, Extract, Cite, Refuse) in
  aquamarine; the Compare stop (the one step touching the LLM) in violet.
- **Image slot:** none required — this slide is diagram-first per the design brief. If a
  server-rack/document-workflow image sourced cleanly, use it small, bottom-corner, as texture
  only.
- **Text:** headline top. Stack name-drops (`React + FastAPI · Postgres + pgvector · FastEmbed
  · llama.cpp (3B)`) in mono font, small, bottom strip — supporting evidence, not the focus.

## Slide 4 — Feasibility and Risks

- **Layout:** "signal control board" — four horizontal tracks, each a Trackline segment. Each
  track shows a saffron risk signal (left) followed by an aquamarine mitigation signal (right),
  per the risk/mitigation pairs in `05_CONTENT_FINAL.md`.
- **Image slot:** `slide4_feasibility_*.jpg` (tender BOQ table or PDF-extraction photo) as a
  small supporting image in a corner, not full-bleed — this slide's information density needs
  the space.
- **Text:** headline top. The 27.3s benchmark proof point rendered as a large mono-font stat
  callout (per the pptx skill's "large stat callouts, 60-72pt" guidance) so it reads as hard
  evidence, not another bullet.

## Slide 5 — Impact

- **Layout:** three before/after row pairs, each row a short Trackline segment transitioning
  from a muted/gray "before" state to a bright aquamarine "after" state — visually literalizes
  the transformation.
- **Image slot:** `slide5_impact_*.jpg` (Kochi Metro commuters/platform photo) as a full-height
  side panel (left third), rows of before/after content in the right two-thirds — matches the
  design brief's stakeholder-lane concept, simplified to fit the actual locked content (which
  is before/after states, not three stakeholder groups — the content draft didn't split by
  stakeholder, so the layout follows the content rather than forcing a mismatch).
- **Text:** headline top ("From tender pile to conflict view"), three before/after rows below.

## Slide 6 — References / Credibility

- **Layout:** "evidence wall" — the Trackline runs vertically down the left as a spine, with
  the three headline-level credibility statements from `05_CONTENT_FINAL.md` as the main
  content (large, prominent), and the supporting tech-name evidence (`FastEmbed · pgvector ·
  llama.cpp · GLiNER · vault-rag-agent precedent`) as small pinned labels along the spine —
  literalizing "evidence," not a bibliography.
- **Image slot:** `slide6_references_*` (KMRL logo, from Wikimedia Commons) small, bottom
  corner, with required attribution text rendered small beneath it if the source license
  requires attribution (check `02_IMAGE_SOURCING_LOG.md` before deciding whether attribution
  text is legally required here).
- **Text:** headline top ("Not a chatbot stack. A clause-comparison pipeline."), three main
  points, small mono evidence strip along the spine.

## Attribution handling (deck-wide)

Any image whose license requires attribution (expected mainly for Wikimedia Commons CC-BY/
CC-BY-SA images, per `02_IMAGE_SOURCING_LOG.md`) gets a small, unobtrusive credit line near
that image — consistent placement and size across the deck, not one big references block at
the end, since slide 6 is already doing double duty as the technical-credibility slide.

## Font availability — resolved

None of the three brief fonts (Anek Malayalam, IBM Plex Sans, IBM Plex Mono) were installed on
this machine. Downloaded all three from Google's official open-source font repository (OFL
license) and installed them per-user (no admin rights available for a system-wide install).
Re-verified via .NET's InstalledFontCollection after install — all three now enumerate
correctly, including the exact "Anek Malayalam ExtraBold" weight the brief wanted. The build
uses the real fonts as specified, not a fallback substitute.
