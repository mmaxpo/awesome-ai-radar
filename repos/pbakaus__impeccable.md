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
| ⭐ **Stars** | 127.2k |
| 🍴 **Forks** | 7.8k |
| 🐞 **Open issues + PRs** | [71](https://github.com/pbakaus/impeccable/issues) |
| 💻 **Languages** | Rust 71% · JavaScript 27% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai` `anti-slop` `design` `slop` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2025-11-16 |
| 📦 **Latest release** | [ext-v1.5.5](https://github.com/pbakaus/impeccable/releases/tag/ext-v1.5.5) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 978.7 MB |
| 🌐 **Website** | https://impeccable.style |

## 📦 Recent releases

### [ext-v1.5.5](https://github.com/pbakaus/impeccable/releases/tag/ext-v1.5.5) — Impeccable Extension v1.5.5
<sub>2026-12-16 · today</sub>

> - **No unnecessary background checks when idle.** The extension no longer repeats background session checks on startup or on a timer when no session is active, and backs off cleanly when an existing session expires.
> Includes all Journeys and Live improvements from Extension v1.5.4. Full changelog: https://impeccable.style/changelog/#ext-v1.5.5

### [cli-v4.13.18](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.18) — CLI 4.13.18 (beta) _(pre-release)_
<sub>2026-12-15 · yesterday</sub>

> Impeccable CLI 4.13.18 (beta): npx impeccable@beta. What's new: https://impeccable.style/changelog/#cli-v4.13.18

### [skill-v4.13.18](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.18) — Skill 4.13.18 (beta) _(pre-release)_
<sub>2026-12-15 · yesterday</sub>

> Impeccable 4.13.18 (beta). What's new: https://impeccable.style/changelog/#v4.13.18. Beta users: npx impeccable@beta update --channel beta

### [ext-v1.5.4](https://github.com/pbakaus/impeccable/releases/tag/ext-v1.5.4) — Extension 1.5.4
<sub>2026-12-15 · yesterday</sub>

> - **Journeys start from your chat.** When you ask your coding agent for a Journey, it starts in Chrome by itself, with no second question about the site. Chrome no longer shows notifications for Journeys.
> - **Answer in chat.** You can answer a Journey's Yes/No questions, or tell it to go on when it pauses for you, in that chat or in the side panel.
> - **Journeys wait their turn.** A Journey that arrives while Chrome is walking another one waits and starts once Chrome is free, instead of being called off.
> - **Check the pick in Live.** Live mode can run Check on the element you picked, with its own list beside it.
> - **Steadier pages.** Clicks scroll the control into view at once, Copy all works on single-page app sub-pages, and password, card and code fields stay hidden in what Journeys read.

### [engine-v0.1.53](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.53) — impeccable engine engine-v0.1.53
<sub>2026-12-15 · yesterday</sub>

> Prebuilt impeccable engine binaries (engine-v0.1.53). The launcher, the npm shim and impeccable install download these on first run. Docs: https://impeccable.style

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [Merge pull request #2224 from pbakaus/ext/me-401-backoff](https://github.com/pbakaus/impeccable/commit/637e3adaa1adc72a38bbb80c82e1f200f239ceec) | pbakaus |
| 2026-12-16 | [Fix: stop extension /me 401 polling loops and back off on 401](https://github.com/pbakaus/impeccable/commit/a6088a267af73ee1eb87778508232bcbb1519409) | pbakaus |
| 2026-12-15 | [Merge pull request #2222 from pbakaus/fix/846-sidecar-fingerprint](https://github.com/pbakaus/impeccable/commit/1139187a15c7177f082f1f9ab3f0ca08affa8773) | pbakaus |
| 2026-12-15 | [Merge pull request #2208 from pbakaus/ext/otp-group-screenshot-cover](https://github.com/pbakaus/impeccable/commit/cd1b907ce878ffbc32ad1a8baf448a04519c9c13) | pbakaus |
| 2026-12-15 | [Await tick after keepAck in extension-loop test before reading pill r…](https://github.com/pbakaus/impeccable/commit/0c26bd9d06476f2ad9f267ba68cbe188c8768e92) | pbakaus |
| 2026-12-15 | [Merge remote-tracking branch 'origin/main' into fix/846-sidecar-finge…](https://github.com/pbakaus/impeccable/commit/4de3175e1c1c872c28efb30f87f032b33c7bbd97) | pbakaus |
| 2026-12-15 | [Merge remote-tracking branch 'origin/main' into ext/otp-group-screens…](https://github.com/pbakaus/impeccable/commit/a13a422da4fc1ed62e026f7b8d52bd6c42654fa3) | pbakaus |
| 2026-12-15 | [Merge pull request #2220 from pbakaus/feat/detect-element-measure](https://github.com/pbakaus/impeccable/commit/04ece43ee66a3f8af5c7d4ddb409767d827ccbfe) | pbakaus |
| 2026-12-15 | [Merge pull request #2218 from pbakaus/feat/round-studio-artifacts-and…](https://github.com/pbakaus/impeccable/commit/218261adb38bb10590c69eec42cd86cda177908f) | pbakaus |
| 2026-12-15 | [Merge pull request #2066 from pbakaus/ext/ask-toolbar-badge](https://github.com/pbakaus/impeccable/commit/d2ba3123f6088d6b3913df19a286ddb21986448f) | pbakaus |

[See all commits ↗](https://github.com/pbakaus/impeccable/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pbakaus/impeccable.git
```
