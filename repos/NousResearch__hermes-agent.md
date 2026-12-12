# NousResearch/hermes-agent

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/NousResearch/hermes-agent)

> The agent that grows with you

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | TCOS |
| **Why it's worth a look** | Self-improving agent that grows with you — huge community |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 271.1k |
| 🍴 **Forks** | 62.2k |
| 🐞 **Open issues + PRs** | [55.5k](https://github.com/NousResearch/hermes-agent/issues) |
| 💻 **Languages** | Python 68% · TypeScript 28% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `ai-agent` `ai-agents` `llm` `anthropic` `chatgpt` `claude` `claude-code` `codex` `hermes` `hermes-agent` `nous-research` `openai` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2025-07-22 |
| 📦 **Latest release** | [v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1696.8 MB |
| 🌐 **Website** | https://hermesagent.com |

## 📦 Recent releases

### [v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3) — Hermes Agent v1.0.3
<sub>2026-12-12 · today</sub>

> **Hermes Agent v1.0.3**
> **Release Date:** December 12, 2026
> > Patch release. This tag rolls up the ~372 PRs merged since v1.0.2 into a stable release for every channel: the desktop apps (macOS .dmg/.zip, Windows installers, Linux AppImages), the Microsoft Store app, the CLI, Docker and Hermes Cloud. Full curated notes for this window ship with v1.1.0.
> **Windows app on v1.0.0–v1.0.2: updating to this release**
> > **Windows Store-style app (App Installer / Store) on v1.0.0–v1.0.2: updating to this release.** The in-app update fails while the background gateway is running (error 0x80073D02; #167580). To update: click **Update now**; when it fails, leave the **"Update Hermes Agent?"** window open, end the Hermes gateway (`python.exe`) in Task Manager, then click **Update**. From this release on, in-app updates drain the gateway themselves (#168133).
> **About this release**
> …

### [canary.20261212T065149Z-v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261212T065149Z-v1.0.2) — Hermes Agent canary canary.20261212T065149Z-v1.0.2 _(pre-release)_
<sub>2026-12-12 · today</sub>

> **Hermes Agent v1.0.2+canary.20261212T065149Z (canary.20261212T065149Z-v1.0.2)**
> **Release Date:** December 12, 2026
> **Downloads**
> **Hermes Desktop**
> | OS | Architecture | Download |
> |---|---|---|
> …

### [v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.2) — Hermes Agent v1.0.2
<sub>2026-12-11 · yesterday</sub>

> **Hermes Agent v1.0.2**
> **Release Date:** December 10, 2026
> > Patch release. v1.0.2 ships the desktop builds v1.0.1 left out: the macOS app (.dmg / .zip), the Windows installers (x64, arm64 and the universal bundle), the Linux AppImages (x64 and arm64), plus the Microsoft Store app, Docker and the CLI. It carries everything in v1.0.1 and the fixes merged since. Full curated notes for this window ship with v1.1.0.
> **What's new since v1.0.1**
> - **Desktop builds for every platform.** The macOS, Windows standalone and Linux desktop apps now ship at the same version as the CLI, Store and Docker. Desktop apps installed from the .dmg or .exe update themselves to v1.0.2.
> - **Desktop:** switching chats no longer flickers, unmounts the composer or jumps the scroll ([#166336](https://github.com/NousResearch/hermes-agent/pull/166336)); live dictation shows its transcript above the waveform ([#166355](https://github.com/NousResearch/hermes-agent/pull/166355)); the Portal Simple controls are reachable again ([#165125](https://github.com/NousResearch/hermes-agent/pull/165125)); a signed-out Webapp tab no longer shows the message box under its sign-in screen ([#167826](https://github.com/NousResearch/hermes-agent/pull/167826)).
> …

### [canary.20261211T065518Z-v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261211T065518Z-v1.0.1) — Hermes Agent canary canary.20261211T065518Z-v1.0.1 _(pre-release)_
<sub>2026-12-11 · yesterday</sub>

> **Hermes Agent v1.0.1+canary.20261211T065518Z (canary.20261211T065518Z-v1.0.1)**
> **Release Date:** December 11, 2026
> **Downloads**
> **Hermes Desktop**
> | OS | Architecture | Download |
> |---|---|---|
> …

### [v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1) — Hermes Agent v1.0.1
<sub>2026-12-11 · yesterday</sub>

> **Hermes Agent v1.0.1**
> **Release Date:** December 10, 2026
> > Patch release. This tag rolls up the ~311 PRs merged since v1.0.0 into a stable release for the GitHub release (CLI and installers), the Microsoft Store app, Docker and Hermes Cloud. Full curated notes for this window ship with v1.1.0.
> **About this release**
> Measured at commit `1432f26bd6`, the window since v1.0.0 contains **1,481 non-merge commits** across **3,044 changed files** (+143,078 / −41,776), **311 merged PRs** and **179 closed issues**.
> Also in the window, undocumented here on purpose: plain MCP installs with unified status, disable and remove across Desktop, the TUI and the classic CLI; a Stable / Canary / Main update-channel picker for the Webapp and remote hosts; in-place migration of Desktop source installs to Stable bundles; capability consent review in the plugin installer; a unified Settings › Models page with an agent picker; ChatGPT on the Connections page; slim and rows looks for the redesigned chat sidebar plus a Sidebar view picker in Appearance; a truthful wait-status indicator in Desktop chats; claiming a pre-booted hosted instance without a restart; `gateway.api_port` to pin the private listener's port; faster session listing and resume reads in the TUI gateway; llama.cpp engines installed on demand instead of shipped in desktop bundles; a docs site rebuilt on Fumadocs and Next.js; and a dompurify security bump in the docs app (GHSA-hrxw-jjj6-2g2j).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [fix(voice): a short change said with a status question still reaches …](https://github.com/NousResearch/hermes-agent/commit/bbcbd50992a7b14be9588c797fa9ce390ad12c71) | teknium1 |
| 2026-12-12 | [fix(voice): a status question said right after a mid-task change stay…](https://github.com/NousResearch/hermes-agent/commit/0268fe08f5e2d08e433468d932c2b41ec88b6d4e) | teknium1 |
| 2026-12-12 | [refactor(config): add per-home ConfigStore layered read API behind ex…](https://github.com/NousResearch/hermes-agent/commit/f70e24f07cb523428d616533d327baca3938eec8) | kshitijk4poor |
| 2026-12-12 | [fix(gateway): type GatewayStartupMixin.session_store as concrete Sess…](https://github.com/NousResearch/hermes-agent/commit/405e2a59d9d7803d1330260029ddc7b1a415e38f) | kshitijk4poor |
| 2026-12-12 | [fix(gateway): narrow optional session_store in _ledger_crash_left_rep…](https://github.com/NousResearch/hermes-agent/commit/cbeb09a78868c7217677823de62b784e693c71a6) | kshitijk4poor |
| 2026-12-12 | [refactor(gateway): use concrete SessionStore and SessionEntry types i…](https://github.com/NousResearch/hermes-agent/commit/40b08d00a2b227235156e12fa5f6144174da80ef) | kshitijk4poor |
| 2026-12-12 | [test(gateway): split Wave 2C lock-off-I/O tests into test_session_sto…](https://github.com/NousResearch/hermes-agent/commit/2bb3ceab82a31a8e6607625343a6d4ad64b26f9f) | kshitijk4poor |
| 2026-12-12 | [refactor(gateway): reuse SessionStore.peek_session_id in release_supe…](https://github.com/NousResearch/hermes-agent/commit/2e9603d6b2f5a542d86bb4fe466ed945f26d4a4c) | kshitijk4poor |
| 2026-12-12 | [fix(gateway): reconcile a fallback-only load right after a whole-inde…](https://github.com/NousResearch/hermes-agent/commit/1b7e940de4e44c66a4913b4a16b94dad4bf8ac76) | kshitijk4poor |
| 2026-12-12 | [fix(gateway): move the last SessionStore._lock storage I/O off the lock](https://github.com/NousResearch/hermes-agent/commit/0345795fe1c8a21abeb6498fc1db437d8d109db3) | kshitijk4poor |

[See all commits ↗](https://github.com/NousResearch/hermes-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NousResearch/hermes-agent.git
```
