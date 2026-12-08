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
| ⭐ **Stars** | 25.1k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [540](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 82% · Swift 8% · HTML 5% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 108.2 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) — 0.8.6rc1
<sub>2026-12-07 · yesterday</sub>

> **oMLX 0.8.6rc1**
> > This is a release candidate. If you need a stable release, please use [oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5).
> oMLX 0.8.6rc1 adds DFlash for Qwen4-35B-A3B, which decodes up to 44% faster than Lightning MTP did in 0.8.5. Qwen4 and Qwen3.8-Flash-Next also decode faster when several long requests run at once, and Kimi K3.1 Pro and an HTTPS listener are new.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos15-sequoia.dmg)
> **DFlash for Qwen4**
> Qwen4-35B-A3B now works with DFlash and the `RadixArk/Qwen4-35B-A3B-Dflash2` drafter (#6059, @avifenesh in #5941, @dkrisman in #6074). It decodes up to 44% faster than Lightning MTP did in 0.8.5, most of all with one to four requests at a time.
> …

### [v0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5) — 0.8.5
<sub>2026-12-04 · 4d ago</sub>

> **oMLX 0.8.5**
> > **Using 0.8.5rc1 or rc2 on macOS 26?** An updater bug in those builds stops the in-app update at "Could not mount DMG", so please download the [macOS 26 / 27 DMG](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos26-27.dmg) and install it by hand.
> oMLX 0.8.5 adds Qwen4 support and an experimental Transformers engine for models that have no MLX port yet. It also makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster, and long prompts take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5" src="https://github.com/user-attachments/assets/5d7747c4-99da-4f94-a917-6d777a1bb36d" />
> **Qwen4**
> …

### [v0.8.5rc2](https://github.com/jundot/omlx/releases/tag/v0.8.5rc2) — 0.8.5rc2
<sub>2026-12-03 · 5d ago</sub>

> **oMLX 0.8.5rc2**
> > This is a hotfix release candidate that fixes #5898 in 0.8.5rc1. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose).
> > If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5rc2 adds an experimental Transformers engine for models that have no MLX port yet, and makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster. Long prompts also take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5rc1" src="https://github.com/user-attachments/assets/0324539a-594b-4444-9603-d942478e1187" />
> …

### [v0.8.5rc1](https://github.com/jundot/omlx/releases/tag/v0.8.5rc1) — 0.8.5rc1
<sub>2026-12-03 · 5d ago</sub>

> **oMLX 0.8.5rc1**
> > **A hotfix, [oMLX 0.8.5rc2](https://github.com/jundot/omlx/releases/tag/v0.8.5rc2), is out. Please use it instead of rc1.** The download links below get rc2.
> > If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5rc1 adds an experimental Transformers engine for models that have no MLX port yet, and makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster. Long prompts also take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5rc1" src="https://github.com/user-attachments/assets/0324539a-594b-4444-9603-d942478e1187" />
> …

### [v0.8.5.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.5.dev1) — 0.8.5.dev1
<sub>2026-11-28 · 10d ago</sub>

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
| 2026-12-08 | [feat(admin): recommend oQe builds from mlx-community alongside Jundot…](https://github.com/jundot/omlx/commit/8afab1cf8927a5cfc965b9f1b5e5c0efc3bcbcb0) | stellarsailor |
| 2026-12-08 | [feat(lora): apply LM head adapters on Qwen4 (#6220) (#6227)](https://github.com/jundot/omlx/commit/4052363b3abead4874e7ade11c2b39a95cae225b) | jundot |
| 2026-12-08 | [fix(oq): invalidate Qwen4-Exp imatrix caches that predate lm_head cap…](https://github.com/jundot/omlx/commit/8572d09a11c8e36d7af5221c4b73c6450c238172) | jundot |
| 2026-12-08 | [feat(mac): add the German strings for the new keys (#6191)](https://github.com/jundot/omlx/commit/4eb8d7c6260693c73a2be5293e4bdbe4b68f96c0) | christianschmidt |
| 2026-12-08 | [fix(omlx-mac): rotate the child server.log at startup (#6104)](https://github.com/jundot/omlx/commit/9502d2b4c8c4465cb74b8cbbd48b63eccb8141b7) | amanvg |
| 2026-12-08 | [fix(mac): sync LSMinimumSystemVersion with embedded MLX wheels (#6213)](https://github.com/jundot/omlx/commit/b24f167e5a35dcf1c3314f93254abc98d8937e8e) | fancyboi999 |
| 2026-12-08 | [feat(splash): add a sparse KV memory setting (#6100)](https://github.com/jundot/omlx/commit/b38cc186cec210c54d7af6bb02a5822f67704398) | ngutech21 |
| 2026-12-08 | [fix(admin): price Inkling-2 MoE width, looped core and sliding KV in …](https://github.com/jundot/omlx/commit/2c95ba47659f0af15857f1a736cf2226d714ea57) | stellarsailor |
| 2026-12-08 | [fix(bench): say that a Cloudflare challenge is network-wide and add t…](https://github.com/jundot/omlx/commit/1a9837408af3bf4a14503bc3bf3f0efa012db40b) | jasonpaulso |
| 2026-12-08 | [perf(offload): use integer products for expert read plans (#6097)](https://github.com/jundot/omlx/commit/2ae02a7ed22d1b058bc16f943dbfbea4e3501046) | Kh4L |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
