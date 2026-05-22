# Stage 7 — Adversarial QA Engine

## Goal
Stress-test the proposal's load-bearing claims with pointed questions and honest answers grounded in the proposal + research. This was ScholarPeer's single most impactful component (ablating QA cost ~26% review quality) — it converts vague unease into specific, defensible findings.

## Method
1. From the **claims ledger** (Stage 2), the **discrepancies** (Stage 5), and the **panel weaknesses** (Stage 6), generate **8–12 probing questions** — one per major aim/claim/risk. Favor questions a tough panelist would ask. Examples of the genre:
   - "The proposal claims <X improves Y by Z%> — is that supported by the cited figure/data, or asserted? Does Stage 3 literature agree or contradict?"
   - "Which milestone actually falsifies the central claim that <…>? If none, what's the gap?"
   - "Does partner <P> provide an operational capability the call requires, or only advisory input?"
   - "Is the go/no-go threshold for <gate> justified, and how does it compare to field norms / the prior version?"
   - "What SOTA competitor from Stage 3 is not addressed, and how would a reviewer weigh that?"

2. **Answer each question** by cross-referencing the proposal's own sections, the figures, and the research notes. Verdict per question: **supported / partially supported / unsupported / contradicted**, with the evidence (proposal span or URL).

3. Don't accommodate: if the proposal can't answer, say so plainly. Note any question that is actually fine — credit defensible claims too (calibration).

## Output → `parsed/adversarial_qa.md`
```
### Q1: <question>  [targets criterion: …]
A: <answer grounded in proposal §/Fig + research URL>
Verdict: supported | partial | unsupported | contradicted
Implication: <how this should move a score / what recommendation it generates>
```

This feeds the Area Chair (Stage 8) as fact-checkable, significance-weighted input.

Status line: e.g. "Stage 7: 10 probes — 3 unsupported, 2 contradicted by literature, 4 partial, 1 solid."
