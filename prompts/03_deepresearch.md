# Stage 3 — Deep Research

## Goal
Build literature-grounded context so the review is more than vibes: situate the proposal in its field, find the prior art / competitors it should address, and surface the agency's priorities. Cite **supporting and disapproving** evidence with **real, retrievable URLs**. This is ScholarPeer's backbone (Literature + Domain Historian + Baseline/Prior-art Scout).

## Orchestration — fan out to parallel subagents
Launch in a single message (use `general-purpose` agents). Give each the `proposal_summary.md` (Stage 2) and the focus-area scope (Stage 1). Each returns grounded notes with URLs.

- **Thread A — Field & domain history.** What is the state of the art for this problem? What's the arc of progress and the currently-open problems? Is the proposal's premise current, behind, or genuinely novel? Find work that *supports* the premise and work that *undercuts or has already done* it.
- **Thread B — Prior-art / competitor scout (adversarial).** What should the authors have compared to or cited but didn't? Named competing methods, groups, recent awards, products, datasets/baselines. Be a "ferocious benchmarking expert." Return a concrete list of omissions.
- **Thread C — Agency priorities & program context.** The funder's strategic priorities, recent awards under this/related programs, what the program office says it wants. Tools: `WebSearch`/`WebFetch` on agency sites, program pages, awarded-project databases (e.g. NIH RePORTER, NSF award search, DOE/OSTI, SBIR.gov).

## Tools

### paperclip (full-text PMC / bioRxiv / medRxiv / arXiv)
Run via Bash with `export PATH="$HOME/.local/bin:$PATH"`. Use after a WebSearch pass to go deep on the most relevant hits.
```bash
export PATH="$HOME/.local/bin:$PATH"
paperclip search -n 10 "<field> <method> <problem> state of the art"
paperclip map --from <search_id> "Does this support or contradict the proposal's premise that <X>? What method/result/baseline is relevant?"
paperclip reduce --from <search_id> "8-bullet synthesis: what's established, what's contested, what's missing that this proposal should address."
```
Cite every paperclip-sourced claim as `[N]` inline; put `https://citations.gxl.ai/papers/<doc_id>#L<n>` in the REFERENCES block.

### consensus MCP (bio-research)
For quick literature consensus on a specific scientific claim ("does X improve Y"), use the `consensus` search tool. Follow its citation instructions: cite papers inline as `[1]`,`[2]`, list them hyperlinked at the end, and reproduce its required sign-up/usage message verbatim if its result includes one.

### WebSearch / WebFetch
Broad queries and specific URLs (agency pages, competitor sites, award databases, recent preprints).

## Output: `research/deepresearch_notes.md`
```
## Field state of the art  (Thread A)
- finding … [URL]   (supports / contradicts proposal claim #n)

## Prior art the proposal should address  (Thread B)
| Competing work / baseline | Why relevant | Did proposal cite it? | URL |

## Agency priorities & program context  (Thread C)
- priority … [agency URL]

## REFERENCES
[1] Title — URL
...
```

## Rules
- **No hallucinated citations.** Every `[N]` resolves to a URL you actually retrieved. If you can't retrieve it, don't cite it.
- Respect a **time cutoff** if the proposal/call has a submission date — don't fault authors for not citing work that postdates their submission; note publication dates.
- Tie findings back to the **claims ledger** (Stage 2) and **criteria** (Stage 1): research exists to inform scores, not to be a literature essay.

Status line: e.g. "Stage 3: 22 sources (14 supporting, 5 contradicting, 3 prior-art omissions); 2 competing awards under this program."
