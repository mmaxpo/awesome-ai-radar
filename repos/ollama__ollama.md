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
| ⭐ **Stars** | 191.5k |
| 🍴 **Forks** | 19.9k |
| 🐞 **Open issues + PRs** | [5.4k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 80% · C 14% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 104.5 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26)
<sub>2026-12-24 · 2d ago</sub>

> **What's Changed**
> * More reliable tool calling with Muse Glimmer 1.0 and 1.5 (#20728, #20855)
> * Faster responses in Claude Code on the MLX runner: the prompt cache is now kept when a client edits a reply before sending it back (#20855)
> * Faster streaming of long responses through the OpenAI-compatible Responses API (#20733)
> * `/v1/chat/completions` no longer returns an error when an earlier tool call has empty arguments (#20595)
> * Fixed the macOS install script failing to launch Ollama on some systems (#16640)
> …

### [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25)
<sub>2026-12-19 · 7d ago</sub>

> **What's Changed**
> * mlxrunner: draft the next block behind a lone verification by @jaingaurav in https://github.com/ollama/ollama/pull/20590
> * mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import by @jaingaurav in https://github.com/ollama/ollama/pull/20649
> * cmd: skip opening a browser for signin on headless Linux by @BruceMacD in https://github.com/ollama/ollama/pull/20662
> * mlxrunner: tokenize message text that spells a control token as text by @jaingaurav in https://github.com/ollama/ollama/pull/20661
> * llama.cpp: version bump b13494 by @pdevine in https://github.com/ollama/ollama/pull/20676
> …

### [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24)
<sub>2026-12-17 · 8d ago</sub>

> **MolmoWeb2**
> Ai2's [molmoweb2](https://ollama.com/library/molmoweb2) is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.
> ```
> ollama pull molmoweb2:9b
> ```
> Note: MolmoWeb2 is a browser agent and runs through Ai2's Chrome extension. Setup steps are on the model page.
> …

### [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23)
<sub>2026-12-14 · 11d ago</sub>

> **Nemotron 3.5 Decision 8B**
> NVIDIA's [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and scores for the questions you supply. It is a 7.2 GB download.
> ```
> ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"
> ```
> **Clef 2**
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 20d ago</sub>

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
| 2026-12-26 | [anthropic: use end_turn for unknown stop reasons (#20588)](https://github.com/ollama/ollama/commit/09eb4b80afb0ea8b8cb321362421c0c16d0451f9) | milennalim |
| 2026-12-26 | [launch: give the Codex restore timeout test more time (#20924)](https://github.com/ollama/ollama/commit/12b2a416aff74a63b27467fe20642a5bb45de75c) | jmorganca |
| 2026-12-26 | [llm: fix memory undercounting in ollama ps (#20886)](https://github.com/ollama/ollama/commit/8fa434fadb4748be20cd46e109f0e10dfbb4fa1b) | jmorganca |
| 2026-12-26 | [ci: run Go tests on Windows and speed up the macOS jobs](https://github.com/ollama/ollama/commit/0ccd08e265d37033fda91397c1e577f6e49b5d9e) | jmorganca |
| 2026-12-26 | [mlx, mlxrunner: do less work per test case](https://github.com/ollama/ollama/commit/d9616f65a943befbf8ab1ff21174377e6cc0f10c) | jmorganca |
| 2026-12-26 | [launch: speed up tests that run fake commands](https://github.com/ollama/ollama/commit/f81e7520c1b3a3fd71f00ee03fd0e3e95b3a72d4) | jmorganca |
| 2026-12-26 | [test: replace fixed waits with fake clocks and shared fixtures](https://github.com/ollama/ollama/commit/76a3f1be9f4ccc16176e3d2bb1d012da474dc70d) | jmorganca |
| 2026-12-26 | [agent, llm, parser: make tests pass on Windows](https://github.com/ollama/ollama/commit/1ebb70356e1be955d7aa1df56080c86614e5ee58) | jmorganca |
| 2026-12-25 | [server, tests: share mock runners and GGUF fixtures](https://github.com/ollama/ollama/commit/57ee644feeb2761deb76026181c0e0aa714bff8b) | jmorganca |
| 2026-12-25 | [server, parsers, launch: simplify helpers and remove duplicate tests](https://github.com/ollama/ollama/commit/a13a460bc076cc4e47d97479f01bdc670121a131) | jmorganca |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
