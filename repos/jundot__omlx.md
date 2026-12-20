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
| ⭐ **Stars** | 26.0k |
| 🍴 **Forks** | 2.5k |
| 🐞 **Open issues + PRs** | [678](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 82% · Swift 7% · HTML 5% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-18 (yesterday) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 107.6 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7) — 0.8.7
<sub>2026-12-18 · yesterday</sub>

> > **Hotfix release:** Fixes NemoChonk using too much memory on long prompts in hot cache only mode (#6605), and maps its `reasoning_effort` to the levels the model knows (#6607). The rest of the notes are the same as 0.8.6.
> **oMLX 0.8.7**
> oMLX 0.8.7 adds Mistral 5 NemoChonk, brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes decoding faster with DFlash and with several requests at once. Requests that arrive together now share their prompt prefix. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos15-sequoia.dmg)
> These notes cover everything since [0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5). If you already run 0.8.6rc2, the new changes are under **Since 0.8.6rc2**. The full lists for the release candidates are in the [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) and [0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) notes.
> <img width="2400" height="1350" alt="image-1797598331584" src="https://github.com/user-attachments/assets/5fc6eec1-b608-47b3-9ba2-1ec41629fcbe" />
> …

### [v0.8.6](https://github.com/jundot/omlx/releases/tag/v0.8.6) — 0.8.6
<sub>2026-12-18 · yesterday</sub>

> > **A hotfix, [oMLX 0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7), is out.** It fixes NemoChonk using too much memory on long prompts in hot cache only mode (#6605). The download links below get 0.8.7.
> **oMLX 0.8.6**
> oMLX 0.8.6 adds Mistral 5 NemoChonk, brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes decoding faster with DFlash and with several requests at once. Requests that arrive together now share their prompt prefix. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos15-sequoia.dmg)
> These notes cover everything since [0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5). If you already run 0.8.6rc2, the new changes are under **Since 0.8.6rc2**. The full lists for the release candidates are in the [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) and [0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) notes.
> <img width="2400" height="1350" alt="image-1797598331584" src="https://github.com/user-attachments/assets/5fc6eec1-b608-47b3-9ba2-1ec41629fcbe" />
> …

### [v0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) — 0.8.6rc2
<sub>2026-12-13 · 6d ago</sub>

> **oMLX 0.8.6rc2**
> > This is a release candidate. If you need a stable release, please use [oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5).
> oMLX 0.8.6rc2 brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes DFlash faster on five model families. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.6rc2/oMLX-0.8.6rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.6rc2/oMLX-0.8.6rc2-macos15-sequoia.dmg)
> These notes cover what changed since [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1), which added DFlash for Qwen4, faster multi-request decoding, Kimi K3.1 Pro and HTTPS.
> <img width="2400" height="1350" alt="omlx_0 8 6rc2_page1" src="https://github.com/user-attachments/assets/859d3261-6108-47d2-8857-650c18c59f65" />
> …

### [v0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) — 0.8.6rc1
<sub>2026-12-07 · 13d ago</sub>

> **oMLX 0.8.6rc1**
> > This is a release candidate. If you need a stable release, please use [oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5).
> oMLX 0.8.6rc1 adds DFlash for Qwen4-35B-A3B, which decodes up to 44% faster than Lightning MTP did in 0.8.5. Qwen4 and Qwen3.8-Flash-Next also decode faster when several long requests run at once, and Kimi K3.1 Pro and an HTTPS listener are new.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos15-sequoia.dmg)
> **DFlash for Qwen4**
> Qwen4-35B-A3B now works with DFlash and the `RadixArk/Qwen4-35B-A3B-Dflash2` drafter (#6059, @avifenesh in #5941, @dkrisman in #6074). It decodes up to 44% faster than Lightning MTP did in 0.8.5, most of all with one to four requests at a time.
> …

### [v0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5) — 0.8.5
<sub>2026-12-04 · 16d ago</sub>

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
| 2026-12-18 | [formula: bump to 0.8.7](https://github.com/jundot/omlx/commit/ac72c2f80a8d4d4888c8d7765382e117b39c8361) | github-actions[bot] |
| 2026-12-18 | [chore: bump version to 0.8.7](https://github.com/jundot/omlx/commit/70b48f6a02321430db2276d0fd7d0454724db2a0) | jundot |
| 2026-12-18 | [fix(mistral_large5): store the prefill GDP conv state as its own arra…](https://github.com/jundot/omlx/commit/bff7bfa40df2fdf25c8d910e9c0be8b5d344f7a8) | zviratko |
| 2026-12-18 | [fix(mistral_large5): map reasoning_effort to low, high or max (#6607)](https://github.com/jundot/omlx/commit/60a9f0f833a0599c28261135c05486c852b1ef75) | jundot |
| 2026-12-18 | [fix(memory-guard): price affine-compressed Qwen4 QSA KV at its packed…](https://github.com/jundot/omlx/commit/c243f3dc7c10699ead00fc560da0b56a5e11a03d) | nick-delirium |
| 2026-12-18 | [ci(wheels): upgrade pip in the smoke-test venv (#6599)](https://github.com/jundot/omlx/commit/596038300c38c281e649298f88bcd802bbf063cb) | jundot |
| 2026-12-18 | [formula: bump to 0.8.6](https://github.com/jundot/omlx/commit/b9d2853e584f781cf2089014519ace6ea3a79328) | github-actions[bot] |
| 2026-12-18 | [chore: bump version to 0.8.6](https://github.com/jundot/omlx/commit/3fa9e6ef1863f34025c68d7a5afd2075d89d26cd) | jundot |
| 2026-12-18 | [fix(mistral_large5): keep routed up projections in MXFP4 at oQ3.5 and…](https://github.com/jundot/omlx/commit/21b25c408c4c80660c5c684c5ee526a8c6e5c8c3) | jundot |
| 2026-12-18 | [perf(mistral_large5): speed up NemoChonk prefill and decode (#6593)](https://github.com/jundot/omlx/commit/03e754ba65a499ff12a074584a6e619d9dbabbc2) | jundot |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
