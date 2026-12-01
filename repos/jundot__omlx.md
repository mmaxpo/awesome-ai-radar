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
| ⭐ **Stars** | 24.1k |
| 🍴 **Forks** | 2.2k |
| 🐞 **Open issues + PRs** | [442](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 82% · Swift 8% · HTML 5% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.5.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.5.dev1) — 2026-11-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 101.2 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.5.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.5.dev1) — 0.8.5.dev1
<sub>2026-11-28 · 3d ago</sub>

> **oMLX 0.8.5.dev1**
> > This is a development release. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5.dev1 adds ERNIE 5.5 Flash Preview and makes Inkling 2 Mini faster when two long requests run at once.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5.dev1/oMLX-0.8.5.dev1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5.dev1/oMLX-0.8.5.dev1-macos15-sequoia.dmg)
> **ERNIE 5.5 Flash Preview**
> oMLX now runs ERNIE 5.5 Flash Preview straight from Baidu's FP4 and FP8 releases, with no conversion. Lightning MTP uses the bundled DSpark draft head, and long prompts prefill without running out of memory (#5720, with fixes from @arfung in #5656). oQ can build it too, including oQh below oQ4 (#5726). Turn on Trust Remote Code for this model, because its chat template ships as code in the model repository.
> …

### [v0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4) — 0.8.4
<sub>2026-11-26 · 5d ago</sub>

> **oMLX 0.8.4**
> oMLX 0.8.4 makes Inkling 2 Mini much faster, adds LoopCD decoding for it, and speeds up DeepSeek V4.1 when several requests run at once. Inkling 2 Mini prefills 51-124% faster than in 0.8.3, decodes twice as fast at 128K, and now runs Lightning MTP for concurrent requests.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.4/oMLX-0.8.4-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.4/oMLX-0.8.4-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="omlx_084_p1" src="https://github.com/user-attachments/assets/215da783-8bbf-4465-a82b-39b3aeefe103" />
> **Faster Inkling 2 Mini**
> Inkling 2 Mini prefills 51-124% faster than in 0.8.3, decodes 42% faster on a short prompt and twice as fast at 128K. Lightning MTP now also runs when two or more requests decode together, so two requests at once get 2.6x the total speed (#5674). Most of the gain comes from new fused Metal kernels for attention, experts and the loop layers, and M1 and M2 Macs with Float16 Activations get faster expert kernels too.
> …

### [v0.8.3](https://github.com/jundot/omlx/releases/tag/v0.8.3) — 0.8.3
<sub>2026-11-22 · 9d ago</sub>

> **oMLX 0.8.3**
> oMLX 0.8.3 is an optimization release for Inkling 2 Mini and the Hy4 family, which got day-0 support in 0.8.1. Inkling 2 Mini prefills about 20% faster and decodes 10-13% faster, Hy4 Flash starts answering sooner and needs less memory, and Claude Code's web search now works with local models.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.3/oMLX-0.8.3-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.3/oMLX-0.8.3-macos15-sequoia.dmg)
> **Faster Inkling 2 Mini**
> Inkling 2 Mini prefills about 20% faster and decodes 10-13% faster than in 0.8.2 (#5538). Rewriting a file or other text from the context is more than twice as fast, as Lightning MTP can now copy up to 15 tokens at a time from it (#5528). A long context also needs about a sixth of the KV memory, 18 -> 3 GB at 98K tokens (-83%) (@masterfasa in #5505).
> > Inkling-2-Mini-oQ4e-mtp, Lightning MTP on, temperature 1.0, on M5 Max. The file rewrite row is on M3 Ultra and compares before and after #5528.
> …

### [v0.8.2](https://github.com/jundot/omlx/releases/tag/v0.8.2) — 0.8.2
<sub>2026-11-21 · 10d ago</sub>

> > **Hotfix release:** Fixes wrong click positions on screenshots with Qwen3.8 Flash-Next (#5474). Everything else is the same as 0.8.1.
> **oMLX 0.8.2**
> oMLX 0.8.2 adds Hy4, Hy4-flash and Inkling 2 Mini, lets you apply a LoRA adapter from a model's settings, and makes MTP verify on M5, GLM-5.3 with several requests and new questions on a cached document faster.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.2/oMLX-0.8.2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.2/oMLX-0.8.2-macos15-sequoia.dmg)
> **New Models: Hy4, Hy4-flash and Inkling 2 Mini**
> Tencent's Hy4 and Hy4-flash run with image input, Lightning MTP and oQ/oQh, and their FP8 releases load as is (#5463). Lightning MTP takes Hy4-flash FP8 from 23.1 to 37.7 tok/s at 32K (+63%). Ready-made oQ4h builds are [Jundot/Hy4-flash-oQ4h-mtp](https://huggingface.co/Jundot/Hy4-flash-oQ4h-mtp) (132 GB) and [Jundot/Hy4-oQ4h-mtp](https://huggingface.co/Jundot/Hy4-oQ4h-mtp) (452 GB).
> …

### [v0.8.1](https://github.com/jundot/omlx/releases/tag/v0.8.1) — 0.8.1
<sub>2026-11-21 · 10d ago</sub>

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
| 2026-12-01 | [ci(triage): warn not to force-push a PR closed for its TL;DR](https://github.com/jundot/omlx/commit/46ffb230cb289d8284c5754d315e623e87d71138) | jundot |
| 2026-12-01 | [fix(inkling2): keep shared-tile verify rows within M1/M2 threadgroup …](https://github.com/jundot/omlx/commit/9ca5fa7c892cf8d55f407105cbe2ddab030ffbfc) | jundot |
| 2026-12-01 | [perf(inkling2): fewer bytes in the prefill glue between the expert an…](https://github.com/jundot/omlx/commit/a35b5464c399653af6c8e7a78e84f474bb8159d9) | avifenesh |
| 2026-12-01 | [perf(engine): reuse the tokens of a long shared prompt prefix (#5325)](https://github.com/jundot/omlx/commit/a77aa9f1df73a787aac7a78062a862a9ad9586b5) | avifenesh |
| 2026-12-01 | [perf(gdn): keep the fused one-row in-projection weights once (#5452)](https://github.com/jundot/omlx/commit/5cbb9d071c43a2e98fcbc8d3cecb283972824f73) | avifenesh |
| 2026-12-01 | [perf(inkling2): 8-bit decode and verify attention on the tensor units…](https://github.com/jundot/omlx/commit/342c048c152345712a096cad203a118ba00249f9) | avifenesh |
| 2026-12-01 | [perf(inkling2): shared-tile verify with rows bit-identical to their d…](https://github.com/jundot/omlx/commit/5861a93973b446755387b66a1abb4227c1eaf37d) | avifenesh |
| 2026-12-01 | [perf(inkling2): 8-bit affine KV cache with decode and verify over the…](https://github.com/jundot/omlx/commit/0671282568810c5276779bf173eafaf3b83c15d1) | avifenesh |
| 2026-12-01 | [perf(prefill-helper): start helper prefills with short chunks (#5806)](https://github.com/jundot/omlx/commit/87d3c07f3c725c0bf68e15542d9f90e21e20ecde) | jundot |
| 2026-12-01 | [perf(glm_moe_dsa): faster sparse MLA prefill attention (#5805)](https://github.com/jundot/omlx/commit/842591c743c30b73117cdbcbb199965f6a96a18a) | jundot |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
