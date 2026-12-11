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
| ⭐ **Stars** | 125.4k |
| 🍴 **Forks** | 7.6k |
| 🐞 **Open issues + PRs** | [119](https://github.com/pbakaus/impeccable/issues) |
| 💻 **Languages** | Rust 71% · JavaScript 27% · TypeScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai` `anti-slop` `design` `slop` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2025-11-16 |
| 📦 **Latest release** | [engine-v0.1.43](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.43) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 958.1 MB |
| 🌐 **Website** | https://impeccable.style |

## 📦 Recent releases

### [engine-v0.1.43](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.43) — impeccable engine engine-v0.1.43
<sub>2026-12-11 · today</sub>

> Prebuilt impeccable engine binaries (engine-v0.1.43). The launcher, the npm shim and impeccable install download these on first run. Docs: https://impeccable.style

### [ext-v1.5.1](https://github.com/pbakaus/impeccable/releases/tag/ext-v1.5.1) — Extension 1.5.1
<sub>2026-12-10 · today</sub>

> - **Fixes and steadier checks.** A maintenance release with bug fixes and more reliable checks. No new permissions.

### [cli-v4.13.8](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.8) — CLI 4.13.8 (beta)
<sub>2026-12-10 · yesterday</sub>

> - **Engine 0.1.42.** Updated runtime binary and platform packages across macOS, Linux, and Windows.
> - **Codex user-scope hook trust.** Global `install` and `update` trust Impeccable's user-scope hooks in `~/.codex/hooks.json` while leaving repository hooks untouched.
> - **OpenAI plugin local-hook opt-in.** Added opt-in local Codex hook setup and clean web-host fallback for the OpenAI plugin package.

### [skill-v4.13.8](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.8) — Skill 4.13.8 (beta)
<sub>2026-12-10 · yesterday</sub>

> - **Pinned to engine 0.1.42.** Skill launchers and generated provider copies update to the latest engine release and checksum manifest.
> - **OpenAI plugin local-vs-web hook opt-in.** Updated OpenAI plugin packaging so local Codex users can opt into Impeccable design hooks while web hosts stay clean without local hooks.
> - **Codex user-scope hook trust.** Installing or updating the global Codex skill trusts Impeccable's user-scope hooks automatically instead of triggering Codex's hook review prompt.

### [loop-v0.2.8](https://github.com/pbakaus/impeccable/releases/tag/loop-v0.2.8) — Impeccable Loop 0.2.8
<sub>2026-12-10 · yesterday</sub>

> **What's new in Impeccable Loop 0.2.8**
> - **Reliable agent wakes and stability:** Fixed a crash and multi-second UI freezes when waking agents, hardened subprocess pipes against `SIGPIPE`, and added automatic once-only recovery if Loop ever exits unexpectedly.
> - **Claude, Codex, and T3 Code wakes:** Wakes reach Claude desktop, Codex app, and T3 Code sessions reliably without posting internal pairing lines into your chat threads.
> - **Shelf and card polish:** Fixed collapsed pick-card thumbnails, single-step code task previews, stuck hover agent faces after closing cards, mixed light/dark shelf chrome, sliding chat drawer parity, and the in-rail Sent outbox.
> - **Setup honesty:** Hid the Copilot Connect button until CLI support ships.
> **SHA-256 (`impeccable-loop-0.2.8.zip`):** `f6dfa44bf5ee9dae29364cb301f52edc90518b344c3fa846eef7367dce21836d`

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [Merge pull request #2058 from pbakaus/fix/openai-plugin-screenshots](https://github.com/pbakaus/impeccable/commit/bc91dceb9443dfa14e8c2f4b1e50cfeb30a8d382) | pbakaus |
| 2026-12-11 | [Merge pull request #2062 from pbakaus/cli/mcp-config-empty-jsonc](https://github.com/pbakaus/impeccable/commit/ff6f4c366cf8a41304389e3548fb685c310e7578) | pbakaus |
| 2026-12-11 | [Refuse stripping comments from hooks.json during undo](https://github.com/pbakaus/impeccable/commit/ef7de66036986e471eb8caadd05bfd7fb00c9625) | pbakaus |
| 2026-12-11 | [Preserve JSONC comments in place, end // comments on CR, and avoid cl…](https://github.com/pbakaus/impeccable/commit/02874ed2065995f42860319222fcb96c1dc2c053) | pbakaus |
| 2026-12-11 | [Handle empty, JSONC, and invalid agent MCP config files cleanly](https://github.com/pbakaus/impeccable/commit/c18064a1ba733c8c808939f7e5a0bac64201d84a) | pbakaus |
| 2026-12-10 | [Release extension 1.5.1: bump manifest and add What's new listing cop…](https://github.com/pbakaus/impeccable/commit/31e4a1377910aad082ea04a4a638c79195bba67a) | abdulwahabone |
| 2026-12-10 | [Fix: omit interface.screenshots from OpenAI plugin manifest](https://github.com/pbakaus/impeccable/commit/ba81e065cf4f25f9be1d6171db99e81d6a53c956) | pbakaus |
| 2026-12-10 | [Merge pull request #2056 from pbakaus/release/skill-4.13.8-beta](https://github.com/pbakaus/impeccable/commit/fa4e80ba3158561eeb2d4db35b64c89c6f0885f1) | pbakaus |
| 2026-12-10 | [Promote 4.13.8: drop the beta publishConfig](https://github.com/pbakaus/impeccable/commit/2923aa91c47ffdfcaa31f8266ec5022da8806c17) | pbakaus |
| 2026-12-10 | [Extension: journeys in your own tab read the page in view](https://github.com/pbakaus/impeccable/commit/bd7958fb298fbef62e3810e09b40800268edbfde) | abdulwahabone |

[See all commits ↗](https://github.com/pbakaus/impeccable/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pbakaus/impeccable.git
```
