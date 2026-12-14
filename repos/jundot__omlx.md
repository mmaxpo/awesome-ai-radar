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
| ⭐ **Stars** | 25.7k |
| 🍴 **Forks** | 2.5k |
| 🐞 **Open issues + PRs** | [590](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 82% · Swift 7% · HTML 5% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 108.1 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) — 0.8.6rc2
<sub>2026-12-13 · yesterday</sub>

> **oMLX 0.8.6rc2**
> > This is a release candidate. If you need a stable release, please use [oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5).
> oMLX 0.8.6rc2 brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes DFlash faster on five model families. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.6rc2/oMLX-0.8.6rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.6rc2/oMLX-0.8.6rc2-macos15-sequoia.dmg)
> These notes cover what changed since [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1), which added DFlash for Qwen4, faster multi-request decoding, Kimi K3.1 Pro and HTTPS.
> <img width="2400" height="1350" alt="omlx_0 8 6rc2_page1" src="https://github.com/user-attachments/assets/859d3261-6108-47d2-8857-650c18c59f65" />
> …

### [v0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) — 0.8.6rc1
<sub>2026-12-07 · 7d ago</sub>

> **oMLX 0.8.6rc1**
> > This is a release candidate. If you need a stable release, please use [oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5).
> oMLX 0.8.6rc1 adds DFlash for Qwen4-35B-A3B, which decodes up to 44% faster than Lightning MTP did in 0.8.5. Qwen4 and Qwen3.8-Flash-Next also decode faster when several long requests run at once, and Kimi K3.1 Pro and an HTTPS listener are new.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos15-sequoia.dmg)
> **DFlash for Qwen4**
> Qwen4-35B-A3B now works with DFlash and the `RadixArk/Qwen4-35B-A3B-Dflash2` drafter (#6059, @avifenesh in #5941, @dkrisman in #6074). It decodes up to 44% faster than Lightning MTP did in 0.8.5, most of all with one to four requests at a time.
> …

### [v0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5) — 0.8.5
<sub>2026-12-04 · 10d ago</sub>

> **oMLX 0.8.5**
> > **Using 0.8.5rc1 or rc2 on macOS 26?** An updater bug in those builds stops the in-app update at "Could not mount DMG", so please download the [macOS 26 / 27 DMG](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos26-27.dmg) and install it by hand.
> oMLX 0.8.5 adds Qwen4 support and an experimental Transformers engine for models that have no MLX port yet. It also makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster, and long prompts take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5" src="https://github.com/user-attachments/assets/5d7747c4-99da-4f94-a917-6d777a1bb36d" />
> **Qwen4**
> …

### [v0.8.5rc2](https://github.com/jundot/omlx/releases/tag/v0.8.5rc2) — 0.8.5rc2
<sub>2026-12-03 · 11d ago</sub>

> **oMLX 0.8.5rc2**
> > This is a hotfix release candidate that fixes #5898 in 0.8.5rc1. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose).
> > If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5rc2 adds an experimental Transformers engine for models that have no MLX port yet, and makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster. Long prompts also take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5rc1" src="https://github.com/user-attachments/assets/0324539a-594b-4444-9603-d942478e1187" />
> …

### [v0.8.5rc1](https://github.com/jundot/omlx/releases/tag/v0.8.5rc1) — 0.8.5rc1
<sub>2026-12-03 · 11d ago</sub>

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
| 2026-12-14 | [perf(ernie5_5): use dense matmuls for long mxfp8 prefill projections …](https://github.com/jundot/omlx/commit/d1fe085c990079a069573c0ea1e92b5176420a3a) | appleguy |
| 2026-12-14 | [perf(ane): Overlap two Qwen prefill chunks on dual ANEs (#6414)](https://github.com/jundot/omlx/commit/8599069cf71fd39169dfe9ceb732d38cb6723143) | onthehub97 |
| 2026-12-14 | [fix(cli): bind scoped IPv6 link-local hosts with their zone (#6432)](https://github.com/jundot/omlx/commit/e8bf2a249cfb1b332c35d59ed03f6ff3a944aa3a) | nonpapfif |
| 2026-12-14 | [fix(integrations): exit model selection on EOF (#6431)](https://github.com/jundot/omlx/commit/e5443504f25561715a9e3f326d7b2e94cc158903) | Woody-Hu |
| 2026-12-14 | [fix(server): keep admin request bodies out of trace logs](https://github.com/jundot/omlx/commit/550ab4caae9ce251bacffc53a290ffcb3c4e7bfe) | jundot |
| 2026-12-14 | [feat(vlm): support Ling 3.2 Flash with image input, MTP and oQ (#6362)](https://github.com/jundot/omlx/commit/c10a293d8da5c03b32d87b7e8ab7cdc6d31fdd1c) | junmo-kim |
| 2026-12-14 | [feat(server): let requests bypass the prefix cache (#6430)](https://github.com/jundot/omlx/commit/56c40681e21f2dab8ec9500b0f8552d5e6d24acd) | jundot |
| 2026-12-14 | [perf(qwen4): tune 8-bit GDN projections for 12-row verification](https://github.com/jundot/omlx/commit/ac1c18899a034e9c4604b9e6861c4b9aa92897b7) | jundot |
| 2026-12-14 | [feat(moe): offload Flint routed experts from SSD (#6404)](https://github.com/jundot/omlx/commit/66a368be2b5248e45fcebcc4bb32e6608c55e00f) | robrrrrt |
| 2026-12-14 | [feat(oq): build Flint oQh v2 checkpoints (#6402)](https://github.com/jundot/omlx/commit/e9742fdeea0fa91868ece77a32e56d511376634b) | robrrrrt |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
