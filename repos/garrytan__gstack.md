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
| ⭐ **Stars** | 146.5k |
| 🍴 **Forks** | 21.6k |
| 🐞 **Open issues + PRs** | [72](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 5% · Go Template 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.116.2.0](https://github.com/garrytan/gstack/releases/tag/v1.116.2.0) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 353.9 MB |

## 📦 Recent releases

### [v1.116.2.0](https://github.com/garrytan/gstack/releases/tag/v1.116.2.0) — gstack v1.116.2.0
<sub>2026-12-29 · today</sub>

> **gstack 1.116.2.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **If you use gbrain: do this once after you update**
> ```bash
> ~/.claude/skills/gstack/bin/gstack-gbrain-sync.ts --check-notes
> ```
> …

### [v1.116.1.0](https://github.com/garrytan/gstack/releases/tag/v1.116.1.0) — gstack v1.116.1.0
<sub>2026-12-28 · yesterday</sub>

> **gstack 1.116.1.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **If you keep notes in gbrain: look for passwords and keys once**
> Reviews, plans and notes that an earlier gstack saved to your brain can contain passwords or keys. Updating doesn't change notes that are already there. So update, then do this once.
> You need gbrain 0.60.893.0 or newer (`gbrain --version`) and `jq`. Run the commands on the computer your brain is on, in one terminal window. On Windows, use Git Bash.
> **1. Change the key first.** If you know that a password or key is in a note, change it now at the service it belongs to. After that the old one is useless, wherever a copy is left. If you don't know, look:
> …

### [v1.116.0.0](https://github.com/garrytan/gstack/releases/tag/v1.116.0.0) — gstack v1.116.0.0
<sub>2026-12-27 · 2d ago</sub>

> **gstack 1.116.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **New installs now count how gstack is used, without your name or an ID for you or your computer.** If you already have gstack, nothing changes: your setting stays as it was, and an update never switches it on.
>   - On a new install, setup shows what is sent and how to turn it off. The first counts go out a day later at the earliest. In a European time zone, on UTC or without a time zone, setup asks first, and no answer means no.
>   - Turn it off with `~/.claude/skills/gstack/bin/gstack-config set telemetry off`, or set `DO_NOT_TRACK=1`. `gstack-telemetry-sync --show` in the same folder prints what would be sent. [What is sent, and what never is](https://github.com/garrytan/gstack/blob/v1.116.0.0/docs/privacy.md). ([#5917](https://github.com/garrytan/gstack/pull/5917), [#5916](https://github.com/garrytan/gstack/pull/5916))
> …

### [v1.115.0.0](https://github.com/garrytan/gstack/releases/tag/v1.115.0.0) — gstack v1.115.0.0
<sub>2026-12-26 · 4d ago</sub>

> **gstack 1.115.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **`/qa`, `/qa-only` and `/design-review` are gone.** Upgrading removes them from Claude Code, Codex and every other tool. In our tests, asking the agent directly did about as well or better, for less money. Ask instead:
>   - "Test <address or command> like a user would. Report what you saw happen; don't fix anything yet."
>   - "Open <address> at desktop and phone width. Fix what looks wrong, and show me before and after screenshots."
> …

### [v1.114.1.0](https://github.com/garrytan/gstack/releases/tag/v1.114.1.0) — gstack v1.114.1.0
<sub>2026-12-24 · 6d ago</sub>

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
| 2026-12-30 | [Say only that an independent test of /plan-ceo-review and /autoplan i…](https://github.com/garrytan/gstack/commit/ba4d4468a997035a5d74eaa86bc7953d0883a7fd) | garrytan |
| 2026-12-30 | [/review: four separate readers, one repair pass, and what stays open …](https://github.com/garrytan/gstack/commit/30079cdc8948e3e3046f9814a598598e8e56924c) | garrytan |
| 2026-12-30 | [/plan-ceo-review is one page that asks whether a plan is the right th…](https://github.com/garrytan/gstack/commit/13d75c485a4427374526bf73a0936ffdfe4852f1) | garrytan |
| 2026-12-30 | [Turning usage counts off deletes what wasn't sent yet (#6019)](https://github.com/garrytan/gstack/commit/cf75dcdb25ce1da73ace69ba92a3e17b86544711) | garrytan |
| 2026-12-30 | [/plan-devex-review, /devex-review, /test-audit and /modernize are one…](https://github.com/garrytan/gstack/commit/6cca3837c035eabdbe07eafc353605b8901e55f4) | garrytan |
| 2026-12-30 | [/design-html leaves no placeholders on the page and tries every contr…](https://github.com/garrytan/gstack/commit/d83c09ed449e9f6b0c2fc31b8b57f25de36f6e40) | garrytan |
| 2026-12-30 | [/retro and /landing-report are one page each, and check what is reall…](https://github.com/garrytan/gstack/commit/a3b1cabb6bdc3b99ac54f7bad7f3341fb7882a16) | garrytan |
| 2026-12-30 | [Two workers can share a folder when their files can't collide (#6013)](https://github.com/garrytan/gstack/commit/488e36f07a0b37872d3ae81f217f85891f68032b) | garrytan |
| 2026-12-30 | [/captain asks for a decision without holding up the rest of the work …](https://github.com/garrytan/gstack/commit/241a5d8868cd7738bc936dbc36bb59aba82e596b) | garrytan |
| 2026-12-30 | [/captain looks at what is left of the day before it plans a new job (…](https://github.com/garrytan/gstack/commit/dd8942438c0dbac0e6a56289079fa69a8dab687e) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
