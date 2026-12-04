# Final Summary — DRISHTI / MetroMind Creative Deck
Phase I of `00_PLAN.md`. Written for Shubh to read when he's back.

## What this is

A second, custom-designed pitch deck for the internal college screening — distinct from the
earlier government-template deck (`DRISHTI_SIH_Idea_PPT*.pptx/pdf`), per the clarification
that the internal round doesn't require the official portal template. Same 6-slide, no-
paragraphs constraint; everything else — palette, typography, layout, imagery — built fresh
and specific to this idea rather than reused from the first deck.

## Deliverables

- **`DRISHTI_MetroMind_Creative_Deck.pptx`** — the deck. Verified via real PowerPoint COM
  automation to open cleanly with no repair prompt (see `11_INTEGRITY_CHECK.md`).
- **`DRISHTI_MetroMind_Creative_Deck.pdf`** — static export, safe fallback regardless of fonts
  or software on a presentation machine.
- **`ppt_v2_assets/images/`** — every sourced photo/logo, all real and license-traceable (see
  `02_IMAGE_SOURCING_LOG.md`).
- **`ppt_v2_docs/00`–`12`** — this full documentation trail (13 files), covering the plan,
  design research, image sourcing, two independent content passes, an adversarial creative
  review, the layout spec, the build log, and three rounds of visual QA plus the PowerPoint
  integrity check.

## How the work was distributed

Per the multi-AI framework instruction to keep this session's own share of the work small:
- **Codex** did the visual design research (real web search — found KMRL's actual brand
  aquamarine, built the "Clause Trackline" motif) and, after OpenCode's relay failed on an
  account-exhaustion error, the adversarial creative review.
- **Hermes** wrote the first content draft, independently landing on the same core throughline
  Codex's later review confirmed was the deck's actual strongest hook.
- **Antigravity** sourced and downloaded 22 real, license-verified images across Wikimedia
  Commons, Unsplash-equivalent free sources, and official logos — a ~20-minute unattended run.
- **OpenCode** was assigned the adversarial review first; failed on relay token exhaustion (an
  infra issue, not a content problem) and was reassigned to Codex rather than retried blind.

This session's own direct work was: the upfront plan, font installation, the actual
pptxgenjs assembly, three rounds of QA-driven layout fixes, and — the one piece that mattered
most — root-causing and fixing the real PowerPoint COM open failure that neither the schema
validator nor LibreOffice caught.

## The one finding worth remembering

Both this deck (pptxgenjs) and the earlier v1 deck (python-pptx edits on the official
template) failed to open in real PowerPoint via COM automation, while the completely
untouched original template opened fine. This wasn't visible from LibreOffice conversion or
schema validation alone — it only surfaced because the integrity check used real PowerPoint,
per your explicit ask. The fix (re-saving through LibreOffice's own OOXML writer) is now
baked into the build process for both decks going forward.

## What's still your call

- **Which deck to actually present** — the government-template deck or this one — is yours to
  decide; nothing here assumes one replaces the other.
- **Whether to add anything about the four non-building team members' presentation prep** —
  deliberately kept off every judged slide in both decks; that material still doesn't exist
  yet if you want it drafted separately.
- **The embedded-video question** — flagged in `00_PLAN.md` §1 and not pursued, in favor of a
  QR/link approach if you want a demo video referenced at all.
