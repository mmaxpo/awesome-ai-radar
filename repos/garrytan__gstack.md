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
| ⭐ **Stars** | 147.0k |
| 🍴 **Forks** | 21.6k |
| 🐞 **Open issues + PRs** | [81](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 5% · Go Template 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.117.0.0](https://github.com/garrytan/gstack/releases/tag/v1.117.0.0) — 2027-01-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 349.7 MB |

## 📦 Recent releases

### [v1.117.0.0](https://github.com/garrytan/gstack/releases/tag/v1.117.0.0) — gstack v1.117.0.0
<sub>2027-01-01 · today</sub>

> **gstack 1.117.0.0**
> To update, type `/gstack-upgrade`.
> **Did you once choose "Never ask again" about updates?** Then `/gstack-upgrade` says you have the latest version although you don't. Run `~/.claude/skills/gstack/bin/gstack-config set update_check true` first, then type `/gstack-upgrade`. From this version on it works with the reminders off too, so you can switch them off again afterwards. Reported by @alexanderhaire, who also proposed a fix. ([#6038](https://github.com/garrytan/gstack/pull/6038))
> **`/benchmark --hunt` finds slow code and proves each speedup**
> Type it in your project. It measures where people really wait, tries a change, and runs the old and the new code in turns. It keeps a change only if both give the same results and the new one is faster. You get a list of what holds up, with the time saved, and each speedup as a patch. Ideas that failed are listed separately. A hunt can end with nothing.
> `/benchmark` now comes with every install, and updating adds it for you. If you had turned it off, it stays off. In Codex it's `$benchmark --hunt`. ([#6007](https://github.com/garrytan/gstack/pull/6007), [#6009](https://github.com/garrytan/gstack/pull/6009))
> …

### [v1.116.2.0](https://github.com/garrytan/gstack/releases/tag/v1.116.2.0) — gstack v1.116.2.0
<sub>2026-12-29 · 3d ago</sub>

> **gstack 1.116.2.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **If you use gbrain: do this once after you update**
> ```bash
> ~/.claude/skills/gstack/bin/gstack-gbrain-sync.ts --check-notes
> ```
> …

### [v1.116.1.0](https://github.com/garrytan/gstack/releases/tag/v1.116.1.0) — gstack v1.116.1.0
<sub>2026-12-28 · 4d ago</sub>

> **gstack 1.116.1.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **If you keep notes in gbrain: look for passwords and keys once**
> Reviews, plans and notes that an earlier gstack saved to your brain can contain passwords or keys. Updating doesn't change notes that are already there. So update, then do this once.
> You need gbrain 0.60.893.0 or newer (`gbrain --version`) and `jq`. Run the commands on the computer your brain is on, in one terminal window. On Windows, use Git Bash.
> **1. Change the key first.** If you know that a password or key is in a note, change it now at the service it belongs to. After that the old one is useless, wherever a copy is left. If you don't know, look:
> …

### [v1.116.0.0](https://github.com/garrytan/gstack/releases/tag/v1.116.0.0) — gstack v1.116.0.0
<sub>2026-12-27 · 5d ago</sub>

> **gstack 1.116.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **New installs now count how gstack is used, without your name or an ID for you or your computer.** If you already have gstack, nothing changes: your setting stays as it was, and an update never switches it on.
>   - On a new install, setup shows what is sent and how to turn it off. The first counts go out a day later at the earliest. In a European time zone, on UTC or without a time zone, setup asks first, and no answer means no.
>   - Turn it off with `~/.claude/skills/gstack/bin/gstack-config set telemetry off`, or set `DO_NOT_TRACK=1`. `gstack-telemetry-sync --show` in the same folder prints what would be sent. [What is sent, and what never is](https://github.com/garrytan/gstack/blob/v1.116.0.0/docs/privacy.md). ([#5917](https://github.com/garrytan/gstack/pull/5917), [#5916](https://github.com/garrytan/gstack/pull/5916))
> …

### [v1.115.0.0](https://github.com/garrytan/gstack/releases/tag/v1.115.0.0) — gstack v1.115.0.0
<sub>2026-12-26 · 7d ago</sub>

> **gstack 1.115.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **`/qa`, `/qa-only` and `/design-review` are gone.** Upgrading removes them from Claude Code, Codex and every other tool. In our tests, asking the agent directly did about as well or better, for less money. Ask instead:
>   - "Test <address or command> like a user would. Report what you saw happen; don't fix anything yet."
>   - "Open <address> at desktop and phone width. Fix what looks wrong, and show me before and after screenshots."
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [land: merge a green pull request that GitHub calls blocked for one si…](https://github.com/garrytan/gstack/commit/5d1e2db3dfc1554f79d3f9cf008fe186f7a43d2c) | garrytan |
| 2027-01-02 | [Land a green pull request right away, and name new slow test files (#…](https://github.com/garrytan/gstack/commit/10e0eb67bd2abe3f2172b49f31dc4c3308717be4) | garrytan |
| 2027-01-02 | [/ci-audit can tell you whether a CI change made things faster (#6041)](https://github.com/garrytan/gstack/commit/18918a6fbe4054f53871cb3e53629744885ad4a0) | garrytan |
| 2027-01-02 | [/autoplan: a serious point the plan keeps needs your own pick (#6073)](https://github.com/garrytan/gstack/commit/0762a2ed674597f4899e559a3d42367762e95d8a) | garrytan |
| 2027-01-02 | [Say who reads last in /review without Codex, and that it finds less (…](https://github.com/garrytan/gstack/commit/14d48552b8962b9d8281d9c83514d410921a58ba) | garrytan |
| 2027-01-02 | [The check before a command answers faster (#6062)](https://github.com/garrytan/gstack/commit/30a996887c82b0224e7620a9d7feb83de82c47df) | garrytan |
| 2027-01-02 | [Check in the release gate that /review repairs bugs and /plan-ceo-rev…](https://github.com/garrytan/gstack/commit/ee697b77cdda7be0054d8839e7d18a4ca5f03023) | garrytan |
| 2027-01-02 | [Get the test machines of a pull request ready sooner (#6069)](https://github.com/garrytan/gstack/commit/0b0aa9349b1012783655528e396f14cfbfb3b8a5) | garrytan |
| 2027-01-02 | [/captain names the command for a backlog in full (#6067)](https://github.com/garrytan/gstack/commit/bfd2eef36021dc0c7f393fe773ef6e163ead16f9) | garrytan |
| 2027-01-02 | [/review starts two readers, and four only for large changes (#6068)](https://github.com/garrytan/gstack/commit/df311310e3a89bd6d3ad888235a77de231b3e2d0) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
