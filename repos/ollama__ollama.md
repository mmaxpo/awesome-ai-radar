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
| ⭐ **Stars** | 191.7k |
| 🍴 **Forks** | 20.0k |
| 🐞 **Open issues + PRs** | [5.4k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 80% · C 14% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 104.7 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26)
<sub>2026-12-24 · 4d ago</sub>

> **What's Changed**
> * More reliable tool calling with Muse Glimmer 1.0 and 1.5 (#20728, #20855)
> * Faster responses in Claude Code on the MLX runner: the prompt cache is now kept when a client edits a reply before sending it back (#20855)
> * Faster streaming of long responses through the OpenAI-compatible Responses API (#20733)
> * `/v1/chat/completions` no longer returns an error when an earlier tool call has empty arguments (#20595)
> * Fixed the macOS install script failing to launch Ollama on some systems (#16640)
> …

### [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25)
<sub>2026-12-19 · 9d ago</sub>

> **What's Changed**
> * mlxrunner: draft the next block behind a lone verification by @jaingaurav in https://github.com/ollama/ollama/pull/20590
> * mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import by @jaingaurav in https://github.com/ollama/ollama/pull/20649
> * cmd: skip opening a browser for signin on headless Linux by @BruceMacD in https://github.com/ollama/ollama/pull/20662
> * mlxrunner: tokenize message text that spells a control token as text by @jaingaurav in https://github.com/ollama/ollama/pull/20661
> * llama.cpp: version bump b13494 by @pdevine in https://github.com/ollama/ollama/pull/20676
> …

### [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24)
<sub>2026-12-17 · 10d ago</sub>

> **MolmoWeb2**
> Ai2's [molmoweb2](https://ollama.com/library/molmoweb2) is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.
> ```
> ollama pull molmoweb2:9b
> ```
> Note: MolmoWeb2 is a browser agent and runs through Ai2's Chrome extension. Setup steps are on the model page.
> …

### [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23)
<sub>2026-12-14 · 13d ago</sub>

> **Nemotron 3.5 Decision 8B**
> NVIDIA's [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and scores for the questions you supply. It is a 7.2 GB download.
> ```
> ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"
> ```
> **Clef 2**
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 22d ago</sub>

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
| 2026-12-28 | [cmd: use larger icons for auto and full in ollama run -x (#20996)](https://github.com/ollama/ollama/commit/6f1fe30200629b1fe58bd3307e698ba2cfef65da) | jmorganca |
| 2026-12-28 | [server: leave query strings out of the request log](https://github.com/ollama/ollama/commit/74753581f433fb1f1c053398e3d629dfeb080d67) | jmorganca |
| 2026-12-28 | [logutil: write the home folder as ~](https://github.com/ollama/ollama/commit/a236233d8444c3875ff389489d723d1f389261d5) | jmorganca |
| 2026-12-28 | [server, transfer: name only the host in request errors](https://github.com/ollama/ollama/commit/ad856b46a149e0ebd89c639cf98ff92340380142) | jmorganca |
| 2026-12-28 | [envconfig: keep proxy credentials out of the log](https://github.com/ollama/ollama/commit/f3037f3534b052cffd7e36672532ccac7276ff37) | jmorganca |
| 2026-12-28 | [agent/tools: keep shell output after bytes that are not UTF-8](https://github.com/ollama/ollama/commit/305e678138e5ecdddc1fc0fdfdd6d55256847c05) | jmorganca |
| 2026-12-28 | [agent/tools: keep UTF-8 characters intact in live shell output](https://github.com/ollama/ollama/commit/8d9063e711aba6c3c61e36ece9611f9aebc95f4b) | asa3311 |
| 2026-12-27 | [cmd: show the mode, model and context use together in ollama run -x](https://github.com/ollama/ollama/commit/f8dcd58bbef027f35af96677eda20d4620dab3b1) | jmorganca |
| 2026-12-27 | [cmd: make answers in ollama run -x less crowded](https://github.com/ollama/ollama/commit/e8f8d93bb1e4e98ba31d2a5518b6f7824159cd5a) | jmorganca |
| 2026-12-27 | [cmd: keep the last menu row on screen in ollama run -x](https://github.com/ollama/ollama/commit/9e9478fc399eb551e4d9c44d4759d87d750054af) | jmorganca |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
