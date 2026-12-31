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
| ⭐ **Stars** | 192.0k |
| 🍴 **Forks** | 20.0k |
| 🐞 **Open issues + PRs** | [5.3k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 92% · C 3% · TypeScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 105.0 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26)
<sub>2026-12-24 · 7d ago</sub>

> **What's Changed**
> * More reliable tool calling with Muse Glimmer 1.0 and 1.5 (#20728, #20855)
> * Faster responses in Claude Code on the MLX runner: the prompt cache is now kept when a client edits a reply before sending it back (#20855)
> * Faster streaming of long responses through the OpenAI-compatible Responses API (#20733)
> * `/v1/chat/completions` no longer returns an error when an earlier tool call has empty arguments (#20595)
> * Fixed the macOS install script failing to launch Ollama on some systems (#16640)
> …

### [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25)
<sub>2026-12-19 · 12d ago</sub>

> **What's Changed**
> * mlxrunner: draft the next block behind a lone verification by @jaingaurav in https://github.com/ollama/ollama/pull/20590
> * mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import by @jaingaurav in https://github.com/ollama/ollama/pull/20649
> * cmd: skip opening a browser for signin on headless Linux by @BruceMacD in https://github.com/ollama/ollama/pull/20662
> * mlxrunner: tokenize message text that spells a control token as text by @jaingaurav in https://github.com/ollama/ollama/pull/20661
> * llama.cpp: version bump b13494 by @pdevine in https://github.com/ollama/ollama/pull/20676
> …

### [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24)
<sub>2026-12-17 · 13d ago</sub>

> **MolmoWeb2**
> Ai2's [molmoweb2](https://ollama.com/library/molmoweb2) is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.
> ```
> ollama pull molmoweb2:9b
> ```
> Note: MolmoWeb2 is a browser agent and runs through Ai2's Chrome extension. Setup steps are on the model page.
> …

### [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23)
<sub>2026-12-14 · 16d ago</sub>

> **Nemotron 3.5 Decision 8B**
> NVIDIA's [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and scores for the questions you supply. It is a 7.2 GB download.
> ```
> ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"
> ```
> **Clef 2**
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 25d ago</sub>

> **Conversation paging**
> Ollama's MLX runtime now pages inactive conversations to disk and restores them when you come back. Returning to a long chat after the model was unloaded, another model was used, or Ollama restarted, picks up from the last saved checkpoint instead of reprocessing the prompt.
> Paging is automatic and bounded: unused conversations expire after 24 hours and can use up to 10% of the filesystem, while Ollama keeps at least 5% of the disk free. To change the size, expiration, or location, or to turn paging off, see the [FAQ](https://docs.ollama.com/faq#how-do-i-control-the-mlx-conversation-cache).
> **DeepSeek V4.1 Flash**
> DeepSeek's [deepseek-v4.1-flash](https://ollama.com/library/deepseek-v4.1-flash) is now supported locally in Ollama on Apple hardware. It is a multimodal mixture-of-experts model with a one-million-token context window, and requires at least 300 GB of VRAM.  (512G Mac Studio recommended)
> ```sh
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [app/ui: support right-to-left messages and Markdown (#21102)](https://github.com/ollama/ollama/commit/41fe6e017997178532a0ff4420bdc93f1cf95f7f) | jmorganca |
| 2026-12-30 | [app: upgrade the desktop UI build to Vite 8 (#21137)](https://github.com/ollama/ollama/commit/21bd9615e6079ce4325217650ee3537eeef00e16) | jmorganca |
| 2026-12-30 | [app: group thinking and tool calls in chat (#21138)](https://github.com/ollama/ollama/commit/22606765e8124ff25238bbf541f4cfaa2f9be814) | jmorganca |
| 2026-12-30 | [build: consolidate open source licenses on macOS, Windows, and Linux …](https://github.com/ollama/ollama/commit/d808636561eefc0a7fa4d62ffdbd247a1e3359dc) | jmorganca |
| 2026-12-30 | [app: show thinking by default and improve slash command navigation (#…](https://github.com/ollama/ollama/commit/cecc726d26f1127811f9af479c684e05b74158f8) | jmorganca |
| 2026-12-30 | [app: fix Move to Applications and Dock launches on macOS (#21112)](https://github.com/ollama/ollama/commit/8951251d615c31234a8b34e184c25d4c541264fd) | jmorganca |
| 2026-12-30 | [mlxrunner: stabilize the Ripple request memory check (#21131)](https://github.com/ollama/ollama/commit/0c74c0a3419dba418c5f4b400ef7abff81203bef) | jmorganca |
| 2026-12-30 | [app: fix quitting from the macOS app switcher (#21132)](https://github.com/ollama/ollama/commit/adedd21e653f55e74033e173d81ef6da9de4d4fb) | jmorganca |
| 2026-12-30 | [app: add a Start at login setting for macOS and Windows (#21035)](https://github.com/ollama/ollama/commit/e64e5561c270b63a756674029d37d4ef099a63b7) | jmorganca |
| 2026-12-30 | [app: move updates to the sidebar and prompt after three minor version…](https://github.com/ollama/ollama/commit/c5798df2666da9b57f5c4a879f582768ba281d42) | jmorganca |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
