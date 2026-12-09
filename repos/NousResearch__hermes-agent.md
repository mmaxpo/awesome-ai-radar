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
| ⭐ **Stars** | 269.6k |
| 🍴 **Forks** | 61.5k |
| 🐞 **Open issues + PRs** | [54.9k](https://github.com/NousResearch/hermes-agent/issues) |
| 💻 **Languages** | Python 68% · TypeScript 28% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `ai-agent` `ai-agents` `llm` `anthropic` `chatgpt` `claude` `claude-code` `codex` `hermes` `hermes-agent` `nous-research` `openai` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2025-07-22 |
| 📦 **Latest release** | [v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1613.5 MB |
| 🌐 **Website** | https://hermesagent.com |

## 📦 Recent releases

### [canary.20261209T065445Z-v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261209T065445Z-v1.0.0) — Hermes Agent canary canary.20261209T065445Z-v1.0.0 _(pre-release)_
<sub>2026-12-09 · today</sub>

> **Hermes Agent v1.0.0+canary.20261209T065445Z (canary.20261209T065445Z-v1.0.0)**
> **Release Date:** December 09, 2026
> **Downloads**
> **Hermes Desktop**
> | OS | Architecture | Download |
> |---|---|---|
> …

### [v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0) — Hermes Agent v1.0.0 — The Olympus Release
<sub>2026-12-08 · yesterday</sub>

> > [!NOTE]
> > Published with waived test: `Full CI pipeline / Python tests / e2e` (test-harness reds, product path verified: core Gemini e2e expected the provider that moved to the google plugin (removed in #166103); one-off meta-ai catalog-refresh egress flake (#166114); Windows x64 in-app update succeeded and relaunched, harness then read an empty old install folder (#166115; arm64 leg passed), waived by @teknium1)
> > Published with waived test: `Windows signed-package acceptance (x64, https://hermes-assets.nousresearch.com/releases/tag/rc.3-... / packaged bundle (open-app-update)` (test-harness reds, product path verified: core Gemini e2e expected the provider that moved to the google plugin (removed in #166103); one-off meta-ai catalog-refresh egress flake (#166114); Windows x64 in-app update succeeded and relaunched, harness then read an empty old install folder (#166115; arm64 leg passed), waived by @teknium1)
> **Hermes Agent v1.0.0 — The Olympus Release**
> **Release Date:** December 8, 2026
> **Since v0.23.0:** ~22,110 commits · ~5,345 merged PRs (about half of them plugin-catalog entries) · ~18,380 files changed · ~1,562,000 insertions · ~442,000 deletions · **~3,340 issues closed** · ~2,300 contributors
> …

### [canary.20261204T064749Z-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6) — Hermes Agent canary canary.20261204T064749Z-v0.23.6 _(pre-release)_
<sub>2026-12-04 · 5d ago</sub>

> **Hermes Agent v0.23.6+canary.20261204T064749Z (canary.20261204T064749Z-v0.23.6)**
> **Release Date:** December 04, 2026
> **Downloads**
> **Hermes Desktop**
> | OS | Architecture | Download |
> |---|---|---|
> …

### [v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6) — Hermes Agent v0.23.6
<sub>2026-12-02 · 7d ago</sub>

> **Hermes Agent v0.23.6**
> **Release Date:** December 1, 2026
> > Patch release. This tag rolls up the ~586 PRs merged since v0.23.5 into a stable release for the GitHub release (CLI and installers), the Microsoft Store app, Docker and Hermes Cloud. Full curated notes for this window ship with v0.24.0.
> **What this patch changes for some setups:**
> - Feishu / Lark, QQ Bot, DingTalk and Weixin now run as plugins instead of in core. Existing homes that use them get the plugin installed automatically; Feishu is installed by default and stays idle until configured.
> - The ByteRover and RetainDB memory providers are removed.
> …

### [canary.20261201T024413Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261201T024413Z-v0.23.5) — Hermes Agent canary canary.20261201T024413Z-v0.23.5 _(pre-release)_
<sub>2026-12-01 · 8d ago</sub>

> **Hermes Agent v0.23.5+canary.20261201T024413Z (canary.20261201T024413Z-v0.23.5)**
> **Release Date:** December 01, 2026
> **Downloads**
> **Hermes Desktop**
> | OS | Architecture | Download |
> |---|---|---|
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [test(sessions): eager resume retries a contended read](https://github.com/NousResearch/hermes-agent/commit/ddf75b32c36fa77c495e6680f3e36b6ca80e2cc1) | yoniebans |
| 2026-12-09 | [fix(sessions): cold and eager resume retry the ancestor prefix read too](https://github.com/NousResearch/hermes-agent/commit/5bb70f39f46c6023b24af767326ebaa7ccff2534) | yoniebans |
| 2026-12-09 | [refactor(sessions): one copy of the child-history read](https://github.com/NousResearch/hermes-agent/commit/99e9ab917e16645c5a16b2c3069c835f991380fe) | yoniebans |
| 2026-12-09 | [fix(sessions): resume retries a contended read once](https://github.com/NousResearch/hermes-agent/commit/29ad49bf11ec3206054381ecd82bda5c3e31e6ef) | yoniebans |
| 2026-12-09 | [fix(sessions): retry transient storage contention during resume](https://github.com/NousResearch/hermes-agent/commit/c19450df40236aaed6d66052a484bad3f27f2001) | peterchangeme |
| 2026-12-09 | [fix(desktop): the packaged app shares one gateway registry state](https://github.com/NousResearch/hermes-agent/commit/234de53f3b6472455d893934be6fdf75a1ccb4bf) | teknium1 |
| 2026-12-09 | [fix(desktop): a removed or re-pointed connection evicts even if teard…](https://github.com/NousResearch/hermes-agent/commit/4f27aeb541e046791b70338492bac9e82a1cf31e) | teknium1 |
| 2026-12-09 | [fix(shared): send connection_id only to a backend that reads it](https://github.com/NousResearch/hermes-agent/commit/50929fb4ce272f4d2a70364e3bf34d86e57ef4a7) | teknium1 |
| 2026-12-09 | [fix(desktop): a secondary declares for the connection its requests carry](https://github.com/NousResearch/hermes-agent/commit/4e85ed4238122387db9365c1e904b2a544b66149) | teknium1 |
| 2026-12-09 | [fix(gateway): a declaration re-homes only withdrawn routes](https://github.com/NousResearch/hermes-agent/commit/8b5fcdf6907ec148a594e4edbcecb1ec6f7519ae) | teknium1 |

[See all commits ↗](https://github.com/NousResearch/hermes-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NousResearch/hermes-agent.git
```
