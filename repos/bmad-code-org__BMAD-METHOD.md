# bmad-code-org/BMAD-METHOD

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/bmad-code-org/BMAD-METHOD)

> Breakthrough Method for Agile Ai Driven Development

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Agile method + agent roles for AI-driven development |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 57.5k |
| 🍴 **Forks** | 6.3k |
| 🐞 **Open issues + PRs** | [24](https://github.com/bmad-code-org/BMAD-METHOD/issues) |
| 💻 **Languages** | Python 93% · JavaScript 5% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agile` `ai` `context-engineering` `spec-driven-development` `sdlc` |
| 🕒 **Last activity** | 2026-12-28 (yesterday) |
| 📅 **Created** | 2025-04-13 |
| 📦 **Latest release** | [v7.3.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.3.0) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 68.3 MB |

## 📦 Recent releases

### [v7.3.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.3.0) — BMad Method v7.3.0 · Amelia Forges Her Destiny
<sub>2026-12-23 · 6d ago</sub>

> ![Amelia Forges Her Destiny, BMad 7.3 comic cover. Amelia hammers glowing code on an anvil as reviewers cheer and an owl stamps a green check.](https://github.com/bmad-code-org/BMAD-METHOD/releases/download/v7.3.0/BMad-7.3-02-Comic.png)
> **🛠️ Meet the new Amelia. Build, debug, test and review with one developer agent.**
> We rebuilt `bmad-build` into [Amelia](https://docs.bmad-method.org/agents/amelia-dev/) and rewrote [Code Review](https://docs.bmad-method.org/build/review-a-change/) from the ground up. Choose `low`, `medium` or `high` review effort for either workflow. Both default to **medium**. With Amelia, you can also choose `none` to skip review and still run your project checks.
> **If you build skills, start with [Toolsmith](https://docs.bmad-method.org/toolsmith/approaches/).** Smithy can turn a correction you keep making into a working skill. In 7.3 you can also teach `bmad-eval` how to recognize a good result by grading real examples together.
> > **Coming from 7.2?** `bmad-build` and `bmad-build-auto` are deprecated. Both still work by name. Use `/bmad-agent-dev` or `/bmad-agent-dev auto` for new work. Ask `bmad-customize` to migrate your Build settings. Amelia has her own settings and commits locally by default.
> >
> …

### [v7.2.1](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.2.1) — BMad Method v7.2.1
<sub>2026-12-07 · 22d ago</sub>

> **🔧 Update BMad while another session is working**
> Setup now refreshes the scripts and configuration it owns in place. If another session writes to memory, a rendered skill or a state file during the update, that work stays in the project.
> **What we fixed**
> - 📚 **Project knowledge.** BMad finds external sources defined in either workspace or repository settings and respects the files you've asked it to ignore.
> - 📂 **Migration from v6.** A naming collision with a companion file now stops the affected spec from being folded into a ticket. The migration also preserves requirement text and references to other specs.
> - 🎯 **Picking the next ticket.** If you haven't selected an initiative and there's only one top-level program, initiative or epic, the ticket tools can use it automatically.
> …

### [v7.2.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.2.0) — BMad Method v7.2.0 · Mission: Traceable
<sub>2026-12-04 · 25d ago</sub>

> ![Mission: Traceable, BMad 7.2 comic cover. A team connects requirements, tickets, code and a final checkmark, with an owl watching.](https://github.com/bmad-code-org/BMAD-METHOD/releases/download/v7.2.0/BMad-7.2-03-Comic.png)
> **🔎 Follow a requirement from the product spec to the code review**
> Which story covers the promise you made in the spec? BMad 7.2 keeps the same requirement ID as work moves from planning through implementation and review. You can check for gaps before you close an epic.
> **What's new**
> - 🧵 **Trace the work.** Give a requirement an ID such as `E01-REQ-01` and follow it through the story and build plan. `tickets.py trace` checks coverage, references to project files and alignment with the plan. A missing link gives you a place to investigate.
> - ✍️ **Write requirements you can test.** Technical specs use EARS patterns to say when something should happen and what the system should do. An advisory checker flags unclear wording. Briefs, pitches and other narrative documents keep their own writing style.
> …

### [v7.1.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.1.0) — BMad Method v7.1.0 · License to Configure
<sub>2026-11-30 · 29d ago</sub>

> ![License to Configure, BMad 7.1 comic cover. A spy team and owl uncover a vault full of customizable tools.](https://github.com/bmad-code-org/BMAD-METHOD/releases/download/v7.1.0/BMad-7.1-03-Comic.png)
> **🌳 One setup for your Git worktrees, shared rules across repositories**
> Create a worktree for a bug fix and BMad can read the settings from your main checkout. If the fix spans an API and a web app in separate repositories, the two projects can share team rules while keeping their own build instructions.
> **What's new**
> - 🔀 **Git worktrees.** When a linked worktree has no local `_bmad/`, it can read the main checkout's configuration, including personal preferences. Give the worktree its own settings when you need a different setup.
> - 📁 **Multi-repo workspaces.** Repositories under one parent can share a workspace. For repositories stored elsewhere, use `git config bmad.workspace <path>` to point each one at it. Repository settings take precedence.
> …

### [v7.0.1](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.0.1) — BMad Method v7.0.1
<sub>2026-11-30 · 29d ago</sub>

> **🛠️ A migration fix for early specs and clearer installation instructions**
> If you tried the pre-release spec folders, some requirements may be plain lines without a list marker. BMad now counts those lines and keeps their original capability references when it moves the spec into a ticket.
> **What changed**
> - 📦 **Installation.** The guide puts the installer and whole-module Skills CLI commands first, with marketplace instructions grouped by coding tool.
> - 🗺️ **Getting oriented.** The README and docs now share an updated diagram of the delivery process.
> > Game Dev Studio was still on v6 for this release. If your project depends on it, use `npx bmad-method@6 install` for the v6 line.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [test(hooks): isolate shell guard checks from the checkout branch](https://github.com/bmad-code-org/BMAD-METHOD/commit/2047f07bc848a1f92fa28790237092cf3d260427) | bmadcode |
| 2026-12-23 | [chore(release): v7.3.0](https://github.com/bmad-code-org/BMAD-METHOD/commit/8ab4695d53138a554fb473030fd11cfb47c6dafc) | bmadcode |
| 2026-12-23 | [chore(release): prepare the 7.3 changelog, upgrade guides and Discord…](https://github.com/bmad-code-org/BMAD-METHOD/commit/416cbc1ed23f74e51987dc2c35aad3d1e0f13a92) | bmadcode |
| 2026-12-23 | [fix(method): verify and resume v6 migrations (#3478)](https://github.com/bmad-code-org/BMAD-METHOD/commit/c4322438593540a655345c001a0faaaad5978f30) | bmadcode |
| 2026-12-23 | [fix(method): resume approved migrations at the first unfinished step](https://github.com/bmad-code-org/BMAD-METHOD/commit/85d42e3df5ca8124180ee957441382943c4c2e89) | Test User |
| 2026-12-23 | [fix(tickets): serialize shared store operations and publish atomicall…](https://github.com/bmad-code-org/BMAD-METHOD/commit/e5886e11813dd51a78069788845742b3652bf395) | bmadcode |
| 2026-12-23 | [fix(method): verify v6 migration criteria, epic status and runtime paths](https://github.com/bmad-code-org/BMAD-METHOD/commit/64910fcd0dd7b66e2e60e403f2da7eb1157b4280) | Test User |
| 2026-12-22 | [chore: reconcile main into dev for the 7.3 release (#3476)](https://github.com/bmad-code-org/BMAD-METHOD/commit/8bb420b6c12cc4340ad464506f85173e66f05928) | bmadcode |
| 2026-12-22 | [fix(core): prevent frontmatter edits from dropping unrelated fields (…](https://github.com/bmad-code-org/BMAD-METHOD/commit/5502d3ee14f3598394c21ed80cd99599a4526bbc) | bmadcode |
| 2026-12-22 | [chore: reconcile main into dev for the 7.3 release](https://github.com/bmad-code-org/BMAD-METHOD/commit/3d71388ca7a128e01ca27835314fb03811dbc1ed) | bmadcode |

[See all commits ↗](https://github.com/bmad-code-org/BMAD-METHOD/commits)

## ⬇️ Get it

```bash
git clone https://github.com/bmad-code-org/BMAD-METHOD.git
```
