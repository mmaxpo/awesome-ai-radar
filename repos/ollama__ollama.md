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
| ⭐ **Stars** | 191.3k |
| 🍴 **Forks** | 19.9k |
| 🐞 **Open issues + PRs** | [5.3k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 80% · C 14% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 103.6 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.26-rc1](https://github.com/ollama/ollama/releases/tag/v0.40.26-rc1) — v0.40.26 _(pre-release)_
<sub>2026-12-24 · today</sub>

> **What's Changed**
> * mlxrunner: isolate the scoring scratch cache test from host memory pressure by @jmorganca in https://github.com/ollama/ollama/pull/20734
> * openai: buffer streamed Responses API text and reasoning by item by @jmorganca in https://github.com/ollama/ollama/pull/20733
> * parsers: preserve explicit Glimmer calls to undeclared tools by @jmorganca in https://github.com/ollama/ollama/pull/20728
> * openai: accept blank tool call arguments by @milennalim in https://github.com/ollama/ollama/pull/20595
> * docs: clarify cloud model authentication by @ParthSareen in https://github.com/ollama/ollama/pull/20763
> …

### [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25)
<sub>2026-12-19 · 5d ago</sub>

> **What's Changed**
> * mlxrunner: draft the next block behind a lone verification by @jaingaurav in https://github.com/ollama/ollama/pull/20590
> * mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import by @jaingaurav in https://github.com/ollama/ollama/pull/20649
> * cmd: skip opening a browser for signin on headless Linux by @BruceMacD in https://github.com/ollama/ollama/pull/20662
> * mlxrunner: tokenize message text that spells a control token as text by @jaingaurav in https://github.com/ollama/ollama/pull/20661
> * llama.cpp: version bump b13494 by @pdevine in https://github.com/ollama/ollama/pull/20676
> …

### [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24)
<sub>2026-12-17 · 6d ago</sub>

> **MolmoWeb2**
> Ai2's [molmoweb2](https://ollama.com/library/molmoweb2) is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.
> ```
> ollama pull molmoweb2:9b
> ```
> Note: MolmoWeb2 is a browser agent and runs through Ai2's Chrome extension. Setup steps are on the model page.
> …

### [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23)
<sub>2026-12-14 · 9d ago</sub>

> **Nemotron 3.5 Decision 8B**
> NVIDIA's [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and scores for the questions you supply. It is a 7.2 GB download.
> ```
> ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"
> ```
> **Clef 2**
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 18d ago</sub>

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
| 2026-12-24 | [llama.cpp: link CoreGraphics so GGUF models load on macOS 14 (#20870)](https://github.com/ollama/ollama/commit/e26e8ad74e547a85e3c723c7410cee2ffe87cedf) | jmorganca |
| 2026-12-24 | [llama.cpp: version bump b13665 (#20866)](https://github.com/ollama/ollama/commit/b8b7ca56deb92cb2ed7a8c8d75af81860f0675c5) | jmorganca |
| 2026-12-24 | [parsers: new improved version of Muse Glimmer tool calling (#20855)](https://github.com/ollama/ollama/commit/3446ba3fe637efbf449393ff65d6b4a3fe2568ca) | jmorganca |
| 2026-12-24 | [ci: skip standalone macOS MLX tests for isolated CLI changes (#20861)](https://github.com/ollama/ollama/commit/560452d9a7327206f9aba4184b9f829482719391) | ParthSareen |
| 2026-12-24 | [feat(cli): handle split escape sequences and unify permission footer …](https://github.com/ollama/ollama/commit/49ce212444620392f977b8da54f826dd9be0ecc6) | ParthSareen |
| 2026-12-23 | [cmd: improve input, rendering, and text selection in ollama run -x (#…](https://github.com/ollama/ollama/commit/53b80f29d0f1da87a0443f1e8517a5ac85bbc2eb) | ParthSareen |
| 2026-12-23 | [integration: use the default temperature for Qwen 3.5 2B chat tests (…](https://github.com/ollama/ollama/commit/4594b8afa0b82a8ba7eccb87d53c16a7a65ef0af) | jaingaurav |
| 2026-12-23 | [cmd: save and load chats as JSON in ollama run -x (#20819)](https://github.com/ollama/ollama/commit/fa9062af170a183195d5fa8109d86b1473b0e837) | ParthSareen |
| 2026-12-22 | [agent: add native agent runtime to Ollama (#20443)](https://github.com/ollama/ollama/commit/01e16e34323215cfaa20e58ff1bac4785997b9c7) | ParthSareen |
| 2026-12-22 | [Fix macOS installer app launch path (#16640)](https://github.com/ollama/ollama/commit/2b95a20bcbcc7c872174c82fca71490b140d8415) | BeauDevCode |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
