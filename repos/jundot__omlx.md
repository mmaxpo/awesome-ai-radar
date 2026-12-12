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
| ⭐ **Stars** | 25.6k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [583](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 82% · Swift 7% · HTML 5% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-11 (yesterday) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 103.9 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) — 0.8.6rc1
<sub>2026-12-07 · 5d ago</sub>

> **oMLX 0.8.6rc1**
> > This is a release candidate. If you need a stable release, please use [oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5).
> oMLX 0.8.6rc1 adds DFlash for Qwen4-35B-A3B, which decodes up to 44% faster than Lightning MTP did in 0.8.5. Qwen4 and Qwen3.8-Flash-Next also decode faster when several long requests run at once, and Kimi K3.1 Pro and an HTTPS listener are new.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos15-sequoia.dmg)
> **DFlash for Qwen4**
> Qwen4-35B-A3B now works with DFlash and the `RadixArk/Qwen4-35B-A3B-Dflash2` drafter (#6059, @avifenesh in #5941, @dkrisman in #6074). It decodes up to 44% faster than Lightning MTP did in 0.8.5, most of all with one to four requests at a time.
> …

### [v0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5) — 0.8.5
<sub>2026-12-04 · 8d ago</sub>

> **oMLX 0.8.5**
> > **Using 0.8.5rc1 or rc2 on macOS 26?** An updater bug in those builds stops the in-app update at "Could not mount DMG", so please download the [macOS 26 / 27 DMG](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos26-27.dmg) and install it by hand.
> oMLX 0.8.5 adds Qwen4 support and an experimental Transformers engine for models that have no MLX port yet. It also makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster, and long prompts take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5" src="https://github.com/user-attachments/assets/5d7747c4-99da-4f94-a917-6d777a1bb36d" />
> **Qwen4**
> …

### [v0.8.5rc2](https://github.com/jundot/omlx/releases/tag/v0.8.5rc2) — 0.8.5rc2
<sub>2026-12-03 · 9d ago</sub>

> **oMLX 0.8.5rc2**
> > This is a hotfix release candidate that fixes #5898 in 0.8.5rc1. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose).
> > If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5rc2 adds an experimental Transformers engine for models that have no MLX port yet, and makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster. Long prompts also take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5rc1" src="https://github.com/user-attachments/assets/0324539a-594b-4444-9603-d942478e1187" />
> …

### [v0.8.5rc1](https://github.com/jundot/omlx/releases/tag/v0.8.5rc1) — 0.8.5rc1
<sub>2026-12-03 · 9d ago</sub>

> **oMLX 0.8.5rc1**
> > **A hotfix, [oMLX 0.8.5rc2](https://github.com/jundot/omlx/releases/tag/v0.8.5rc2), is out. Please use it instead of rc1.** The download links below get rc2.
> > If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5rc1 adds an experimental Transformers engine for models that have no MLX port yet, and makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster. Long prompts also take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5rc1" src="https://github.com/user-attachments/assets/0324539a-594b-4444-9603-d942478e1187" />
> …

### [v0.8.5.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.5.dev1) — 0.8.5.dev1
<sub>2026-11-28 · 14d ago</sub>

> **oMLX 0.8.5.dev1**
> > This is a development release. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5.dev1 adds ERNIE 5.5 Flash Preview and makes Inkling 2 Mini faster when two long requests run at once.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5.dev1/oMLX-0.8.5.dev1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5.dev1/oMLX-0.8.5.dev1-macos15-sequoia.dmg)
> **ERNIE 5.5 Flash Preview**
> oMLX now runs ERNIE 5.5 Flash Preview straight from Baidu's FP4 and FP8 releases, with no conversion. Lightning MTP uses the bundled DSpark draft head, and long prompts prefill without running out of memory (#5720, with fixes from @arfung in #5656). oQ can build it too, including oQh below oQ4 (#5726). Turn on Trust Remote Code for this model, because its chat template ships as code in the model repository.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [perf(dflash): choose the verify depth on the GPU and widen blocks by …](https://github.com/jundot/omlx/commit/5872dbca35ec1f74e64229e7c0caa9c8f33b6c2f) | jundot |
| 2026-12-11 | [fix(ocr,scheduler): configure paddleocr_vl defaults and guard detoken…](https://github.com/jundot/omlx/commit/e0053ae16b14022e1a4f89249a773f0a3b7466e9) | gonokie |
| 2026-12-11 | [perf(dflash): verify deeper on draft blocks the drafter is sure of (#…](https://github.com/jundot/omlx/commit/8460f8d214839fcd9a0144838decec63be44ace2) | jundot |
| 2026-12-11 | [fix(moe-offload): support flat text-only checkpoint prefix for qwen4_…](https://github.com/jundot/omlx/commit/6275a3e70d1c497ddecaf035eff830f54af78d6c) | gonokie |
| 2026-12-11 | [fix(web): mount chat message blocks only for their role (#6320)](https://github.com/jundot/omlx/commit/80d04f594587a2abcf342f405c066719c785b738) | ngutech21 |
| 2026-12-11 | [perf(oq): feed oQh search helpers from a shared chunk queue (#6304)](https://github.com/jundot/omlx/commit/7adb28e73581ce5ba5ef06e658f6b03e2b65b769) | zviratko |
| 2026-12-11 | [Support exact text spans from d1 in System One (#6302)](https://github.com/jundot/omlx/commit/0540879290e1e5a21c5eba44ba3e0c9d547e4fe7) | achembarpu |
| 2026-12-11 | [feat(logging): add a setting to keep logs off the disk (#6301)](https://github.com/jundot/omlx/commit/f5112419af4fae647a94e15f9db5dd28e668901a) | ngutech21 |
| 2026-12-11 | [fix(cache): persist SSD cache read order across restarts (#6305)](https://github.com/jundot/omlx/commit/21407300e4981961b50c253910026153be854907) | ngutech21 |
| 2026-12-11 | [feat(api): support logit_bias on chat and text completions (#6285)](https://github.com/jundot/omlx/commit/81b34d5a88be37c18957056d99f3c3ec13e19507) | danieljvdm |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
