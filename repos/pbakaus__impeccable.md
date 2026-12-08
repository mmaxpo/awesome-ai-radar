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
| ⭐ **Stars** | 124.0k |
| 🍴 **Forks** | 7.5k |
| 🐞 **Open issues + PRs** | [108](https://github.com/pbakaus/impeccable/issues) |
| 💻 **Languages** | Rust 71% · JavaScript 26% · TypeScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai` `anti-slop` `design` `slop` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2025-11-16 |
| 📦 **Latest release** | [engine-v0.1.39](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.39) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 948.7 MB |
| 🌐 **Website** | https://impeccable.style |

## 📦 Recent releases

### [cli-v4.13.5](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.5) — CLI 4.13.5 (beta) _(pre-release)_
<sub>2026-12-08 · today</sub>

> - **Loop in Antigravity.** `impeccable loop connect --agent antigravity` connects Antigravity to Impeccable Loop, and waiting for an answer runs in the background, so a card never blocks your agent.
> - **The designer starts itself.** Your connected agents are told to run `impeccable designer` when they start a dev server for a site you are iterating on, so you no longer start it by hand. A version whose CSS Loop's preview would drop is refused, with the selector to fix.
> - **Loop 0.2.6.** `impeccable loop install` installs Loop 0.2.6.
> - **Fewer false alarms.** The static scan resolves `rem` against the page's root font size, and a freshly seeded world no longer reads as out of date.

### [skill-v4.13.5](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.5) — Skill 4.13.5 (beta) _(pre-release)_
<sub>2026-12-08 · today</sub>

> - **Lighter context.** `impeccable context` drops the bookkeeping your agent never acts on, so a later call is about 5.9 KB where it was 6.8 KB, and the first call is about 7.7 KB where it was 10.2 KB.
> - **A hook that stays out of the way.** The design hook reports only what an edit introduced and says nothing after a clean edit.
> - **Windows.** The Claude Code plugin's hooks run in PowerShell on Windows.
> - **Engine 0.1.39.** The skill's launcher fetches the new engine once and checks it against its published checksum before it runs.

### [engine-v0.1.39](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.39) — impeccable engine engine-v0.1.39
<sub>2026-12-08 · today</sub>

> Prebuilt impeccable engine binaries (engine-v0.1.39). The launcher, the npm shim and impeccable install download these on first run. Docs: https://impeccable.style

### [cli-v4.13.4](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.4) — CLI 4.13.4 (beta) _(pre-release)_
<sub>2026-12-07 · today</sub>

> - **A design chooser anyone can read.** When your agent offers directions for something new, the page shows three options side by side, each with a picture, a plain name and one sentence. Pick one with "Build this one", or say what should change and it builds that option again.
> - **detect --fix.** `impeccable detect --fix` fixes the tells it is certain about, such as dark glows and gradient text, with no model and no tokens. It shows the diffs first; add `--write` to apply them.
> - **A quieter design hook.** The hook reports each finding once per session, and only in files that session edited, so long sessions spend far fewer tokens on it.
> - **Live finds your dev server.** Live mode now tries the port your project names, in a `--port` flag of your dev script or a Vite or Astro config, before the usual ones.
> - **Fewer false alarms.** A slow diagonal drift is no longer called a marquee, and hatched chart bars and legend swatches are no longer called decorative stripes. The eyebrow-chip rule now also catches sentence-case pills with an icon above a heading.

### [skill-v4.13.4](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.4) — Skill 4.13.4 (beta) _(pre-release)_
<sub>2026-12-07 · today</sub>

> - **Lighter to load.** The skill's main file went from 12.7 KB to 7.2 KB with no rule dropped, so your agent spends less of its context before it starts work.
> - **Two or three questions before new work.** Before it builds a new page, your agent asks two or three questions about your product, even when the request already looks complete.
> - **Engine 0.1.38.** The skill's launcher fetches the new engine once and checks it against its published checksum before it runs.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [Merge pull request #1969 from pbakaus/ext/review-fixes](https://github.com/pbakaus/impeccable/commit/9196bd73e0dd7c6b949ace432922ed1fbc1236e8) | abdulwahabone |
| 2026-12-08 | [Extension: Align check waits for a page that changes its own address …](https://github.com/pbakaus/impeccable/commit/f83f0bded8e09ff73315774e67977503ab527427) | abdulwahabone |
| 2026-12-08 | [Extension: Slop check's outlines show after the extension is updated …](https://github.com/pbakaus/impeccable/commit/7c33a1eeaf64f992724fe7f85ef462d8b0e41d46) | abdulwahabone |
| 2026-12-08 | [Extension: a check that failed is tried on the next tab that comes to…](https://github.com/pbakaus/impeccable/commit/bfcf2d082f93055d1fa662703908cfde831a69a2) | abdulwahabone |
| 2026-12-08 | [Extension: an app's own routes are pages of their own in every check](https://github.com/pbakaus/impeccable/commit/86c77c6f41b1f3248a49c6bc5bd9a304cf90e70c) | abdulwahabone |
| 2026-12-08 | [Extension: turning a rule off in Slop check takes its outlines off th…](https://github.com/pbakaus/impeccable/commit/bf21d1b54fe61f259b83b3c3d198341aec7820d2) | abdulwahabone |
| 2026-12-08 | [Merge pull request #1852 from pbakaus/ext/screen-walk-fixes](https://github.com/pbakaus/impeccable/commit/4b8d0eeb48d294ed5b387942cf492bc055db1e40) | abdulwahabone |
| 2026-12-08 | [Merge pull request #1963 from pbakaus/cli/codex-old-loop](https://github.com/pbakaus/impeccable/commit/f28c8037d990fc9231c2bf7d80bd5e2bdad246dd) | pbakaus |
| 2026-12-08 | [Merge pull request #1964 from pbakaus/live/delete-pick](https://github.com/pbakaus/impeccable/commit/dbe3a49d3ed1eab3f630a256d7f43d2f5a1eda99) | pbakaus |
| 2026-12-08 | [Live Delete: a closed-root component nested in an open one keeps its …](https://github.com/pbakaus/impeccable/commit/59f913cebae342fc6edf6dd29859b0265033f799) | pbakaus |

[See all commits ↗](https://github.com/pbakaus/impeccable/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pbakaus/impeccable.git
```
