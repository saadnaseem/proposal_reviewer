# Stage 2 — Comprehension (Summarizer)

## Goal
Distill the proposal into a dense, structured representation that every downstream stage and subagent reads instead of the raw text. This defeats "lost-in-the-middle" (ScholarPeer's most foundational agent — ablating it cost ~10% review quality) and gives reviewer subagents a compact, faithful brief.

## Produce `parsed/proposal_summary.md` with these sections

1. **One-paragraph thesis** — what the project proposes, for whom, why now.
2. **Specific aims / objectives** — numbered, verbatim where possible, each with its claimed outcome.
3. **Approach & methods** — per aim: what they'll do, what's novel vs. routine, key assumptions.
4. **Preliminary data / evidence** — what's shown, how strong, which figure/table backs each claim (`→ Fig N [p.X]`).
5. **Work plan** — milestones, timeline, go/no-go gates **with their exact thresholds** (you'll cross-check these in Stage 5).
6. **Deliverables** — what the project actually produces by end of period.
7. **Team & resources** — roles, named leads (flag any major deliverable with **no named lead**), institutions, facilities, partners (and whether partners are operational vs. advisory, cost-share vs. in-kind).
8. **Budget** — total, by institution/category, any notable line items or changes.
9. **Claims ledger** — a numbered list of every **falsifiable or load-bearing claim** the proposal makes ("X improves Y by Z%", "approach generalizes to W", "partner provides V"). Each entry: claim → where stated `[p.X]` → what evidence is offered (data / citation / assertion-only). This ledger feeds Stages 5 and 7.

## Rules
- Be faithful, not generous: record what the proposal *says*, not the most charitable reading. Mark assertion-only claims as such.
- Quote sparingly but exactly for load-bearing phrases (you'll need them as evidence spans).
- Note anything **promised in narrative but absent from the work plan/milestones** — pre-flag it for Stage 5; this is the classic "narrated, not scoped" gap.

Status line: e.g. "Stage 2: 3 aims, 4 milestones, 12 load-bearing claims (5 assertion-only), 1 deliverable lacks a named lead."
