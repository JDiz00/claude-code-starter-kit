# Start Here — Claude Code Setup Starter (Free)

Welcome. This free starter gives you the single highest-leverage piece of a production Claude Code setup: a **behavioral contract** that makes the agent consistent, honest, and useful — plus one example guardrail skill. Three steps, ~10 minutes.

## What's in this folder
| File | What it does |
|---|---|
| `CLAUDE.md` | The starter behavioral contract — drop-in, then tune. |
| `skills/verify-before-done.md` | An example guardrail skill: the agent must verify before claiming success. |

## 3 steps
1. **Place the contract.** Copy `CLAUDE.md` into your project root (project-specific rules) or `~/.claude/CLAUDE.md` (applies everywhere). Start a fresh Claude Code session so it loads.
2. **Add the example skill.** Copy `skills/verify-before-done.md` into `~/.claude/skills/verify-before-done/SKILL.md`. Now the agent has a reusable "don't claim done until verified" habit.
3. **Tune it.** Edit the contract to match how you actually work — response style, your stack, your conventions. The contract is a living document; the agent re-reads it every session.

## What the full Playbook adds
- A **skill library** that scales (structure, naming, routing — not 300 dead files).
- **Model routing** that sends cheap work to cheap models automatically.
- **Persistent memory** + a knowledge graph so the agent recalls past decisions and never re-researches your own work.
- **Guardrail hooks** (verify-before-done, pre-build recall, capability self-awareness) wired and enforced.
- The **dark-neon PDF/HTML output pipeline** so deliverables look shippable.

Want it? → https://expressive446.gumroad.com/l/qlypgs

---
*Free to use and adapt. Claude is a trademark of Anthropic PBC. This product is not affiliated with, endorsed by, or sponsored by Anthropic.*
