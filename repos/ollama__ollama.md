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
| ⭐ **Stars** | 189.6k |
| 🍴 **Forks** | 19.5k |
| 🐞 **Open issues + PRs** | [5.0k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 77% · C 16% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 97.7 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.22-rc0](https://github.com/ollama/ollama/releases/tag/v0.40.22-rc0) — v0.40.22 _(pre-release)_
<sub>2026-12-05 · 3d ago</sub>

> **What's Changed**
> * renderers: advertise only Qwen4's reasoning effort levels by @dhiltgen in https://github.com/ollama/ollama/pull/20178
> * inkling2: speed up Inkling 2 Mini on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/20127
> * mlxrunner: persist inactive conversation caches by @dhiltgen in https://github.com/ollama/ollama/pull/19745
> * llm: give EmbeddingGemma 2 images the reference 280-token budget by @jaingaurav in https://github.com/ollama/ollama/pull/20157
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.21...v0.40.22-rc0

### [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21)
<sub>2026-12-04 · 4d ago</sub>

> **Qwen4-35B-A3B**
> Alibaba's new Qwen4-35B-A3B is now available.
> <img width="5400" height="3600" alt="image" src="https://github.com/user-attachments/assets/fe42b0b2-1f65-43e9-ab1e-0030bd3a13d6" />
> **What's Changed**
> * build: add sm120 to cuda woa preset by @sarahwu185 in https://github.com/ollama/ollama/pull/20138
> * llama.cpp: version bump b12973 by @dhiltgen in https://github.com/ollama/ollama/pull/20145
> …

### [v0.40.20](https://github.com/ollama/ollama/releases/tag/v0.40.20)
<sub>2026-11-28 · 9d ago</sub>

> **Medgemma 2**
> Medgemma 2 is Google's most advanced open model for health AI, built for real-world clinical workflows.
> ```sh
> ollama run medgemma2
> ```
> **Molmo 3**
> …

### [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19)
<sub>2026-11-26 · 11d ago</sub>

> **What's Changed**
> * inkling2: faster short histories, draft proposals and conv snapshots by @dhiltgen in https://github.com/ollama/ollama/pull/19881
> * mlxrunner: compact Engram history buffers by @pdevine in https://github.com/ollama/ollama/pull/19913
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19917
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.18...v0.40.19-rc0

### [v0.40.18](https://github.com/ollama/ollama/releases/tag/v0.40.18)
<sub>2026-11-24 · 14d ago</sub>

> **What's Changed**
> * mlx: fuse Inkling residual mixing on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/19808
> * mlxrunner: share tensor helpers and model setup across architectures by @jaingaurav in https://github.com/ollama/ollama/pull/19805
> * llama.cpp: version bump b12651 + remove jetpack5 support by @pdevine in https://github.com/ollama/ollama/pull/19865
> * inkling2: faster Metal decode, prefill and draft rounds by @dhiltgen in https://github.com/ollama/ollama/pull/19843
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.17...v0.40.18-rc0

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [openai: keep assistant text in responses with tool calls (#20182)](https://github.com/ollama/ollama/commit/07bf76bd3dc4d6d28f7bbabeb1aa1391b42f0721) | milennalim |
| 2026-12-08 | [mlxrunner: batch drafting proposals and recurrent replay (#19769)](https://github.com/ollama/ollama/commit/0970e1e71cefe5c00e7befc9917d14e77260d16a) | dhiltgen |
| 2026-12-08 | [anthropic: keep every thinking block when converting assistant messag…](https://github.com/ollama/ollama/commit/ecec661f1576d001ff93ce5c9bf197ad1b364a94) | milennalim |
| 2026-12-08 | [openai: close the message item before reasoning in responses streams …](https://github.com/ollama/ollama/commit/a88ae0023cebbb47a4675f431498eb53a96c17cf) | milennalim |
| 2026-12-08 | [app: render chat sidebar history in batches (#20090)](https://github.com/ollama/ollama/commit/77049248b5faac1d2b930b34d406faed0105bc32) | ParthSareen |
| 2026-12-08 | [mlxrunner: keep retained arrays under MLX's Metal resource limit (#20…](https://github.com/ollama/ollama/commit/2b16fcdccb6125815f2caacc22ae6203ce2edb68) | jaingaurav |
| 2026-12-08 | [ci: restore docker cache import, unpin buildx, harden apt mirror (#20…](https://github.com/ollama/ollama/commit/82947479ef5257bc876f005a272fcaf5df7e9ac6) | dhiltgen |
| 2026-12-08 | [cli: set thinking levels according to the model (#20186)](https://github.com/ollama/ollama/commit/aa7ddbc9b1d478c2fa153f23d25027ef39482d8b) | pdevine |
| 2026-12-08 | [integration: default num_predict to 8k (#20260)](https://github.com/ollama/ollama/commit/8abbc20cb98252908cb03771d98608d543ca208f) | dhiltgen |
| 2026-12-07 | [mlxrunner/molmo3: end the turn when plain chat starts a point (#20147)](https://github.com/ollama/ollama/commit/8c13b107aebc39d16f03a60f3293922de8fab8c4) | jaingaurav |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
