# ollama/ollama

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/ollama/ollama)

> Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Run open models locally with one command |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 188.8k |
| 🍴 **Forks** | 19.3k |
| 🐞 **Open issues + PRs** | [4.9k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 75% · C 17% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 96.1 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.20-rc0](https://github.com/ollama/ollama/releases/tag/v0.40.20-rc0) — v0.40.20 _(pre-release)_
<sub>2026-11-28 · 3d ago</sub>

> **What's Changed**
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19953
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.19...v0.40.20-rc0

### [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19)
<sub>2026-11-26 · 5d ago</sub>

> **What's Changed**
> * inkling2: faster short histories, draft proposals and conv snapshots by @dhiltgen in https://github.com/ollama/ollama/pull/19881
> * mlxrunner: compact Engram history buffers by @pdevine in https://github.com/ollama/ollama/pull/19913
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19917
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.18...v0.40.19-rc0

### [v0.40.18](https://github.com/ollama/ollama/releases/tag/v0.40.18)
<sub>2026-11-24 · 7d ago</sub>

> **What's Changed**
> * mlx: fuse Inkling residual mixing on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/19808
> * mlxrunner: share tensor helpers and model setup across architectures by @jaingaurav in https://github.com/ollama/ollama/pull/19805
> * llama.cpp: version bump b12651 + remove jetpack5 support by @pdevine in https://github.com/ollama/ollama/pull/19865
> * inkling2: faster Metal decode, prefill and draft rounds by @dhiltgen in https://github.com/ollama/ollama/pull/19843
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.17...v0.40.18-rc0

### [v0.40.17](https://github.com/ollama/ollama/releases/tag/v0.40.17)
<sub>2026-11-10 · 21d ago</sub>

> **Inkling 2 Mini**
> [Inkling 2 Mini](https://ollama.com/library/inkling-2-mini) from Thinking Machines is a 26B parameter model with 5.4B active.
> Its looped layers give it more computation per token than its size suggests, and it still fits on a Mac at about 20GB. It handles text and images, tool calls, and thinking, and scores 79.2% on SWE-Bench Verified).
> ```
>   ollama run inkling-2-mini
> ```
> …

### [v0.40.16](https://github.com/ollama/ollama/releases/tag/v0.40.16)
<sub>2026-11-09 · 22d ago</sub>

> **Ripple Preview**
> [Ripple Preview](https://ollama.com/library/ripple-preview) from Ricursive Intelligence is a 65B dense model built for agentic coding.
> ```sh
> ollama run ripple-preview
> ```
> **What's Changed**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Merge pull request #20049 from ollama/gemma4-repair-unclosed-object-i…](https://github.com/ollama/ollama/commit/834f7f2ef15711f234c85408b821123d8e2c717e) | milennalim |
| 2026-12-01 | [launch: stabilize ChatGPT process timeout tests (#20073)](https://github.com/ollama/ollama/commit/ed4347b21f081d65ff680466408084c498d05216) | hoyyeva |
| 2026-12-01 | [mlxrunner: stabilize cache and decoder unit tests (#20053)](https://github.com/ollama/ollama/commit/2a52799af64afa8aed9b5f037046d10480c5eabb) | dhiltgen |
| 2026-12-01 | [mlx: speed up batched Inkling target verification on Metal (#20016)](https://github.com/ollama/ollama/commit/97e8bebfda77801b03675b916e1cd7fe0c11184e) | dhiltgen |
| 2026-12-01 | [mlxrunner: fake host memory in TestAdmissionReclaimsIdleHistory (#20052)](https://github.com/ollama/ollama/commit/07798c63ed74a0ec8bfec0d825b01df8350f9bdc) | jaingaurav |
| 2026-12-01 | [mlx: honor larger declared image budgets for Gemma 4 (#20054)](https://github.com/ollama/ollama/commit/11149476d2f02212b7603b31e9881945166f3dcf) | jaingaurav |
| 2026-12-01 | [model/parsers: cover quoted brackets in Gemma 4 regression](https://github.com/ollama/ollama/commit/c4a634c16781112a7a3b418669d9d8ecccf8f1cb) | milennalim |
| 2026-12-01 | [model/parsers: trim Gemma 4 repair comment and tests](https://github.com/ollama/ollama/commit/edf205031ae107986675aed71381395fa768990e) | milennalim |
| 2026-11-30 | [model/parsers: repair Gemma 4 tool calls missing a "}" in an array](https://github.com/ollama/ollama/commit/4e25f3b70ea608621c3e2ca88b8c02ebbbec785b) | Anne |
| 2026-11-29 | [mlxrunner: keep a chat's restore points unless memory is short (#20012)](https://github.com/ollama/ollama/commit/d0e848237e61ea0b4c2a66f825752103abb12b63) | jmorganca |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
