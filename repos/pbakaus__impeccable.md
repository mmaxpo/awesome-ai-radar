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
| ⭐ **Stars** | 132.5k |
| 🍴 **Forks** | 8.1k |
| 🐞 **Open issues + PRs** | [78](https://github.com/pbakaus/impeccable/issues) |
| 💻 **Languages** | Rust 70% · JavaScript 27% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai` `anti-slop` `design` `slop` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2025-11-16 |
| 📦 **Latest release** | [ext-v1.5.8](https://github.com/pbakaus/impeccable/releases/tag/ext-v1.5.8) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 989.9 MB |
| 🌐 **Website** | https://impeccable.style |

## 📦 Recent releases

### [ext-v1.5.8](https://github.com/pbakaus/impeccable/releases/tag/ext-v1.5.8) — Extension 1.5.8
<sub>2026-12-28 · today</sub>

> - **Questions stay on a phone screen.** When a phone-size Journey asks before deleting, paying or sending, a long question now wraps, with No, Yes and Stop in reach.
> - **Clear where to answer.** If a question is still too long for the page and the side panel is closed, the on-page pill tells you to click the Impeccable icon.
> - **Long button labels show in the question.** When a Journey asks about a button with a long label, the question shows its words instead of saying the page doesn’t name it.
> - **A stuck page no longer blocks the next Journey.** If a page stops responding, the extension lets go of it, so your next Journey can start.
> - **More cookie banners handled.** Journeys recognize more kinds of cookie banner, with updated rules from the open source autoconsent library.

### [cli-v4.13.22](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.22) — CLI 4.13.22 (beta)
<sub>2026-12-28 · yesterday</sub>

> Impeccable CLI 4.13.22 (beta): npx impeccable@beta. What's new: https://impeccable.style/changelog/#cli-v4.13.22

### [skill-v4.13.22](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.22) — Skill 4.13.22 (beta)
<sub>2026-12-28 · yesterday</sub>

> Impeccable 4.13.22 (beta). What's new: https://impeccable.style/changelog/#v4.13.22. Beta users: npx impeccable@beta update --channel beta

### [engine-v0.1.57](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.57) — impeccable engine engine-v0.1.57
<sub>2026-12-27 · 2d ago</sub>

> Prebuilt impeccable engine binaries (engine-v0.1.57). The launcher, the npm shim and impeccable install download these on first run. Docs: https://impeccable.style

### [loop-v0.3.3](https://github.com/pbakaus/impeccable/releases/tag/loop-v0.3.3) — Impeccable Loop 0.3.3
<sub>2026-12-26 · 2d ago</sub>

> **Impeccable Loop 0.3.3**
> Everything in 0.3.2, plus:
> **Fixed**
> - **Design rounds wake your agent again.** In Antigravity, picking a look on a design round card now wakes the chat that asked, as other cards do. Before, the pick waited in Loop until you next typed to your agent.
> - **A busy Mac no longer drops a wake.** If Loop is slow to answer as a turn ends, your agent now waits a moment longer for it instead of missing your answer.
> - **The Codex app lets go of your typing sooner.** In the Codex desktop app, an answer within 5 minutes still wakes Codex at once. After that, Loop lets the turn end, so anything you type is never held up for long.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [Merge pull request #2387 from pbakaus/cli/sharing-missing-kind](https://github.com/pbakaus/impeccable/commit/11c04008e739c8004761b43d9aa6a3e73937d305) | pbakaus |
| 2026-12-29 | [Windows launcher: read the download server's reply as text only (#2380)](https://github.com/pbakaus/impeccable/commit/814eac1833422d0d17069e36d81cffcf32acd73e) | abdulwahabone |
| 2026-12-29 | [Only a numeric revision fills a kind; an equal timestamp stays ignored](https://github.com/pbakaus/impeccable/commit/e1f38e8e404e322bbbd8abeeb200232399c46da1) | pbakaus |
| 2026-12-29 | [The sharing file keeps a fail-closed hold across later writes](https://github.com/pbakaus/impeccable/commit/8a3350843e7225fb6807579084738505ed3746cb) | pbakaus |
| 2026-12-29 | [A same-revision Settings reply leaves a kind a fail-closed rule keeps…](https://github.com/pbakaus/impeccable/commit/7715f4d7ebf91427079417eceb37b88164332cb7) | pbakaus |
| 2026-12-29 | [Merge pull request #2374 from pbakaus/cli/frame-limit-megabyte](https://github.com/pbakaus/impeccable/commit/627cccb231eb9d83bd38ef8bcdbbae0fca7d3048) | pbakaus |
| 2026-12-28 | [Merge pull request #2381 from pbakaus/release/skill-4.13.22-beta](https://github.com/pbakaus/impeccable/commit/5b8a57f563a217cdae9328ffe7adaae972be7b5c) | impeccable-release[bot] |
| 2026-12-28 | [Promote 4.13.22: drop the beta publishConfig](https://github.com/pbakaus/impeccable/commit/ea52f0b2db999e1fc1026661738f6e614da64b6a) | impeccable-release[bot] |
| 2026-12-28 | [Merge pull request #2373 from pbakaus/cli/listen-backoff](https://github.com/pbakaus/impeccable/commit/4216d6b1d942f86182a098b63badabaff4019138) | pbakaus |
| 2026-12-27 | [The listener's process id sits beside its lock, where Windows lets a …](https://github.com/pbakaus/impeccable/commit/e1ce733d3146f37d8035bbbc71e51cbff00cc08d) | pbakaus |

[See all commits ↗](https://github.com/pbakaus/impeccable/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pbakaus/impeccable.git
```
