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
| ⭐ **Stars** | 190.6k |
| 🍴 **Forks** | 19.7k |
| 🐞 **Open issues + PRs** | [5.2k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 78% · C 15% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 101.4 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24)
<sub>2026-12-17 · today</sub>

> **MolmoWeb2**
> Ai2's [molmoweb2](https://ollama.com/library/molmoweb2) is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.
> ```
> ollama pull molmoweb2:9b
> ```
> Note: MolmoWeb2 is a browser agent and runs through Ai2's Chrome extension. Setup steps are on the model page.
> …

### [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23)
<sub>2026-12-14 · 3d ago</sub>

> **Nemotron 3.5 Decision 8B**
> NVIDIA's [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and scores for the questions you supply. It is a 7.2 GB download.
> ```
> ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"
> ```
> **Clef 2**
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 12d ago</sub>

> **Conversation paging**
> Ollama's MLX runtime now pages inactive conversations to disk and restores them when you come back. Returning to a long chat after the model was unloaded, another model was used, or Ollama restarted, picks up from the last saved checkpoint instead of reprocessing the prompt.
> Paging is automatic and bounded: unused conversations expire after 24 hours and can use up to 10% of the filesystem, while Ollama keeps at least 5% of the disk free. To change the size, expiration, or location, or to turn paging off, see the [FAQ](https://docs.ollama.com/faq#how-do-i-control-the-mlx-conversation-cache).
> **DeepSeek V4.1 Flash**
> DeepSeek's [deepseek-v4.1-flash](https://ollama.com/library/deepseek-v4.1-flash) is now supported locally in Ollama on Apple hardware. It is a multimodal mixture-of-experts model with a one-million-token context window, and requires at least 300 GB of VRAM.  (512G Mac Studio recommended)
> ```sh
> …

### [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21)
<sub>2026-12-04 · 14d ago</sub>

> **Qwen4-35B-A3B**
> Alibaba's new Qwen4-35B-A3B is now available.
> <img width="5400" height="3600" alt="image" src="https://github.com/user-attachments/assets/fe42b0b2-1f65-43e9-ab1e-0030bd3a13d6" />
> **What's Changed**
> * build: add sm120 to cuda woa preset by @sarahwu185 in https://github.com/ollama/ollama/pull/20138
> * llama.cpp: version bump b12973 by @dhiltgen in https://github.com/ollama/ollama/pull/20145
> …

### [v0.40.20](https://github.com/ollama/ollama/releases/tag/v0.40.20)
<sub>2026-11-28 · 19d ago</sub>

> **Medgemma 2**
> Medgemma 2 is Google's most advanced open model for health AI, built for real-world clinical workflows.
> ```sh
> ollama run medgemma2
> ```
> **Molmo 3**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [llama.cpp: version bump b13448 (#20648)](https://github.com/ollama/ollama/commit/f15458bf676886a48e2d8792f8cf6735fae19794) | dhiltgen |
| 2026-12-18 | [docs: added descriptions to api endpoint docs (#20647)](https://github.com/ollama/ollama/commit/a5b506379a2d9e5584453b1427016bc030b627fc) | milennalim |
| 2026-12-18 | [server: abort interrupted cloud responses after gin recovery (#20566)](https://github.com/ollama/ollama/commit/8e83ba4eb31c3bd6338d3cccfb9c76f6237da800) | milennalim |
| 2026-12-17 | [mlxrunner: Qwen4 and 3.8 flash next MXFP8 projection, connection and …](https://github.com/ollama/ollama/commit/51c2b71db54538a2d806e826d1e0b33c9caee93a) | dhiltgen |
| 2026-12-17 | [launch: prefer npm for the Ollama Pi plugin (#20631)](https://github.com/ollama/ollama/commit/9aa4834e446f96e7a984ccdfaa0466fe158890c6) | hoyyeva |
| 2026-12-17 | [server, parsers: clean up logging (#20639)](https://github.com/ollama/ollama/commit/9f8410efaef76462c483a17ab2ea0e4ce9c4839e) | drifkin |
| 2026-12-17 | [docs: document openai audio endpoints in openapi (#20390)](https://github.com/ollama/ollama/commit/2c71c15f6d14a8e7ad84f670b1f5699b05bfe0cd) | milennalim |
| 2026-12-17 | [Merge pull request #20248 from praffulomg/docs-supported-cloud-model-…](https://github.com/ollama/ollama/commit/89508f412f0f992de8c323b4cb22eb9e7731b0cf) | anra8571 |
| 2026-12-17 | [docs: document openai models and embeddings in openapi (#20388)](https://github.com/ollama/ollama/commit/88485ceb150c161e3f81689cceb5b5482c4b35c1) | milennalim |
| 2026-12-17 | [docs: document web search and fetch in openapi (#20387)](https://github.com/ollama/ollama/commit/fc35150b89790b39969172e1cf530ee94f8f411f) | milennalim |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
