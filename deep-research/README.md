# deep-research

deep-research is a Claude plugin developed as part of [The Third Mind](https://modularthinking.io), a newsletter that ships a companion plugin with every issue.

It gives Claude a two-agent research brain: a lead that plans and orchestrates, and parallel subagents that dig.

---

## How It Works

When you ask Claude to research a topic, compare options, or compile a report, the **research-lead** agent takes over. It classifies your query, builds a research plan, and dispatches multiple **research-subagent** instances in parallel — each handling a distinct angle. The lead then synthesizes all findings into a polished, sourced report.

Every claim in the output includes a source URL.

---

## Activation

Just ask naturally:

- "Research the current state of quantum computing"
- "Compare the top project management tools for remote teams"
- "What are the most promising approaches to longevity research?"

Claude routes these automatically to the research-lead agent.

---

## Installation

```bash
/plugin marketplace add https://github.com/kayronchip/the-third-mind
/plugin install deep-research@the-third-mind
```

---

Built by [Kayron Chip](https://modularthinking.io) — License: MIT
