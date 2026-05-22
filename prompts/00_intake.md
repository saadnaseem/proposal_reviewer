# Stage 0 — Intake & Parse

## Goal
Turn the proposal and the call into clean, structured markdown, render proposal figures to images, and confirm your interpretation with the user before spending research effort.

## Steps

1. **Create the run folder** `proposal_review_YYYYMMDD_HHMMSS/` with subdirs `parsed/ research/ figures/` in the user's cwd. Write the initial `manifest.json` (input paths + `sha256`, call source, mode, timestamp, tool versions).

2. **Parse the proposal** to `parsed/proposal.md`:
   - PDF → use the `anthropic-skills:pdf` skill or `pdftotext -layout`. Preserve section headings, page numbers, tables, figure captions, references, budget lines, milestones, go/no-go gates.
   - docx → `anthropic-skills:docx` skill or `pandoc -t markdown`.
   - Tag each extracted block with its page number (`[p.N]`) so later stages can cite spans.

3. **Parse the call** to `parsed/call.md`:
   - File → same converters. URL → `WebFetch` the page; if it's a PDF link, download and convert.
   - Capture verbatim: the **review/evaluation criteria** and any **weights/percentages**, eligibility, required sections, page/font/margin limits, focus areas/topics, cost-share, deadlines, and any scoring scale the agency itself uses.

4. **Render figures for vision analysis** (Stage 4 will critique them):
   ```bash
   pdftoppm -png -r 200 "<proposal.pdf>" figures/page
   ```
   This produces `figures/page-NN.png`. Use `pdfinfo` to get page count. (If the proposal is docx, convert to PDF first: `pandoc <file>.docx -o /tmp/prop.pdf` or `soffice --headless --convert-to pdf`.) Build a list of which pages contain figures from the captions found in step 2.

5. **Revision/red-team mode**: if the user supplied a prior proposal version and/or prior review, parse them too → `parsed/proposal_prior.md`, `parsed/prior_review.md`. Note the filenames in `manifest.json` under `revision_mode`.

## ✋ Pause — confirm interpretation

Before continuing, tell the user, in a few lines:
- Proposal title, PI/org (if stated), page count, # figures detected.
- The call identifier and the **review criteria you found** (just the names + weights — full deconstruction is Stage 1).
- The focus area/topic you believe the proposal targets within the call.
- Mode (fresh / revision / no-call).

Ask them to confirm or correct before you proceed. If the proposal or call failed to parse cleanly, say exactly what's missing and ask for a better copy rather than guessing.
