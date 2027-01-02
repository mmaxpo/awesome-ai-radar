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
| 🐞 **Open issues + PRs** | [96](https://github.com/MervinPraison/PraisonAI/issues) |
| 💻 **Languages** | Python 76% · TypeScript 16% · Rust 6% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `aiagents` `framework` `ai-agent-framework` `ai-agents` `multi-agent` `multi-agent-system` `multi-agents` `ai-agent-sdk` `ai-agents-sdk` `openclaw` `air-gapped` `llm` `on-premise` `private-ai` `python` `regulated-industries` `self-hosted` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2024-03-19 |
| 📦 **Latest release** | [v4.15.0](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.15.0) — 2027-01-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 187.4 MB |
| 🌐 **Website** | https://praison.ai |

## 📦 Recent releases

### [v4.15.0](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.15.0) — PraisonAI v4.15.0
<sub>2027-01-02 · today</sub>

> Release v4.15.0

### [v4.14.0](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.14.0) — PraisonAI v4.14.0
<sub>2026-12-31 · yesterday</sub>

> Upgrade with `pip install -U praisonai`. Packages: praisonai 4.14.0, praisonaiagents 1.14.0, and 0.3.17 of the seven smaller packages.
> **Highlights**
> - Fast Python mode is now the default: the first streamed word comes sooner and uses less memory.
> - A2A and AG-UI: each conversation has its own history, AG-UI passes context and state, and A2A can follow a running task.
> - `max_budget` now counts every paid model reply.
> - Email bot: can check the sender with your mail server.
> …

### [v4.13.0](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.13.0) — PraisonAI v4.13.0
<sub>2026-12-30 · 2d ago</sub>

> Upgrade with `pip install -U praisonai`. Packages: praisonai 4.13.0, praisonaiagents 1.13.0, and 0.3.16 of the seven smaller packages.
> **Highlights**
> - `fallback_models` also step in when the main model is rate limited or gone.
> - A failed model call counts as failed in chats, schedules, background runs and the gateway. Chat users get a reply instead of silence.
> - `max_budget` stops before the next paid request.
> - Attach files with `praisonai run --file`.
> …

### [v4.12.0](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.12.0) — PraisonAI v4.12.0
<sub>2026-12-25 · 7d ago</sub>

> Release v4.12.0

### [v4.11.0](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.11.0) — PraisonAI v4.11.0
<sub>2026-12-25 · 7d ago</sub>

> Release v4.11.0

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [Release v4.15.0](https://github.com/MervinPraison/PraisonAI/commit/25fd064b4c92a9e0edf1826859a6ec63d349a51c) | praisonai-triage-agent[bot] |
| 2027-01-02 | [fix(bot): preserve all chunks when UnifiedDelivery chunk 0 fails duri…](https://github.com/MervinPraison/PraisonAI/commit/e997e20d2dfeafb321d1802b7c7ca2ca8b35f05e) | MervinPraison |
| 2027-01-02 | [fix(ts): return early in EntrySearch on non-positive limit or empty e…](https://github.com/MervinPraison/PraisonAI/commit/b1da4a61daba363c9f753c2fbfd9f0384790e199) | embrace897 |
| 2027-01-02 | [docs: auto-update feature parity trackers [skip ci]](https://github.com/MervinPraison/PraisonAI/commit/0f9b2ebaf0909af2707d4e3a1606e5ccd07820d6) | MervinPraison |
| 2027-01-02 | [fix(agents): report and retry failed knowledge sources (#9169) (#9180)](https://github.com/MervinPraison/PraisonAI/commit/56ee044fb4a0fae15d3f35490b59c1312f4788ba) | PHLIH |
| 2027-01-02 | [fix(tools): keep a tool's parameters when one type hint does not reso…](https://github.com/MervinPraison/PraisonAI/commit/1eb893c264ed4f8290e3363563d27db7b6548fe4) | pgqihere |
| 2027-01-02 | [fix(recipe): keep backend-stored runs when RunHistory.cleanup() runs …](https://github.com/MervinPraison/PraisonAI/commit/21547e013c6c47976e69ace836802cace8b29f9b) | kstanghere |
| 2027-01-02 | [fix(bot): harden DLQ redelivery safety for stored_parts, concurrent t…](https://github.com/MervinPraison/PraisonAI/commit/16b5d960794ee6602f2723a70308620db4ef6f19) | MervinPraison |
| 2027-01-02 | [docs: auto-update feature parity trackers [skip ci]](https://github.com/MervinPraison/PraisonAI/commit/1f0327553cf1b29b308bcf27eecbc6d722857810) | MervinPraison |
| 2027-01-02 | [fix(llm): harden provider registry switch_model, fallback, tool loop,…](https://github.com/MervinPraison/PraisonAI/commit/7b6d956f15b07c2c6f50dea01c3eff096f00f0c5) | MervinPraison |

[See all commits ↗](https://github.com/MervinPraison/PraisonAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/MervinPraison/PraisonAI.git
```
