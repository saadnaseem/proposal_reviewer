# Stage 9 — Synthesis Report

## Goal
Assemble `report.md` — the deliverable — from everything upstream. Structure follows `example_review.docx` (the human red-team review we're modeling). Use `templates/report_template.md` as the skeleton.

## Assemble these sections (in order)

1. **Header** — proposal title, PI/org, the call (ID + topic/focus area), reviewer framing (persona/instructions if given), mode (fresh / revision / no-call), date.
2. **Executive Summary** — the posture (Fund / Fund-with-required-revisions / Major-revision / Decline) + the 3–4 decisive findings in plain language. State the overall weighted score and confidence. End with the floor-vs-decision framing: this raises the floor and flags issues; the human PM/panel decides.
3. **What the Proposal Got Right** — genuine strengths, grounded. Don't pad; credit real ones.
4. **Critical Weaknesses** — ranked by impact (Stage 8 ranking). Each: the finding, why it matters, the criterion it hurts, evidence (proposal span or URL).
5. **Recommendations** — ranked by expected score impact. Concrete and actionable ("Add a Milestone N that delivers X and is falsifiable by metric Y"), not vague ("improve clarity"). Where useful, mirror example_review's Priority-1..N framing.
6. **Criterion-by-criterion scorecard** — table:
   `| Criterion | Weight | Score (1/2/3) | Confidence | Key evidence | What would raise it |`
   plus a short paragraph per criterion with the rationale and any dissent.
7. **Discrepancy table** — from Stage 5 (type, finding, location, severity, criterion).
8. **Call-adherence checklist** — required element / focus-area artifact → met / partial / missing → evidence-or-gap.
9. **Figure feedback** — per-figure verdict from Stage 4.
10. **Revision delta** (revision mode only) — from Stage 10: addressed vs. unaddressed prior findings + per-criterion score deltas.
11. **Overall recommendation** — restated with the weighted logic, and the *minimum viable revisions to reach the funding line* (à la example_review §6).
12. **References** — every supporting/disapproving citation with a retrievable URL; agency-document URLs; note the time cutoff used.

## Style
- Specifics over adjectives: every paragraph should carry a number, a location, a citation, or a named criterion. If it doesn't, cut it.
- Honest, not harsh; not sycophantic. Name caveats prominently, don't bury them.
- The scorecard, discrepancy table, and adherence checklist are the spine — make them skimmable.

## Finalize
- Ensure `report.md`, `scorecard.json`, and the `figures/`,`research/`,`parsed/` artifacts are all written.
- Update `manifest.json`: completion time, any `degraded_stages`.

## Then run self-critique (`critic.md`, Stage 9 checks). Apply fixes.

## ✋ Pause — final review
Present the Executive Summary + scorecard to the user. State where the full report lives. Offer: adjust criteria weights and re-score, deepen research on a specific weakness, draft an author-facing response letter, or (if they ask) export to docx via the docx skill. Reaffirm: the human makes the funding decision.
