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
| ⭐ **Stars** | 121.7k |
| 🍴 **Forks** | 7.3k |
| 🐞 **Open issues + PRs** | [62](https://github.com/pbakaus/impeccable/issues) |
| 💻 **Languages** | Rust 73% · JavaScript 25% · TypeScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai` `anti-slop` `design` `slop` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2025-11-16 |
| 📦 **Latest release** | [engine-v0.1.37](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.37) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 940.4 MB |
| 🌐 **Website** | https://impeccable.style |

## 📦 Recent releases

### [cli-v4.13.3](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.3) — CLI 4.13.3 (beta) _(pre-release)_
<sub>2026-12-04 · today</sub>

> - **Your designer, in Loop.** With Impeccable Pro, `impeccable designer` connects your coding agent to Impeccable Loop for Live: pick an element in your page, your agent draws three versions, and the one you keep goes into your source. You choose in Loop while your agents keep working. It works only with a dev server running from your own repository.
> - **Loop 0.2.4.** `impeccable loop install` installs Loop 0.2.4.
> - **Known issue.** While another Impeccable command is signing you in, `detect` may send its design health report instead of skipping it this once. It never waits on the sign-in. The next engine fixes it.
> - **On Windows and Linux.** Loop is a Mac app, so `impeccable loop` there now names the command that does work: `npx impeccable loop connect --mcp-only` gives your agents Impeccable's tools without it.

### [engine-v0.1.37](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.37) — impeccable engine engine-v0.1.37
<sub>2026-12-04 · today</sub>

> Prebuilt impeccable engine binaries (engine-v0.1.37). The launcher, the npm shim and impeccable install download these on first run. Docs: https://impeccable.style

### [loop-v0.2.4](https://github.com/pbakaus/impeccable/releases/tag/loop-v0.2.4) — Loop 0.2.4
<sub>2026-12-04 · today</sub>

> Live in Loop: with a local app's tab in front, Loop shows what you picked and the versions your designer draws, and Keep applies one in your source.

### [skill-v4.13.2](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.2) — Skill 4.13.2
<sub>2026-12-03 · today</sub>

> - **Engine 0.1.36.** The skill's launcher fetches the new engine once and checks it against its published checksum before it runs.

### [cli-v4.13.2](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.2) — CLI 4.13.2
<sub>2026-12-03 · today</sub>

> - **Loop 0.2.3.** `impeccable loop install` installs Loop 0.2.3, which no longer reports a different Impeccable server on a fresh install.
> - **Plain sign-in errors.** A sign-in the service refuses says it expired or was already used, and anything else says Impeccable couldn't finish it, never a raw service code.
> - **Install without a terminal.** With no terminal and no harness found, `install` stops and says to pass `-y` or `--providers`, instead of asking again and again.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [Merge pull request #1861 from pbakaus/cli/ren-2687-health-next](https://github.com/pbakaus/impeccable/commit/63469aab280ac4e0829ef97f85f7a224c85569ca) | pbakaus |
| 2026-12-04 | [Carry health upload next steps into detect JSON](https://github.com/pbakaus/impeccable/commit/3baf87f822485c4d9b7b99ba0fb8d34c7a4a9dc1) | pbakaus |
| 2026-12-04 | [Merge pull request #1859 from pbakaus/cli/login-adds-mcp](https://github.com/pbakaus/impeccable/commit/e1e768c1d6bf8f6397f31a143bcb560e44b24a12) | pbakaus |
| 2026-12-04 | [A test can never reach a person's real agent configuration (REN-2526)](https://github.com/pbakaus/impeccable/commit/e26acb8a326ef617de8d636496aefbfea705f8d1) | pbakaus |
| 2026-12-04 | [login's tools serve the service it signed in to, not Loop's (REN-2526)](https://github.com/pbakaus/impeccable/commit/db91ef5dd9968e1501d1927526770e63c7fec18e) | pbakaus |
| 2026-12-04 | [Merge pull request #1839 from pbakaus/cli/live-dev-port](https://github.com/pbakaus/impeccable/commit/837f3a633eb52df8d0443b8b2cc67e06e8792a4d) | pbakaus |
| 2026-12-04 | [Merge pull request #1860 from pbakaus/ext/default-faces-retry](https://github.com/pbakaus/impeccable/commit/36215ec3b57338f4695260f44b24696af8ce2ce4) | pbakaus |
| 2026-12-04 | [Side panel: faces are asked again only for own and default personas, …](https://github.com/pbakaus/impeccable/commit/9c285e70b6182d5db51de26bb84e94b438103fcb) | pbakaus |
| 2026-12-04 | [Side panel: a default persona still showing its letter gets its face …](https://github.com/pbakaus/impeccable/commit/a8615aa4c9dff484cc9471cea7b6e692d039f037) | pbakaus |
| 2026-12-04 | [login gives every coding agent Impeccable's MCP tools, as install's s…](https://github.com/pbakaus/impeccable/commit/9cb1088e79bc5ca06cec41668a2d57fe3aa00c4d) | pbakaus |

[See all commits ↗](https://github.com/pbakaus/impeccable/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pbakaus/impeccable.git
```
