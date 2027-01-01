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
| ⭐ **Stars** | 26.7k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [714](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 83% · Swift 7% · HTML 4% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.10.dev2](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev2) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 120.8 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.10.dev2](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev2) — 0.8.10.dev2
<sub>2026-12-30 · yesterday</sub>

> **oMLX 0.8.10.dev2**
> > This is a development release. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9).
> oMLX 0.8.10.dev2 speeds up Qwen4, DeepSeek V4.1 Flash and NemoChonk, and cuts the wait for long prompts with MoE Expert Offload. It also writes less to the SSD cache and fixes a GPU hang with Qwen4 on M2 Macs. These are the changes since [0.8.10.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev1).
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.10.dev2/oMLX-0.8.10.dev2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.10.dev2/oMLX-0.8.10.dev2-macos15-sequoia.dmg)
> **Faster Qwen4, DeepSeek V4.1 Flash and NemoChonk**
> **Qwen4** stays fast in very long chats, with up to 31% faster decoding at 1M tokens. Short chats with Lightning MTP gain up to 11% (@dennis777 in #7133, #7134, #7136, #7157).
> …

### [v0.8.10.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev1) — 0.8.10.dev1
<sub>2026-12-27 · 4d ago</sub>

> **oMLX 0.8.10.dev1**
> > This is a development release. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9).
> oMLX 0.8.10.dev1 speeds up Qwen4, DeepSeek V4.1 Flash and Muse Glimmer, and runs MoE models that stream their experts from the SSD about 1.5x faster.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.10.dev1/oMLX-0.8.10.dev1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.10.dev1/oMLX-0.8.10.dev1-macos15-sequoia.dmg)
> **Faster decoding and prefill**
> **Qwen4** runs four requests up to 57% faster, and M2 Macs read prompts 28% faster (#6955, #6956, #7061).
> …

### [v0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9) — 0.8.9
<sub>2026-12-23 · 9d ago</sub>

> **oMLX 0.8.9**
> oMLX 0.8.9 brings Prefill Accelerator V2, which makes prefill 1.9x faster with the same 10 GB GPU. Muse Glimmer and Qwen4 decode faster, most of all with several requests at once, and long sessions need less memory.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.9/oMLX-0.8.9-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.9/oMLX-0.8.9-macos15-sequoia.dmg)
> https://github.com/user-attachments/assets/f67e9a3f-0784-4005-890e-cc34f9456a7b
> **Prefill Accelerator V2**
> One 10 GB NVIDIA GPU is enough, even for a 100 GB model. Put it in a PC next to your Mac, and it takes over a big part of reading your long prompts.
> …

### [v0.8.8](https://github.com/jundot/omlx/releases/tag/v0.8.8) — 0.8.8
<sub>2026-12-21 · 10d ago</sub>

> **oMLX 0.8.8**
> oMLX 0.8.8 is a short follow-up to 0.8.7. It makes Mistral 5 NemoChonk and Muse Glimmer faster and more stable, cuts NemoChonk Flash memory by 30 GB, and lets one loaded model switch LoRA adapters per request.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.8/oMLX-0.8.8-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.8/oMLX-0.8.8-macos15-sequoia.dmg)
> **Mistral 5 NemoChonk**
> NemoChonk Nano decodes faster on every Mac. M1 to M4 Macs get their own fast kernels for decode and prefill, and two requests at once now share Lightning MTP (@onthehub97 in #6729).
> > NemoChonk Nano oQ4e, Lightning MTP, sampled, decode tok/s, mean of 2 runs, before and after #6729.
> …

### [v0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7) — 0.8.7
<sub>2026-12-18 · 13d ago</sub>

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
| 2027-01-01 | [perf(ane): overlap two Qwen4 prompt chunks on the ANE (#6808)](https://github.com/jundot/omlx/commit/2b73d25a70190e76044f9fb7cf82dd0d2a2f9d78) | onthehub97 |
| 2027-01-01 | [fix(qwen4): read QSA keys and values by their strides](https://github.com/jundot/omlx/commit/403fda7a7b544c1681d3f3f9b4c0d0a7f6895bce) | jundot |
| 2027-01-01 | [perf(oq): square dense imatrix activations in MLX (#7301)](https://github.com/jundot/omlx/commit/eb41a162ad620e60eed35b051ad0875a3911ce60) | MyCometG3 |
| 2027-01-01 | [fix(moe-offload): free memory on every expert slot release (#7363)](https://github.com/jundot/omlx/commit/ad5c4701964b4e486fcee85e80a4eccf1f3a7af4) | nonpapfif |
| 2027-01-01 | [fix(deepseek_v41): free memory when restored expert slots are release…](https://github.com/jundot/omlx/commit/117368315d72a4af7a0827e8686efb1f327cf784) | nonpapfif |
| 2027-01-01 | [feat(splash): serve Mistral 5 Nano MLX checkpoints through Splash 1.9…](https://github.com/jundot/omlx/commit/310bb688d1311ad0515625ff8cfd137019603043) | DominicVonk |
| 2027-01-01 | [feat(qwen4): run Agnes 3.1 Pro on the Qwen4-Exp path (#7385)](https://github.com/jundot/omlx/commit/6f9defff41bcbd84f3a571a32709322354e3e80a) | jundot |
| 2027-01-01 | [fix(turboquant): persist K/V head dimensions for SSD cache restore (#…](https://github.com/jundot/omlx/commit/71567e04d91de3264d61753ef5452baaf79e8584) | UnderLotus |
| 2027-01-01 | [fix(engine-pool): wire model memory before the weights load (#5550) (…](https://github.com/jundot/omlx/commit/2029f5ed3f11c9c4e8ab0a5d4c19038f431127bb) | jundot |
| 2026-12-31 | [perf(deepseek_v41): decode a single request about 14% faster on M5 (#…](https://github.com/jundot/omlx/commit/5883092a15e1fe3350fd14203a86d7b0daf5e2a9) | jundot |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
