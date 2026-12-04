# DRISHTI / MetroMind — Creative Pitch Deck v2, Master Plan
Written 22 Aug 2026, before any build work starts, per Shubh's explicit instruction to plan
heavily first. This is the plan the rest of the work is executed against. Every subsequent
`.md` file in this folder is a real work-product from following this plan, not decoration.

## 0. What changed from v1

The first deck (`DRISHTI_SIH_Idea_PPT*.pptx/pdf`) followed the official government SIH portal
template exactly, because the assumption was that format was mandatory. Shubh clarified: the
31 Aug event is the **internal college screening**, not the national portal submission — the
official template constraint doesn't actually apply here. For this round he wants a
**custom-designed, heavily visual, minimal-text deck**: real images, strong creative layout,
still 6 slides max, still no paragraphs, but built to look premium and distinctive rather than
bureaucratic. The original 6-slide official template stays available as a separate fallback —
this is a new, second deck, not a revision of the first.

## 1. Non-negotiable constraints (from Shubh + the project blueprint)

- Maximum 6 slides.
- No paragraphs anywhere — points, short phrases, and visuals carry the meaning.
- Every factual claim must still trace to the locked project blueprint
  (`project_blueprint.md`) — visual polish doesn't get a pass on accuracy. Judges can still ask
  pointed questions.
- The idea must *read* as clearly differentiated and unique, grounded in the real mechanism
  (the Tender Clause Conflict Checker), not asserted generically.
- Real images only, sourced from licenses that are actually safe to use in a submission that
  may be shown publicly: Unsplash, Pexels, Pixabay, Wikimedia Commons, or genuine public-domain
  government/press imagery. No scraping arbitrary Google Images results — that's a real
  copyright exposure for something judges (and possibly the internet, if shared later) will
  see.
- Embedded video is explicitly out of scope for this pass: SIH's own portal rule requires a
  static PDF for final submission, so any video embed would not survive that conversion even if
  it worked live, and cross-machine video-codec reliability is a real risk for a screening
  presented from an unfamiliar machine or projector. If Shubh wants a demo video, the safer
  version is a QR code / short link on the deck pointing to an externally hosted clip, not an
  embedded file — flagged for his call, not decided unilaterally here.
- Must open cleanly in real Microsoft PowerPoint (confirmed installed on this machine at
  `C:\Program Files\Microsoft Office\root\Office16\POWERPNT.EXE`) with no repair prompt, and
  the content after any hypothetical repair must match what was actually designed. This gets
  checked with real PowerPoint via COM automation, not just LibreOffice conversion — LibreOffice
  is materially more tolerant of malformed OOXML than real PowerPoint is, so a clean LibreOffice
  render does not prove a clean PowerPoint open.

## 2. Design direction (to be researched, not guessed)

The pptx skill's own design guidance (color palette theory, layout patterns, typography
pairing, "don't default to blue," dominant-color-plus-accent rule, one repeated visual motif)
is the starting brief, but the actual palette and imagery need to be *specific to this idea* —
KMRL, Kochi Metro, government document overload, AI-assisted document intelligence — not a
generic tech-startup look. This gets delegated as real research, not assumed.

## 3. Work breakdown and delegation (multi-AI framework, minimal direct Claude Code work)

Per Shubh's explicit instruction to use the multi-AI framework and keep Claude Code's own share
of the work small, the coordinator's job here is: dispatch, gather, verify, assemble the actual
file, and run the QA loop. The following phases each delegate to a different CLI where it
makes sense, per the framework's own "use all available delegate AIs" rule:

**Phase A — Design research (delegated).** A CLI with real web search researches a specific,
opinionated visual direction for this exact idea: palette (with hex codes), font pairing,
layout motif, and 6-8 *specific* image concepts per slide (not generic "office" or "technology"
stock imagery — concrete, searchable concepts tied to KMRL/tenders/document-AI). Output:
`01_DESIGN_RESEARCH.md`.

**Phase B — Image sourcing (delegated, real downloads).** A CLI with web access searches the
license-safe sources listed above for the specific concepts from Phase A, and actually
downloads the chosen images to `ppt_v2_assets/images/`, logging source URL and license for
each. Output: `02_IMAGE_SOURCING_LOG.md` plus the actual image files.

**Phase C — Content rewrite (delegated).** A CLI rewrites the deck's copy from the existing
blueprint down to the minimum text a visual-first slide needs — headlines and short labels,
not the bullet-heavy copy used in the government-template version. Grounded in the same locked
facts (flagship feature, stack, real benchmark, real risks). Output: `03_CONTENT_DRAFT_V1.md`.

**Phase D — Adversarial creative review (delegated, different CLI than Phase C).** A second,
different CLI reviews the Phase C draft specifically for whether it reads as unique/memorable
to a judge seeing dozens of decks, and whether the visual concept list from Phase A actually
supports that read. This is the "make it look unique even where the underlying tech is
similar to other RAG projects" instruction — addressed honestly, not by inventing false
claims. Output: `04_CONTENT_ADVERSARIAL_REVIEW.md`.

**Phase E — Content finalized (coordinator synthesis).** Merge C + D into locked, final
per-slide copy. Output: `05_CONTENT_FINAL.md`.

**Phase F — Layout spec (coordinator, informed by A-E).** A concrete, slide-by-slide
composition plan: what image goes where, what text goes where, what the visual hierarchy is.
This is the blueprint the actual build follows, so the build step is mechanical rather than
another round of creative decisions. Output: `06_LAYOUT_SPEC.md`.

**Phase G — Build (coordinator, pptxgenjs).** Assemble the real .pptx from the layout spec and
sourced images. Output: `07_BUILD_LOG.md` plus the actual file.

**Phase H — QA, multiple rounds.**
  1. Content QA (markitdown extraction, check against Phase E). → `08_CONTENT_QA.md`
  2. Visual QA via a fresh-eyes subagent (render to images, hunt for defects), at least one
     fix-and-reverify cycle, same discipline as the v1 deck. → `09_VISUAL_QA_ROUND1.md`,
     `10_VISUAL_QA_ROUND2.md`, and further rounds as needed until a pass finds nothing new.
  3. **Real PowerPoint integrity check** — open the file via PowerPoint COM automation
     (not just LibreOffice), capture whether a repair prompt/event fires, and if content had
     to be repaired, diff it against the layout spec to confirm nothing was silently dropped
     or reformatted. → `11_INTEGRITY_CHECK.md`

**Phase I — Final summary.** → `12_FINAL_SUMMARY.md`, plus a direct message to Shubh when he's
back, since he said he'd be away.

That's 12 documentation files (00 through 12, i.e. 13 counting this one) — comfortably past
the "11 or more" he asked for, and each one is a real artifact from an actual phase of work,
not padding.

## 4. Verification discipline carried over from the rest of this project

Every delegated result gets checked against evidence before being trusted (per the multi-AI
framework's own quality gates) — image licenses get verified, not assumed; claims in the
content draft get checked against the blueprint; the "does this look unique" review is read in
full, not skimmed; and the PowerPoint integrity check is a real programmatic open, not a
LibreOffice proxy treated as equivalent.

## 5. Sequencing note

Phases A-D are independent of each other in principle but B depends on A's concept list, and D
depends on C's draft — so the real execution order is A and C in parallel, then B (from A) and
D (from C) in parallel, then E/F/G/H sequentially. This keeps wall-clock time down despite the
number of phases, appropriate given this is meant to run substantially unattended.
