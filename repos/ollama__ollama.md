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
| ⭐ **Stars** | 191.9k |
| 🍴 **Forks** | 20.0k |
| 🐞 **Open issues + PRs** | [5.4k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 93% · C 3% · TypeScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 105.8 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26)
<sub>2026-12-24 · 6d ago</sub>

> **What's Changed**
> * More reliable tool calling with Muse Glimmer 1.0 and 1.5 (#20728, #20855)
> * Faster responses in Claude Code on the MLX runner: the prompt cache is now kept when a client edits a reply before sending it back (#20855)
> * Faster streaming of long responses through the OpenAI-compatible Responses API (#20733)
> * `/v1/chat/completions` no longer returns an error when an earlier tool call has empty arguments (#20595)
> * Fixed the macOS install script failing to launch Ollama on some systems (#16640)
> …

### [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25)
<sub>2026-12-19 · 11d ago</sub>

> **What's Changed**
> * mlxrunner: draft the next block behind a lone verification by @jaingaurav in https://github.com/ollama/ollama/pull/20590
> * mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import by @jaingaurav in https://github.com/ollama/ollama/pull/20649
> * cmd: skip opening a browser for signin on headless Linux by @BruceMacD in https://github.com/ollama/ollama/pull/20662
> * mlxrunner: tokenize message text that spells a control token as text by @jaingaurav in https://github.com/ollama/ollama/pull/20661
> * llama.cpp: version bump b13494 by @pdevine in https://github.com/ollama/ollama/pull/20676
> …

### [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24)
<sub>2026-12-17 · 12d ago</sub>

> **MolmoWeb2**
> Ai2's [molmoweb2](https://ollama.com/library/molmoweb2) is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.
> ```
> ollama pull molmoweb2:9b
> ```
> Note: MolmoWeb2 is a browser agent and runs through Ai2's Chrome extension. Setup steps are on the model page.
> …

### [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23)
<sub>2026-12-14 · 15d ago</sub>

> **Nemotron 3.5 Decision 8B**
> NVIDIA's [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and scores for the questions you supply. It is a 7.2 GB download.
> ```
> ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"
> ```
> **Clef 2**
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 24d ago</sub>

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
| 2026-12-30 | [parsers: repair Gemma 4 strings that start like JSON literals (#21103)](https://github.com/ollama/ollama/commit/16d307bab08134bb7c56d7b13aee7c225b4172b7) | jmorganca |
| 2026-12-30 | [app/ui: preserve literal math in nested code fences (#21099)](https://github.com/ollama/ollama/commit/63b0965b226cc46743744e83dd8a3680c97be786) | tanecoli |
| 2026-12-30 | [docs: update desktop development and app connection instructions](https://github.com/ollama/ollama/commit/213dce9551b99ccf679f8b31fb5c095c3a46ae50) | jmorganca |
| 2026-12-30 | [app: restore thinking preferences, chat titles and file drops](https://github.com/ollama/ollama/commit/2878cbd01255c1a1ee410c3e7565a13dbd5cef08) | jmorganca |
| 2026-12-30 | [app: preserve settings across retries and delayed responses](https://github.com/ollama/ollama/commit/b12ccddb08257d2f1d87b1110d9cf8a8634461e5) | jmorganca |
| 2026-12-30 | [app: serialize settings changes and apply them in commit order](https://github.com/ollama/ollama/commit/fa9371818b498d9a8ee245f70f333f1d0e2cd3eb) | jmorganca |
| 2026-12-30 | [app: preserve full transcripts when changing chat metadata](https://github.com/ollama/ollama/commit/cfa7484b9dbe0420c667b40d37d0e8ecd82c7eaf) | jmorganca |
| 2026-12-30 | [app: replace the desktop webview with native windows and agent-backed…](https://github.com/ollama/ollama/commit/0fb360fcc496a0cc5204c894596e51103729d4e8) | jmorganca |
| 2026-12-30 | [app: rank installed and recommended models by available memory](https://github.com/ollama/ollama/commit/560d201ee97a5660e5cc51047932e07725650d97) | jmorganca |
| 2026-12-30 | [agent: support follow-up messages, worktrees and Windows tools](https://github.com/ollama/ollama/commit/bb23d094b29ce374ab58ce3ab7d6dcabe1701fb0) | jmorganca |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
