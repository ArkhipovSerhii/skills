# skills

Claude Code entry points for the canonical skills in the [agent](https://github.com/ArkhipovSerhii/agent) repository. Each `<name>/SKILL.md` repeats the skill's `name` and `description` (so Claude Code can discover it) and tells Claude to read `.agents/skills/<name>/SKILL.md`.

## Use in a project

```text
<project>/.agents/        ← clone of agent
<project>/.claude/skills/ ← clone of this repository
<project>/.eval/          ← clone of eval (optional, for skill maintenance)
```

Edit skill content in the agent repository only. Update a wrapper here when a skill is added, renamed, or its description changes.
