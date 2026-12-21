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
| ⭐ **Stars** | 26.1k |
| 🍴 **Forks** | 2.5k |
| 🐞 **Open issues + PRs** | [641](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 82% · Swift 7% · HTML 5% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 108.4 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7) — 0.8.7
<sub>2026-12-18 · 2d ago</sub>

> > **Hotfix release:** Fixes NemoChonk using too much memory on long prompts in hot cache only mode (#6605), and maps its `reasoning_effort` to the levels the model knows (#6607). The rest of the notes are the same as 0.8.6.
> **oMLX 0.8.7**
> oMLX 0.8.7 adds Mistral 5 NemoChonk, brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes decoding faster with DFlash and with several requests at once. Requests that arrive together now share their prompt prefix. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos15-sequoia.dmg)
> These notes cover everything since [0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5). If you already run 0.8.6rc2, the new changes are under **Since 0.8.6rc2**. The full lists for the release candidates are in the [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) and [0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) notes.
> <img width="2400" height="1350" alt="image-1797598331584" src="https://github.com/user-attachments/assets/5fc6eec1-b608-47b3-9ba2-1ec41629fcbe" />
> …

### [v0.8.6](https://github.com/jundot/omlx/releases/tag/v0.8.6) — 0.8.6
<sub>2026-12-18 · 3d ago</sub>

> > **A hotfix, [oMLX 0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7), is out.** It fixes NemoChonk using too much memory on long prompts in hot cache only mode (#6605). The download links below get 0.8.7.
> **oMLX 0.8.6**
> oMLX 0.8.6 adds Mistral 5 NemoChonk, brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes decoding faster with DFlash and with several requests at once. Requests that arrive together now share their prompt prefix. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos15-sequoia.dmg)
> These notes cover everything since [0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5). If you already run 0.8.6rc2, the new changes are under **Since 0.8.6rc2**. The full lists for the release candidates are in the [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) and [0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) notes.
> <img width="2400" height="1350" alt="image-1797598331584" src="https://github.com/user-attachments/assets/5fc6eec1-b608-47b3-9ba2-1ec41629fcbe" />
> …

### [v0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) — 0.8.6rc2
<sub>2026-12-13 · 8d ago</sub>

> **oMLX 0.8.6rc2**
> > This is a release candidate. If you need a stable release, please use [oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5).
> oMLX 0.8.6rc2 brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes DFlash faster on five model families. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.6rc2/oMLX-0.8.6rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.6rc2/oMLX-0.8.6rc2-macos15-sequoia.dmg)
> These notes cover what changed since [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1), which added DFlash for Qwen4, faster multi-request decoding, Kimi K3.1 Pro and HTTPS.
> <img width="2400" height="1350" alt="omlx_0 8 6rc2_page1" src="https://github.com/user-attachments/assets/859d3261-6108-47d2-8857-650c18c59f65" />
> …

### [v0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) — 0.8.6rc1
<sub>2026-12-07 · 14d ago</sub>

> **oMLX 0.8.6rc1**
> > This is a release candidate. If you need a stable release, please use [oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5).
> oMLX 0.8.6rc1 adds DFlash for Qwen4-35B-A3B, which decodes up to 44% faster than Lightning MTP did in 0.8.5. Qwen4 and Qwen3.8-Flash-Next also decode faster when several long requests run at once, and Kimi K3.1 Pro and an HTTPS listener are new.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos15-sequoia.dmg)
> **DFlash for Qwen4**
> Qwen4-35B-A3B now works with DFlash and the `RadixArk/Qwen4-35B-A3B-Dflash2` drafter (#6059, @avifenesh in #5941, @dkrisman in #6074). It decodes up to 44% faster than Lightning MTP did in 0.8.5, most of all with one to four requests at a time.
> …

### [v0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5) — 0.8.5
<sub>2026-12-04 · 17d ago</sub>

> **oMLX 0.8.5**
> > **Using 0.8.5rc1 or rc2 on macOS 26?** An updater bug in those builds stops the in-app update at "Could not mount DMG", so please download the [macOS 26 / 27 DMG](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos26-27.dmg) and install it by hand.
> oMLX 0.8.5 adds Qwen4 support and an experimental Transformers engine for models that have no MLX port yet. It also makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster, and long prompts take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5" src="https://github.com/user-attachments/assets/5d7747c4-99da-4f94-a917-6d777a1bb36d" />
> **Qwen4**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [test(fa256): keep the fake kernel out of the real mlx_lm SDPA](https://github.com/jundot/omlx/commit/995516513a8490ded4c7e9639ffd49c021730639) | jundot |
| 2026-12-21 | [feat(lora): serve exposed profile adapters from one loaded model (#6361)](https://github.com/jundot/omlx/commit/6b10ade0b252b04745999404009584d0c7415462) | nick-rose-gh |
| 2026-12-21 | [fix(ui): show why a draft model failed to load in model settings (#6782)](https://github.com/jundot/omlx/commit/f6e77dda671f4c8efb995a26530709aeeb5e73fc) | jundot |
| 2026-12-21 | [fix(dflash): load causal DFlash2 drafters for every target (#6782)](https://github.com/jundot/omlx/commit/c3d0c428557658adc522e0bff833a8f95a63e0d3) | jundot |
| 2026-12-21 | [fix(mac): show model settings on the first open (#6618)](https://github.com/jundot/omlx/commit/932c905d86941465507830958c5ec07f033d2c52) | jundot |
| 2026-12-21 | [fix(api): strip output special tokens per loaded tokenizer (#6675)](https://github.com/jundot/omlx/commit/f82d0f8f2c4735ab9b94c9dc2737152c8eac60cb) | jundot |
| 2026-12-21 | [fix(embedding): keep EmbeddingGemma 2 video input after a VLM load (#…](https://github.com/jundot/omlx/commit/301bbf97aff0605a6290370121c7748813dc4951) | jundot |
| 2026-12-21 | [fix(vlm): keep hyphens in Mistral tool call names (#6647)](https://github.com/jundot/omlx/commit/ee8e69875c8496f1bbafea042f9e7a7271a95fbf) | jundot |
| 2026-12-21 | [perf(mistral_large5): run packed MXFP4 projections on offloaded Nano …](https://github.com/jundot/omlx/commit/65159ee96b1cc5cc39e0a8728ebbb3fc5e58df62) | iggerask |
| 2026-12-21 | [feat(muse_glimmer): support skipping the vision encoder at load time …](https://github.com/jundot/omlx/commit/d6f97525e1f19caa7a9bae20bad97fa7fecb6f80) | popfido |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
