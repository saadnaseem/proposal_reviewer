# Stage 6 — Reviewer Panel

## Goal
Run an independent, multi-persona panel that scores the proposal against the Stage 1 criteria. Independence + diversity is the bias-reduction mechanism (ReviewerToo); the Area Chair (Stage 8) reconciles them.

## Orchestration
- Read `personas.md` first.
- Launch **one subagent per persona in a single message** (default 4 → P1–P4). Use `general-purpose` agents.
- Each agent gets the identical packet (proposal summary, criteria checklist, research notes, figure critique, audit) + its persona charter + the user's optional reviewer instructions.
- Agents **do not see each other's output.** Single-turn each — no back-and-forth (avoids groupthink and rebuttal sycophancy).

## Each persona returns (structured)
```
## Persona: <P#>
### Per-criterion scores
| Criterion | Score (1/2/3) | Confidence (H/M/L) | Justification | Evidence (proposal span or URL) |

### Strengths
- <grounded bullet>
### Weaknesses
- <grounded bullet, tagged with the criterion it hurts and severity>
### Recommendations (this persona)
- <concrete, actionable>
### Overall (this persona)
- Score (1/2/3), confidence, one-line recommendation (fund / hold-revise / decline)
```

## Rules
- **Score scale:** 1 = meets/strong, 2 = needs improvement, 3 = poor/significant improvement (lower is better). Use the full range; calibrate per `personas.md`.
- **Grounding mandatory:** every score and bullet cites a proposal span (`§/p/Fig`) or a research URL. Drop anything you can't ground.
- **No fabrication:** if a persona lacks evidence for a criterion, score it Low confidence and say what's missing.
- Save all four persona outputs to `parsed/panel_reviews.md`.

## Then run self-critique (`critic.md`, Stage 6 checks) on the collected panel before handing to the Area Chair — check for cherry-picking, ungrounded claims, and miscalibrated scores across personas.

Status line: e.g. "Stage 6: 4 personas done. Criterion spread — Sci Merit {1,2,2,2}, Approach {2,3,2,3}, Program-fit {3,3,2,3}; disagreement on Team."
