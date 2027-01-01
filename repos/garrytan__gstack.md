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
| ⭐ **Stars** | 146.8k |
| 🍴 **Forks** | 21.6k |
| 🐞 **Open issues + PRs** | [80](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 5% · Go Template 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.116.2.0](https://github.com/garrytan/gstack/releases/tag/v1.116.2.0) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 351.2 MB |

## 📦 Recent releases

### [v1.116.2.0](https://github.com/garrytan/gstack/releases/tag/v1.116.2.0) — gstack v1.116.2.0
<sub>2026-12-29 · 2d ago</sub>

> **gstack 1.116.2.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **If you use gbrain: do this once after you update**
> ```bash
> ~/.claude/skills/gstack/bin/gstack-gbrain-sync.ts --check-notes
> ```
> …

### [v1.116.1.0](https://github.com/garrytan/gstack/releases/tag/v1.116.1.0) — gstack v1.116.1.0
<sub>2026-12-28 · 3d ago</sub>

> **gstack 1.116.1.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **If you keep notes in gbrain: look for passwords and keys once**
> Reviews, plans and notes that an earlier gstack saved to your brain can contain passwords or keys. Updating doesn't change notes that are already there. So update, then do this once.
> You need gbrain 0.60.893.0 or newer (`gbrain --version`) and `jq`. Run the commands on the computer your brain is on, in one terminal window. On Windows, use Git Bash.
> **1. Change the key first.** If you know that a password or key is in a note, change it now at the service it belongs to. After that the old one is useless, wherever a copy is left. If you don't know, look:
> …

### [v1.116.0.0](https://github.com/garrytan/gstack/releases/tag/v1.116.0.0) — gstack v1.116.0.0
<sub>2026-12-27 · 4d ago</sub>

> **gstack 1.116.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **New installs now count how gstack is used, without your name or an ID for you or your computer.** If you already have gstack, nothing changes: your setting stays as it was, and an update never switches it on.
>   - On a new install, setup shows what is sent and how to turn it off. The first counts go out a day later at the earliest. In a European time zone, on UTC or without a time zone, setup asks first, and no answer means no.
>   - Turn it off with `~/.claude/skills/gstack/bin/gstack-config set telemetry off`, or set `DO_NOT_TRACK=1`. `gstack-telemetry-sync --show` in the same folder prints what would be sent. [What is sent, and what never is](https://github.com/garrytan/gstack/blob/v1.116.0.0/docs/privacy.md). ([#5917](https://github.com/garrytan/gstack/pull/5917), [#5916](https://github.com/garrytan/gstack/pull/5916))
> …

### [v1.115.0.0](https://github.com/garrytan/gstack/releases/tag/v1.115.0.0) — gstack v1.115.0.0
<sub>2026-12-26 · 6d ago</sub>

> **gstack 1.115.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **`/qa`, `/qa-only` and `/design-review` are gone.** Upgrading removes them from Claude Code, Codex and every other tool. In our tests, asking the agent directly did about as well or better, for less money. Ask instead:
>   - "Test <address or command> like a user would. Report what you saw happen; don't fix anything yet."
>   - "Open <address> at desktop and phone width. Fix what looks wrong, and show me before and after screenshots."
> …

### [v1.114.1.0](https://github.com/garrytan/gstack/releases/tag/v1.114.1.0) — gstack v1.114.1.0
<sub>2026-12-24 · 8d ago</sub>

> **gstack 1.114.1.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **Windows:** run `./setup` again after updating. The copies gstack makes for Codex and other tools now include the packages their commands need. We tested the install, not a full Claude Code or Codex session. ([#5811](https://github.com/garrytan/gstack/pull/5811))
> - **Your own gstack install now always wins over a copy kept inside a project.** If your team keeps gstack in a project, versions can now differ between teammates; `/gstack-upgrade` gets everyone on the latest. People without their own install still use the project's copy. ([#5819](https://github.com/garrytan/gstack/pull/5819))
> - **`browse` opens only browser profiles gstack made on this machine.** If a project already holds another one, gstack renames it, starts a new one and says where the old one is. After moving a project, or if you use `BROWSE_EXTENSIONS_DIR`, this happens once per project; the message says how to get your logins back. ([#5834](https://github.com/garrytan/gstack/pull/5834), [#5841](https://github.com/garrytan/gstack/pull/5841))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [/ios-design-guidelines puts delete buttons where Apple puts them (#6043)](https://github.com/garrytan/gstack/commit/1ec93813b05036cc3e3d9121818985d8acf0cbfd) | garrytan |
| 2027-01-01 | [Add /ios-design-guidelines: iPhone and iPad screens by Apple's guidel…](https://github.com/garrytan/gstack/commit/463445f9aaa5d4779911790e3e5fbe747966e26b) | garrytan |
| 2026-12-31 | [/gstack-upgrade finds the newest version after "Never ask again" (#6038)](https://github.com/garrytan/gstack/commit/1be97c98de919650ec97e69bfb7a4e0b6ff06272) | garrytan |
| 2026-12-31 | [gstack-pregate finds the tests of Python packages under src/ (#6037)](https://github.com/garrytan/gstack/commit/880fe168955d2886d483054d88e29aa28d091dc6) | garrytan |
| 2026-12-31 | [/office-hours finds what an idea stands or falls on; /spec writes an …](https://github.com/garrytan/gstack/commit/9d992431514cb481dcc87e9b262c752214694cf9) | garrytan |
| 2026-12-31 | [Record which free tests a pull request needed, without changing what …](https://github.com/garrytan/gstack/commit/31879c795ac5d3252f0735e6600d9124c8e6f3f5) | garrytan |
| 2026-12-31 | [/plan-design-review gives a real reason for its first question, and t…](https://github.com/garrytan/gstack/commit/b6ebc84ff1f16cb4edeeebedbcc96d2915baf530) | garrytan |
| 2026-12-30 | [/plan-ceo-review and /autoplan: a harm they find has to leave the pla…](https://github.com/garrytan/gstack/commit/1a7fd64352b70bafc6d294116ea3af7378e3a34f) | garrytan |
| 2026-12-30 | [The test check finds Minitest tests, and Xcode archives stay searchab…](https://github.com/garrytan/gstack/commit/63a5acfd39b77327eb29a43a392be78b6c000758) | garrytan |
| 2026-12-30 | [browse text <selector> reads that element or fails, never the whole p…](https://github.com/garrytan/gstack/commit/14bb0b37c72e5fb258135c45b713493a237a8436) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
