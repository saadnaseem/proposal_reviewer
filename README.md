# proposal-reviewer

A [Claude Code](https://claude.com/claude-code) **skill** that reviews a scientific funding proposal against its funding call and produces a rigorous, citation-grounded report: how to improve the proposal, whether it adheres to the call, and where its own claims are internally inconsistent.

It runs a multi-agent pipeline — call deconstruction → comprehension → deep literature/prior-art research → figure analysis (vision) → discrepancy audit → an independent multi-persona reviewer panel + adversarial QA → an Area Chair meta-review → a scored markdown report. Scoring is **1 = strong, 2 = needs improvement, 3 = poor**, per criterion, each with a confidence level and evidence. Supports a **fresh review** and a **revision/red-team** mode (new vs. prior version).

Design draws on three peer-review-with-LLM papers — **AgentReview**, **ReviewerToo**, and **ScholarPeer** (see [`reference/source_papers/README.md`](reference/source_papers/README.md)).

---

## Install (use as a Claude Code skill)

Skills live in `~/.claude/skills/<skill-name>/`. Clone this repo **directly into that location** so the folder is named `proposal-reviewer`:

```bash
git clone https://github.com/saadnaseem/proposal_reviewer.git ~/.claude/skills/proposal-reviewer
```

Already cloned elsewhere? Either move it or symlink it (the same pattern Claude Code uses for shared skills):

```bash
ln -s /path/to/proposal_reviewer ~/.claude/skills/proposal-reviewer
```

> **Why this exact path:** the skill's stage files reference `~/.claude/skills/proposal-reviewer/prompts/...`. Cloning to that directory makes those paths resolve. If you install somewhere else, update those paths or use the symlink above.

**Verify** it's picked up — start (or restart) Claude Code and run:

```
/proposal-reviewer
```

You should see the skill load and ask for the proposal + the call. (You can also just say: *"review this proposal against this call"* and attach the files.)

### Update later

```bash
cd ~/.claude/skills/proposal-reviewer && git pull
```

---

## Prerequisites

The skill orchestrates Claude's built-in tools plus a few CLIs for parsing and figures:

| Tool | Used for | Install |
|------|----------|---------|
| **pandoc** | docx/markdown ↔ conversion, report → docx | `brew install pandoc` |
| **poppler** (`pdftotext`, `pdftoppm`, `pdfinfo`) | parse call PDFs, render figures for vision critique | `brew install poppler` |
| **WebSearch / WebFetch** | deep research (built into Claude Code) | — |
| *(optional)* **paperclip** | full-text PMC/bioRxiv/arXiv search | optional; the skill falls back to WebSearch |
| *(optional)* **consensus MCP** | scientific-claim consensus | optional |

Everything else (the reviewer panel, Area Chair, scoring) runs inside Claude Code.

---

## Usage

1. Put your **proposal** (PDF or docx) and the **funding call** (PDF / text / URL) somewhere accessible.
2. In Claude Code: `/proposal-reviewer` — or attach both files and ask for a review.
3. The skill asks for anything missing (proposal, call, optional reviewer instructions, mode), then runs end-to-end, **pausing at ✋ gates** to confirm: (a) its interpretation of the documents, (b) the scored criteria + weights it extracted from the call, and (c) the final report.

**Optional inputs** you can provide up front:
- Reviewer instructions (persona/seniority, agency priorities to weight, specific concerns, page/format limits, conflict-of-interest notes, target topic within the call).
- **Revision/red-team mode:** also provide a prior proposal version and/or a prior review — the skill diffs them and reports score deltas.
- **No-call mode:** if you have no call, it reviews against generic merit criteria (and says so).

### Output

A timestamped folder in your working directory:

```
proposal_review_YYYYMMDD_HHMMSS/
├── report.md            # the deliverable (exec summary, ranked weaknesses + recommendations,
│                         #   per-criterion scorecard, discrepancy table, call-adherence checklist,
│                         #   figure feedback, references)
├── parsed/              # proposal.md, call.md, criteria_checklist.md, audit, panel reviews
├── research/            # deepresearch_notes.md with retrievable citation URLs
├── figures/             # rendered/extracted figures + per-figure critique
├── scorecard.json       # per-criterion scores, confidence, discrepancies (revision-trackable)
└── manifest.json        # inputs + sha256, tools, timestamps
```

Convert the report to Word with: `pandoc report.md -o report.docx --from gfm`.

---

## How it works (pipeline)

| Stage | What it does |
|-------|--------------|
| 0 Intake | Parse proposal + call; render/extract figures |
| 1 Call deconstruction | Turn the call into a scored-criteria rubric + adherence checklist |
| 2 Comprehension | Structured proposal summary + claims ledger |
| 3 Deep research | Field/domain history, prior-art/competitor scout, agency priorities — grounded in real URLs |
| 4 Figure analysis | Vision critique of each figure (does it support its claim?) |
| 5 Discrepancy audit | Internal consistency + call adherence |
| 6 Reviewer panel | 3–4 independent personas score each criterion (run in parallel) |
| 7 Adversarial QA | Probing questions per claim, answered against the proposal + research |
| 8 Area Chair | Fact-checks the panel, reconciles, sets consensus scores |
| 9 Synthesis | Assembles the report |

Stage prompts live in [`prompts/`](prompts/), the scoring scale in [`reference/scoring_rubric.md`](reference/scoring_rubric.md), and the report skeleton in [`templates/report_template.md`](templates/report_template.md).

---

## Customizing

- **Reviewer personas:** edit [`prompts/personas.md`](prompts/personas.md).
- **Scoring scale / confidence:** edit [`reference/scoring_rubric.md`](reference/scoring_rubric.md).
- **Agency criteria patterns** (DOE/NIH/NSF/SBIR): edit [`reference/call_types.md`](reference/call_types.md).
- **Report structure:** edit [`templates/report_template.md`](templates/report_template.md).

---

## Notes & limitations

- This skill **raises the floor and flags issues with evidence; a human makes the funding decision.** It is a drafting/QA aid, not a replacement for peer review.
- Deep research depends on what's publicly retrievable; it cites real URLs and does not invent references.
- Your proposals and review outputs are **not** part of this repo (see `.gitignore`).

## License

MIT — see [LICENSE](LICENSE).
