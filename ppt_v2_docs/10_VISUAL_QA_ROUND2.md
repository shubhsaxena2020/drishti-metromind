# Visual QA — Rounds 2 and 3
Continuation of Phase H.2. Two more fresh-eyes subagent passes, each re-verifying the previous
round's fixes by name rather than assuming they landed, plus a fresh bug hunt each time.

## Round 2 findings

- Slide 4 overlap: **confirmed fixed.**
- Slide 3 whitespace: **only partially fixed** — the pipeline row itself was repositioned, but
  a large gap between the subtitle and the icon row remained.
- Slide 3 "Cite" icon read as a mismatched typographic glyph next to the other four vector
  icons.
- Slide 4's small supporting photo (the largest-by-filesize candidate) showed a signal-box
  *interior* that looked like an unrelated building rather than the intended diagram metaphor.
- Photo credit text on slides 1 and 5 had low contrast sitting directly on photo content, no
  backing.
- Slide 6's vertical trackline motif ran through a large empty zone below its last bullet
  point, reading as unintentional rather than a deliberate design element.
- Minor: slide 1's trackline crossed a busy part of the train photo; slide 2's bullet list sat
  slightly close to the footer bar. Both assessed as low-severity and left as-is given the
  overlay/margin already in place.

## Round 2 fixes applied

- Added a divider + one-line differentiation callout to slide 3, filling the gap with real
  content instead of just repositioning elements.
- Swapped the `Cite` icon from `FaQuoteRight` to `FaLink` for visual consistency.
- Overrode the image-selection default for slide 4 to specifically pick the clearer
  "signal diagram board" photo instead of the largest file.
- Added a semi-transparent scrim behind every on-photo credit line.
- Redistributed slide 6's bullet points further down the trackline and attempted a small
  circular "station marker" at the line's end.

## Round 3 findings (re-verification)

- Slide 3 gap: **confirmed fixed.**
- Cite icon: **confirmed fixed** — zoomed inspection shows a proper vector glyph matching the
  set.
- Slide 4 photo + banner: **confirmed fixed**, no overlap, on-topic image.
- Photo credit contrast: **confirmed fixed** on both flagged slides.
- Slide 6 station marker: **not present** — the redistribution half of the fix landed, but the
  marker shape itself never rendered in the output.
- No new overlaps, cutoffs, footer collisions, or contrast issues found anywhere else. Overall
  deck assessed as visually consistent and premium slide-to-slide.

## Investigation of the missing station marker

Reproduced independently of visual QA: the shape's XML was verified present, correctly
positioned, and schema-valid (confirmed by direct inspection of the packed OOXML — position,
size, fill, and border all matched exactly what the build script specified). Tried a
higher-contrast fill as a first fix attempt; still did not render. Rather than continue
debugging a LibreOffice-specific rendering quirk with no clear cause, the more robust fix was
applied instead: shorten the trackline itself to end exactly at its last real content point,
which removes the "runs into nothing" problem without depending on a shape that wouldn't
render. Re-rendered and confirmed clean — see `07_BUILD_LOG.md` item 7 for the full account.
