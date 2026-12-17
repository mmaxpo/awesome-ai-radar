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
| ⭐ **Stars** | 25.9k |
| 🍴 **Forks** | 2.5k |
| 🐞 **Open issues + PRs** | [578](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 82% · Swift 7% · HTML 5% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 108.0 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) — 0.8.6rc2
<sub>2026-12-13 · 3d ago</sub>

> **oMLX 0.8.6rc2**
> > This is a release candidate. If you need a stable release, please use [oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5).
> oMLX 0.8.6rc2 brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes DFlash faster on five model families. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.6rc2/oMLX-0.8.6rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.6rc2/oMLX-0.8.6rc2-macos15-sequoia.dmg)
> These notes cover what changed since [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1), which added DFlash for Qwen4, faster multi-request decoding, Kimi K3.1 Pro and HTTPS.
> <img width="2400" height="1350" alt="omlx_0 8 6rc2_page1" src="https://github.com/user-attachments/assets/859d3261-6108-47d2-8857-650c18c59f65" />
> …

### [v0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) — 0.8.6rc1
<sub>2026-12-07 · 10d ago</sub>

> **oMLX 0.8.6rc1**
> > This is a release candidate. If you need a stable release, please use [oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5).
> oMLX 0.8.6rc1 adds DFlash for Qwen4-35B-A3B, which decodes up to 44% faster than Lightning MTP did in 0.8.5. Qwen4 and Qwen3.8-Flash-Next also decode faster when several long requests run at once, and Kimi K3.1 Pro and an HTTPS listener are new.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos15-sequoia.dmg)
> **DFlash for Qwen4**
> Qwen4-35B-A3B now works with DFlash and the `RadixArk/Qwen4-35B-A3B-Dflash2` drafter (#6059, @avifenesh in #5941, @dkrisman in #6074). It decodes up to 44% faster than Lightning MTP did in 0.8.5, most of all with one to four requests at a time.
> …

### [v0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5) — 0.8.5
<sub>2026-12-04 · 13d ago</sub>

> **oMLX 0.8.5**
> > **Using 0.8.5rc1 or rc2 on macOS 26?** An updater bug in those builds stops the in-app update at "Could not mount DMG", so please download the [macOS 26 / 27 DMG](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos26-27.dmg) and install it by hand.
> oMLX 0.8.5 adds Qwen4 support and an experimental Transformers engine for models that have no MLX port yet. It also makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster, and long prompts take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5" src="https://github.com/user-attachments/assets/5d7747c4-99da-4f94-a917-6d777a1bb36d" />
> **Qwen4**
> …

### [v0.8.5rc2](https://github.com/jundot/omlx/releases/tag/v0.8.5rc2) — 0.8.5rc2
<sub>2026-12-03 · 13d ago</sub>

> **oMLX 0.8.5rc2**
> > This is a hotfix release candidate that fixes #5898 in 0.8.5rc1. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose).
> > If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5rc2 adds an experimental Transformers engine for models that have no MLX port yet, and makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster. Long prompts also take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5rc1" src="https://github.com/user-attachments/assets/0324539a-594b-4444-9603-d942478e1187" />
> …

### [v0.8.5rc1](https://github.com/jundot/omlx/releases/tag/v0.8.5rc1) — 0.8.5rc1
<sub>2026-12-03 · 14d ago</sub>

> **oMLX 0.8.5rc1**
> > **A hotfix, [oMLX 0.8.5rc2](https://github.com/jundot/omlx/releases/tag/v0.8.5rc2), is out. Please use it instead of rc1.** The download links below get rc2.
> > If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5rc1 adds an experimental Transformers engine for models that have no MLX port yet, and makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster. Long prompts also take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5rc1" src="https://github.com/user-attachments/assets/0324539a-594b-4444-9603-d942478e1187" />
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [fix(mac): avoid a false hidden icon warning when the menu bar auto-hi…](https://github.com/jundot/omlx/commit/7415c4e2a4a37998e82cafa733df90100be2cb5d) | sudo-holla |
| 2026-12-17 | [fix(scheduler): match media turns to pending stores by key-aware prefix](https://github.com/jundot/omlx/commit/d0f6124b6df5cfc682cfb36bee7bd0731a7beebf) | jundot |
| 2026-12-17 | [fix(chat): route tool-result images to the vlm as a user message (#6056)](https://github.com/jundot/omlx/commit/d2d8731d2724d23358cb5212003daac4cb65a75e) | jundot |
| 2026-12-17 | [fix(deepseek_v41): encode control-token text in messages as plain tex…](https://github.com/jundot/omlx/commit/b439c088a89a15f8d0d8b0fd846b9e0bcd1d894a) | jundot |
| 2026-12-17 | [feat(oq): measure layer sensitivity by how planned bits change the ou…](https://github.com/jundot/omlx/commit/72225579ed217502f81bfe1a3f3232ba002d037a) | jundot |
| 2026-12-17 | [feat(web): load and unload models from the Model Manager](https://github.com/jundot/omlx/commit/f5a95f153b1e7aa6239e397fa771baf90ac5facc) | jundot |
| 2026-12-17 | [fix(qwen4): support affine4/affine8 KV cache quantization on QSA laye…](https://github.com/jundot/omlx/commit/28ac72e4eb92eee28991362a3fa13b118d7c35d1) | stereosurfer |
| 2026-12-17 | [perf(qwen4): accelerate long batched QSA beyond the Metal selector li…](https://github.com/jundot/omlx/commit/406242b786a6789b593df09bf18db5f225fdb7b1) | suntp |
| 2026-12-17 | [fix(cache): stop a shared cache dir from poisoning DeepSeek V4.1 pref…](https://github.com/jundot/omlx/commit/1dae1402ddbb6226733c1f7bdeee21bad5df8219) | junmo-kim |
| 2026-12-17 | [feat(embedding): accept video items for EmbeddingGemma 2 (#6466)](https://github.com/jundot/omlx/commit/9eb8aad75f0b83a23cc0357750a2bf4a16149f48) | dima6312 |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
