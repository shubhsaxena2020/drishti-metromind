# Build Log — DRISHTI / MetroMind Creative Deck
Phase G of `00_PLAN.md`. Built with pptxgenjs (LAYOUT_WIDE, 13.333"×7.5") from
`06_LAYOUT_SPEC.md`, using the real sourced images from `02_IMAGE_SOURCING_LOG.md` and the
final copy from `05_CONTENT_FINAL.md`.

## Tooling

- **pptxgenjs 4.0.1** for slide assembly (already installed globally).
- **react-icons + react-dom + sharp** for rasterizing vector icons to PNG at build time
  (installed globally, verified working before the real build — a standalone icon-render test
  was run first to confirm the pipeline end to end).
- **Google Fonts (OFL license), installed per-user**: Anek Malayalam, IBM Plex Sans, IBM Plex
  Mono. None were present on this machine; downloaded from Google's official font repository
  and installed to `%LOCALAPPDATA%\Microsoft\Windows\Fonts` (no admin rights available for a
  system-wide install). Re-verified via .NET's `InstalledFontCollection` after install — all
  three enumerate correctly, including the specific "Anek Malayalam ExtraBold" weight the
  design brief called for.

## Real bugs found and fixed during the build (not just polish)

1. **Character encoding corruption.** Literal em-dash/en-dash characters typed directly in the
   Node source file got corrupted to U+FFFD when the script ran without `PYTHONUTF8=1` forced
   — same category of Windows-default-codepage issue hit earlier in this project's docx
   generation. Fixed by always invoking the build with `PYTHONUTF8=1 PYTHONIOENCODING=utf-8`.
2. **Slide 4 stat-callout overlap.** The original layout put the "27.3s" benchmark stat in a
   tall box on the right, overlapping and truncating the mitigation column's text mid-word.
   Caught in visual QA round 1. Fixed by moving it to a wide horizontal banner below the
   risk/mitigation rows instead of a competing side column.
3. **Slide 3 empty whitespace, twice.** Round 1 QA found the pipeline sitting too low with dead
   space above and below. First fix (moving elements) was only a partial improvement — round 2
   QA caught that a large gap between the subtitle and the icon row remained. Second fix added
   real content (a divider + a one-line differentiation claim) to fill the space meaningfully,
   not just repositioned elements.
4. **Slide 3 "Cite" icon mismatch.** `FaQuoteRight` rendered as a bold typographic glyph,
   visually inconsistent with the other four vector icons in the pipeline row. Swapped to
   `FaLink`, which matches the others' weight and style.
5. **Slide 4 risk image mismatch.** The largest-by-filesize candidate for the small supporting
   photo was a signal-box *interior* that visual QA flagged as reading like an unrelated
   building rather than the intended "signal diagram board" metaphor. Overrode the
   pick-largest-file default to specifically select the clearer diagram-style candidate.
6. **Low-contrast photo credits.** Attribution text sitting directly on photos had no
   backing and was hard to read in places (especially over lighter parts of an image). Added a
   semi-transparent dark scrim behind every on-photo credit line.
7. **Slide 6 trackline running into dead space.** The vertical "spine" motif extended well past
   its last content point into a large empty zone before the bottom evidence line. First fix
   attempt (a small circular "station marker" shape at the line's end) reproducibly failed to
   render in LibreOffice despite fully valid, correctly-positioned XML — confirmed via direct
   OOXML inspection, not assumed. Rather than keep chasing that rendering quirk, the more
   robust fix was applied: shorten the line itself to match its actual content span.
8. **Real PowerPoint COM open failure — the most significant finding.** LibreOffice conversion
   and the OOXML schema validator both passed clean, but opening the file via real PowerPoint
   COM automation failed outright ("PowerPoint could not open the file" / "file is corrupted
   and unreadable"). Root-caused in two parts:
   - A genuine schema violation: `p:notesMasterIdLst` was in the wrong position in
     `presentation.xml` (after `sldIdLst` instead of before it, per the CT_Presentation
     element order) — likely a pptxgenjs library quirk. Fixed by hand-editing the unpacked XML
     and repacking.
   - Even after that fix, real COM still refused the file, while an *unmodified* copy of the
     original official SIH template opened fine via the identical COM script — proving this
     wasn't a generic environment limitation. Isolated by testing the untouched template
     (worked), the v1 python-pptx-edited deck (failed), and this pptxgenjs-built deck (failed)
     — both independently-generated files failed the same way, the untouched original didn't.
     Resolution: re-saving the file through LibreOffice's own OOXML writer (`--convert-to
     pptx`) normalizes whatever both tools leave subtly non-conformant. The re-saved file opens
     cleanly in real PowerPoint with no repair prompt — verified via COM, not assumed. A
     before/after visual re-check confirmed the LibreOffice re-save introduced no visual drift.

## Final file

`DRISHTI_MetroMind_Creative_Deck.pptx` — the LibreOffice-normalized version, confirmed via
real PowerPoint COM automation to open cleanly with no repair prompt. See
`11_INTEGRITY_CHECK.md` for the full verification record.
