# Visual QA — Round 1
Phase H.2 of `00_PLAN.md`. Fresh-eyes subagent inspection of the first build, rendered to
images via LibreOffice + poppler.

## Findings

1. **Slide 4 — critical bug.** The dark "27.3s" stat-callout box overlapped the risk/mitigation
   list's mitigation column, truncating text mid-word ("Lean AI delegation, honest MVP s...").
2. **Slide 3 — layout imbalance.** Large uneven empty whitespace above and below the pipeline
   icon row; the slide read as noticeably emptier than the others.

## Disposition

Both fixed before the next round:
- Slide 4: stat callout moved from a competing side column to a wide horizontal banner below
  the risk/mitigation rows — eliminates the overlap entirely rather than just narrowing it.
- Slide 3: pipeline row moved up, subtitle/pipeline/stack-bar spacing tightened.

(Slide 3's fix later proved only partial — see `10_VISUAL_QA_ROUND2.md`.)
