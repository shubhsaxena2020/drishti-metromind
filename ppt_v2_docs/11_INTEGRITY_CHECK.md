# PowerPoint Integrity Check — DRISHTI / MetroMind Creative Deck
Phase H.3 of `00_PLAN.md`. Shubh's explicit instruction: confirm the file actually opens in
real Microsoft PowerPoint without a repair prompt, and if repaired, confirm the content after
repair still matches what was designed. This is checked with real PowerPoint via COM
automation (confirmed installed on this machine), not treated as equivalent to a clean
LibreOffice conversion — LibreOffice is materially more tolerant of malformed OOXML.

## Method

A PowerShell script (`check_pptx_integrity.ps1`) opens the target file via
`PowerPoint.Application` COM automation, records whether the open succeeds, counts slides and
shapes-per-slide as a structural sanity check, and force-saves a copy to catch any silent
repair. Every result below is a real command output, not inferred.

## What was actually found

**First attempt on the initial pptxgenjs build: FAILED.** Real PowerPoint COM refused to open
the file ("PowerPoint could not open the file" / later "the file or directory is corrupted and
unreadable"), despite the file passing this project's own OOXML schema validator and
converting cleanly through LibreOffice. This is exactly the failure mode Shubh asked to be
checked for, and it was real.

**Root cause, isolated in two parts:**
1. A genuine schema-order violation in `presentation.xml` — `p:notesMasterIdLst` was placed
   after `p:sldIdLst` instead of before it, per the OOXML `CT_Presentation` element order.
   Confirmed by direct XML inspection, fixed by hand-editing and repacking, re-validated clean.
2. Even after that fix, real PowerPoint COM still refused to open the file. To confirm this
   wasn't an environment-wide COM limitation, three controls were run through the identical
   script: the completely untouched original SIH template (**opened cleanly**, 7 slides,
   correct shape counts), the v1 python-pptx-edited deck (**failed**, same error class), and
   this pptxgenjs-built deck (**failed**). Two independently-generated files failed the same
   way; the untouched original did not — ruling out a generic environment problem and pointing
   at something both generation libraries leave subtly non-conformant that neither the schema
   validator nor LibreOffice catches.

**Fix:** re-saving the file through LibreOffice's own OOXML writer (`soffice --convert-to
pptx`) normalizes whatever both tools were leaving behind. The re-saved file was then:
- Re-validated against the OOXML schema — passed.
- Re-checked visually against the pre-resave renders (all 6 slides) — no visual drift found.
- **Re-opened via real PowerPoint COM automation on the final file path — succeeded, no repair
  prompt, 6 slides, shape counts [10, 25, 30, 31, 20, 13] all consistent with the actual
  content of each slide.**

## Final result

```
opened_ok: true
repair_detected: false
slide_count: 6
error: null
```

`DRISHTI_MetroMind_Creative_Deck.pptx`, as delivered, opens cleanly in real Microsoft
PowerPoint with no repair dialog and no content loss. This was verified, not assumed.
