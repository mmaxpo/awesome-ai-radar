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
| ⭐ **Stars** | 192.1k |
| 🍴 **Forks** | 20.1k |
| 🐞 **Open issues + PRs** | [5.3k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 92% · C 3% · TypeScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 105.2 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26)
<sub>2026-12-24 · 8d ago</sub>

> **What's Changed**
> * More reliable tool calling with Muse Glimmer 1.0 and 1.5 (#20728, #20855)
> * Faster responses in Claude Code on the MLX runner: the prompt cache is now kept when a client edits a reply before sending it back (#20855)
> * Faster streaming of long responses through the OpenAI-compatible Responses API (#20733)
> * `/v1/chat/completions` no longer returns an error when an earlier tool call has empty arguments (#20595)
> * Fixed the macOS install script failing to launch Ollama on some systems (#16640)
> …

### [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25)
<sub>2026-12-19 · 13d ago</sub>

> **What's Changed**
> * mlxrunner: draft the next block behind a lone verification by @jaingaurav in https://github.com/ollama/ollama/pull/20590
> * mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import by @jaingaurav in https://github.com/ollama/ollama/pull/20649
> * cmd: skip opening a browser for signin on headless Linux by @BruceMacD in https://github.com/ollama/ollama/pull/20662
> * mlxrunner: tokenize message text that spells a control token as text by @jaingaurav in https://github.com/ollama/ollama/pull/20661
> * llama.cpp: version bump b13494 by @pdevine in https://github.com/ollama/ollama/pull/20676
> …

### [v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24)
<sub>2026-12-17 · 14d ago</sub>

> **MolmoWeb2**
> Ai2's [molmoweb2](https://ollama.com/library/molmoweb2) is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.
> ```
> ollama pull molmoweb2:9b
> ```
> Note: MolmoWeb2 is a browser agent and runs through Ai2's Chrome extension. Setup steps are on the model page.
> …

### [v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23)
<sub>2026-12-14 · 17d ago</sub>

> **Nemotron 3.5 Decision 8B**
> NVIDIA's [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and scores for the questions you supply. It is a 7.2 GB download.
> ```
> ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"
> ```
> **Clef 2**
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 26d ago</sub>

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
| 2027-01-01 | [app: fix upgrades with Move to Applications on macOS (#21183)](https://github.com/ollama/ollama/commit/be38911b99a0b56b94728463d3b5e36dc92f11e8) | jmorganca |
| 2027-01-01 | [agent: keep finished tool results when a run stops early (#21166)](https://github.com/ollama/ollama/commit/f612236ef1493d313f1b44c3107ce43fbf87407e) | Kuang-xianxin |
| 2027-01-01 | [llm: share the code that streams llama-server replies (#21179)](https://github.com/ollama/ollama/commit/52cab9881bdfb4cf8d6482fd1f7b51266b94a608) | jmorganca |
| 2027-01-01 | [app/ui: center the update icon in the sidebar (#21181)](https://github.com/ollama/ollama/commit/8e05546381f1dc832ad30391ee1462ce1ddc824e) | jmorganca |
| 2026-12-31 | [app/ui: keep unsaved edits when follow-up messages arrive (#21177)](https://github.com/ollama/ollama/commit/5e433ac517daaf148633522b8d61440f9239f6b1) | rishabhhgit |
| 2026-12-31 | [cmd/tui: delete whole characters from the selector filter (#21162)](https://github.com/ollama/ollama/commit/df900543f53979f4835dbf0c91587c3e170b701e) | ssilistre |
| 2026-12-31 | [api: preserve JSON number precision in tool calls and schemas (#21174)](https://github.com/ollama/ollama/commit/854633e92621257a1561de05bb31749041980ecc) | jmorganca |
| 2026-12-31 | [app/ui: keep C#, .NET and names next to punctuation in chat titles (#…](https://github.com/ollama/ollama/commit/f7ee1777fd87db003952c5cd6ea9d7142d56b4e1) | iskhakovzak |
| 2026-12-31 | [app/ui: find phrases across inline Markdown formatting (#21170)](https://github.com/ollama/ollama/commit/968b8f9f975b499a9dc03ead0d45443593c5eff0) | rishabhhgit |
| 2026-12-31 | [app/ui: show diffs for approved edits outside the chat folder (#21175)](https://github.com/ollama/ollama/commit/a89900997afd4ff7cef4747a13e17eb2b0e557c4) | jmorganca |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
