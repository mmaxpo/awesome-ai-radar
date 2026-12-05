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
| ⭐ **Stars** | 122.3k |
| 🍴 **Forks** | 7.5k |
| 🐞 **Open issues + PRs** | [74](https://github.com/pbakaus/impeccable/issues) |
| 💻 **Languages** | Rust 73% · JavaScript 25% · TypeScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai` `anti-slop` `design` `slop` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2025-11-16 |
| 📦 **Latest release** | [engine-v0.1.37](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.37) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 942.0 MB |
| 🌐 **Website** | https://impeccable.style |

## 📦 Recent releases

### [cli-v4.13.3](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.3) — CLI 4.13.3 (beta) _(pre-release)_
<sub>2026-12-04 · yesterday</sub>

> - **Your designer, in Loop.** With Impeccable Pro, `impeccable designer` connects your coding agent to Impeccable Loop for Live: pick an element in your page, your agent draws three versions, and the one you keep goes into your source. You choose in Loop while your agents keep working. It works only with a dev server running from your own repository.
> - **Loop 0.2.4.** `impeccable loop install` installs Loop 0.2.4.
> - **Known issue.** While another Impeccable command is signing you in, `detect` may send its design health report instead of skipping it this once. It never waits on the sign-in. The next engine fixes it.
> - **On Windows and Linux.** Loop is a Mac app, so `impeccable loop` there now names the command that does work: `npx impeccable loop connect --mcp-only` gives your agents Impeccable's tools without it.

### [engine-v0.1.37](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.37) — impeccable engine engine-v0.1.37
<sub>2026-12-04 · yesterday</sub>

> Prebuilt impeccable engine binaries (engine-v0.1.37). The launcher, the npm shim and impeccable install download these on first run. Docs: https://impeccable.style

### [loop-v0.2.4](https://github.com/pbakaus/impeccable/releases/tag/loop-v0.2.4) — Loop 0.2.4
<sub>2026-12-04 · yesterday</sub>

> Live in Loop: with a local app's tab in front, Loop shows what you picked and the versions your designer draws, and Keep applies one in your source.

### [skill-v4.13.2](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.2) — Skill 4.13.2
<sub>2026-12-03 · yesterday</sub>

> - **Engine 0.1.36.** The skill's launcher fetches the new engine once and checks it against its published checksum before it runs.

### [cli-v4.13.2](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.2) — CLI 4.13.2
<sub>2026-12-03 · yesterday</sub>

> - **Loop 0.2.3.** `impeccable loop install` installs Loop 0.2.3, which no longer reports a different Impeccable server on a fresh install.
> - **Plain sign-in errors.** A sign-in the service refuses says it expired or was already used, and anything else says Impeccable couldn't finish it, never a raw service code.
> - **Install without a terminal.** With no terminal and no harness found, `install` stops and says to pass `-y` or `--providers`, instead of asking again and again.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [Merge pull request #1881 from pbakaus/cli/designer-to-main](https://github.com/pbakaus/impeccable/commit/fd00b34ef636a3b69b82e500b18370664dc9274e) | pbakaus |
| 2026-12-05 | [designer: a draw is proposed before its versions reach Loop (review)](https://github.com/pbakaus/impeccable/commit/357d74678be415e7a17be0e26fec0fbffe3bf835) | pbakaus |
| 2026-12-05 | [designer: no Path import that only Windows uses (REN-2916)](https://github.com/pbakaus/impeccable/commit/a468b0b40031699bbb26ae759dc8c695bc455fc0) | pbakaus |
| 2026-12-05 | [designer: the port check runs on Unix only; Windows refuses every pag…](https://github.com/pbakaus/impeccable/commit/f21117efff9056cdb48a0b3e764ceb0cd5fffd15) | pbakaus |
| 2026-12-05 | [designer is a known verb, so a path named designer never turns it int…](https://github.com/pbakaus/impeccable/commit/a142ae6b7d3abf18d9e8a2bfb98f2fe60309a9f5) | pbakaus |
| 2026-12-05 | [designer: printed commands use the launcher's spelling (REN-2916, 4.1…](https://github.com/pbakaus/impeccable/commit/5eddee2c630ea6723ca243c17f7766e25ccbf28c) | pbakaus |
| 2026-12-05 | [designer: an lsof listing that fails or complains refuses (REN-2916 f…](https://github.com/pbakaus/impeccable/commit/c4870983a61d996ca5988555d831a1bb42023cbb) | pbakaus |
| 2026-12-05 | [designer: prove who answers the origin, since macOS hides netstat fro…](https://github.com/pbakaus/impeccable/commit/7142b2f0e327cca0dbc4a38ceb1ae09e5cc864f1) | pbakaus |
| 2026-12-05 | [designer: floor read round 2 (REN-2916)](https://github.com/pbakaus/impeccable/commit/d9e5df7f00854a2a112b3a1333207c84ebacfa02) | pbakaus |
| 2026-12-05 | [designer: floor read round 1 (REN-2916)](https://github.com/pbakaus/impeccable/commit/e2d20a583574b1a2c5e28ccd977758154acc3f59) | pbakaus |

[See all commits ↗](https://github.com/pbakaus/impeccable/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pbakaus/impeccable.git
```
