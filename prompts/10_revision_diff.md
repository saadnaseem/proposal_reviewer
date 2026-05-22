# Stage 10 — Revision / Red-Team Diff  (revision mode only)

## Goal
When a prior proposal version and/or a prior review were supplied, evaluate the revision *as a revision*: what changed, whether prior findings were actually closed, and how scores moved. Mirrors `example_review.docx`, which reviewed `narrative_new.pdf` against `narrative.pdf`. Run **before Stage 9**; its output becomes the report's "Revision delta" section.

## Inputs
`parsed/proposal_summary.md` (current), `parsed/proposal_prior.md`, `parsed/prior_review.md` (if given), current discrepancies/scores (Stages 5–8).

## Procedure

1. **Change inventory.** Diff current vs. prior: new/removed/reworded aims, milestones, partners, budget lines, go/no-go thresholds, figures. Distinguish **substantive re-scoping** from **cosmetic re-framing** (adding the call's vocabulary without changing the work plan — a recurring pattern; example_review §1: "largely a re-framing rather than a re-scoping").

2. **Prior-finding tracker.** For each finding in the prior review (or each prior-version weakness you can reconstruct), classify: **Resolved / Partially addressed / Narrated-only (vocabulary added, work plan unchanged) / Unaddressed / Newly introduced**. Cite the current-proposal location.

3. **Threshold-weakening check.** Did any go/no-go gate, success metric, or scope get *weakened* between versions without justification? Flag explicitly (example_review §3.5).

4. **Score deltas.** For each criterion, compare the consensus score to the prior score (from the prior review if available, else estimate the prior and label it as such). Report direction and the reason. **Do not** credit score gains for vocabulary-only changes — only for changes that close the underlying gap (anti-sycophancy).

## Output → `parsed/revision_delta.md`
```
## Change inventory
- substantive: …    cosmetic/re-framing: …

## Prior-finding tracker
| Prior finding | Status | Evidence in revision (loc) |

## Threshold/scope changes
| Item | Prior | Now | Justified? |

## Score deltas
| Criterion | Prior | Now | Δ | Reason |
```

Status line: e.g. "Stage 10: 6 prior findings — 2 resolved, 2 narrated-only, 2 unaddressed; go/no-go weakened (unjustified); net score +0.0 to +0.3, gated on the focus-area artifact."
