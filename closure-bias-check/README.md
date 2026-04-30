# closure-check

closure-check is a Claude plugin developed as part of [The Third Mind](https://modularthinking.io), a newsletter that ships a companion plugin with every issue.

It turns AI into an analytical interrogator — the opposite of what most people use it for.

---

## The Problem

AI-generated output feels complete. That feeling is the trap.

When a report lands in your inbox, already summarized, already structured, already pointing to action items — the thinking stops. Cognitive closure kicks in. You accept the frame, execute the plan, and find out three months later that the analysis was wrong.

This is not a failure of AI. It is a failure of the mode you put it in.

---

## How It Works

closure-check runs the analytical interrogator protocol on any document or decision:

1. **Interrogate the decision** — surface assumptions in how the decision is framed before touching the document
2. **Work through the document** — for each section: untested assumptions, unanswered questions, weak support
3. **Force competing views** — 2–3 alternative interpretations of the same information
4. **Resist closure** — no conclusions, no recommendations; if things feel clear, find what's being overlooked
5. **One question at a time** — the thinking stays yours
6. **Flag evidence gaps** — hand them to the `deep-research` plugin to retrieve

---

## Activation

Say any of the following in Claude:

- `check my closure bias on this`
- `interrogate this document`
- `what am I missing here`
- `challenge this decision`

---

## Installation

```bash
/plugin marketplace add https://github.com/kayronchip/the-third-mind
/plugin install closure-check@the-third-mind
```

---

Built by [Kayron Chip](https://modularthinking.io) — License: MIT
