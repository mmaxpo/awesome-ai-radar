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
| ⭐ **Stars** | 190.5k |
| 🍴 **Forks** | 19.7k |
| 🐞 **Open issues + PRs** | [5.2k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 78% · C 15% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 101.4 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23)
<sub>2026-12-14 · 2d ago</sub>

> **Nemotron 3.5 Decision 8B**
> NVIDIA's [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and scores for the questions you supply. It is a 7.2 GB download.
> ```
> ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"
> ```
> **Clef 2**
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 11d ago</sub>

> **Conversation paging**
> Ollama's MLX runtime now pages inactive conversations to disk and restores them when you come back. Returning to a long chat after the model was unloaded, another model was used, or Ollama restarted, picks up from the last saved checkpoint instead of reprocessing the prompt.
> Paging is automatic and bounded: unused conversations expire after 24 hours and can use up to 10% of the filesystem, while Ollama keeps at least 5% of the disk free. To change the size, expiration, or location, or to turn paging off, see the [FAQ](https://docs.ollama.com/faq#how-do-i-control-the-mlx-conversation-cache).
> **DeepSeek V4.1 Flash**
> DeepSeek's [deepseek-v4.1-flash](https://ollama.com/library/deepseek-v4.1-flash) is now supported locally in Ollama on Apple hardware. It is a multimodal mixture-of-experts model with a one-million-token context window, and requires at least 300 GB of VRAM.  (512G Mac Studio recommended)
> ```sh
> …

### [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21)
<sub>2026-12-04 · 13d ago</sub>

> **Qwen4-35B-A3B**
> Alibaba's new Qwen4-35B-A3B is now available.
> <img width="5400" height="3600" alt="image" src="https://github.com/user-attachments/assets/fe42b0b2-1f65-43e9-ab1e-0030bd3a13d6" />
> **What's Changed**
> * build: add sm120 to cuda woa preset by @sarahwu185 in https://github.com/ollama/ollama/pull/20138
> * llama.cpp: version bump b12973 by @dhiltgen in https://github.com/ollama/ollama/pull/20145
> …

### [v0.40.20](https://github.com/ollama/ollama/releases/tag/v0.40.20)
<sub>2026-11-28 · 18d ago</sub>

> **Medgemma 2**
> Medgemma 2 is Google's most advanced open model for health AI, built for real-world clinical workflows.
> ```sh
> ollama run medgemma2
> ```
> **Molmo 3**
> …

### [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19)
<sub>2026-11-26 · 20d ago</sub>

> **What's Changed**
> * inkling2: faster short histories, draft proposals and conv snapshots by @dhiltgen in https://github.com/ollama/ollama/pull/19881
> * mlxrunner: compact Engram history buffers by @pdevine in https://github.com/ollama/ollama/pull/19913
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19917
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.18...v0.40.19-rc0

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [mlxrunner: evaluate persistent cache state during pipelined decoding …](https://github.com/ollama/ollama/commit/24ed293117bcd7f38404b8ad4d9db3fdc35febe2) | jayd609 |
| 2026-12-17 | [model/parsers: return unparsed qwen tool calls as content without too…](https://github.com/ollama/ollama/commit/9b5190cc414ee348de2a31ce64d61138355edd1a) | jaingaurav |
| 2026-12-16 | [discover: include macOS swap-outs in memory pressure (#19897)](https://github.com/ollama/ollama/commit/a9acb995efd808a36354da2dfe669f238b2c85d2) | Lanqiao-Luca |
| 2026-12-16 | [openai: resolve tool names from preceding calls (#20587)](https://github.com/ollama/ollama/commit/2709ddf20c316f10083c994bc481977817bcc7bf) | milennalim |
| 2026-12-16 | [openai: preserve numeric constraints in Responses tool schemas (#20564)](https://github.com/ollama/ollama/commit/cb7fcdb87b39ef7b402ce316e8709d6d5fb4073b) | Sampsonyu |
| 2026-12-16 | [Pi: use the Ollama plugin (#19798)](https://github.com/ollama/ollama/commit/092ea881ad801458be21de24f9f97d7761809a7c) | hoyyeva |
| 2026-12-16 | [mlxrunner: bypass the file cache for near-capacity Metal loads (#20593)](https://github.com/ollama/ollama/commit/eaa0a17dfbf61ef062452e45f676c4d8ccc30803) | dhiltgen |
| 2026-12-16 | [anthropic: report max_tokens on length-limited tool turns (#20571)](https://github.com/ollama/ollama/commit/59b249366436eff022dfe300cd1ab9d7d919d029) | milennalim |
| 2026-12-16 | [server: preserve tool calls alongside parsed text (#20569)](https://github.com/ollama/ollama/commit/ad4dedc2ec1cf8d455f504b873515816a380de7e) | milennalim |
| 2026-12-16 | [mlx: add GLM 5.3 and 5.3 Flash support (#20439)](https://github.com/ollama/ollama/commit/d7cb22ecf9b3f426fb393f7e340c84d13bb0f18c) | dhiltgen |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
