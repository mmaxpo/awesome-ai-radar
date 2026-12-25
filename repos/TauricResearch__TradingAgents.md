# TauricResearch/TradingAgents

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/TauricResearch/TradingAgents)

> TradingAgents: Towards Agentic Finance Research

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Multi-agent LLM trading framework (analyst, risk, trader roles) |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 127.3k |
| 🍴 **Forks** | 24.3k |
| 🐞 **Open issues + PRs** | [186](https://github.com/TauricResearch/TradingAgents/issues) |
| 💻 **Languages** | TypeScript 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `finance` `llm` `multiagent` `trading` `investment` |
| 🕒 **Last activity** | 2026-12-23 (yesterday) |
| 📅 **Created** | 2024-12-28 |
| 📦 **Latest release** | [v1.0.4](https://github.com/TauricResearch/TradingAgents/releases/tag/v1.0.4) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 11.5 MB |
| 🌐 **Website** | https://tauric.ai |

## 📦 Recent releases

### [v1.0.4](https://github.com/TauricResearch/TradingAgents/releases/tag/v1.0.4)
<sub>2026-12-23 · yesterday</sub>

> **New**
> - Updates: **Update automatically**, in the update prompt, installs new releases in the background.
> **Fixed**
> - Updates: Ctrl+C stops an update that is downloading.
> - Ratings: every instrument rated in one question is saved, not only the last.
> - Plan mode: the step list also works when no agents are available, as without a Tauric key.
> …

### [v1.0.3](https://github.com/TauricResearch/TradingAgents/releases/tag/v1.0.3)
<sub>2026-12-13 · 11d ago</sub>

> **Updated**
> - **Tauric API 2.x support.** Users of TradingAgents 1.0.2 or earlier should upgrade to restore compatibility with Tauric.
> - **Price history.** Retrieves all pages within the requested time range.
> **Fixed**
> - Handles unrecognized values in extensible Tauric API fields.
> - Distinguishes data that has not yet been published from missing data.
> …

### [v1.0.2](https://github.com/TauricResearch/TradingAgents/releases/tag/v1.0.2)
<sub>2026-12-04 · 20d ago</sub>

> **Fixed**
> - Limits: a question that reaches its time, step or token limit ends with an answer written from the research so far, saying what is missing.
> - Agents: a specialist's report reaches the lead agent whole; a long text cut to fit says where to read the rest.
> - Models: a reply cut off mid-stream by an OpenAI-compatible server is retried.
> - News: the news list marks a time that is an article's listing time, not its publication time.
> - Export: an answer's open code block is closed with the fence that opened it.
> …

### [v1.0.1](https://github.com/TauricResearch/TradingAgents/releases/tag/v1.0.1)
<sub>2026-11-25 · 1mo ago</sub>

> **Fixed**
> - Plan mode: the PDF report shows the question you asked, with what you added while planning, instead of "Carry out the plan".
> - Reports: the report starts with the answer; progress notes written along the way are left out.
> - Price history: a one-year window that spans February 29 is no longer refused.
> - Correlation: returns over only three shared dates are refused instead of reported as a perfect +1 or -1; four dates are the minimum.
> - API keys: saving a key confirms it by the provider's name ("Stored the Tauric API key").
> …

### [v1.0.0](https://github.com/TauricResearch/TradingAgents/releases/tag/v1.0.0)
<sub>2026-11-24 · 1mo ago</sub>

> - TradingAgents: Towards Agentic Finance Research.
> **Research**
> - Agents: Equity Research, Macro Strategy, Quant Research and Risk Analysis research in parallel and report back.
> - Skills: sixteen built-in research methods, from an earnings review to a DCF valuation.
> - Your own agents and skills, as Markdown files.
> - Plan mode: review and revise a research plan before it runs.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [Merge pull request #1817 from TauricResearch/release/1.0.4](https://github.com/TauricResearch/TradingAgents/commit/d25ed9596a620534371509bad36966af32d732e0) | Yijia-Xiao |
| 2026-12-23 | [release: TradingAgents 1.0.4](https://github.com/TauricResearch/TradingAgents/commit/5b74024eef5e9377922e3d9159337d46e83bd37f) | Yijia-Xiao |
| 2026-12-23 | [docs(readme): remove the note on placing trades](https://github.com/TauricResearch/TradingAgents/commit/1c4617b566db2a902e7fe4b4dcda48722e197a7a) | Yijia-Xiao |
| 2026-12-23 | [feat(data): support Tauric API 3.0.0](https://github.com/TauricResearch/TradingAgents/commit/16ebc655c5e948e17168a093c154208f4d67f908) | Yijia-Xiao |
| 2026-12-23 | [feat(cli): add automatic updates](https://github.com/TauricResearch/TradingAgents/commit/d739a34a81ba7e7df5091a4486121e9c1df1438d) | Yijia-Xiao |
| 2026-12-23 | [build(deps): update dependencies](https://github.com/TauricResearch/TradingAgents/commit/17e6c7bae795a09d853e0f4fba5554e27d448984) | Yijia-Xiao |
| 2026-12-23 | [perf(yahoo): reuse one date format per exchange time zone](https://github.com/TauricResearch/TradingAgents/commit/fca0bb9e1c885820978242a23da373eefaed6950) | Yijia-Xiao |
| 2026-12-23 | [fix(citations): show a citation without a matching result as [?]](https://github.com/TauricResearch/TradingAgents/commit/c2536a4478e971e4c44930843b468a1cbacfa174) | Yijia-Xiao |
| 2026-12-23 | [fix(analysis): correct optimizer weights, flat-series correlation and…](https://github.com/TauricResearch/TradingAgents/commit/b5b53720859d2801a7a6201c5074df917b307c88) | Yijia-Xiao |
| 2026-12-23 | [fix(engine): save every rating in a question and offer plans without …](https://github.com/TauricResearch/TradingAgents/commit/3a11a041ce17eb5cde5b0128e04dd3d0b28ce566) | Yijia-Xiao |

[See all commits ↗](https://github.com/TauricResearch/TradingAgents/commits)

## ⬇️ Get it

```bash
git clone https://github.com/TauricResearch/TradingAgents.git
```
