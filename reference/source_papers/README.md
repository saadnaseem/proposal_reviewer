# Source papers (provenance)

The `proposal-reviewer` skill adapts ideas from three "peer review with LLM agents" papers. The PDFs themselves are **not** distributed in this repo (copyright); cite/read them at the links below.

1. **AgentReview: Exploring Peer Review Dynamics with LLM Agents** — Jin et al., 2024. arXiv:2406.12708. https://arxiv.org/abs/2406.12708 · project: https://agentreview.github.io/
   - Used for: the **independent reviewer panel → Area Chair** structure and explicit bias awareness (authority / anchoring / groupthink).

2. **ReviewerToo** — modular framework for AI-assisted peer review (LLM reviewer personas + fact-checking meta-reviewer, evaluated on ICLR submissions).
   - Used for: **diverse reviewer personas** to surface bias, mandatory evidence grounding, a **fact-checking meta-reviewer**, ensemble aggregation, single-turn passes, and the principle *AI raises the floor; the human makes the final call.*
   - (Add the canonical citation/URL here when finalizing.)

3. **ScholarPeer** — multi-agent automated peer-review framework (summarizer + literature + domain historian + baseline scout + adversarial QA engine).
   - Used for: the **deep-research backbone** and the **adversarial QA engine** (their single most impactful component), with every claim grounded in a real, retrievable URL.
   - (Add the canonical citation/URL here when finalizing.)

The output report format is modeled on a DOE-style "red-team" proposal review (not distributed — internal/sensitive).
