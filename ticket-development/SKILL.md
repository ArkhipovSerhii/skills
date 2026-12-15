---
name: ticket-development
description: "Develop or audit a complete ticket through a configurable pipeline of model agents from any vendor (OpenAI, Anthropic, Google), with reviews, tests, custom evaluation, and change documentation, using this repository's shared workflow."
---

# Ticket Development

Read and follow the canonical workflow at `.agents/skills/ticket-development/SKILL.md` from the repository root. Resolve its relative references against `.agents/skills/ticket-development/`, not this wrapper. Keep one copy of the workflow and evaluation rules.

You are the coordinator when the user invokes `/ticket-development <ticket>`. Use the shared `models.json` agents and pipeline and the `scripts/model-task.mjs` bridge to call the configured providers; use the same `.ticket-workflow/<ticket-id>/` record when switching between Claude Code and Codex. Read applicable repository instructions and available implementation skills.

If the incoming prompt identifies you as a bounded worker, perform only that delegated task. Do not restart the lifecycle or invoke more model workers.
