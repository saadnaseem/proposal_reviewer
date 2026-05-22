# Stage 8 — Area Chair Meta-Review

## Goal
Act as the Area Chair / lead panelist. Fact-check the panel, reconcile disagreement, and produce the **consensus per-criterion scores + confidence** and the overall recommendation that the report will present. This is ReviewerToo's fact-checking metareviewer + AgentReview's AC.

## Inputs
Panel reviews (Stage 6), adversarial QA (Stage 7), discrepancy + adherence audit (Stage 5), figure critique (Stage 4), research notes (Stage 3), criteria rubric (Stage 1).

## Procedure

1. **Fact-check the panel.** For each significant claim a persona made, verify it against the proposal text and research. Discard claims that are wrong or ungrounded; keep and weight the rest by significance (a fatal focus-area gap outweighs a typo). Note any persona that over- or under-reacted.

2. **Reconcile per-criterion scores.** For each criterion, look at the four persona scores. Don't just average — **adjudicate**: which persona had the evidence right? Resolve splits using the QA verdicts and the audit. Assign the consensus **score (1/2/3)** + **confidence (H/M/L)**. Confidence is High when personas agree and evidence is strong; Low when they split or evidence is thin. Record the dissent if it's substantive.

3. **Compute the overall.** Combine criterion scores using the call's **weights** (Stage 1). The overall recommendation must be **consistent** with the weighted scores and the mandatory-requirement results:
   - mostly 1s, no high-severity discrepancy, all mandatory met → **Fund / competitive**
   - mixed 2s, fixable high-severity items → **Fund with required revisions / hold-resubmit**
   - any 3 on a high-weight criterion, a missing focus-area artifact, or a failed mandatory requirement → **Major revision needed / decline as-is**
   Set overall confidence too.

4. **Rank the findings.** Order weaknesses by impact-on-score (severity × criterion weight). Order recommendations by how much they would move the composite — this drives the report's ranked lists.

## Output → finalize `scorecard.json` and write `parsed/meta_review.md`
- Every criterion: consensus score, confidence, 1–2 line rationale, key evidence, dissent (if any).
- Overall: weighted score, recommendation, confidence.
- Ranked weaknesses and ranked recommendations (with the criterion each addresses and expected score impact).

Status line: e.g. "Stage 8: overall = Fund-with-required-revisions (Med confidence). Criteria 1/2/2/3/2. Top lever: deliver one focus-area artifact in the work plan (Approach 3→2)."
