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
| ⭐ **Stars** | 192.2k |
| 🍴 **Forks** | 20.1k |
| 🐞 **Open issues + PRs** | [5.4k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 92% · C 3% · TypeScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 105.0 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26)
<sub>2026-12-24 · 9d ago</sub>

> **What's Changed**
> * More reliable tool calling with Muse Glimmer 1.0 and 1.5 (#20728, #20855)
> * Faster responses in Claude Code on the MLX runner: the prompt cache is now kept when a client edits a reply before sending it back (#20855)
> * Faster streaming of long responses through the OpenAI-compatible Responses API (#20733)
> * `/v1/chat/completions` no longer returns an error when an earlier tool call has empty arguments (#20595)
> * Fixed the macOS install script failing to launch Ollama on some systems (#16640)
> …

### [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25)
<sub>2026-12-19 · 14d ago</sub>

> **What's Changed**
> * mlxrunner: draft the next block behind a lone verification by @jaingaurav in https://github.com/ollama/ollama/pull/20590
> * mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import by @jaingaurav in https://github.com/ollama/ollama/pull/20649
> * cmd: skip opening a browser for signin on headless Linux by @BruceMacD in https://github.com/ollama/ollama/pull/20662
> * mlxrunner: tokenize message text that spells a control token as text by @jaingaurav in https://github.com/ollama/ollama/pull/20661
> * llama.cpp: version bump b13494 by @pdevine in https://github.com/ollama/ollama/pull/20676
> …

### [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24)
<sub>2026-12-17 · 15d ago</sub>

> **MolmoWeb2**
> Ai2's [molmoweb2](https://ollama.com/library/molmoweb2) is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.
> ```
> ollama pull molmoweb2:9b
> ```
> Note: MolmoWeb2 is a browser agent and runs through Ai2's Chrome extension. Setup steps are on the model page.
> …

### [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23)
<sub>2026-12-14 · 18d ago</sub>

> **Nemotron 3.5 Decision 8B**
> NVIDIA's [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and scores for the questions you supply. It is a 7.2 GB download.
> ```
> ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"
> ```
> **Clef 2**
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 27d ago</sub>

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
| 2027-01-02 | [llama.cpp: version bump b13895 (#21242)](https://github.com/ollama/ollama/commit/400c7780492f248c72e400800e0b2b8ce58d0905) | jmorganca |
| 2027-01-02 | [llama/server: remove C++ string delimiters from bundled licenses (#21…](https://github.com/ollama/ollama/commit/d63854be067bc07346d71a30957e9f1d50f63ed5) | jmorganca |
| 2027-01-01 | [server: preserve chat logprobs across split thinking tags (#21209)](https://github.com/ollama/ollama/commit/f83228c8e5b774502cbdbcaa78d930473e7d3441) | rishabhhgit |
| 2027-01-01 | [app/ui: keep the latest chat open when requests finish out of order (…](https://github.com/ollama/ollama/commit/023632201e322c0a65537c45806261ae6a98fa40) | rishabhhgit |
| 2027-01-01 | [cmd: avoid copying streamed agent replies to track tool spacing (#21220)](https://github.com/ollama/ollama/commit/24bdd4b824ba4a937cb911a5df40233135a2bb53) | rishabhhgit |
| 2027-01-01 | [app: fix upgrades with Move to Applications on macOS (#21183)](https://github.com/ollama/ollama/commit/be38911b99a0b56b94728463d3b5e36dc92f11e8) | jmorganca |
| 2027-01-01 | [agent: keep finished tool results when a run stops early (#21166)](https://github.com/ollama/ollama/commit/f612236ef1493d313f1b44c3107ce43fbf87407e) | Kuang-xianxin |
| 2027-01-01 | [llm: share the code that streams llama-server replies (#21179)](https://github.com/ollama/ollama/commit/52cab9881bdfb4cf8d6482fd1f7b51266b94a608) | jmorganca |
| 2027-01-01 | [app/ui: center the update icon in the sidebar (#21181)](https://github.com/ollama/ollama/commit/8e05546381f1dc832ad30391ee1462ce1ddc824e) | jmorganca |
| 2026-12-31 | [app/ui: keep unsaved edits when follow-up messages arrive (#21177)](https://github.com/ollama/ollama/commit/5e433ac517daaf148633522b8d61440f9239f6b1) | rishabhhgit |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
