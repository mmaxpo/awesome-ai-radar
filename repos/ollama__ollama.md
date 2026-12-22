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
| ⭐ **Stars** | 191.0k |
| 🍴 **Forks** | 19.8k |
| 🐞 **Open issues + PRs** | [5.3k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 79% · C 15% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 103.4 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25)
<sub>2026-12-19 · 3d ago</sub>

> **What's Changed**
> * mlxrunner: draft the next block behind a lone verification by @jaingaurav in https://github.com/ollama/ollama/pull/20590
> * mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import by @jaingaurav in https://github.com/ollama/ollama/pull/20649
> * cmd: skip opening a browser for signin on headless Linux by @BruceMacD in https://github.com/ollama/ollama/pull/20662
> * mlxrunner: tokenize message text that spells a control token as text by @jaingaurav in https://github.com/ollama/ollama/pull/20661
> * llama.cpp: version bump b13494 by @pdevine in https://github.com/ollama/ollama/pull/20676
> …

### [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24)
<sub>2026-12-17 · 4d ago</sub>

> **MolmoWeb2**
> Ai2's [molmoweb2](https://ollama.com/library/molmoweb2) is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.
> ```
> ollama pull molmoweb2:9b
> ```
> Note: MolmoWeb2 is a browser agent and runs through Ai2's Chrome extension. Setup steps are on the model page.
> …

### [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23)
<sub>2026-12-14 · 7d ago</sub>

> **Nemotron 3.5 Decision 8B**
> NVIDIA's [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and scores for the questions you supply. It is a 7.2 GB download.
> ```
> ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"
> ```
> **Clef 2**
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 16d ago</sub>

> **Conversation paging**
> Ollama's MLX runtime now pages inactive conversations to disk and restores them when you come back. Returning to a long chat after the model was unloaded, another model was used, or Ollama restarted, picks up from the last saved checkpoint instead of reprocessing the prompt.
> Paging is automatic and bounded: unused conversations expire after 24 hours and can use up to 10% of the filesystem, while Ollama keeps at least 5% of the disk free. To change the size, expiration, or location, or to turn paging off, see the [FAQ](https://docs.ollama.com/faq#how-do-i-control-the-mlx-conversation-cache).
> **DeepSeek V4.1 Flash**
> DeepSeek's [deepseek-v4.1-flash](https://ollama.com/library/deepseek-v4.1-flash) is now supported locally in Ollama on Apple hardware. It is a multimodal mixture-of-experts model with a one-million-token context window, and requires at least 300 GB of VRAM.  (512G Mac Studio recommended)
> ```sh
> …

### [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21)
<sub>2026-12-04 · 18d ago</sub>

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
| 2026-12-22 | [integration: skip missing CUDA device errors on Windows hosts without…](https://github.com/ollama/ollama/commit/587e5b47c83ac2a273595f3040d0cac7b8e4f475) | jaingaurav |
| 2026-12-22 | [mlxrunner: reject CUDA startup without a visible GPU (#20777)](https://github.com/ollama/ollama/commit/edf262abef6b0f6849c11e4d71c9fc73fa048b4a) | jaingaurav |
| 2026-12-22 | [integration: reuse setupVisionModel for text and OCR tests (#20726)](https://github.com/ollama/ollama/commit/cac805d2e0d5636a7a6616b9f7ade14666f77c52) | jaingaurav |
| 2026-12-21 | [nemochonk: address review follow-ups (#20663)](https://github.com/ollama/ollama/commit/a36f966b7dc44b29eb6c3f1b5854cded847dbf92) | jaingaurav |
| 2026-12-21 | [docs: clarify cloud model authentication (#20763)](https://github.com/ollama/ollama/commit/fba754faeac73ca87da71c9d0b0da6458d4f2ee5) | ParthSareen |
| 2026-12-21 | [openai: accept blank tool call arguments (#20595)](https://github.com/ollama/ollama/commit/74c7009939eb5b3da1b418b4e809329272af69b4) | milennalim |
| 2026-12-21 | [parsers: preserve explicit Glimmer calls to undeclared tools (#20728)](https://github.com/ollama/ollama/commit/98a891d45ec0c326de99f12772a45d090d588325) | jmorganca |
| 2026-12-21 | [openai: buffer streamed Responses API text and reasoning by item (#20…](https://github.com/ollama/ollama/commit/660a5de9ac871df5414594320a133d21b101f6d6) | jmorganca |
| 2026-12-21 | [mlxrunner: isolate the scoring scratch cache test from host memory pr…](https://github.com/ollama/ollama/commit/02408a537e71b0655c81520bd4c5fdae77d0aa68) | jmorganca |
| 2026-12-19 | [Add muse-glimmer-1.5 (#20680)](https://github.com/ollama/ollama/commit/8a71c43b48a2f3adc89651b62d0ee95060f08cea) | pdevine |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
