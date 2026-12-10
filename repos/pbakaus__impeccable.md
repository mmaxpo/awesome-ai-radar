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
| ⭐ **Stars** | 125.0k |
| 🍴 **Forks** | 7.6k |
| 🐞 **Open issues + PRs** | [101](https://github.com/pbakaus/impeccable/issues) |
| 💻 **Languages** | Rust 71% · JavaScript 27% · TypeScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai` `anti-slop` `design` `slop` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2025-11-16 |
| 📦 **Latest release** | [loop-v0.2.8](https://github.com/pbakaus/impeccable/releases/tag/loop-v0.2.8) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 958.6 MB |
| 🌐 **Website** | https://impeccable.style |

## 📦 Recent releases

### [cli-v4.13.8](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.8) — CLI 4.13.8 (beta) _(pre-release)_
<sub>2026-12-10 · today</sub>

> - **Engine 0.1.42.** Updated runtime binary and platform packages across macOS, Linux, and Windows.
> - **Codex user-scope hook trust.** Global `install` and `update` trust Impeccable's user-scope hooks in `~/.codex/hooks.json` while leaving repository hooks untouched.
> - **OpenAI plugin local-hook opt-in.** Added opt-in local Codex hook setup and clean web-host fallback for the OpenAI plugin package.

### [skill-v4.13.8](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.8) — Skill 4.13.8 (beta) _(pre-release)_
<sub>2026-12-10 · today</sub>

> - **Pinned to engine 0.1.42.** Skill launchers and generated provider copies update to the latest engine release and checksum manifest.
> - **OpenAI plugin local-vs-web hook opt-in.** Updated OpenAI plugin packaging so local Codex users can opt into Impeccable design hooks while web hosts stay clean without local hooks.
> - **Codex user-scope hook trust.** Installing or updating the global Codex skill trusts Impeccable's user-scope hooks automatically instead of triggering Codex's hook review prompt.

### [loop-v0.2.8](https://github.com/pbakaus/impeccable/releases/tag/loop-v0.2.8) — Impeccable Loop 0.2.8
<sub>2026-12-10 · today</sub>

> **What's new in Impeccable Loop 0.2.8**
> - **Reliable agent wakes and stability:** Fixed a crash and multi-second UI freezes when waking agents, hardened subprocess pipes against `SIGPIPE`, and added automatic once-only recovery if Loop ever exits unexpectedly.
> - **Claude, Codex, and T3 Code wakes:** Wakes reach Claude desktop, Codex app, and T3 Code sessions reliably without posting internal pairing lines into your chat threads.
> - **Shelf and card polish:** Fixed collapsed pick-card thumbnails, single-step code task previews, stuck hover agent faces after closing cards, mixed light/dark shelf chrome, sliding chat drawer parity, and the in-rail Sent outbox.
> - **Setup honesty:** Hid the Copilot Connect button until CLI support ships.
> **SHA-256 (`impeccable-loop-0.2.8.zip`):** `f6dfa44bf5ee9dae29364cb301f52edc90518b344c3fa846eef7367dce21836d`

### [engine-v0.1.42](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.42) — impeccable engine engine-v0.1.42
<sub>2026-12-10 · today</sub>

> Prebuilt impeccable engine binaries (engine-v0.1.42). The launcher, the npm shim and impeccable install download these on first run. Docs: https://impeccable.style

### [cli-v4.13.7](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.7) — CLI 4.13.7 (beta)
<sub>2026-12-10 · today</sub>

> - **Engine 0.1.41.** Updated runtime binary and platform packages across macOS, Linux, and Windows.
> - **Fail-closed IMPECCABLE_BIN check.** The npm shim refuses to fall back to a platform package or download when `IMPECCABLE_BIN` is set but missing or not executable.
> - **Grok Build naming.** Renamed customer-facing Cursor labels to Grok Build across CLI output and harness docs.
> - **Per-element browser scan findings.** Added the `unfoldRepeats` browser scan option so repeated low-contrast, nested-card, and design-system findings can be reported per element while keeping default CLI output unchanged.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [Extension: journeys in your own tab read the page in view](https://github.com/pbakaus/impeccable/commit/bd7958fb298fbef62e3810e09b40800268edbfde) | abdulwahabone |
| 2026-12-10 | [Merge pull request #2048 from pbakaus/cli/mcp-only-unsupported-loop](https://github.com/pbakaus/impeccable/commit/bdcf4f19e48b45810a6bb35629e4a38fb61783ec) | pbakaus |
| 2026-12-10 | [Merge pull request #2034 from pbakaus/cli/codex-trust-skill-hooks](https://github.com/pbakaus/impeccable/commit/a4984bb8ea60d1693cc68eb5832b3a5e38d308b3) | pbakaus |
| 2026-12-10 | [Merge pull request #2047 from pbakaus/cli/login-plan-taste-text](https://github.com/pbakaus/impeccable/commit/e8d32babe813f0f3e6ce20244fa6b839a2501661) | pbakaus |
| 2026-12-10 | [Merge pull request #2052 from pbakaus/cli/openai-plugin-local-hooks](https://github.com/pbakaus/impeccable/commit/05368e94e91441379e8e3cdaca5fbce4e23c183f) | pbakaus |
| 2026-12-10 | [Fix Windows POSIX command slashes and openai_plugin FakeProbe path ha…](https://github.com/pbakaus/impeccable/commit/06e2a02409ea62e01659c3308b56e52d36c5c8b0) | pbakaus |
| 2026-12-10 | [Keep cmd_launcher_forwards_engine_exit_code contract on helper exits](https://github.com/pbakaus/impeccable/commit/f1d49e4c7757b1b801c26618232f8bbec4c924bc) | pbakaus |
| 2026-12-10 | [Exclude adaptive native projects from web detector fallback in launchers](https://github.com/pbakaus/impeccable/commit/b85059ccc8f7c349e66d9c5206f2cbb2291e8ca8) | pbakaus |
| 2026-12-10 | [Address review findings and rig feedback on OpenAI plugin hook workflow](https://github.com/pbakaus/impeccable/commit/918af9e8f20bfb7980f534edd983042c5fd3b7c7) | pbakaus |
| 2026-12-10 | [Remove wired hooks.json before Web host assertion in context_cli test](https://github.com/pbakaus/impeccable/commit/09f3a893fe51e61c0d84d59388c2513a544dadac) | pbakaus |

[See all commits ↗](https://github.com/pbakaus/impeccable/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pbakaus/impeccable.git
```
