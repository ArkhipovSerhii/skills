---
name: skill-orchestrator
description: "Selects and sequences skills when a request spans several of them or when available skills overlap. Use for compound requests (e.g. a NestJS endpoint plus a React screen, a feature plus an SQL review), when several skills could apply and the right primary is unclear, or when a named skill is missing. Routes by user intent and the actual project stack, loads only relevant instructions, and skips specialist skills when none fits. Not needed when one skill clearly matches."
---

# skill-orchestrator

Read and follow the canonical skill at `.agents/skills/skill-orchestrator/SKILL.md` from the repository root. Resolve its relative references against `.agents/skills/skill-orchestrator/`, not this wrapper. Edit only the canonical copy; this wrapper exists so Claude Code and Codex share one version.
