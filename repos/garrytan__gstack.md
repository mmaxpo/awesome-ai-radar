# garrytan/gstack

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/garrytan/gstack)

> Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Garry Tan's Claude Code setup: 23 opinionated role tools |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 146.3k |
| 🍴 **Forks** | 21.6k |
| 🐞 **Open issues + PRs** | [74](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 5% · Go Template 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.116.1.0](https://github.com/garrytan/gstack/releases/tag/v1.116.1.0) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 353.3 MB |

## 📦 Recent releases

### [v1.116.1.0](https://github.com/garrytan/gstack/releases/tag/v1.116.1.0) — gstack v1.116.1.0
<sub>2026-12-28 · today</sub>

> **gstack 1.116.1.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **If you keep notes in gbrain: look for passwords and keys once**
> Reviews, plans and notes that an earlier gstack saved to your brain can contain passwords or keys. Updating doesn't change notes that are already there. So update, then do this once.
> You need gbrain 0.60.893.0 or newer (`gbrain --version`) and `jq`. Run the commands on the computer your brain is on, in one terminal window. On Windows, use Git Bash.
> **1. Change the key first.** If you know that a password or key is in a note, change it now at the service it belongs to. After that the old one is useless, wherever a copy is left. If you don't know, look:
> …

### [v1.116.0.0](https://github.com/garrytan/gstack/releases/tag/v1.116.0.0) — gstack v1.116.0.0
<sub>2026-12-27 · yesterday</sub>

> **gstack 1.116.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **New installs now count how gstack is used, without your name or an ID for you or your computer.** If you already have gstack, nothing changes: your setting stays as it was, and an update never switches it on.
>   - On a new install, setup shows what is sent and how to turn it off. The first counts go out a day later at the earliest. In a European time zone, on UTC or without a time zone, setup asks first, and no answer means no.
>   - Turn it off with `~/.claude/skills/gstack/bin/gstack-config set telemetry off`, or set `DO_NOT_TRACK=1`. `gstack-telemetry-sync --show` in the same folder prints what would be sent. [What is sent, and what never is](https://github.com/garrytan/gstack/blob/v1.116.0.0/docs/privacy.md). ([#5917](https://github.com/garrytan/gstack/pull/5917), [#5916](https://github.com/garrytan/gstack/pull/5916))
> …

### [v1.115.0.0](https://github.com/garrytan/gstack/releases/tag/v1.115.0.0) — gstack v1.115.0.0
<sub>2026-12-26 · 3d ago</sub>

> **gstack 1.115.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **`/qa`, `/qa-only` and `/design-review` are gone.** Upgrading removes them from Claude Code, Codex and every other tool. In our tests, asking the agent directly did about as well or better, for less money. Ask instead:
>   - "Test <address or command> like a user would. Report what you saw happen; don't fix anything yet."
>   - "Open <address> at desktop and phone width. Fix what looks wrong, and show me before and after screenshots."
> …

### [v1.114.1.0](https://github.com/garrytan/gstack/releases/tag/v1.114.1.0) — gstack v1.114.1.0
<sub>2026-12-24 · 5d ago</sub>

> **gstack 1.114.1.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **Windows:** run `./setup` again after updating. The copies gstack makes for Codex and other tools now include the packages their commands need. We tested the install, not a full Claude Code or Codex session. ([#5811](https://github.com/garrytan/gstack/pull/5811))
> - **Your own gstack install now always wins over a copy kept inside a project.** If your team keeps gstack in a project, versions can now differ between teammates; `/gstack-upgrade` gets everyone on the latest. People without their own install still use the project's copy. ([#5819](https://github.com/garrytan/gstack/pull/5819))
> - **`browse` opens only browser profiles gstack made on this machine.** If a project already holds another one, gstack renames it, starts a new one and says where the old one is. After moving a project, or if you use `BROWSE_EXTENSIONS_DIR`, this happens once per project; the message says how to get your logins back. ([#5834](https://github.com/garrytan/gstack/pull/5834), [#5841](https://github.com/garrytan/gstack/pull/5841))
> …

### [v1.114.0.0](https://github.com/garrytan/gstack/releases/tag/v1.114.0.0) — gstack v1.114.0.0
<sub>2026-12-23 · 5d ago</sub>

> **gstack 1.114.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> gstack now needs far fewer model reviews, and no review stops because of how many rounds have run.
> **Before you update**
> - **Bun:** 1.4.2 is still the oldest supported version, and `./setup` refuses anything below 1.3.3. On Bun 1.4.2 or older you'll see one harmless extra line when gstack starts. `bun upgrade` removes it.
> - **Windows:** we tested the install, the core skills starting and the security fix, but not a full Claude Code or Codex session. Please update anyway.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [/gstack-ship is shorter and doesn't ask again once you said ship (#5996)](https://github.com/garrytan/gstack/commit/2c4f157d933b7d326d70178d2a6bc11ab982b504) | garrytan |
| 2026-12-29 | [Only refuse wipes by default: gstack stops asking before deletes, res…](https://github.com/garrytan/gstack/commit/2c21c26e25b66a67a0a1680cc51d44b26edcea2f) | garrytan |
| 2026-12-29 | [/land-and-deploy gets a change live and proves it there, on one page …](https://github.com/garrytan/gstack/commit/9b779b2bee05c354c8b9dac3597cb4f48ff26d83) | garrytan |
| 2026-12-29 | [Never report a negative working time in /retro (#5994)](https://github.com/garrytan/gstack/commit/ac2e80a81525bc25485c30c2c74047945e06face) | garrytan |
| 2026-12-29 | [/plan-eng-review is one page that finds what your plan forgot (#5988)](https://github.com/garrytan/gstack/commit/5c9fc7aa4327a6310eb4b533a467cb6a11251700) | garrytan |
| 2026-12-29 | [Count people and work in /retro, not merges, bots and lock files (#5992)](https://github.com/garrytan/gstack/commit/154891115012ec84197ca904fc6ccb0ab4df8354) | garrytan |
| 2026-12-29 | [Never propose a version that is already a tag, and count forks and st…](https://github.com/garrytan/gstack/commit/1e5e428cceebc98f762297907b5c8fc988a9cba7) | garrytan |
| 2026-12-29 | [/build-check starts from the CI config and says what it left to CI (#…](https://github.com/garrytan/gstack/commit/035240e0ce4e85d7a63c07f345c6a2fcfae1b592) | garrytan |
| 2026-12-29 | [gstack-crew wait returns for a worker that failed before the wait beg…](https://github.com/garrytan/gstack/commit/73e75562b4f13e4dd2b97352f19e060592b82f4b) | garrytan |
| 2026-12-29 | [Land gstack's own changes without a second full test run (#5986)](https://github.com/garrytan/gstack/commit/addc5dfd37131d053ee523c2c903cc7f9ef51849) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
