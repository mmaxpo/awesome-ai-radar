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
| ⭐ **Stars** | 57.2k |
| 🍴 **Forks** | 6.3k |
| 🐞 **Open issues + PRs** | [37](https://github.com/bmad-code-org/BMAD-METHOD/issues) |
| 💻 **Languages** | Python 89% · HTML 6% · JavaScript 4% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agile` `ai` `context-engineering` `spec-driven-development` `sdlc` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2025-04-13 |
| 📦 **Latest release** | [v7.2.1](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.2.1) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 63.3 MB |

## 📦 Recent releases

### [v7.2.1](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.2.1) — BMad Method v7.2.1
<sub>2026-12-07 · 15d ago</sub>

> **🔧 Update BMad while another session is working**
> Setup now refreshes the scripts and configuration it owns in place. If another session writes to memory, a rendered skill or a state file during the update, that work stays in the project.
> **What we fixed**
> - 📚 **Project knowledge.** BMad finds external sources defined in either workspace or repository settings and respects the files you've asked it to ignore.
> - 📂 **Migration from v6.** A naming collision with a companion file now stops the affected spec from being folded into a ticket. The migration also preserves requirement text and references to other specs.
> - 🎯 **Picking the next ticket.** If you haven't selected an initiative and there's only one top-level program, initiative or epic, the ticket tools can use it automatically.
> …

### [v7.2.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.2.0) — BMad Method v7.2.0
<sub>2026-12-04 · 18d ago</sub>

> **🔎 Follow a requirement from the product spec to the code review**
> Which story covers the promise you made in the spec? BMad 7.2 keeps the same requirement ID as work moves from planning through implementation and review. You can check for gaps before you close an epic.
> **What's new**
> - 🧵 **Trace the work.** Give a requirement an ID such as `E01-REQ-01` and follow it through the story and build plan. `tickets.py trace` checks coverage, references to project files and alignment with the plan. A missing link gives you a place to investigate.
> - ✍️ **Write requirements you can test.** Technical specs use EARS patterns to say when something should happen and what the system should do. An advisory checker flags unclear wording. Briefs, pitches and other narrative documents keep their own writing style.
> - 🗺️ **Connect goals to releases.** The new capabilities matrix in an initiative PRD shows which epics deliver each capability and which outcome it's meant to support.
> …

### [v7.1.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.1.0) — BMad Method v7.1.0
<sub>2026-11-30 · 22d ago</sub>

> **🌳 One setup for your Git worktrees, shared rules across repositories**
> Create a worktree for a bug fix and BMad can read the settings from your main checkout. If the fix spans an API and a web app in separate repositories, the two projects can share team rules while keeping their own build instructions.
> **What's new**
> - 🔀 **Git worktrees.** When a linked worktree has no local `_bmad/`, it can read the main checkout's configuration, including personal preferences. Give the worktree its own settings when you need a different setup.
> - 📁 **Multi-repo workspaces.** Repositories under one parent can share a workspace. For repositories stored elsewhere, use `git config bmad.workspace <path>` to point each one at it. Repository settings take precedence.
> - 🧰 **One rule for several skills.** Ask `bmad-customize` to apply a preference across matching agents or workflows. Share team rules in `_bmad/custom/rules.toml` and keep your own in `rules.user.toml`.
> …

### [v7.0.1](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.0.1) — BMad Method v7.0.1
<sub>2026-11-30 · 22d ago</sub>

> **🛠️ A migration fix for early specs and clearer installation instructions**
> If you tried the pre-release spec folders, some requirements may be plain lines without a list marker. BMad now counts those lines and keeps their original capability references when it moves the spec into a ticket.
> **What changed**
> - 📦 **Installation.** The guide puts the installer and whole-module Skills CLI commands first, with marketplace instructions grouped by coding tool.
> - 🗺️ **Getting oriented.** The README and docs now share an updated diagram of the delivery process.
> > Game Dev Studio was still on v6 for this release. If your project depends on it, use `npx bmad-method@6 install` for the v6 line.
> …

### [v7.0.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.0.0) — BMad Method v7.0.0
<sub>2026-11-29 · 23d ago</sub>

> **🤝 BMad 7 is the teams edition**
> We rebuilt BMad from the ground up so your PM, designer and developers can work on the same feature in separate sessions and still agree on what to ship.
> Take a [meeting room booking app](https://github.com/bmad-code-org/BMAD-METHOD/blob/v7.0.0/docs/scenarios/plan-a-feature-as-a-team.md). Facilities wants to release unused rooms after 15 minutes. Your designer asks a good question.
> > What does someone see if they tap **Check in** just as another team books the room?
> In BMad 7, that question can start in a design session, become an acceptance criterion in a story and end up in a test. Nobody has to dig through someone else’s chat to find the answer.
> **🌳 Plan a program or pick up a single story**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [Merge pull request #3424 from bmad-code-org/docs/readme-company-note](https://github.com/bmad-code-org/BMAD-METHOD/commit/466d3822ba28eeff215d08a52500b2aa4df06cf3) | bmadcode |
| 2026-12-09 | [docs(readme): credit BMad Code as the company behind the method](https://github.com/bmad-code-org/BMAD-METHOD/commit/b48fd085e7241c90c7898f345c1feacb0f48b920) | rdsimp |
| 2026-12-07 | [chore(release): v7.2.1](https://github.com/bmad-code-org/BMAD-METHOD/commit/5b9138e610fb5f9d16e302b4be3f5f031f440864) | bmadcode |
| 2026-12-07 | [feat(github): format Discord release notifications as clean Markdown …](https://github.com/bmad-code-org/BMAD-METHOD/commit/6433bc2c4afde3c7208313bafd8c43427b036c27) | bmadcode |
| 2026-12-07 | [docs(changelog): add v7.2.1 release notes (#3414)](https://github.com/bmad-code-org/BMAD-METHOD/commit/9ed017cfbb12989822125bbbb75392eda545b276) | bmadcode |
| 2026-12-07 | [fix(migrate): stop fold-specs from overwriting tickets and dropping r…](https://github.com/bmad-code-org/BMAD-METHOD/commit/fa1105249b5ee7c378bc6ec8ca296c33455014b5) | SamuelPSantiago |
| 2026-12-07 | [fix(setup): update only setup-owned files in _bmad instead of swappin…](https://github.com/bmad-code-org/BMAD-METHOD/commit/395e72b283da18a0d1e8ecce3c333005eca562b6) | SamuelPSantiago |
| 2026-12-07 | [fix(knowledge): read project knowledge sources from core.knowledge_so…](https://github.com/bmad-code-org/BMAD-METHOD/commit/cfff1cb428300b1829a9cf8974162fc520e9331a) | SamuelPSantiago |
| 2026-12-06 | [feat(github): standardize issue forms, auto-labeling, Discord routing…](https://github.com/bmad-code-org/BMAD-METHOD/commit/dc65c1a098b3cded0ceffb488a568e0b7f95defc) | bmadcode |
| 2026-12-05 | [fix(hooks): keep stop gate fast, prevent timeout thrash, and check do…](https://github.com/bmad-code-org/BMAD-METHOD/commit/5d749398de717af3523106996b64502c953e6006) | bmadcode |

[See all commits ↗](https://github.com/bmad-code-org/BMAD-METHOD/commits)

## ⬇️ Get it

```bash
git clone https://github.com/bmad-code-org/BMAD-METHOD.git
```
