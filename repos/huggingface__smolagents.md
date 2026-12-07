# huggingface/smolagents

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/huggingface/smolagents)

> 🤗 smolagents: a barebones library for agents that think in code.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Hugging Face's small, code-first agent library: agents write and run Python instead of JSON tool calls. |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 30.7k |
| 🍴 **Forks** | 3.3k |
| 🐞 **Open issues + PRs** | [653](https://github.com/huggingface/smolagents/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-06 (yesterday) |
| 📅 **Created** | 2024-12-05 |
| 📦 **Latest release** | [v1.26.0](https://github.com/huggingface/smolagents/releases/tag/v1.26.0) — 2026-05-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 7.4 MB |
| 🌐 **Website** | https://huggingface.co/docs/smolagents |

## 📦 Recent releases

### [v1.26.0](https://github.com/huggingface/smolagents/releases/tag/v1.26.0)
<sub>2026-05-29 · 6mo ago</sub>

> **What's Changed**
> * Bump dev version: v1.26.0.dev0 by @albertvillanova in https://github.com/huggingface/smolagents/pull/2273
> * Add new possible error message to test of LiteLLM providers w/o key by @albertvillanova in https://github.com/huggingface/smolagents/pull/2275
> * Fix typo cleanups across docs, examples, and tests by @luojiyin1987 in https://github.com/huggingface/smolagents/pull/2208
> * fix: correct f-string escaping in ToolSerializer.dumps error message by @Ricardo-M-L in https://github.com/huggingface/smolagents/pull/2134
> * Revert fix: correct f-string escaping by @albertvillanova in https://github.com/huggingface/smolagents/pull/2291
> …

### [v1.25.0](https://github.com/huggingface/smolagents/releases/tag/v1.25.0)
<sub>2026-05-14 · 6mo ago</sub>

> **What's Changed**
> * Bump dev version: v1.25.0.dev0 by @albertvillanova in https://github.com/huggingface/smolagents/pull/1939
> * Fix import of TokenUsage by @albertvillanova in https://github.com/huggingface/smolagents/pull/1943
> * Add MLflow integration doc by @B-Step62 in https://github.com/huggingface/smolagents/pull/1884
> * Refactor agent/model deserialization: Replace importlib with registry pattern by @albertvillanova in https://github.com/huggingface/smolagents/pull/1944
> * Update _function_type_hints_utils.py: CohereForAI -> CohereLabs by @Michellehbn in https://github.com/huggingface/smolagents/pull/1946
> …

### [v1.24.0](https://github.com/huggingface/smolagents/releases/tag/v1.24.0)
<sub>2026-01-16 · 10mo ago</sub>

> **What's Changed**
> * Bump version to 1.24 by @aymeric-roucher in https://github.com/huggingface/smolagents/pull/1871
> * Fix: Add backward compatibility for deprecated HfApiModel by @MohammadKassas143 in https://github.com/huggingface/smolagents/pull/1863
> * Fix typo in secure_code_execution.md by @jonathanagustin in https://github.com/huggingface/smolagents/pull/1892
> * Update no-stop-sequence model list to support gpt-5.2* by @aymeric-roucher in https://github.com/huggingface/smolagents/pull/1895
> * Fix run_gaia.py token_counts when managed agent is called more than once by @suryabdev in https://github.com/huggingface/smolagents/pull/1878
> …

### [v1.23.0](https://github.com/huggingface/smolagents/releases/tag/v1.23.0)
<sub>2025-11-17 · 1y ago</sub>

> **Improvements ✨**
> * Update final answer checks to accept the agent instance by @Zoe14 in https://github.com/huggingface/smolagents/pull/1648
> * Dialog mode CLI by @aymeric-roucher in https://github.com/huggingface/smolagents/pull/1540
> * Add Blaxel support for remote code execution by @Joffref in https://github.com/huggingface/smolagents/pull/1791
> * Proposition: Add exponential backoff with jitter for retries by @suryabdev in https://github.com/huggingface/smolagents/pull/1829
> * Cut generation at stop sequence post generation by @aymeric-roucher in https://github.com/huggingface/smolagents/pull/1802
> …

### [v1.22.0](https://github.com/huggingface/smolagents/releases/tag/v1.22.0)
<sub>2025-09-25 · 1y ago</sub>

> **What's Changed**
> * Bump dev version: v1.22.0.dev0 by @albertvillanova in https://github.com/huggingface/smolagents/pull/1657
> * refactor(PythonExecutor): inherit from ABC and declare abstract methods by @HairlessVillager in https://github.com/huggingface/smolagents/pull/1654
> * Fix error for GPT-5 not supporting the `stop` parameter by @Xmader in https://github.com/huggingface/smolagents/pull/1662
> * Enable return_full_result directly in run method by @aymeric-roucher in https://github.com/huggingface/smolagents/pull/1658
> * Make RunResult json serializable by @aymeric-roucher in https://github.com/huggingface/smolagents/pull/1659
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Report streamed token usage once per request in API models (#3403)](https://github.com/huggingface/smolagents/commit/d70f95ee6f03f670b05db903504b5d4c31d388c2) | Vidit-lab |
| 2026-12-05 | [Tag container images with the short commit SHA](https://github.com/huggingface/smolagents/commit/c2398ddc6c9236b812e1299a82cdf86b8753cc4b) | julien-c |
| 2026-12-04 | [document the smolagent Docker command (#3396)](https://github.com/huggingface/smolagents/commit/628ee5c0cba8f778d2032a16a050d72d174b88ac) | julien-cto |
| 2026-12-04 | [Publish a multi-platform smolagents image to Hugging Face](https://github.com/huggingface/smolagents/commit/3fc32206be6056e8cc86a52894be1e4624b51f8a) | julien-c |
| 2026-12-04 | [preserve flatten_messages_as_text on model reload (#3392)](https://github.com/huggingface/smolagents/commit/15c63c27cecf98128fbcba8cf490cff9604592f4) | julien-cto |
| 2026-12-02 | [Preserve client_kwargs when explicit args are unset (#3369) (#3370)](https://github.com/huggingface/smolagents/commit/9c2cdc725b9c78e2d7778d5b513cb44a70b33154) | newcloud123 |
| 2026-11-30 | [fix(models): prevent deadlock and stale stream leakage in Transformer…](https://github.com/huggingface/smolagents/commit/81a339c3b29e5896023e14116a90b40139af1f71) | xiaoyuCR7 |
| 2026-11-26 | [Add NvidiaModel for NVIDIA NIM (#3323)](https://github.com/huggingface/smolagents/commit/474bb3314bb6b6e18d8a743f5f6582c06dd3b6e2) | richa-nvidia |
| 2026-11-25 | [remove redundant UTF-8 reload tests (#3301)](https://github.com/huggingface/smolagents/commit/505b76b28d5cab580d7a4e0eaf4e8f142819e6a9) | julien-cto |
| 2026-11-25 | [fix(save-load): decode saved agents and tools as UTF-8 on reload (#3211)](https://github.com/huggingface/smolagents/commit/a8e75ce57f258368d527d20d9d42656ae090c974) | lester076 |

[See all commits ↗](https://github.com/huggingface/smolagents/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/smolagents.git
```
