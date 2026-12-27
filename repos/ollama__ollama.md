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
| ⭐ **Stars** | 191.6k |
| 🍴 **Forks** | 19.9k |
| 🐞 **Open issues + PRs** | [5.4k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 80% · C 14% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 104.3 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26)
<sub>2026-12-24 · 3d ago</sub>

> **What's Changed**
> * More reliable tool calling with Muse Glimmer 1.0 and 1.5 (#20728, #20855)
> * Faster responses in Claude Code on the MLX runner: the prompt cache is now kept when a client edits a reply before sending it back (#20855)
> * Faster streaming of long responses through the OpenAI-compatible Responses API (#20733)
> * `/v1/chat/completions` no longer returns an error when an earlier tool call has empty arguments (#20595)
> * Fixed the macOS install script failing to launch Ollama on some systems (#16640)
> …

### [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25)
<sub>2026-12-19 · 8d ago</sub>

> **What's Changed**
> * mlxrunner: draft the next block behind a lone verification by @jaingaurav in https://github.com/ollama/ollama/pull/20590
> * mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import by @jaingaurav in https://github.com/ollama/ollama/pull/20649
> * cmd: skip opening a browser for signin on headless Linux by @BruceMacD in https://github.com/ollama/ollama/pull/20662
> * mlxrunner: tokenize message text that spells a control token as text by @jaingaurav in https://github.com/ollama/ollama/pull/20661
> * llama.cpp: version bump b13494 by @pdevine in https://github.com/ollama/ollama/pull/20676
> …

### [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24)
<sub>2026-12-17 · 9d ago</sub>

> **MolmoWeb2**
> Ai2's [molmoweb2](https://ollama.com/library/molmoweb2) is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.
> ```
> ollama pull molmoweb2:9b
> ```
> Note: MolmoWeb2 is a browser agent and runs through Ai2's Chrome extension. Setup steps are on the model page.
> …

### [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23)
<sub>2026-12-14 · 12d ago</sub>

> **Nemotron 3.5 Decision 8B**
> NVIDIA's [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and scores for the questions you supply. It is a 7.2 GB download.
> ```
> ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"
> ```
> **Clef 2**
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 21d ago</sub>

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
| 2026-12-27 | [cmd: list every step in ollama run -x](https://github.com/ollama/ollama/commit/fc2281e105ac9bb0f130240329bf5640bc7f934e) | jmorganca |
| 2026-12-27 | [cmd: redesign the ollama run -x terminal](https://github.com/ollama/ollama/commit/b85f65dafebb96968588ed3ce9d0e77ccc0985a6) | jmorganca |
| 2026-12-27 | [cmd: remove the suggested first prompts from ollama run -x](https://github.com/ollama/ollama/commit/a033af7e4509d364b07078c7cfd8eb9bf2f05637) | jmorganca |
| 2026-12-27 | [agent: share the edit tool's matching with approval previews](https://github.com/ollama/ollama/commit/a1524bd977a7fe54bc4f5f2af5f03a5c2b2fb1f7) | jmorganca |
| 2026-12-27 | [cmd: share how the person's editor is found](https://github.com/ollama/ollama/commit/07625b244df6da12ea0299226562d7c2bfe9a5e8) | jmorganca |
| 2026-12-27 | [cmd: wrap long yes/no prompts](https://github.com/ollama/ollama/commit/b27613160ad4cc78e369fdfeb0a4a1ed37b8020a) | jmorganca |
| 2026-12-27 | [cmd: ask before working in a directory containing home](https://github.com/ollama/ollama/commit/6d1c0cb9842472de09938015c61c26ce4801ccfe) | jmorganca |
| 2026-12-27 | [cmd: ask before loading project skills](https://github.com/ollama/ollama/commit/9d60bcc349bd8cf86bb5c285d1218c4476be76d8) | jmorganca |
| 2026-12-27 | [cmd: skip tools that need approval in runs with a prompt](https://github.com/ollama/ollama/commit/2cd5d18d152de2b79aa50d299f7ad98d1c9fe75d) | jmorganca |
| 2026-12-27 | [agent: allow ordinary project edits in Ask](https://github.com/ollama/ollama/commit/d5e5c39fc01b749241fffaf0f53be882f230a2fb) | jmorganca |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
