# pbakaus/impeccable

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/pbakaus/impeccable)

> The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Front-end design quality skill: shape, critique, polish, animate |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 132.0k |
| 🍴 **Forks** | 8.1k |
| 🐞 **Open issues + PRs** | [72](https://github.com/pbakaus/impeccable/issues) |
| 💻 **Languages** | Rust 70% · JavaScript 27% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai` `anti-slop` `design` `slop` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2025-11-16 |
| 📦 **Latest release** | [engine-v0.1.57](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.57) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 988.8 MB |
| 🌐 **Website** | https://impeccable.style |

## 📦 Recent releases

### [cli-v4.13.22](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.22) — CLI 4.13.22 (beta) _(pre-release)_
<sub>2026-12-28 · today</sub>

> Impeccable CLI 4.13.22 (beta): npx impeccable@beta. What's new: https://impeccable.style/changelog/#cli-v4.13.22

### [skill-v4.13.22](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.22) — Skill 4.13.22 (beta) _(pre-release)_
<sub>2026-12-28 · today</sub>

> Impeccable 4.13.22 (beta). What's new: https://impeccable.style/changelog/#v4.13.22. Beta users: npx impeccable@beta update --channel beta

### [engine-v0.1.57](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.57) — impeccable engine engine-v0.1.57
<sub>2026-12-27 · yesterday</sub>

> Prebuilt impeccable engine binaries (engine-v0.1.57). The launcher, the npm shim and impeccable install download these on first run. Docs: https://impeccable.style

### [loop-v0.3.3](https://github.com/pbakaus/impeccable/releases/tag/loop-v0.3.3) — Impeccable Loop 0.3.3
<sub>2026-12-26 · yesterday</sub>

> **Impeccable Loop 0.3.3**
> Everything in 0.3.2, plus:
> **Fixed**
> - **Design rounds wake your agent again.** In Antigravity, picking a look on a design round card now wakes the chat that asked, as other cards do. Before, the pick waited in Loop until you next typed to your agent.
> - **A busy Mac no longer drops a wake.** If Loop is slow to answer as a turn ends, your agent now waits a moment longer for it instead of missing your answer.
> - **The Codex app lets go of your typing sooner.** In the Codex desktop app, an answer within 5 minutes still wakes Codex at once. After that, Loop lets the turn end, so anything you type is never held up for long.
> …

### [ext-v1.5.7](https://github.com/pbakaus/impeccable/releases/tag/ext-v1.5.7) — Extension 1.5.7
<sub>2026-12-26 · 2d ago</sub>

> - **Confirmations fit narrow pages.** When a Journey asks before submitting, paying or deleting on a narrow window, the on-page pill now points you to answer in the side panel so buttons never clip off screen, and uses the system font.
> - **Plainer error messages.** Connection drops and other extension errors now explain what happened in plain words and what to try next.
> - **Journeys ask before leaving the site.** Journeys running in their own tab now ask before navigating to another site, clean up their tab reliably when a run ends, and recover cleanly if Chrome stops the extension worker.
> - **Cleaner local checks.** Heat map now ends with a Did you know card like Squint test, Slop check stays on its own tab, and active checks clear when you switch tabs or close the panel.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [Merge pull request #2373 from pbakaus/cli/listen-backoff](https://github.com/pbakaus/impeccable/commit/4216d6b1d942f86182a098b63badabaff4019138) | pbakaus |
| 2026-12-27 | [The listener's process id sits beside its lock, where Windows lets a …](https://github.com/pbakaus/impeccable/commit/e1ce733d3146f37d8035bbbc71e51cbff00cc08d) | pbakaus |
| 2026-12-27 | [loop listen waits out a refused connect and runs once per sign-in per…](https://github.com/pbakaus/impeccable/commit/f080494296527d2805ac33d9ee4e9ffaa5d0be77) | pbakaus |
| 2026-12-26 | [Merge pull request #2367 from pbakaus/loop-pin-0-3-3](https://github.com/pbakaus/impeccable/commit/6e7765487e0753ba4ac7fd9cd8af6b6086e7d78a) | abdulwahabone |
| 2026-12-26 | [Merge pull request #2369 from pbakaus/journeys/paused-line-names-exte…](https://github.com/pbakaus/impeccable/commit/23bc80791c07cc1d34a3d7cac98b511fd7fa974b) | abdulwahabone |
| 2026-12-26 | [Merge pull request #2366 from pbakaus/ext/ask-long-named-delete](https://github.com/pbakaus/impeccable/commit/ff56fc48af3045a6a2c1f88821bab9d41166ef0f) | abdulwahabone |
| 2026-12-26 | [Journeys: the paused line names another extension as a likely cause](https://github.com/pbakaus/impeccable/commit/82955d259c5ea07d4b55ee8ab709c677a85dd2a9) | abdulwahabone |
| 2026-12-26 | [Extension: a journey lets go of a tab whose page stopped answering (#…](https://github.com/pbakaus/impeccable/commit/2d1f84f265f5dee114e7a8ce4f710c767fdfb963) | abdulwahabone |
| 2026-12-26 | [Extension: hold every button to its whole name after a Yes](https://github.com/pbakaus/impeccable/commit/9f9d475b5c1ab75be5f7e6b841c3cc2609133ae5) | abdulwahabone |
| 2026-12-26 | [Record Loop 0.3.3 release checksum pin](https://github.com/pbakaus/impeccable/commit/d3718ba09966c9bdd4b253c0c25783b9cdfd4da1) | pbakaus |

[See all commits ↗](https://github.com/pbakaus/impeccable/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pbakaus/impeccable.git
```
