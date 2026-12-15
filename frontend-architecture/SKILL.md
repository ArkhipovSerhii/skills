---
name: frontend-architecture
description: Project-agnostic frontend architecture for React + MobX (MVVM) applications. Covers layers (app/composition root, features, shared UI, domain, data access, platform/infrastructure, shared lib), the dependency rule and acyclic dependencies, ports & adapters and dependency injection (with or without a container), feature isolation and public APIs, cross-feature communication, routing, cross-cutting services, folder and naming conventions, and how to enforce boundaries (ESLint, dependency-cruiser) and adopt them in a legacy codebase. Use when deciding where code goes, adding a feature/page/service/repository, designing DI or a composition root, reviewing a PR for layering, import cycles or cross-feature coupling, or planning a refactor. Pair with mvvm-mobx-react for in-feature View/ViewModel rules. If the repo has a project-profile skill or CLAUDE.md, its folder names take precedence over the defaults here.
---

# frontend-architecture

Read and follow the canonical skill at `.agents/skills/frontend-architecture/SKILL.md` from the repository root. Resolve its relative references against `.agents/skills/frontend-architecture/`, not this wrapper. Edit only the canonical copy; this wrapper exists so Claude Code and Codex share one version.
