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
| ⭐ **Stars** | 78.0k |
| 🍴 **Forks** | 5.3k |
| 🐞 **Open issues + PRs** | [281](https://github.com/Fission-AI/OpenSpec/issues) |
| 💻 **Languages** | TypeScript 98% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `spec` `ai` `context-engineering` `engineering` `planning` `prd` `sdlc` `spec-driven-development` `specification` `sdd` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2025-08-05 |
| 📦 **Latest release** | [v2.4.2](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.2) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 15.0 MB |
| 🌐 **Website** | https://openspec.dev/ |

## 📦 Recent releases

### [v2.4.2](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.2)
<sub>2026-12-21 · 6d ago</sub>

> **Patch Changes**
> - [#2454](https://github.com/Fission-AI/OpenSpec/pull/2454) [`328b4e8`](https://github.com/Fission-AI/OpenSpec/commit/328b4e85e589e988889e50b5f796b5a7359eec56) Thanks [@ChrisPaliqaw](https://github.com/ChrisPaliqaw)! - The Explore skill is less than half its previous length: about 1,400 words instead of 3,300. Most of the advice on how to think, the example dialogues and the repeated guardrails are gone.
>   The steps for creating a change, and for handling a project that isn't set up for OpenSpec, moved into reference files that the agent reads only when the conversation needs them. Explore still never writes code, and still asks before it writes planning files. The rules for stores, custom schemas and Create lifecycle actions are kept, in fewer words.
>   Run `openspec update` after upgrading to refresh your installed skills.

### [v2.4.1](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.1) — v2.4.1 - Safer skill updates
<sub>2026-12-12 · 15d ago</sub>

> **What's New in v2.4.1**
> OpenSpec protects your edits to global skills and remembers when your team wants to keep skills in the repo.
> **Fixed**
> - **Edited global skills** - `openspec init` and `openspec update` ask before replacing or deleting files you’ve edited. In scripts, they stop before discarding edits unless you pass `--force`.
> - **Project skills** - `openspec init --scope project` saves `skillsScope: project` in the project config. Commit that change so `openspec update` won’t ask your teammates to switch to global skills.
> **Improved**
> …

### [v2.4.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.0) — v2.4.0 - Presets, dedicated store checkouts
<sub>2026-12-11 · 16d ago</sub>

> **What's New in v2.4.0**
> OpenSpec now lets you share one setup across many projects with presets, and lets parallel agent sessions each work in their own store checkout.
> **New: Presets**
> Use the same OpenSpec setup in every project. A preset holds a schema, plus any context, rules, operation guidance and lifecycle actions, and lives in a git repo or a local folder.
> - `openspec preset add` links a preset to your project.
> - `openspec preset update` moves your project to the preset's latest version.
> …

### [v2.3.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.3.0) — v2.3.0 - Lifecycle Actions
<sub>2026-12-02 · 25d ago</sub>

> **What's New in v2.3.0**
> OpenSpec now supports lifecycle actions, letting you extend your agent's workflow with reusable actions at specific checkpoints.
> **New: Lifecycle actions**
> Customize what your agent does before or after creating, implementing, or archiving a change.
> For example:
> - Check for overlapping changes before creating a new one.
> …

### [v2.2.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.2.0) — v2.2.0 - The /openspec skill router
<sub>2026-11-24 · 1mo ago</sub>

> **What's New in v2.2.0**
> **OpenSpec now has a skill router.** Type `/openspec`, say what you want, and the router picks the right OpenSpec skill and runs it.
> **How to upgrade**
> Run `openspec update`. The update adds the `openspec` router skill and changes no other skill.
> **New: the `/openspec` skill router**
> - **One command for everything** - `/openspec` accepts any OpenSpec request in plain words. In Codex the command is `$openspec`.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [feat(sync): shorten the Sync skill (#2503)](https://github.com/Fission-AI/OpenSpec/commit/a3a5b0425e0499d126e8bd320d6cbca0e59a645b) | ChrisPaliqaw |
| 2026-12-28 | [feat(update): shorten the Update skill (#2502)](https://github.com/Fission-AI/OpenSpec/commit/aed10aea9d2f3ee041f7adf9eec5e5a09e6f9c92) | ChrisPaliqaw |
| 2026-12-28 | [fix(installer): don't take a missing file for a finished download (#2…](https://github.com/Fission-AI/OpenSpec/commit/515693fd16fbd76448bc03a51479834dd2f92e3e) | ChrisPaliqaw |
| 2026-12-27 | [chore(openspec): archive apply-reads-task-files (#2495)](https://github.com/Fission-AI/OpenSpec/commit/148663aed0b3554335c262215d280b2dbbed292d) | ChrisPaliqaw |
| 2026-12-27 | [feat(apply): shorten the Apply skill and have the CLI name the task f…](https://github.com/Fission-AI/OpenSpec/commit/33d82e12f837486784a3168aa9e0f70d2d205fd5) | ChrisPaliqaw |
| 2026-12-25 | [feat(skills): shorten Propose and move conditional steps to reference…](https://github.com/Fission-AI/OpenSpec/commit/4f1cfc7be541eb04ecb11f4356d2642bdf6c9d17) | ChrisPaliqaw |
| 2026-12-22 | [fix(skills): restore Explore's safeguards for creating a change (#2478)](https://github.com/Fission-AI/OpenSpec/commit/cbd4eddfba9997ad58bdc51c69b3f1d39013a239) | ChrisPaliqaw |
| 2026-12-22 | [docs(community): add spec-driven-with-beads schema (#2471)](https://github.com/Fission-AI/OpenSpec/commit/17acf2b9a8d09e9e834ba43e465d48e2502b09ee) | ChrisPaliqaw |
| 2026-12-22 | [fix(config): put new config.yaml settings above the example comments …](https://github.com/Fission-AI/OpenSpec/commit/53d37f235930fafc95161f7bf1d916c8102b4155) | ChrisPaliqaw |
| 2026-12-21 | [Version Packages (#2470)](https://github.com/Fission-AI/OpenSpec/commit/4f28a56a994ddbcdd647c1639036ab8c8b6d62a6) | openspec-release-bot[bot] |

[See all commits ↗](https://github.com/Fission-AI/OpenSpec/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Fission-AI/OpenSpec.git
```
