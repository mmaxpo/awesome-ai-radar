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
| ⭐ **Stars** | 77.4k |
| 🍴 **Forks** | 5.3k |
| 🐞 **Open issues + PRs** | [267](https://github.com/Fission-AI/OpenSpec/issues) |
| 💻 **Languages** | TypeScript 98% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `spec` `ai` `context-engineering` `engineering` `planning` `prd` `sdlc` `spec-driven-development` `specification` `sdd` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2025-08-05 |
| 📦 **Latest release** | [v2.4.1](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.1) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 15.1 MB |
| 🌐 **Website** | https://openspec.dev/ |

## 📦 Recent releases

### [v2.4.1](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.1) — v2.4.1 - Safer skill updates
<sub>2026-12-12 · 6d ago</sub>

> **What's New in v2.4.1**
> OpenSpec protects your edits to global skills and remembers when your team wants to keep skills in the repo.
> **Fixed**
> - **Edited global skills** - `openspec init` and `openspec update` ask before replacing or deleting files you’ve edited. In scripts, they stop before discarding edits unless you pass `--force`.
> - **Project skills** - `openspec init --scope project` saves `skillsScope: project` in the project config. Commit that change so `openspec update` won’t ask your teammates to switch to global skills.
> **Improved**
> …

### [v2.4.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.0) — v2.4.0 - Presets, dedicated store checkouts
<sub>2026-12-11 · 7d ago</sub>

> **What's New in v2.4.0**
> OpenSpec now lets you share one setup across many projects with presets, and lets parallel agent sessions each work in their own store checkout.
> **New: Presets**
> Use the same OpenSpec setup in every project. A preset holds a schema, plus any context, rules, operation guidance and lifecycle actions, and lives in a git repo or a local folder.
> - `openspec preset add` links a preset to your project.
> - `openspec preset update` moves your project to the preset's latest version.
> …

### [v2.3.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.3.0) — v2.3.0 - Lifecycle Actions
<sub>2026-12-02 · 16d ago</sub>

> **What's New in v2.3.0**
> OpenSpec now supports lifecycle actions, letting you extend your agent's workflow with reusable actions at specific checkpoints.
> **New: Lifecycle actions**
> Customize what your agent does before or after creating, implementing, or archiving a change.
> For example:
> - Check for overlapping changes before creating a new one.
> …

### [v2.2.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.2.0) — v2.2.0 - The /openspec skill router
<sub>2026-11-24 · 24d ago</sub>

> **What's New in v2.2.0**
> **OpenSpec now has a skill router.** Type `/openspec`, say what you want, and the router picks the right OpenSpec skill and runs it.
> **How to upgrade**
> Run `openspec update`. The update adds the `openspec` router skill and changes no other skill.
> **New: the `/openspec` skill router**
> - **One command for everything** - `/openspec` accepts any OpenSpec request in plain words. In Codex the command is `$openspec`.
> …

### [v2.1.1](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.1.1) — v2.1.1 - Offline skill installs, safer archive
<sub>2026-11-19 · 29d ago</sub>

> **OpenSpec 2.1.1**
> This release smooths out a handful of rough edges. Skills now install straight from the CLI, with no Git and no network needed. Archive is more careful with your main specs, and `validate --strict` catches two problems before they reach archive. Your workflows don't change.
> **How to upgrade**
> Update the OpenSpec CLI, then run this in each project:
> ```bash
> openspec update
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [test: stop replacing process.env in config edit and store Git tests (…](https://github.com/Fission-AI/OpenSpec/commit/b63cc4fb9a9c57b3685d2189113107eefca8ffcb) | ChrisPaliqaw |
| 2026-12-15 | [docs(community): add ks-gated schema (#2437)](https://github.com/Fission-AI/OpenSpec/commit/3a369962f6b0345c59a553a38c7d1fe4ffe85aa0) | ChrisPaliqaw |
| 2026-12-14 | [chore(deps): bump minimatch, skills, and @types/node (#2433)](https://github.com/Fission-AI/OpenSpec/commit/f0c26a9584064f615d520e5589d070adaaaafc78) | TabishB |
| 2026-12-14 | [chore(deps): bump the website-dependencies group across 1 directory w…](https://github.com/Fission-AI/OpenSpec/commit/57be58912f2583fdfde82b32dd79ab3e7ad840b8) | dependabot[bot] |
| 2026-12-14 | [ci: bump actions/setup-node (#2429)](https://github.com/Fission-AI/OpenSpec/commit/28c09f2ac159926e9bc1f5d9c5a092c76cd35ad2) | dependabot[bot] |
| 2026-12-12 | [Version Packages (#2425)](https://github.com/Fission-AI/OpenSpec/commit/288182470c89874d098609396b98ce129ff4d4ab) | openspec-release-bot[bot] |
| 2026-12-12 | [chore(deps): bump the production-dependencies group across 1 director…](https://github.com/Fission-AI/OpenSpec/commit/bedc65de465439e5e9165d56d4be33d0e7c50b0b) | dependabot[bot] |
| 2026-12-12 | [test: remove redundant provider, legacy delivery, and prose tests (#2…](https://github.com/Fission-AI/OpenSpec/commit/198a4077809256719a6b94fbdedc4db1aa30e773) | TabishB |
| 2026-12-12 | [ci: stop repeating validation, and speed up what is left (#2405)](https://github.com/Fission-AI/OpenSpec/commit/a04e28d4b3567c3d5c58be8176c1c02001d63b4c) | TabishB |
| 2026-12-12 | [fix(skills): guide agents writing openspec/config.yaml (#2414)](https://github.com/Fission-AI/OpenSpec/commit/d9dd5d399f8876c758abdd1a28fa9564e87e05ce) | TabishB |

[See all commits ↗](https://github.com/Fission-AI/OpenSpec/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Fission-AI/OpenSpec.git
```
