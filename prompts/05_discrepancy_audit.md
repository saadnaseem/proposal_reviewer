# Stage 5 — Discrepancy & Consistency Audit

## Goal
Hunt for internal contradictions and call-adherence gaps — the things a sharp program manager catches on a close read. This is ScholarPeer's technical-soundness pass adapted to proposals. Output a concrete **discrepancy table** (feeds the report) and complete the **adherence checklist**.

## A. Internal consistency (cross-check the proposal against itself)
Walk the claims ledger (Stage 2), the work plan, the budget, and the figure verdicts (Stage 4). Look for:

- **Narrated-but-not-scoped** — capabilities promised in the narrative/aims/figures that have **no corresponding milestone, deliverable, or go/no-go gate**. (The single highest-value finding; see `example_review.docx` §3.1.)
- **Claim vs. evidence** — load-bearing claims backed only by assertion, or by a figure that doesn't actually show it (from Stage 4).
- **Milestones vs. ambition** — do the milestones actually test the central promise, or only peripheral pieces? Is the headline capability **falsifiable** within the work plan?
- **Go/no-go integrity** — are thresholds defined? Were they **weakened vs. a prior version** (revision mode) or set suspiciously low/unjustified? (example_review.docx §3.5: No-go moved 0.60→0.50 with no justification.)
- **Budget consistency** — totals add up; institution/category splits match the narrative; unexplained changes; effort vs. role mismatches; a major deliverable (e.g. a TEA) with no funded/named lead.
- **Scope vs. claim** — does the broad impact claim match the actually-proposed (often narrower) work? Over-generalization.
- **Numbers integrity** — every percentage/metric/market-size the proposal cites: is it sourced or asserted? Cross-check the big ones against Stage 3 research.
- **Partner reality** — are partners operational (data, facilities, cost share, commercial pull) or advisory-only? Does an advisory partner stand in for a required operational one?

## B. Call adherence (proposal vs. Stage 1 rubric)
For each **mandatory requirement** and the **focus-area required artifact(s)**: mark **met / partial / missing** with the proposal location or the gap. The focus-area artifact check is critical — *using the topic's vocabulary is not the same as delivering the topic's required artifact.*

## Output → discrepancy table + adherence checklist (write into `scorecard.json` and a scratch `parsed/audit.md`)
```
## Discrepancies
| # | Type | Finding | Location | Severity (high/med/low) | Affects criterion |
|---|------|---------|----------|-------------------------|-------------------|

## Call adherence
| Requirement / required artifact | Status (met/partial/missing) | Evidence / gap |
```

Severity drives the ranking of weaknesses in the report. Each discrepancy must cite a **location** (proposal span) and, where research-based, a URL.

Status line: e.g. "Stage 5: 9 discrepancies (3 high — incl. focus-area artifact missing, go/no-go weakened, advisory-only partner); adherence 7/10 met, 1 partial, 2 missing."
