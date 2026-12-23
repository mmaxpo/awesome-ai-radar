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
| ⭐ **Stars** | 31.0k |
| 🍴 **Forks** | 3.4k |
| 🐞 **Open issues + PRs** | [649](https://github.com/huggingface/smolagents/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2024-12-05 |
| 📦 **Latest release** | [v1.26.1](https://github.com/huggingface/smolagents/releases/tag/v1.26.1) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 7.4 MB |
| 🌐 **Website** | https://huggingface.co/docs/smolagents |

## 📦 Recent releases

### [v1.26.1](https://github.com/huggingface/smolagents/releases/tag/v1.26.1)
<sub>2026-12-16 · 6d ago</sub>

> **Bug Fixes 🐛**
> * Load tokenizer and processor from the same revision as the model by @albertvillanova in https://github.com/huggingface/smolagents/commit/c20e3af1
> * Only upload files for file-type parameters in `Tool.from_space` by @albertvillanova in https://github.com/huggingface/smolagents/commit/b2c360b7
> * Pass the token argument that the installed gradio_client accepts in `Tool.from_space` by @albertvillanova and @uuzzrm in https://github.com/huggingface/smolagents/pull/3487
> **Full Changelog**: https://github.com/huggingface/smolagents/compare/v1.26.0...v1.26.1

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
<sub>2026-05-14 · 7mo ago</sub>

> **What's Changed**
> * Bump dev version: v1.25.0.dev0 by @albertvillanova in https://github.com/huggingface/smolagents/pull/1939
> * Fix import of TokenUsage by @albertvillanova in https://github.com/huggingface/smolagents/pull/1943
> * Add MLflow integration doc by @B-Step62 in https://github.com/huggingface/smolagents/pull/1884
> * Refactor agent/model deserialization: Replace importlib with registry pattern by @albertvillanova in https://github.com/huggingface/smolagents/pull/1944
> * Update _function_type_hints_utils.py: CohereForAI -> CohereLabs by @Michellehbn in https://github.com/huggingface/smolagents/pull/1946
> …

### [v1.24.0](https://github.com/huggingface/smolagents/releases/tag/v1.24.0)
<sub>2026-01-16 · 11mo ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [fix(remote-executors): quote each pip requirement as one shell argume…](https://github.com/huggingface/smolagents/commit/536e43b8d73c1f2b40ac70df0458df3eefd2152b) | gravion-ux |
| 2026-12-21 | [fix truncation with non-positive length (#3574)](https://github.com/huggingface/smolagents/commit/91a27040ea0402dc15b59d8e48cfbf5bd23b3fbc) | julien-cto |
| 2026-12-21 | [Fix off-by-one MAX_WHILE_ITERATIONS check in evaluate_while (#3495)](https://github.com/huggingface/smolagents/commit/54c4cfba62e6b448f9f68eeea477ddf66eef9e72) | btech10512 |
| 2026-12-20 | [Apply pull request policy check to all authors without write access (…](https://github.com/huggingface/smolagents/commit/50b4bec3b1aaf3bb01a2f524ee5a2d98b85e803b) | albertvillanova |
| 2026-12-19 | [fix: execute parallel tool calls that share an id instead of dropping…](https://github.com/huggingface/smolagents/commit/d355a138eab746ac4604670146e8c90f251ce6ab) | lester076 |
| 2026-12-17 | [remove DeepWiki badge (#3500)](https://github.com/huggingface/smolagents/commit/cc3bff97d2454bfaa40dd0f3fc1a9c47aac890e7) | julien-cto |
| 2026-12-17 | [fix(local_python_executor): bind lambda arguments like CPython (#3193)](https://github.com/huggingface/smolagents/commit/e290c0ab85920d6e093fb02d1aa1c3316cda138d) | HhH666-ux |
| 2026-12-16 | [Pass the token argument that the installed gradio_client accepts in T…](https://github.com/huggingface/smolagents/commit/7393bed0cc26469a4308cc85a3f2fd234ac4abe3) | albertvillanova |
| 2026-12-16 | [Merge commit from fork](https://github.com/huggingface/smolagents/commit/27cc74d17dce15a718002ab1d8da8b7a7e45bd14) | albertvillanova |
| 2026-12-16 | [Merge commit from fork](https://github.com/huggingface/smolagents/commit/2c7479d41973619de4b8b315374a8f9d77401b17) | albertvillanova |

[See all commits ↗](https://github.com/huggingface/smolagents/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/smolagents.git
```
