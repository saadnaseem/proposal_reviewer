# Stage 4 — Figure Analysis (vision)

## Goal
Critique every figure the way a reviewer skimming the PDF would — and catch the classic failure mode: a figure that *looks* like a deliverable but is an aspirational cartoon, not data (e.g. `example_review.docx`: "the digital twin is present in Figure 1 as a block diagram and in the narrative as a capability claim" — but no actual artifact).

## Steps

1. Use the `figures/page-NN.png` images rendered in Stage 0. For each page that contains a figure, **Read the PNG** (the Read tool renders it visually) so you can actually see it. If a single figure needs a closer look, re-render that page at higher DPI:
   ```bash
   pdftoppm -png -r 300 -f <N> -l <N> "<proposal.pdf>" figures/zoom
   ```

2. For **each figure**, assess and record:
   - **Legibility** — readable at print size? axis labels, units, scale bars, legend, sample sizes present?
   - **Type** — real data / simulation / schematic / cartoon / borrowed-from-elsewhere? State which.
   - **Claim support** — find where the text cites this figure (from the claims ledger / proposal summary). Does the figure actually *support* that claim, or is it decorative / aspirational? **A schematic of a desired capability is not evidence the capability exists.** Flag any gap as a discrepancy candidate for Stage 5.
   - **Narrative match** — do the numbers/trends in the figure match what the text says about them?
   - **Integrity flags** — missing error bars, truncated/dual axes, no n, cherry-picked range, reused panel, unlabeled units, "representative" with no replication.

## Output: `figures/figure_critique.md`
```
### Figure N (p.X) — <caption>
- Type: <data | schematic | cartoon | …>
- Legibility: <pass | issues: …>
- Cited at: <§/p where text references it>; supports claim #<k>? <yes | partial | no — it's a schematic, not data>
- Narrative match: <ok | mismatch: …>
- Integrity flags: <none | …>
- Verdict: <strength | minor fix | weakness → discrepancy>
```

Push every "weakness" verdict into the Stage 5 discrepancy table. If figures couldn't be rendered, note it and review the text's claims about them instead.

Status line: e.g. "Stage 4: 5 figures — 2 strong (real data), 2 schematic-as-evidence (flagged), 1 missing error bars."
