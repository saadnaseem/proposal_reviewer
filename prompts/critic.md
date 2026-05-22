# Self-Critique Template

Apply after **Stage 1, Stage 6, and Stage 9**. The goal is to catch sloppy reasoning before it propagates into the report.

## Generic checks (every stage)
1. **Grounding** — does every score / strength / weakness cite a proposal span or a retrievable URL? Any ungrounded claim → drop it or label it explicitly as reviewer judgment.
2. **Specificity** — vague claims ("the approach is weak") vs. specific ("Aim 2 has no control for X; milestone M2 doesn't test it"). Rewrite the vague ones.
3. **Falsifiability** — would I recognize if I were wrong? What in the proposal would change my mind?
4. **Cherry-picking** — am I ignoring strengths that cut against a harsh verdict, or weaknesses that cut against a generous one?
5. **Numbers integrity** — every count/%/score I cite traces to the scorecard, the audit, or a source. If not, recompute.
6. **Calibration** — am I using the full 1/2/3 range, or defaulting to 2 for everything? Are 1s genuinely competitive and 3s genuinely score-sinking?

## Stage 1 (call deconstruction) — additional
- Did I extract the call's **actual** criteria and weights, or impose a generic template? Defer to the call's wording.
- Did I invent any weight or page limit the call doesn't state? (Must be "unspecified," not guessed.)
- Did I capture the **focus-area required artifact** (not just the topic title)?

## Stage 6 (panel) — additional
- Do the personas actually differ, or did they collapse into one voice? Real diversity surfaces bias.
- Anti-sycophancy (revision mode): did any persona credit vocabulary-only changes as real improvement?
- Authority/anchoring: did any score lean on PI/institution prestige or the abstract's framing rather than evidence?
- Is each criterion grounded by at least one concrete proposal location?

## Stage 9 (report) — additional
- Is the overall recommendation **consistent** with the weighted per-criterion scores and the mandatory-requirement results?
- Does every paragraph carry a number, a location, a citation, or a named criterion? Cut filler.
- Are recommendations actionable (a reviewer could execute them), not "needs more work"?
- Are caveats and the human-makes-the-decision framing prominent, not buried?
- Do the References all resolve to real URLs?

## Output (markdown block, then apply revisions)
```
## Self-critique (Stage <N>)
- Grounding: [pass | issue: …]
- Specificity: [pass | issue: …]
- Calibration: [pass | issue: …]
- Cherry-picking: [pass | issue: …]
- Numbers: [verified against scorecard/audit]
- (stage-specific): [...]
Revisions applied: [none | list]
```
