# The Third Mind — Plugin Marketplace Design

**Date:** 2026-04-30
**Author:** Kayron Chip
**Repo:** `kayronchip/the-third-mind`

---

## Overview

`the-third-mind` is a Claude Code plugin marketplace for the Modular Thinking newsletter. Each newsletter issue ships a companion plugin that readers can install. The marketplace repo hosts all plugins in one place so readers add a single marketplace URL and install any plugin by name.

---

## Repository Structure

```
the-third-mind/
├── .claude-plugin/
│   └── marketplace.json           # Root marketplace manifest listing all plugins
├── deep-research/                 # Plugin: research agent system
│   ├── .claude-plugin/
│   │   └── plugin.json
│   ├── agents/
│   │   ├── research-lead.md
│   │   └── research-subagent.md
│   └── README.md
└── think-better/                  # Plugin: structured thinking skill
    ├── .claude-plugin/
    │   └── plugin.json
    ├── skills/
    │   └── think-better/
    │       ├── SKILL.md
    │       └── references/
    │           ├── triage-guide.md
    │           └── modes.md
    └── README.md
```

---

## Marketplace Manifest

`/.claude-plugin/marketplace.json` — root-level, lists all plugins:

```json
{
  "name": "the-third-mind",
  "owner": {
    "name": "Kayron Chip",
    "email": "kc@modularthinking.io"
  },
  "plugins": [
    {
      "name": "deep-research",
      "description": "Two-agent research system: a lead agent orchestrates parallel subagents to research any topic and synthesize a polished report.",
      "source": "./deep-research"
    },
    {
      "name": "think-better",
      "description": "Structured thinking partner for decisions and problems. Runs triage, mode selection, guided questioning, and synthesis.",
      "source": "./think-better"
    }
  ]
}
```

---

## Plugin: deep-research

### Purpose
A two-agent system for deep research. The `research-lead` agent breaks down a query, plans a research strategy, dispatches parallel `research-subagent` instances, and synthesizes findings into a polished report.

### Agents
- **research-lead** — orchestrator. Classifies queries (depth-first, breadth-first, straightforward), builds a research plan, spawns 1–20 subagents in parallel, writes the final report.
- **research-subagent** — worker. Receives a bounded task from the lead, runs WebSearch + WebFetch in an OODA loop, returns findings with source URLs. Not invoked directly by users.

### plugin.json
```json
{
  "name": "deep-research",
  "version": "1.0.0",
  "description": "Two-agent research system that orchestrates parallel subagents to research any topic and synthesize a polished report."
}
```

### Activation
Claude auto-triggers `research-lead` when the user asks to research a topic, compare options, compile a report, or answer a complex multi-source question.

---

## Plugin: think-better

### Purpose
A structured thinking skill that runs the TPS framework (Triage, Probe, Synthesize) to help users think through decisions without handing the judgment to AI.

### Content
Copied directly from `kayronchip/think-better` — skills, references, and README unchanged.

### plugin.json
```json
{
  "name": "think-better",
  "version": "1.0.2",
  "description": "Structured thinking partner for decisions and problems. Runs triage, mode selection, guided questioning, and synthesis. Never gives direct answers."
}
```

### Activation
Triggered by `/think-better`, `think through [problem]`, or `help me decide [decision]`.

---

## Reader Installation

```bash
# Add the marketplace once
/plugin marketplace add https://github.com/kayronchip/the-third-mind

# Install individual plugins
/plugin install deep-research@the-third-mind
/plugin install think-better@the-third-mind
```

---
