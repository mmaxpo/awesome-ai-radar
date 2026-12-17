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
| ⭐ **Stars** | 127.5k |
| 🍴 **Forks** | 7.8k |
| 🐞 **Open issues + PRs** | [71](https://github.com/pbakaus/impeccable/issues) |
| 💻 **Languages** | Rust 71% · JavaScript 27% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai` `anti-slop` `design` `slop` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2025-11-16 |
| 📦 **Latest release** | [engine-v0.1.54](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.54) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 976.1 MB |
| 🌐 **Website** | https://impeccable.style |

## 📦 Recent releases

### [cli-v4.13.19](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.19) — CLI 4.13.19 (beta) _(pre-release)_
<sub>2026-12-16 · today</sub>

> Impeccable CLI 4.13.19 (beta): npx impeccable@beta. What's new: https://impeccable.style/changelog/#cli-v4.13.19

### [skill-v4.13.19](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.19) — Skill 4.13.19 (beta) _(pre-release)_
<sub>2026-12-16 · today</sub>

> Impeccable 4.13.19 (beta). What's new: https://impeccable.style/changelog/#v4.13.19. Beta users: npx impeccable@beta update --channel beta

### [engine-v0.1.54](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.54) — impeccable engine engine-v0.1.54
<sub>2026-12-16 · today</sub>

> Prebuilt impeccable engine binaries (engine-v0.1.54). The launcher, the npm shim and impeccable install download these on first run. Docs: https://impeccable.style

### [ext-v1.5.5](https://github.com/pbakaus/impeccable/releases/tag/ext-v1.5.5) — Impeccable Extension v1.5.5
<sub>2026-12-16 · yesterday</sub>

> - **No unnecessary background checks when idle.** The extension no longer repeats background session checks on startup or on a timer when no session is active, and backs off cleanly when an existing session expires.
> Includes all Journeys and Live improvements from Extension v1.5.4. Full changelog: https://impeccable.style/changelog/#ext-v1.5.5

### [loop-v0.3.1](https://github.com/pbakaus/impeccable/releases/tag/loop-v0.3.1) — Impeccable Loop 0.3.1
<sub>2026-12-16 · today</sub>

> **Impeccable Loop 0.3.1**
> **Reliability & sign-in**
> - Stop prompting for Keychain access while you are away (screen locked, asleep, or idle) so automatic updates no longer sign you out overnight, and resume cleanly when you return.
> - Fixed a delivery retry loop when multiple answers queue for the same session, and improved rate-limit (`Retry-After`) and token-rotation handling on live event connections.
> - Show a clear **"Can't reach Impeccable"** message with **Retry** when the API host is unreachable, and show a plan recovery prompt instead of **Offline** when a subscription has lapsed.
> - Fixed walkthrough video playback and reload recovery when opening film cards.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [Merge pull request #2240 from pbakaus/cli/try-reset](https://github.com/pbakaus/impeccable/commit/476a2f7f355f3787f9239d553344305d546c070d) | pbakaus |
| 2026-12-17 | [Rehearsal targets never reach the person's own Loop](https://github.com/pbakaus/impeccable/commit/b0607808280e4e6f51511f6f8592bbbc647d26f3) | pbakaus |
| 2026-12-17 | [Rehearsal targets also refuse a hard-linked file in their home](https://github.com/pbakaus/impeccable/commit/c2cda11ee3828a5742dee7c1b44c126a2790f586) | pbakaus |
| 2026-12-17 | [Rehearsal targets refuse a link anywhere in their home](https://github.com/pbakaus/impeccable/commit/97f3ea4bbabd18cb48c6f09fbdb5e3735a4983e2) | pbakaus |
| 2026-12-17 | [Rehearsal targets: never panic on a non-UTF-8 environment; refuse a h…](https://github.com/pbakaus/impeccable/commit/2428ef2f2a501147a7ca2c445de0092ac7f38a2b) | pbakaus |
| 2026-12-17 | [Rehearsal runs get a home folder of their own; the wipe removes what …](https://github.com/pbakaus/impeccable/commit/fcef047ceb7bc511011ed30cdd8ba0c6b02acb24) | pbakaus |
| 2026-12-17 | [try: the scratch project gets its own impeccable, so npx impeccable t…](https://github.com/pbakaus/impeccable/commit/60b24d6fabb07e1bcbb9d8e36bc321f9f494bcf9) | pbakaus |
| 2026-12-17 | [try: a full sign-in, background work and release cleanup stay in the …](https://github.com/pbakaus/impeccable/commit/89da9bed997de33d4676f0797122abfb2131f7f3) | pbakaus |
| 2026-12-17 | [Hidden --local/--staging targets and `try` for starting a fresh person](https://github.com/pbakaus/impeccable/commit/fcedfa2abb5aa7abb6088d2ad6320215882d0114) | pbakaus |
| 2026-12-16 | [Merge pull request #2231 from pbakaus/ext/pro-welcome-app-host](https://github.com/pbakaus/impeccable/commit/e3f7ad851177ad61d699dfcb036a9337c5ba16f6) | pbakaus |

[See all commits ↗](https://github.com/pbakaus/impeccable/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pbakaus/impeccable.git
```
