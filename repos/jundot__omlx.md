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
| 🐞 **Open issues + PRs** | [651](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 83% · Swift 7% · HTML 4% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.10.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev1) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 114.6 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.10.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev1) — 0.8.10.dev1
<sub>2026-12-27 · 2d ago</sub>

> **oMLX 0.8.10.dev1**
> > This is a development release. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9).
> oMLX 0.8.10.dev1 speeds up Qwen4, DeepSeek V4.1 Flash and Muse Glimmer, and runs MoE models that stream their experts from the SSD about 1.5x faster.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.10.dev1/oMLX-0.8.10.dev1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.10.dev1/oMLX-0.8.10.dev1-macos15-sequoia.dmg)
> **Faster decoding and prefill**
> **Qwen4** runs four requests up to 57% faster, and M2 Macs read prompts 28% faster (#6955, #6956, #7061).
> …

### [v0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9) — 0.8.9
<sub>2026-12-23 · 7d ago</sub>

> **oMLX 0.8.9**
> oMLX 0.8.9 brings Prefill Accelerator V2, which makes prefill 1.9x faster with the same 10 GB GPU. Muse Glimmer and Qwen4 decode faster, most of all with several requests at once, and long sessions need less memory.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.9/oMLX-0.8.9-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.9/oMLX-0.8.9-macos15-sequoia.dmg)
> https://github.com/user-attachments/assets/f67e9a3f-0784-4005-890e-cc34f9456a7b
> **Prefill Accelerator V2**
> One 10 GB NVIDIA GPU is enough, even for a 100 GB model. Put it in a PC next to your Mac, and it takes over a big part of reading your long prompts.
> …

### [v0.8.8](https://github.com/jundot/omlx/releases/tag/v0.8.8) — 0.8.8
<sub>2026-12-21 · 8d ago</sub>

> **oMLX 0.8.8**
> oMLX 0.8.8 is a short follow-up to 0.8.7. It makes Mistral 5 NemoChonk and Muse Glimmer faster and more stable, cuts NemoChonk Flash memory by 30 GB, and lets one loaded model switch LoRA adapters per request.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.8/oMLX-0.8.8-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.8/oMLX-0.8.8-macos15-sequoia.dmg)
> **Mistral 5 NemoChonk**
> NemoChonk Nano decodes faster on every Mac. M1 to M4 Macs get their own fast kernels for decode and prefill, and two requests at once now share Lightning MTP (@onthehub97 in #6729).
> > NemoChonk Nano oQ4e, Lightning MTP, sampled, decode tok/s, mean of 2 runs, before and after #6729.
> …

### [v0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7) — 0.8.7
<sub>2026-12-18 · 11d ago</sub>

> > **Hotfix release:** Fixes NemoChonk using too much memory on long prompts in hot cache only mode (#6605), and maps its `reasoning_effort` to the levels the model knows (#6607). The rest of the notes are the same as 0.8.6.
> **oMLX 0.8.7**
> oMLX 0.8.7 adds Mistral 5 NemoChonk, brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes decoding faster with DFlash and with several requests at once. Requests that arrive together now share their prompt prefix. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos15-sequoia.dmg)
> These notes cover everything since [0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5). If you already run 0.8.6rc2, the new changes are under **Since 0.8.6rc2**. The full lists for the release candidates are in the [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) and [0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) notes.
> <img width="2400" height="1350" alt="image-1797598331584" src="https://github.com/user-attachments/assets/5fc6eec1-b608-47b3-9ba2-1ec41629fcbe" />
> …

### [v0.8.6](https://github.com/jundot/omlx/releases/tag/v0.8.6) — 0.8.6
<sub>2026-12-18 · 12d ago</sub>

> > **A hotfix, [oMLX 0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7), is out.** It fixes NemoChonk using too much memory on long prompts in hot cache only mode (#6605). The download links below get 0.8.7.
> **oMLX 0.8.6**
> oMLX 0.8.6 adds Mistral 5 NemoChonk, brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes decoding faster with DFlash and with several requests at once. Requests that arrive together now share their prompt prefix. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos15-sequoia.dmg)
> These notes cover everything since [0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5). If you already run 0.8.6rc2, the new changes are under **Since 0.8.6rc2**. The full lists for the release candidates are in the [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) and [0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) notes.
> <img width="2400" height="1350" alt="image-1797598331584" src="https://github.com/user-attachments/assets/5fc6eec1-b608-47b3-9ba2-1ec41629fcbe" />
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [fix(thinking): keep think tags inside tool-call arguments (#7064)](https://github.com/jundot/omlx/commit/99c5373074777d44068b765605f3611971a880bf) | nonpapfif |
| 2026-12-30 | [perf(mistral_large5): use the wide prefill step for offloaded NemoCho…](https://github.com/jundot/omlx/commit/aadf06ddda0a0541f6b01c62ece13fa135222c17) | jundot |
| 2026-12-30 | [fix(grammar): let thinking models reason before JSON output (#7231)](https://github.com/jundot/omlx/commit/f6916fb048f5bf881faa25a3cd96c77bacb6c322) | nonpapfif |
| 2026-12-30 | [feat(decision): support Perplexity Decider v1.3 (#7234)](https://github.com/jundot/omlx/commit/4d2cf8928fbe2d140780357279153a64357a3a83) | dialogbox |
| 2026-12-30 | [fix(muse_glimmer): stop mlx-lm's parser from turning quoted calls int…](https://github.com/jundot/omlx/commit/b42e59bb3db461912292df65620325f556c33c77) | jundot |
| 2026-12-30 | [perf(mtp): copy context drafts from JSON-escaped, line-numbered tool …](https://github.com/jundot/omlx/commit/bdefd3787cf2010a0bad722524100ae3b1b763cd) | zviratko |
| 2026-12-30 | [fix(scheduler): re-raise Metal command buffer errors when storing a f…](https://github.com/jundot/omlx/commit/4d8f387125bdbf89e0f12b8c9022e464aafb1b27) | jundot |
| 2026-12-30 | [feat(lora): allow DFlash with a LoRA adapter (#6973)](https://github.com/jundot/omlx/commit/57a2ab15746069d71311223dcd8c798c8c6a2694) | yoyo930021 |
| 2026-12-30 | [fix(moe-offload): prevent Metal timeouts when loading resident expert…](https://github.com/jundot/omlx/commit/055b539d5db1d162006b9e8136ef2d1aa5c4816b) | iggerask |
| 2026-12-30 | [feat(dory2): support Nemotron-Labs Dory2.0 4B (#7232)](https://github.com/jundot/omlx/commit/1def10786843196dc565338414154a8e4d548cc5) | wrknme |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
