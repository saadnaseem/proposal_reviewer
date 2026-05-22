# Stage 1 — Call Deconstruction

## Goal
Convert the funding call into a **machine-checkable rubric**. This rubric is the spine of the entire review — every later stage scores against it. Write it to `parsed/criteria_checklist.md` and seed `scorecard.json`.

## Extract, verbatim where possible

1. **Scored evaluation criteria** — the named criteria the agency uses to judge merit, with their **weights** (percent or relative). Quote the call's own wording for each criterion; do not paraphrase it away. If the call gives sub-bullets under a criterion, capture them — those are what reviewers actually check.

2. **Mandatory requirements (pass/fail, not scored)** — eligibility, page limits, font/margin, required sections (e.g. data management plan, biosketches, budget justification, letters of support), cost-share, deadlines, allowed/disallowed costs, focus-area scope. These become the **adherence checklist**.

3. **Focus-area / topic scope** — what the specific topic *explicitly asks for*. The single most common fatal flaw (see `example_review.docx`) is a proposal that uses the topic's vocabulary but does not deliver the topic's required artifact. Capture the exact language of what the topic must produce.

4. **Agency priorities & framing** — mission language, strategic priorities, "the program seeks…" statements. These weight the impact/significance judgment.

See `reference/call_types.md` for the typical criteria patterns of DOE (FOA), NIH (Significance/Innovation/Approach/Investigators/Environment), NSF (Intellectual Merit + Broader Impacts), ARPA-E, and SBIR/STTR — use it to recognize and normalize criteria, **but always defer to the actual call's wording**.

## Output: `parsed/criteria_checklist.md`

```
## Scored criteria
| # | Criterion (call's wording) | Weight | What reviewers check (sub-bullets) |
|---|---|---|---|

## Mandatory requirements (pass/fail)
| Requirement | Source (call §/page) | How to verify in proposal |
|---|---|---|

## Focus-area required artifact(s)
- <exact thing the topic must deliver>

## Agency priorities
- <bullet list with call citations>
```

Seed `scorecard.json`:
```json
{
  "mode": "fresh|revision|no-call",
  "criteria": [{"name": "...", "weight": 0.30, "score": null, "confidence": null, "evidence": []}],
  "mandatory": [{"requirement": "...", "status": null}],
  "discrepancies": [],
  "overall": {"score": null, "recommendation": null, "confidence": null}
}
```

## No-call mode
If no call was provided, use the generic merit rubric in `reference/call_types.md` (Novelty/Significance, Approach/Feasibility, Team/Resources, Impact, Budget) and record `"mode": "no-call"`. Say so prominently.

## ✋ Pause — confirm criteria + weights
Show the user the scored criteria + weights and the mandatory list. Ask them to confirm, adjust weights, or add agency priorities you may have missed. **Do not invent weights** — if the call doesn't specify them, mark "equal/unspecified" and ask.

## Then run self-critique (`critic.md`, Stage 1 checks).
