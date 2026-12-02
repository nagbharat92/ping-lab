# Idea: Notes App with AI Skill Nodes

Captured: 2026-03-02

---

## The Concept

A notes app where each note node can have AI skill nodes attached to it that expand the idea outward.

## How It Works

Before anything else, the AI checks whether the idea resembles something previously captured or explored. Surfacing connections before expanding.

Each note can then branch into skill nodes:

- **Deep research** — explores the idea space, finds prior art, surfaces relevant context
- **MVP product spec** — flushes out the idea into a spec formatted for a coding agent to act on directly

## The Core Focus: Handoff Skills Only

These are not execution skills. They are handoff skills. The output of each skill is designed to be handed to a coding agent:

- VS Code
- Cursor
- Codex
- Claude Code

The notes app generates. The coding agent builds.

---

## Open Questions

- What does the similarity check look like? Vector search across note history? LLM comparison?
- How structured does the MVP spec need to be for each coding agent target?
- Does the user pick which skill to run, or does the AI suggest?
