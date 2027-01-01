# MervinPraison/PraisonAI

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/MervinPraison/PraisonAI)

> Open-source Python framework for AI agent teams. Run them in Telegram, Discord, Slack or WhatsApp, on a schedule with spend caps, or fully offline on your own computer.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Low-code multi-agent framework |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 10.7k |
| 🍴 **Forks** | 1.8k |
| 🐞 **Open issues + PRs** | [95](https://github.com/MervinPraison/PraisonAI/issues) |
| 💻 **Languages** | Python 76% · TypeScript 16% · Rust 6% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `aiagents` `framework` `ai-agent-framework` `ai-agents` `multi-agent` `multi-agent-system` `multi-agents` `ai-agent-sdk` `ai-agents-sdk` `openclaw` `air-gapped` `llm` `on-premise` `private-ai` `python` `regulated-industries` `self-hosted` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2024-03-19 |
| 📦 **Latest release** | [v4.14.0](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.14.0) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 184.2 MB |
| 🌐 **Website** | https://praison.ai |

## 📦 Recent releases

### [v4.14.0](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.14.0) — PraisonAI v4.14.0
<sub>2026-12-31 · today</sub>

> Upgrade with `pip install -U praisonai`. Packages: praisonai 4.14.0, praisonaiagents 1.14.0, and 0.3.17 of the seven smaller packages.
> **Highlights**
> - Fast Python mode is now the default: the first streamed word comes sooner and uses less memory.
> - A2A and AG-UI: each conversation has its own history, AG-UI passes context and state, and A2A can follow a running task.
> - `max_budget` now counts every paid model reply.
> - Email bot: can check the sender with your mail server.
> …

### [v4.13.0](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.13.0) — PraisonAI v4.13.0
<sub>2026-12-30 · yesterday</sub>

> Upgrade with `pip install -U praisonai`. Packages: praisonai 4.13.0, praisonaiagents 1.13.0, and 0.3.16 of the seven smaller packages.
> **Highlights**
> - `fallback_models` also step in when the main model is rate limited or gone.
> - A failed model call counts as failed in chats, schedules, background runs and the gateway. Chat users get a reply instead of silence.
> - `max_budget` stops before the next paid request.
> - Attach files with `praisonai run --file`.
> …

### [v4.12.0](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.12.0) — PraisonAI v4.12.0
<sub>2026-12-25 · 6d ago</sub>

> Release v4.12.0

### [v4.11.0](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.11.0) — PraisonAI v4.11.0
<sub>2026-12-25 · 7d ago</sub>

> Release v4.11.0

### [v4.10.0](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.10.0) — PraisonAI v4.10.0
<sub>2026-12-25 · 7d ago</sub>

> Release v4.10.0
> Upgrade with `pip install -U praisonai`. Packages: praisonai 4.10.0, praisonaiagents 1.10.0, and 0.3.13 of the seven smaller packages.
> **Highlights**
> - A finished tool is not run again when the model fails.
> - Cut-off replies and failed runs are reported as failures.
> - One time limit covers the whole turn.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [docs: auto-update feature parity trackers [skip ci]](https://github.com/MervinPraison/PraisonAI/commit/830c69fd6cedc3ca02716b5808d0a349bda090a2) | MervinPraison |
| 2027-01-01 | [fix(llm): stream OpenAI Responses API events and hide LiteLLM text to…](https://github.com/MervinPraison/PraisonAI/commit/146322b74a4cd111953c76a94c2679f7d1fb1d5f) | MervinPraison |
| 2027-01-01 | [fix(agents,llm,sandbox): Tier 1 LLM provider registry (TRI-99), auton…](https://github.com/MervinPraison/PraisonAI/commit/176ada0693caca9702689680399b8da58d92af5c) | MervinPraison |
| 2027-01-01 | [docs: auto-update api.md [skip ci]](https://github.com/MervinPraison/PraisonAI/commit/9f73b043bdd45ed293f5838bf7a809566b7b8f8b) | MervinPraison |
| 2027-01-01 | [fix(ts): AgentOS subclass private fields, ComputerUse options, planni…](https://github.com/MervinPraison/PraisonAI/commit/bff317ca0bbed4d749554e40a337b27e33aefb21) | MervinPraison |
| 2027-01-01 | [refactor(release): use shared _release_lib.py CLI in pypi-release.yml…](https://github.com/MervinPraison/PraisonAI/commit/2ff486456524af59f1089b53c0d1f84301ddc3ac) | MervinPraison |
| 2027-01-01 | [fix(wrapper): resolve #9100 defaults/inheritance/scheduler DRY, recip…](https://github.com/MervinPraison/PraisonAI/commit/658be760046513ebd73da622536d78d451900c27) | MervinPraison |
| 2027-01-01 | [fix(code): respect --no-save for session usage and persist CLI backen…](https://github.com/MervinPraison/PraisonAI/commit/4889ced7280cb33afb0e1a3658999c08a48cb9b9) | MervinPraison |
| 2027-01-01 | [refactor(ts): deduplicate CLI errors, MCP wrappers, embeddings, and u…](https://github.com/MervinPraison/PraisonAI/commit/644c8d3238da4aafc5a938a2a6848a293472e363) | MervinPraison |
| 2027-01-01 | [fix(bot): avoid replaying split replies on partial failure and harden…](https://github.com/MervinPraison/PraisonAI/commit/e3c7e99be0c72dc41080172b4822f49d11601fec) | MervinPraison |

[See all commits ↗](https://github.com/MervinPraison/PraisonAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/MervinPraison/PraisonAI.git
```
