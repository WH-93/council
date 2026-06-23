# council

A Claude Code skill that runs any question, idea, or decision through a **council of 5 AI advisors**. They independently analyze it, peer-review each other's work anonymously, then a chairman synthesizes a final verdict that tells you where the advisors agree, where they clash, and what to actually do.

Adapted from [Andrej Karpathy's LLM Council](https://github.com/karpathy/llm-council): dispatch a query to multiple perspectives, have them peer-review each other anonymously, then a chairman produces the final answer. This version runs entirely inside Claude using sub-agents with different *thinking lenses* instead of different models.

## The five advisors

| Advisor | Thinking lens |
|---|---|
| **The Contrarian** | Hunts for what's wrong, missing, or about to fail. |
| **The First Principles Thinker** | Strips assumptions and asks what you're *actually* trying to solve. |
| **The Expansionist** | Looks for the upside and adjacent opportunity everyone else missed. |
| **The Outsider** | Zero context, fresh eyes. Catches the curse of knowledge. |
| **The Executor** | Only cares whether it can be done, and the fastest first step. |

They create three natural tensions — Contrarian vs. Expansionist (downside vs. upside), First Principles vs. Executor (rethink vs. just do it), with the Outsider keeping everyone honest.

## How a session works

1. **Frame** the question (with workspace context enrichment).
2. **Convene** — spawn all 5 advisors in parallel; each leans fully into its angle.
3. **Peer review** — anonymize the 5 responses, spawn 5 reviewers to find the strongest take, the biggest blind spot, and what everyone missed.
4. **Chairman synthesis** — one agent produces the verdict: where the council agrees, where it clashes, blind spots caught in review, a real recommendation, and the one thing to do first.
5. **HTML report** + **6. Markdown transcript** saved as artifacts.

## Triggers

Say **"council this"**, "run the council", "war room this", "pressure-test this", "stress-test this", or "debate this" — or bring a real decision with a tradeoff ("should I X or Y", "which option", "I'm torn between..."). It deliberately does **not** fire on simple factual lookups or trivial yes/no questions.

## Install

User-level (global) — available in every project:

```bash
mkdir -p ~/.claude/skills/council
# place SKILL.md inside
cp SKILL.md ~/.claude/skills/council/SKILL.md
```

Or per-project:

```bash
mkdir -p .claude/skills/council && cp SKILL.md .claude/skills/council/SKILL.md
```

Then invoke it in any Claude Code session with a council-worthy question.

## License

MIT
