# skills (archived)

This repository moved into [agent](https://github.com/ArkhipovSerhii/agent). The Claude Code skill wrappers now live in [`agent/.claude/skills`](https://github.com/ArkhipovSerhii/agent/tree/main/.claude/skills), next to the canonical skills they point to.

In a project, link `.claude/skills` to the agent repository's wrappers instead of cloning this repository:

```powershell
New-Item -ItemType Junction -Path .claude\skills -Target .agents\.claude\skills
```

This repository is archived and read-only.
