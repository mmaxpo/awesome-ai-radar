# jundot/omlx

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/jundot/omlx)

> LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Local LLM server for Apple Silicon (batching + SSD cache) |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 26.6k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [680](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 83% · Swift 7% · HTML 4% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.10.dev2](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev2) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 113.8 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.10.dev2](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev2) — 0.8.10.dev2
<sub>2026-12-30 · today</sub>

> **oMLX 0.8.10.dev2**
> > This is a development release. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9).
> oMLX 0.8.10.dev2 speeds up Qwen4, DeepSeek V4.1 Flash and NemoChonk, and cuts the wait for long prompts with MoE Expert Offload. It also writes less to the SSD cache and fixes a GPU hang with Qwen4 on M2 Macs. These are the changes since [0.8.10.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev1).
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.10.dev2/oMLX-0.8.10.dev2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.10.dev2/oMLX-0.8.10.dev2-macos15-sequoia.dmg)
> **Faster Qwen4, DeepSeek V4.1 Flash and NemoChonk**
> **Qwen4** stays fast in very long chats, with up to 31% faster decoding at 1M tokens. Short chats with Lightning MTP gain up to 11% (@dennis777 in #7133, #7134, #7136, #7157).
> …

### [v0.8.10.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev1) — 0.8.10.dev1
<sub>2026-12-27 · 3d ago</sub>

> **oMLX 0.8.10.dev1**
> > This is a development release. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9).
> oMLX 0.8.10.dev1 speeds up Qwen4, DeepSeek V4.1 Flash and Muse Glimmer, and runs MoE models that stream their experts from the SSD about 1.5x faster.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.10.dev1/oMLX-0.8.10.dev1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.10.dev1/oMLX-0.8.10.dev1-macos15-sequoia.dmg)
> **Faster decoding and prefill**
> **Qwen4** runs four requests up to 57% faster, and M2 Macs read prompts 28% faster (#6955, #6956, #7061).
> …

### [v0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9) — 0.8.9
<sub>2026-12-23 · 8d ago</sub>

> **oMLX 0.8.9**
> oMLX 0.8.9 brings Prefill Accelerator V2, which makes prefill 1.9x faster with the same 10 GB GPU. Muse Glimmer and Qwen4 decode faster, most of all with several requests at once, and long sessions need less memory.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.9/oMLX-0.8.9-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.9/oMLX-0.8.9-macos15-sequoia.dmg)
> https://github.com/user-attachments/assets/f67e9a3f-0784-4005-890e-cc34f9456a7b
> **Prefill Accelerator V2**
> One 10 GB NVIDIA GPU is enough, even for a 100 GB model. Put it in a PC next to your Mac, and it takes over a big part of reading your long prompts.
> …

### [v0.8.8](https://github.com/jundot/omlx/releases/tag/v0.8.8) — 0.8.8
<sub>2026-12-21 · 9d ago</sub>

> **oMLX 0.8.8**
> oMLX 0.8.8 is a short follow-up to 0.8.7. It makes Mistral 5 NemoChonk and Muse Glimmer faster and more stable, cuts NemoChonk Flash memory by 30 GB, and lets one loaded model switch LoRA adapters per request.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.8/oMLX-0.8.8-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.8/oMLX-0.8.8-macos15-sequoia.dmg)
> **Mistral 5 NemoChonk**
> NemoChonk Nano decodes faster on every Mac. M1 to M4 Macs get their own fast kernels for decode and prefill, and two requests at once now share Lightning MTP (@onthehub97 in #6729).
> > NemoChonk Nano oQ4e, Lightning MTP, sampled, decode tok/s, mean of 2 runs, before and after #6729.
> …

### [v0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7) — 0.8.7
<sub>2026-12-18 · 12d ago</sub>

> > **Hotfix release:** Fixes NemoChonk using too much memory on long prompts in hot cache only mode (#6605), and maps its `reasoning_effort` to the levels the model knows (#6607). The rest of the notes are the same as 0.8.6.
> **oMLX 0.8.7**
> oMLX 0.8.7 adds Mistral 5 NemoChonk, brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes decoding faster with DFlash and with several requests at once. Requests that arrive together now share their prompt prefix. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos15-sequoia.dmg)
> These notes cover everything since [0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5). If you already run 0.8.6rc2, the new changes are under **Since 0.8.6rc2**. The full lists for the release candidates are in the [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) and [0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) notes.
> <img width="2400" height="1350" alt="image-1797598331584" src="https://github.com/user-attachments/assets/5fc6eec1-b608-47b3-9ba2-1ec41629fcbe" />
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [perf(deepseek_v41): decode a single request about 14% faster on M5 (#…](https://github.com/jundot/omlx/commit/5883092a15e1fe3350fd14203a86d7b0daf5e2a9) | jundot |
| 2026-12-31 | [fix(memory-guard): stop shrinking prefill chunks for buffers MLX can …](https://github.com/jundot/omlx/commit/8d0ed701df5ada84e64690a64a66702b28cc38a3) | jundot |
| 2026-12-31 | [fix(grammar): match JSON Schema patterns anywhere in the string (#7343)](https://github.com/jundot/omlx/commit/32c4dfb90939eb7568a0121886d3d874f2cdaed3) | jundot |
| 2026-12-31 | [fix(chat): keep focus in the message box while a reply streams (#7342)](https://github.com/jundot/omlx/commit/c70b03a50ca0b073baf903d478a26d2a9104022b) | jundot |
| 2026-12-30 | [chore: bump version to 0.8.10.dev2](https://github.com/jundot/omlx/commit/7c75ca6aca7a6b1f3b6abefaa29e199a911f692e) | jundot |
| 2026-12-30 | [test(downloads): remove a timing-dependent speed readout test](https://github.com/jundot/omlx/commit/8cf635deffd5f0bb3343324c70647552c95634d5) | jundot |
| 2026-12-30 | [perf(deepseek_v41): speed up long prompts, the first answer and concu…](https://github.com/jundot/omlx/commit/6df6c0ff326ec770a56cccf056f65308d278efe2) | jundot |
| 2026-12-30 | [fix(cache): don't drop the whole prefix when one SSD read fails (#7322)](https://github.com/jundot/omlx/commit/cb36b34f5e757ffdf5eb0d1e6e9140f3de54b504) | jundot |
| 2026-12-30 | [perf(deepseek_v4): stop recompiling the expert block builder for each…](https://github.com/jundot/omlx/commit/0e4c52acdd9eaa1484c76501e5ba41234f633f49) | wyanzhao |
| 2026-12-30 | [fix(qwen4): avoid a GPU hang on M2 before macOS 27 (#7321)](https://github.com/jundot/omlx/commit/73292345ef4923925b2cc2a5224f39ae57a5f1b7) | jundot |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
