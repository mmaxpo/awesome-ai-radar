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
| 🐞 **Open issues + PRs** | [437](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 82% · Swift 8% · HTML 5% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.5.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.5.dev1) — 2026-11-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 101.1 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.5.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.5.dev1) — 0.8.5.dev1
<sub>2026-11-28 · 2d ago</sub>

> **oMLX 0.8.5.dev1**
> > This is a development release. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5.dev1 adds ERNIE 5.5 Flash Preview and makes Inkling 2 Mini faster when two long requests run at once.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5.dev1/oMLX-0.8.5.dev1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5.dev1/oMLX-0.8.5.dev1-macos15-sequoia.dmg)
> **ERNIE 5.5 Flash Preview**
> oMLX now runs ERNIE 5.5 Flash Preview straight from Baidu's FP4 and FP8 releases, with no conversion. Lightning MTP uses the bundled DSpark draft head, and long prompts prefill without running out of memory (#5720, with fixes from @arfung in #5656). oQ can build it too, including oQh below oQ4 (#5726). Turn on Trust Remote Code for this model, because its chat template ships as code in the model repository.
> …

### [v0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4) — 0.8.4
<sub>2026-11-26 · 4d ago</sub>

> **oMLX 0.8.4**
> oMLX 0.8.4 makes Inkling 2 Mini much faster, adds LoopCD decoding for it, and speeds up DeepSeek V4.1 when several requests run at once. Inkling 2 Mini prefills 51-124% faster than in 0.8.3, decodes twice as fast at 128K, and now runs Lightning MTP for concurrent requests.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.4/oMLX-0.8.4-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.4/oMLX-0.8.4-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="omlx_084_p1" src="https://github.com/user-attachments/assets/215da783-8bbf-4465-a82b-39b3aeefe103" />
> **Faster Inkling 2 Mini**
> Inkling 2 Mini prefills 51-124% faster than in 0.8.3, decodes 42% faster on a short prompt and twice as fast at 128K. Lightning MTP now also runs when two or more requests decode together, so two requests at once get 2.6x the total speed (#5674). Most of the gain comes from new fused Metal kernels for attention, experts and the loop layers, and M1 and M2 Macs with Float16 Activations get faster expert kernels too.
> …

### [v0.8.3](https://github.com/jundot/omlx/releases/tag/v0.8.3) — 0.8.3
<sub>2026-11-22 · 7d ago</sub>

> **oMLX 0.8.3**
> oMLX 0.8.3 is an optimization release for Inkling 2 Mini and the Hy4 family, which got day-0 support in 0.8.1. Inkling 2 Mini prefills about 20% faster and decodes 10-13% faster, Hy4 Flash starts answering sooner and needs less memory, and Claude Code's web search now works with local models.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.3/oMLX-0.8.3-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.3/oMLX-0.8.3-macos15-sequoia.dmg)
> **Faster Inkling 2 Mini**
> Inkling 2 Mini prefills about 20% faster and decodes 10-13% faster than in 0.8.2 (#5538). Rewriting a file or other text from the context is more than twice as fast, as Lightning MTP can now copy up to 15 tokens at a time from it (#5528). A long context also needs about a sixth of the KV memory, 18 -> 3 GB at 98K tokens (-83%) (@masterfasa in #5505).
> > Inkling-2-Mini-oQ4e-mtp, Lightning MTP on, temperature 1.0, on M5 Max. The file rewrite row is on M3 Ultra and compares before and after #5528.
> …

### [v0.8.2](https://github.com/jundot/omlx/releases/tag/v0.8.2) — 0.8.2
<sub>2026-11-21 · 9d ago</sub>

> > **Hotfix release:** Fixes wrong click positions on screenshots with Qwen3.8 Flash-Next (#5474). Everything else is the same as 0.8.1.
> **oMLX 0.8.2**
> oMLX 0.8.2 adds Hy4, Hy4-flash and Inkling 2 Mini, lets you apply a LoRA adapter from a model's settings, and makes MTP verify on M5, GLM-5.3 with several requests and new questions on a cached document faster.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.2/oMLX-0.8.2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.2/oMLX-0.8.2-macos15-sequoia.dmg)
> **New Models: Hy4, Hy4-flash and Inkling 2 Mini**
> Tencent's Hy4 and Hy4-flash run with image input, Lightning MTP and oQ/oQh, and their FP8 releases load as is (#5463). Lightning MTP takes Hy4-flash FP8 from 23.1 to 37.7 tok/s at 32K (+63%). Ready-made oQ4h builds are [Jundot/Hy4-flash-oQ4h-mtp](https://huggingface.co/Jundot/Hy4-flash-oQ4h-mtp) (132 GB) and [Jundot/Hy4-oQ4h-mtp](https://huggingface.co/Jundot/Hy4-oQ4h-mtp) (452 GB).
> …

### [v0.8.1](https://github.com/jundot/omlx/releases/tag/v0.8.1) — 0.8.1
<sub>2026-11-21 · 9d ago</sub>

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
| 2026-11-30 | [perf: compile the DSA index score kernel once per head count](https://github.com/jundot/omlx/commit/1862bd1749ee6af9b184340a723bac3457b9b83c) | jundot |
| 2026-11-30 | [fix(prefill): split a throttled span evenly instead of leaving a stub…](https://github.com/jundot/omlx/commit/9fed1dde8ab2eff888761ceb3216d1e5859d5cab) | avifenesh |
| 2026-11-30 | [fix(scheduler): read a cold SSD prefix before admitting its request (…](https://github.com/jundot/omlx/commit/4569d23fd5ffab16acd3c1bee781bef267b13d34) | zviratko |
| 2026-11-30 | [perf(gemma3): reduce time to first token for 4-bit Gemma 3 12B on M1 …](https://github.com/jundot/omlx/commit/6d4b7d534ec4040ca3fbbdf84d378608c79da334) | lclarko |
| 2026-11-30 | [test(deepseek_v41): pass verify to the undeduped Engram stub](https://github.com/jundot/omlx/commit/30fd7bb6087d571133314ad16e7322dd3fc8cb57) | jundot |
| 2026-11-30 | [perf(cache): reserve decode headroom for long-prompt KV caches (#5615)](https://github.com/jundot/omlx/commit/c71f4ebfa98cd11d9402462aaab8aff2e2d54ce6) | iggerask |
| 2026-11-30 | [fix(web): drop the focus ring on autofocused dialog titles (#5778)](https://github.com/jundot/omlx/commit/66013b3fa0da7316ef3c5c95547112942ad44990) | stellarsailor |
| 2026-11-30 | [fix(web): raise the last light-theme text to WCAG AA (#4734)](https://github.com/jundot/omlx/commit/e607ee342454efd3205314dea1c792f7e5bd2fa5) | LXD-8 |
| 2026-11-30 | [fix(cluster): accept a host key type the address is not pinned with (…](https://github.com/jundot/omlx/commit/3d25275cacad401adee365bf3689008081fa3d2b) | monroewilliams |
| 2026-11-30 | [feat(moe-offload): stream oQh routed experts on DeepSeek V4.1 (#5671)](https://github.com/jundot/omlx/commit/02ccda378d70b17536ccd71045f16f24ded9208c) | williamxie1989 |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
