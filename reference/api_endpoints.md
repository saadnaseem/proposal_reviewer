# Tools & Endpoints

## Document parsing
- **PDF → text/md:** `pdftotext -layout in.pdf out.txt`; or the `anthropic-skills:pdf` skill for tables/structure.
- **docx → md:** `pandoc in.docx -o out.md`; or `anthropic-skills:docx` skill.
- **docx → pdf** (to render figures): `soffice --headless --convert-to pdf in.docx` or `pandoc in.docx -o out.pdf`.
- **Page count / info:** `pdfinfo in.pdf`.

## Figure rendering (Stage 4)
```bash
pdftoppm -png -r 200 in.pdf figures/page          # all pages → figures/page-NN.png
pdftoppm -png -r 300 -f N -l N in.pdf figures/zoom # single page, high DPI
```
Then `Read` the PNG (the Read tool renders images visually for critique).

## Literature deep research (Stage 3)

### paperclip — full text PMC / bioRxiv / medRxiv / arXiv
```bash
export PATH="$HOME/.local/bin:$PATH"
paperclip search -n 10 "<query>"
paperclip map    --from <search_id> "<per-paper question>"
paperclip reduce --from <search_id> "<synthesis instruction>"
```
Citation form: `https://citations.gxl.ai/papers/<doc_id>#L<n>`.

### consensus MCP (bio-research)
Search tool for scientific-claim consensus. Cite results inline `[1]`,`[2]`; list hyperlinked at end; reproduce its required sign-up/usage message verbatim if present. Batch ≤3 searches; on rate-limit wait 30s.

### WebSearch / WebFetch
Broad queries + specific URLs. Useful award/program databases:
- NIH RePORTER — reporter.nih.gov
- NSF award search — nsf.gov/awardsearch
- DOE / OSTI — osti.gov
- SBIR/STTR — sbir.gov
- ARPA-E — arpa-e.energy.gov/our-programs

## Grounding rule
Every cited claim must resolve to a **retrievable URL** you actually fetched, or a **proposal span** (`§ / p.N / Fig N`). No hallucinated references. Respect the proposal's submission-date cutoff when judging "missing" citations.
