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
| ⭐ **Stars** | 24.2k |
| 🍴 **Forks** | 2.3k |
| 🐞 **Open issues + PRs** | [412](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 82% · Swift 8% · HTML 5% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.5.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.5.dev1) — 2026-11-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 104.2 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.5.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.5.dev1) — 0.8.5.dev1
<sub>2026-11-28 · 4d ago</sub>

> **oMLX 0.8.5.dev1**
> > This is a development release. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5.dev1 adds ERNIE 5.5 Flash Preview and makes Inkling 2 Mini faster when two long requests run at once.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5.dev1/oMLX-0.8.5.dev1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5.dev1/oMLX-0.8.5.dev1-macos15-sequoia.dmg)
> **ERNIE 5.5 Flash Preview**
> oMLX now runs ERNIE 5.5 Flash Preview straight from Baidu's FP4 and FP8 releases, with no conversion. Lightning MTP uses the bundled DSpark draft head, and long prompts prefill without running out of memory (#5720, with fixes from @arfung in #5656). oQ can build it too, including oQh below oQ4 (#5726). Turn on Trust Remote Code for this model, because its chat template ships as code in the model repository.
> …

### [v0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4) — 0.8.4
<sub>2026-11-26 · 6d ago</sub>

> **oMLX 0.8.4**
> oMLX 0.8.4 makes Inkling 2 Mini much faster, adds LoopCD decoding for it, and speeds up DeepSeek V4.1 when several requests run at once. Inkling 2 Mini prefills 51-124% faster than in 0.8.3, decodes twice as fast at 128K, and now runs Lightning MTP for concurrent requests.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.4/oMLX-0.8.4-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.4/oMLX-0.8.4-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="omlx_084_p1" src="https://github.com/user-attachments/assets/215da783-8bbf-4465-a82b-39b3aeefe103" />
> **Faster Inkling 2 Mini**
> Inkling 2 Mini prefills 51-124% faster than in 0.8.3, decodes 42% faster on a short prompt and twice as fast at 128K. Lightning MTP now also runs when two or more requests decode together, so two requests at once get 2.6x the total speed (#5674). Most of the gain comes from new fused Metal kernels for attention, experts and the loop layers, and M1 and M2 Macs with Float16 Activations get faster expert kernels too.
> …

### [v0.8.3](https://github.com/jundot/omlx/releases/tag/v0.8.3) — 0.8.3
<sub>2026-11-22 · 10d ago</sub>

> **oMLX 0.8.3**
> oMLX 0.8.3 is an optimization release for Inkling 2 Mini and the Hy4 family, which got day-0 support in 0.8.1. Inkling 2 Mini prefills about 20% faster and decodes 10-13% faster, Hy4 Flash starts answering sooner and needs less memory, and Claude Code's web search now works with local models.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.3/oMLX-0.8.3-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.3/oMLX-0.8.3-macos15-sequoia.dmg)
> **Faster Inkling 2 Mini**
> Inkling 2 Mini prefills about 20% faster and decodes 10-13% faster than in 0.8.2 (#5538). Rewriting a file or other text from the context is more than twice as fast, as Lightning MTP can now copy up to 15 tokens at a time from it (#5528). A long context also needs about a sixth of the KV memory, 18 -> 3 GB at 98K tokens (-83%) (@masterfasa in #5505).
> > Inkling-2-Mini-oQ4e-mtp, Lightning MTP on, temperature 1.0, on M5 Max. The file rewrite row is on M3 Ultra and compares before and after #5528.
> …

### [v0.8.2](https://github.com/jundot/omlx/releases/tag/v0.8.2) — 0.8.2
<sub>2026-11-21 · 12d ago</sub>

> > **Hotfix release:** Fixes wrong click positions on screenshots with Qwen3.8 Flash-Next (#5474). Everything else is the same as 0.8.1.
> **oMLX 0.8.2**
> oMLX 0.8.2 adds Hy4, Hy4-flash and Inkling 2 Mini, lets you apply a LoRA adapter from a model's settings, and makes MTP verify on M5, GLM-5.3 with several requests and new questions on a cached document faster.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.2/oMLX-0.8.2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.2/oMLX-0.8.2-macos15-sequoia.dmg)
> **New Models: Hy4, Hy4-flash and Inkling 2 Mini**
> Tencent's Hy4 and Hy4-flash run with image input, Lightning MTP and oQ/oQh, and their FP8 releases load as is (#5463). Lightning MTP takes Hy4-flash FP8 from 23.1 to 37.7 tok/s at 32K (+63%). Ready-made oQ4h builds are [Jundot/Hy4-flash-oQ4h-mtp](https://huggingface.co/Jundot/Hy4-flash-oQ4h-mtp) (132 GB) and [Jundot/Hy4-oQ4h-mtp](https://huggingface.co/Jundot/Hy4-oQ4h-mtp) (452 GB).
> …

### [v0.8.1](https://github.com/jundot/omlx/releases/tag/v0.8.1) — 0.8.1
<sub>2026-11-21 · 12d ago</sub>

> **oMLX 0.8.1**
> oMLX 0.8.1 adds Hy4, Hy4-flash and Inkling 2 Mini, lets you apply a LoRA adapter from a model's settings, and makes MTP verify on M5, GLM-5.3 with several requests and new questions on a cached document faster.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.1/oMLX-0.8.1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.1/oMLX-0.8.1-macos15-sequoia.dmg)
> **New Models: Hy4, Hy4-flash and Inkling 2 Mini**
> Tencent's Hy4 and Hy4-flash run with image input, Lightning MTP and oQ/oQh, and their FP8 releases load as is (#5463). Lightning MTP takes Hy4-flash FP8 from 23.1 to 37.7 tok/s at 32K (+63%). Ready-made oQ4h builds are [Jundot/Hy4-flash-oQ4h-mtp](https://huggingface.co/Jundot/Hy4-flash-oQ4h-mtp) (132 GB) and [Jundot/Hy4-oQ4h-mtp](https://huggingface.co/Jundot/Hy4-oQ4h-mtp) (452 GB).
> > M3 Ultra 512GB, 32K prompt, Lightning MTP on. MTP decode moves with draft acceptance, so single runs can differ.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [fix(updater): mount the release DMG with diskutil, not hdiutil (#5861)](https://github.com/jundot/omlx/commit/86b6f85e6e048c34d6f1a77cdf67f0c43a32dc86) | joshuaswarren |
| 2026-12-03 | [i18n(zh): complete and align the Simplified Chinese catalogs (#5204)](https://github.com/jundot/omlx/commit/ef3caab9dd3f521c512d0286492e7bdd9dc37ffd) | LXD-8 |
| 2026-12-03 | [perf(moe): run the expert verify gather on 2-bit weights (#5838)](https://github.com/jundot/omlx/commit/07437222c058d6c96221bb2623acb97e55767408) | joshuaswarren |
| 2026-12-03 | [perf(splash): detect startup readiness sooner (#5832)](https://github.com/jundot/omlx/commit/00e28f105fba75822e3fe495e53c185ffd6b6c3f) | oddmundleikvoll |
| 2026-12-03 | [fix(server): report OCR generation limits in model status (#5870)](https://github.com/jundot/omlx/commit/023ddf3dbd1df961bcb46e8b18751313025d39d9) | Atishay8192261 |
| 2026-12-03 | [fix(thinking): see a reopened reasoning block when the tokenizer has …](https://github.com/jundot/omlx/commit/5e90d59bb1b4263d667f01de504e993f4f9e7b6f) | anatolykoptev |
| 2026-12-03 | [fix(prefill-helper): let the helper Mac dismiss a stale host card wit…](https://github.com/jundot/omlx/commit/9eb22a988053ca9b09642c698fcba5397ee333dd) | jundot |
| 2026-12-03 | [fix(prefill-helper): tell the old helper Mac when no model uses it an…](https://github.com/jundot/omlx/commit/aca53afc5a4efa5773c47e6f91fdd72bf804b2d0) | joshuaswarren |
| 2026-12-03 | [perf(moe): run the one-token routed decode on 3-bit weights (#5837)](https://github.com/jundot/omlx/commit/8c99ca3cf0e6d2d05d715efbb963c1b3d8eea6f9) | joshuaswarren |
| 2026-12-03 | [fix(server): answer a dead MTLCompilerService with an actionable 503 …](https://github.com/jundot/omlx/commit/323442a7453f54d8459f6d4fe6c266b3b4a234be) | joshuaswarren |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
