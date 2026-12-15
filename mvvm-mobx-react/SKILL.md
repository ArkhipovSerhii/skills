---
name: mvvm-mobx-react
description: Project-agnostic guide to MVVM with React + MobX, following the canonical pattern (Gossman's MVVM, Fowler's Presentation Model, MobX's state→derivation→reaction model, React's pure-render rules). Covers the roles of Model / ViewModel / View, the main data flow, ViewModel lifecycle and disposal, how VMs compose and communicate WITHOUT circular dependencies or cross-references, the wiring toolkit (withViewModel, useViewModel, createViewModelContext/connect, view-model host), async and forms in VMs, and testing. Works with MobX 5 (decorators) and MobX 6 (makeObservable). Use when writing, reviewing or refactoring ViewModels, observer components, VM↔View wiring, VM-to-VM communication, or when a component doesn't re-render, MobX warns about changes outside actions, or VMs leak after unmount. If the repo has a project-profile skill or CLAUDE.md with MVVM conventions, its names and versions take precedence over the defaults here.
---

# mvvm-mobx-react

Read and follow the canonical skill at `.agents/skills/mvvm-mobx-react/SKILL.md` from the repository root. Resolve its relative references against `.agents/skills/mvvm-mobx-react/`, not this wrapper. Edit only the canonical copy; this wrapper exists so Claude Code and Codex share one version.
