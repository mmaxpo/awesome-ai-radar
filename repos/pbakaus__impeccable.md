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
| ⭐ **Stars** | 121.1k |
| 🍴 **Forks** | 7.3k |
| 🐞 **Open issues + PRs** | [63](https://github.com/pbakaus/impeccable/issues) |
| 💻 **Languages** | Rust 73% · JavaScript 25% · TypeScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai` `anti-slop` `design` `slop` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2025-11-16 |
| 📦 **Latest release** | [skill-v4.13.1](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.1) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 935.6 MB |
| 🌐 **Website** | https://impeccable.style |

## 📦 Recent releases

### [skill-v4.13.1](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.1) — Skill 4.13.1
<sub>2026-12-02 · today</sub>

> - **Apply stays in your chat.** In live mode, Apply hands the variant you picked to the agent you're chatting with and never starts another one. With no chat session open, the page tells you to start live mode from your chat.

### [cli-v4.13.1](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.1) — CLI 4.13.1
<sub>2026-12-02 · today</sub>

> - **The MCP server never hangs.** `impeccable mcp` answers an agent's start within 5 seconds, and calls run side by side with their own deadlines, so one slow call never holds up the rest.
> - **Loop's new tool names.** The CLI accepts Loop's `loop.*` tool names as well as `needs_you.*`.

### [engine-v0.1.35](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.35) — impeccable engine engine-v0.1.35
<sub>2026-12-02 · today</sub>

> Prebuilt impeccable engine binaries (engine-v0.1.35). The launcher, the npm shim and impeccable install download these on first run. Docs: https://impeccable.style

### [skill-v4.13.0](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.0) — Skill 4.13.0
<sub>2026-12-01 · yesterday</sub>

> - **Safer saved reports.** Audit and critique write a report's details to a file instead of the command line, so page text never reaches your shell. Thanks to [@MehdiDilypse](https://github.com/MehdiDilypse) for reporting it.
> - **Critiques that remember.** A critique lists every finding, and when you critique the same page again it shows what changed since the last run.

### [cli-v4.13.0](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.0) — CLI 4.13.0
<sub>2026-12-01 · yesterday</sub>

> - **No URL query in saved reports.** A saved report keeps a page's address without its query string or fragment, so tokens in a URL stay out of it.
> - **Foundations looks further.** `impeccable foundations` also checks your npm dependencies and the deployed site's HTTPS, security headers, email DNS and `security.txt`, at most once a day.
> - **Android Chrome.** `detect --cdp` connects to Android Chrome's DevTools endpoint.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [Merge pull request #1831 from pbakaus/tools/publish-engine](https://github.com/pbakaus/impeccable/commit/33b3a1724d2b6af8bb89c3a26058d36129cb0583) | pbakaus |
| 2026-12-03 | [Merge pull request #1830 from pbakaus/cli/install-eof](https://github.com/pbakaus/impeccable/commit/6fa2674d777ab19b3c22d463e2a2517bd470cf22) | pbakaus |
| 2026-12-03 | [publish-engine: record checksums through check-engine-release's expor…](https://github.com/pbakaus/impeccable/commit/b6f59a1e2b549658a7f6708149cff56758a32fea) | pbakaus |
| 2026-12-03 | [release.yml publish-engine: sign, release and publish the platform pa…](https://github.com/pbakaus/impeccable/commit/b5acfc61cb148d700870a1ccc6355f3bea78f69c) | pbakaus |
| 2026-12-03 | [Merge pull request #1828 from pbakaus/tools/release-gates](https://github.com/pbakaus/impeccable/commit/4ca08a074ad3aac690a0ef8054245643636c960c) | pbakaus |
| 2026-12-03 | [release.yml: a changelog download failure reaches the gate instead of…](https://github.com/pbakaus/impeccable/commit/9a07db2a85f29a874ccbfc9f4cacbf798d16556a) | pbakaus |
| 2026-12-03 | [release gates: the engine tag at its own version, the published chang…](https://github.com/pbakaus/impeccable/commit/c9f9c2543bf72ed5d1ff8236701470c6bf2cecdb) | pbakaus |
| 2026-12-03 | [install: with no input left, stop instead of asking for harnesses for…](https://github.com/pbakaus/impeccable/commit/017cab22046d814bcf96c99f2cc6d1be5ca3eee0) | pbakaus |
| 2026-12-03 | [Merge pull request #1825 from pbakaus/fix/dark-glow-inset-keyframes-c…](https://github.com/pbakaus/impeccable/commit/773cfb9aefdccdb149e725118cd44f83cc9b120f) | pbakaus |
| 2026-12-03 | [Merge pull request #1818 from pbakaus/cli/claims-followups](https://github.com/pbakaus/impeccable/commit/59ec9c5255ba563e1dc477745deb216b7524fb97) | pbakaus |

[See all commits ↗](https://github.com/pbakaus/impeccable/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pbakaus/impeccable.git
```
