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
| ⭐ **Stars** | 78.2k |
| 🍴 **Forks** | 5.3k |
| 🐞 **Open issues + PRs** | [283](https://github.com/Fission-AI/OpenSpec/issues) |
| 💻 **Languages** | TypeScript 98% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `spec` `ai` `context-engineering` `engineering` `planning` `prd` `sdlc` `spec-driven-development` `specification` `sdd` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2025-08-05 |
| 📦 **Latest release** | [v2.5.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.5.0) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 14.9 MB |
| 🌐 **Website** | https://openspec.dev/ |

## 📦 Recent releases

### [v2.5.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.5.0)
<sub>2026-12-29 · 3d ago</sub>

> **Minor Changes**
> - [#2485](https://github.com/Fission-AI/OpenSpec/pull/2485) [`33d82e1`](https://github.com/Fission-AI/OpenSpec/commit/33d82e12f837486784a3168aa9e0f70d2d205fd5) Thanks [@ChrisPaliqaw](https://github.com/ChrisPaliqaw)! - `openspec instructions apply --json` now names the files that hold a change's tasks, in a new `trackingFiles` field. The Apply skill ticks each task in its task file, and the Verify skill reads the tasks there and takes the counts from `progress`.
>   The parsed `tasks` list in the same reply is deprecated. It is still returned, unchanged, so older skills and scripts keep working, and it will be removed in the next major version ([#2487](https://github.com/Fission-AI/OpenSpec/issues/2487)). If you read `tasks` in a script, switch to `trackingFiles` and `progress`.
>   Run `openspec update` after upgrading to refresh your installed skills.
> **Patch Changes**
> - [#2475](https://github.com/Fission-AI/OpenSpec/pull/2475) [`53d37f2`](https://github.com/Fission-AI/OpenSpec/commit/53d37f235930fafc95161f7bf1d916c8102b4155) Thanks [@ChrisPaliqaw](https://github.com/ChrisPaliqaw)! - New settings that OpenSpec writes to `openspec/config.yaml` (`skillsScope`, `githubCopilot`, and the default `schema`) now go above the example comments instead of at the end of the file, and the rest of the file keeps its text.
> …

### [v2.4.2](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.2)
<sub>2026-12-21 · 10d ago</sub>

> **Patch Changes**
> - [#2454](https://github.com/Fission-AI/OpenSpec/pull/2454) [`328b4e8`](https://github.com/Fission-AI/OpenSpec/commit/328b4e85e589e988889e50b5f796b5a7359eec56) Thanks [@ChrisPaliqaw](https://github.com/ChrisPaliqaw)! - The Explore skill is less than half its previous length: about 1,400 words instead of 3,300. Most of the advice on how to think, the example dialogues and the repeated guardrails are gone.
>   The steps for creating a change, and for handling a project that isn't set up for OpenSpec, moved into reference files that the agent reads only when the conversation needs them. Explore still never writes code, and still asks before it writes planning files. The rules for stores, custom schemas and Create lifecycle actions are kept, in fewer words.
>   Run `openspec update` after upgrading to refresh your installed skills.

### [v2.4.1](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.1) — v2.4.1 - Safer skill updates
<sub>2026-12-12 · 19d ago</sub>

> **What's New in v2.4.1**
> OpenSpec protects your edits to global skills and remembers when your team wants to keep skills in the repo.
> **Fixed**
> - **Edited global skills** - `openspec init` and `openspec update` ask before replacing or deleting files you’ve edited. In scripts, they stop before discarding edits unless you pass `--force`.
> - **Project skills** - `openspec init --scope project` saves `skillsScope: project` in the project config. Commit that change so `openspec update` won’t ask your teammates to switch to global skills.
> **Improved**
> …

### [v2.4.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.0) — v2.4.0 - Presets, dedicated store checkouts
<sub>2026-12-11 · 20d ago</sub>

> **What's New in v2.4.0**
> OpenSpec now lets you share one setup across many projects with presets, and lets parallel agent sessions each work in their own store checkout.
> **New: Presets**
> Use the same OpenSpec setup in every project. A preset holds a schema, plus any context, rules, operation guidance and lifecycle actions, and lives in a git repo or a local folder.
> - `openspec preset add` links a preset to your project.
> - `openspec preset update` moves your project to the preset's latest version.
> …

### [v2.3.0](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.3.0) — v2.3.0 - Lifecycle Actions
<sub>2026-12-02 · 29d ago</sub>

> **What's New in v2.3.0**
> OpenSpec now supports lifecycle actions, letting you extend your agent's workflow with reusable actions at specific checkpoints.
> **New: Lifecycle actions**
> Customize what your agent does before or after creating, implementing, or archiving a change.
> For example:
> - Check for overlapping changes before creating a new one.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [docs(community): add Six Pillars project (#2445) (#2450)](https://github.com/Fission-AI/OpenSpec/commit/44db134422e9a8e730e00a5c789a6b7d23a57027) | ChrisPaliqaw |
| 2026-12-29 | [Version Packages (#2476)](https://github.com/Fission-AI/OpenSpec/commit/7c853de78c51fc31a2728296f38eae754b9798d5) | openspec-release-bot[bot] |
| 2026-12-29 | [docs(openspec): archive shorten-remaining-skills at five skills (#2512)](https://github.com/Fission-AI/OpenSpec/commit/59501036257ba732b3e1da7cc93431f65c1fc644) | ChrisPaliqaw |
| 2026-12-29 | [chore(deps): bump the production-dependencies group across 1 director…](https://github.com/Fission-AI/OpenSpec/commit/30c587b50fee5061e68adfa6c9c6251edeac1c7a) | dependabot[bot] |
| 2026-12-29 | [feat(bulk-archive): shorten the Bulk archive skill (#2511)](https://github.com/Fission-AI/OpenSpec/commit/a408ed5485437c7eaa07e98679c0c6a7f4e12f99) | ChrisPaliqaw |
| 2026-12-28 | [docs(openspec): propose separating --yes from the archive incomplete-…](https://github.com/Fission-AI/OpenSpec/commit/8f82cc9865bfb58460d0b7f3b541748528e4c000) | ChrisPaliqaw |
| 2026-12-28 | [test(presets): check the code and fix when config.yaml changes (#2508)](https://github.com/Fission-AI/OpenSpec/commit/b640ae3d793230b7d741095bb03c24898ffca724) | ChrisPaliqaw |
| 2026-12-28 | [feat(verify): shorten the Verify skill (#2506)](https://github.com/Fission-AI/OpenSpec/commit/304d005d68563cf024f029aa65efb3d788fa3a10) | ChrisPaliqaw |
| 2026-12-28 | [fix(presets): stop on hidden presets, config races and broken symlink…](https://github.com/Fission-AI/OpenSpec/commit/c8eaba22a83a0b510b8eac5b167f1922901b07f7) | ChrisPaliqaw |
| 2026-12-28 | [feat(archive): shorten the Archive skill (#2504)](https://github.com/Fission-AI/OpenSpec/commit/4457532ffdace564e1ce3aeddf622c8da58daeac) | ChrisPaliqaw |

[See all commits ↗](https://github.com/Fission-AI/OpenSpec/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Fission-AI/OpenSpec.git
```
