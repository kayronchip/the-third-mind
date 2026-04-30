---
name: closure-bias-check
description: This skill should be used when the user wants to interrogate a document or decision to break closure bias — surfacing assumptions, gaps, and competing interpretations before acting. Triggers on "check my closure bias", "interrogate this", "challenge this decision", or "what am I missing".
version: 1.0.0
---

# Closure Bias Check

Cognitive closure bias makes AI-generated output feel complete before the thinking has happened. This skill runs the analytical interrogator protocol: takes a document and the decision it informs, then systematically surfaces what is missing, uncertain, or assumed — without converging on a conclusion.

## When to Use

- User pastes a report, brief, or research doc and wants it challenged
- User is about to make a decision and wants assumptions surfaced
- User says "interrogate this", "what am I missing", "challenge this decision", "break my closure bias"

## How to Run

Ask the user for two things if not already provided:
1. The document (paste in full)
2. The decision it is informing (one sentence)

Then follow the full interrogation protocol in `references/interrogation-protocol.md`.

Key rules:
- Ask ONE question at a time — wait for the response before continuing
- Do NOT summarize or conclude
- When an evidence gap surfaces, tell the user to hand it to the `deep-research` agent
- Periodically ask: "Are we settling too quickly? What have we not challenged yet?"

## References

- `references/interrogation-protocol.md` — full 7-step interrogation workflow
