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
| ⭐ **Stars** | 190.7k |
| 🍴 **Forks** | 19.7k |
| 🐞 **Open issues + PRs** | [5.2k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 79% · C 15% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 101.9 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.25-rc0](https://github.com/ollama/ollama/releases/tag/v0.40.25-rc0) — v0.40.25 _(pre-release)_
<sub>2026-12-19 · today</sub>

> **What's Changed**
> * mlxrunner: draft the next block behind a lone verification by @jaingaurav in https://github.com/ollama/ollama/pull/20590
> * mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import by @jaingaurav in https://github.com/ollama/ollama/pull/20649
> * cmd: skip opening a browser for signin on headless Linux by @BruceMacD in https://github.com/ollama/ollama/pull/20662
> * mlxrunner: tokenize message text that spells a control token as text by @jaingaurav in https://github.com/ollama/ollama/pull/20661
> * llama.cpp: version bump b13494 by @pdevine in https://github.com/ollama/ollama/pull/20676
> …

### [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24)
<sub>2026-12-17 · yesterday</sub>

> **MolmoWeb2**
> Ai2's [molmoweb2](https://ollama.com/library/molmoweb2) is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.
> ```
> ollama pull molmoweb2:9b
> ```
> Note: MolmoWeb2 is a browser agent and runs through Ai2's Chrome extension. Setup steps are on the model page.
> …

### [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23)
<sub>2026-12-14 · 4d ago</sub>

> **Nemotron 3.5 Decision 8B**
> NVIDIA's [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and scores for the questions you supply. It is a 7.2 GB download.
> ```
> ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"
> ```
> **Clef 2**
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 13d ago</sub>

> **Conversation paging**
> Ollama's MLX runtime now pages inactive conversations to disk and restores them when you come back. Returning to a long chat after the model was unloaded, another model was used, or Ollama restarted, picks up from the last saved checkpoint instead of reprocessing the prompt.
> Paging is automatic and bounded: unused conversations expire after 24 hours and can use up to 10% of the filesystem, while Ollama keeps at least 5% of the disk free. To change the size, expiration, or location, or to turn paging off, see the [FAQ](https://docs.ollama.com/faq#how-do-i-control-the-mlx-conversation-cache).
> **DeepSeek V4.1 Flash**
> DeepSeek's [deepseek-v4.1-flash](https://ollama.com/library/deepseek-v4.1-flash) is now supported locally in Ollama on Apple hardware. It is a multimodal mixture-of-experts model with a one-million-token context window, and requires at least 300 GB of VRAM.  (512G Mac Studio recommended)
> ```sh
> …

### [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21)
<sub>2026-12-04 · 15d ago</sub>

> **Qwen4-35B-A3B**
> Alibaba's new Qwen4-35B-A3B is now available.
> <img width="5400" height="3600" alt="image" src="https://github.com/user-attachments/assets/fe42b0b2-1f65-43e9-ab1e-0030bd3a13d6" />
> **What's Changed**
> * build: add sm120 to cuda woa preset by @sarahwu185 in https://github.com/ollama/ollama/pull/20138
> * llama.cpp: version bump b12973 by @dhiltgen in https://github.com/ollama/ollama/pull/20145
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [Add muse-glimmer-1.5 (#20680)](https://github.com/ollama/ollama/commit/8a71c43b48a2f3adc89651b62d0ee95060f08cea) | pdevine |
| 2026-12-19 | [llama.cpp: version bump b13494 (#20676)](https://github.com/ollama/ollama/commit/75d52b1dd944a601bb0b280752dd701ded2a04f8) | pdevine |
| 2026-12-19 | [mlxrunner, llm: tokenize message text that spells a control token as …](https://github.com/ollama/ollama/commit/75f0690b5db31b0328122391b9b15e31acf45dbb) | jaingaurav |
| 2026-12-18 | [cmd: skip opening a browser for signin on headless Linux (#20662)](https://github.com/ollama/ollama/commit/8fa7b2dc687c13dcf6a0dfe5fd190ca1636a8dd9) | BruceMacD |
| 2026-12-18 | [mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import (#20…](https://github.com/ollama/ollama/commit/3ff49771672c37a6fb897adfd882c0d5961f82a1) | jaingaurav |
| 2026-12-18 | [mlxrunner: draft the next block behind a lone verification (#20590)](https://github.com/ollama/ollama/commit/4b6082e0ac2e8f295c8bf6c91c3d10ed09f0c5f5) | jaingaurav |
| 2026-12-18 | [llama.cpp: version bump b13448 (#20648)](https://github.com/ollama/ollama/commit/f15458bf676886a48e2d8792f8cf6735fae19794) | dhiltgen |
| 2026-12-18 | [docs: added descriptions to api endpoint docs (#20647)](https://github.com/ollama/ollama/commit/a5b506379a2d9e5584453b1427016bc030b627fc) | milennalim |
| 2026-12-18 | [server: abort interrupted cloud responses after gin recovery (#20566)](https://github.com/ollama/ollama/commit/8e83ba4eb31c3bd6338d3cccfb9c76f6237da800) | milennalim |
| 2026-12-17 | [mlxrunner: Qwen4 and 3.8 flash next MXFP8 projection, connection and …](https://github.com/ollama/ollama/commit/51c2b71db54538a2d806e826d1e0b33c9caee93a) | dhiltgen |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
