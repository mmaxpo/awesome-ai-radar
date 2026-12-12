# Fission-AI/OpenSpec

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/Fission-AI/OpenSpec)

> Spec-driven development (SDD) for AI coding assistants.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Spec-driven development for AI coding assistants |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 77.0k |
| 🍴 **Forks** | 5.3k |
| 🐞 **Open issues + PRs** | [256](https://github.com/Fission-AI/OpenSpec/issues) |
| 💻 **Languages** | TypeScript 98% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `spec` `ai` `context-engineering` `engineering` `planning` `prd` `sdlc` `spec-driven-development` `specification` `sdd` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2025-08-05 |
| 📦 **Latest release** | [v2.4.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.0) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 15.2 MB |
| 🌐 **Website** | https://openspec.dev/ |

## 📦 Recent releases

### [v2.4.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.0) — v2.4.0 - Presets, dedicated store checkouts
<sub>2026-12-11 · today</sub>

> **What's New in v2.4.0**
> OpenSpec now lets you share one setup across many projects with presets, and lets parallel agent sessions each work in their own store checkout.
> **New: Presets**
> Use the same OpenSpec setup in every project. A preset holds a schema, plus any context, rules, operation guidance and lifecycle actions, and lives in a git repo or a local folder.
> - `openspec preset add` links a preset to your project.
> - `openspec preset update` moves your project to the preset's latest version.
> …

### [v2.3.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.3.0) — v2.3.0 - Lifecycle Actions
<sub>2026-12-02 · 9d ago</sub>

> **What's New in v2.3.0**
> OpenSpec now supports lifecycle actions, letting you extend your agent's workflow with reusable actions at specific checkpoints.
> **New: Lifecycle actions**
> Customize what your agent does before or after creating, implementing, or archiving a change.
> For example:
> - Check for overlapping changes before creating a new one.
> …

### [v2.2.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.2.0) — v2.2.0 - The /openspec skill router
<sub>2026-11-24 · 18d ago</sub>

> **What's New in v2.2.0**
> **OpenSpec now has a skill router.** Type `/openspec`, say what you want, and the router picks the right OpenSpec skill and runs it.
> **How to upgrade**
> Run `openspec update`. The update adds the `openspec` router skill and changes no other skill.
> **New: the `/openspec` skill router**
> - **One command for everything** - `/openspec` accepts any OpenSpec request in plain words. In Codex the command is `$openspec`.
> …

### [v2.1.1](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.1.1) — v2.1.1 - Offline skill installs, safer archive
<sub>2026-11-19 · 22d ago</sub>

> **OpenSpec 2.1.1**
> This release smooths out a handful of rough edges. Skills now install straight from the CLI, with no Git and no network needed. Archive is more careful with your main specs, and `validate --strict` catches two problems before they reach archive. Your workflows don't change.
> **How to upgrade**
> Update the OpenSpec CLI, then run this in each project:
> ```bash
> openspec update
> …

### [v2.1.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.1.0) — v2.1.0 - Global skills
<sub>2026-11-17 · 25d ago</sub>

> **OpenSpec 2.1**
> OpenSpec now supports global skills for coding agents. Install the skills once and your agent can use them in every project on your machine.
> As more teams adopt Vercel’s `skills` installer, it’s becoming a common way to install skills across coding tools. OpenSpec is adopting it too, so we can spend less time maintaining installer code and more time improving the skills themselves.
> The OpenSpec workflows themselves haven't changed.
> **What changed**
> - **Skills can be installed globally.** Vercel’s installer handles the location for each supported agent, whether it reads `~/.agents/skills/` or uses its own folder.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [ci: stop repeating validation, and speed up what is left (#2405)](https://github.com/Fission-AI/OpenSpec/commit/a04e28d4b3567c3d5c58be8176c1c02001d63b4c) | TabishB |
| 2026-12-12 | [fix(skills): guide agents writing openspec/config.yaml (#2414)](https://github.com/Fission-AI/OpenSpec/commit/d9dd5d399f8876c758abdd1a28fa9564e87e05ce) | TabishB |
| 2026-12-12 | [fix(skills): protect edited global skills when switching a project (#…](https://github.com/Fission-AI/OpenSpec/commit/2f2ca621dcf4dbfe90fe1009ec69d213df99d4a0) | TabishB |
| 2026-12-12 | [fix(init): remember explicit project skill scope on update (#2413)](https://github.com/Fission-AI/OpenSpec/commit/f3909b98bcf33c2c67ea7eb8d99287119ed89c43) | TabishB |
| 2026-12-12 | [perf(config): keep validation and tool discovery out of config reads …](https://github.com/Fission-AI/OpenSpec/commit/01ceb8fe3a7455f9acd951c14f7b4e75f3b61ca4) | TabishB |
| 2026-12-12 | [fix: restore v-prefixed Changesets release tags (#2408)](https://github.com/Fission-AI/OpenSpec/commit/051247716d725b5752d00274990cdafc6e5d6322) | ChrisPaliqaw |
| 2026-12-11 | [Version Packages (#2374)](https://github.com/Fission-AI/OpenSpec/commit/ba2f20bb44853bdd7a1147ee390c4de89c9338c5) | openspec-release-bot[bot] |
| 2026-12-11 | [feat(presets): share an OpenSpec setup across projects (#2394)](https://github.com/Fission-AI/OpenSpec/commit/a065e5089659a5f32262ba9d9e7ccddb823d5be6) | ChrisPaliqaw |
| 2026-12-11 | [docs(stores): explain dedicated checkouts for parallel agent sessions…](https://github.com/Fission-AI/OpenSpec/commit/c3dcc7367f9ea92e8fc0391256c3ab2192b9b5a9) | TabishB |
| 2026-12-11 | [feat(store): support separate store checkouts for worktrees and clone…](https://github.com/Fission-AI/OpenSpec/commit/e6dd0c847fca55c3569f7c95a814fc7933ea4c0d) | TabishB |

[See all commits ↗](https://github.com/Fission-AI/OpenSpec/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Fission-AI/OpenSpec.git
```
