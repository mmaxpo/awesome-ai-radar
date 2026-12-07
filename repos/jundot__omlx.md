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
| ⭐ **Stars** | 25.0k |
| 🍴 **Forks** | 2.5k |
| 🐞 **Open issues + PRs** | [519](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 82% · Swift 8% · HTML 5% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 102.5 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) — 0.8.6rc1
<sub>2026-12-07 · today</sub>

> **oMLX 0.8.6rc1**
> > This is a release candidate. If you need a stable release, please use [oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5).
> oMLX 0.8.6rc1 adds DFlash for Qwen4-35B-A3B, which decodes up to 44% faster than Lightning MTP did in 0.8.5. Qwen4 and Qwen3.8-Flash-Next also decode faster when several long requests run at once, and Kimi K3.1 Pro and an HTTPS listener are new.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.6rc1/oMLX-0.8.6rc1-macos15-sequoia.dmg)
> **DFlash for Qwen4**
> Qwen4-35B-A3B now works with DFlash and the `RadixArk/Qwen4-35B-A3B-Dflash2` drafter (#6059, @avifenesh in #5941, @dkrisman in #6074). It decodes up to 44% faster than Lightning MTP did in 0.8.5, most of all with one to four requests at a time.
> …

### [v0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5) — 0.8.5
<sub>2026-12-04 · 3d ago</sub>

> **oMLX 0.8.5**
> > **Using 0.8.5rc1 or rc2 on macOS 26?** An updater bug in those builds stops the in-app update at "Could not mount DMG", so please download the [macOS 26 / 27 DMG](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos26-27.dmg) and install it by hand.
> oMLX 0.8.5 adds Qwen4 support and an experimental Transformers engine for models that have no MLX port yet. It also makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster, and long prompts take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5/oMLX-0.8.5-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5" src="https://github.com/user-attachments/assets/5d7747c4-99da-4f94-a917-6d777a1bb36d" />
> **Qwen4**
> …

### [v0.8.5rc2](https://github.com/jundot/omlx/releases/tag/v0.8.5rc2) — 0.8.5rc2
<sub>2026-12-03 · 4d ago</sub>

> **oMLX 0.8.5rc2**
> > This is a hotfix release candidate that fixes #5898 in 0.8.5rc1. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose).
> > If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5rc2 adds an experimental Transformers engine for models that have no MLX port yet, and makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster. Long prompts also take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5rc1" src="https://github.com/user-attachments/assets/0324539a-594b-4444-9603-d942478e1187" />
> …

### [v0.8.5rc1](https://github.com/jundot/omlx/releases/tag/v0.8.5rc1) — 0.8.5rc1
<sub>2026-12-03 · 4d ago</sub>

> **oMLX 0.8.5rc1**
> > **A hotfix, [oMLX 0.8.5rc2](https://github.com/jundot/omlx/releases/tag/v0.8.5rc2), is out. Please use it instead of rc1.** The download links below get rc2.
> > If you need a stable release, please use [oMLX 0.8.4](https://github.com/jundot/omlx/releases/tag/v0.8.4).
> oMLX 0.8.5rc1 adds an experimental Transformers engine for models that have no MLX port yet, and makes Qwen3.6, Qwen3.8, DeepSeek V4.1, GLM-5.3 and Inkling 2 faster. Long prompts also take less memory, most of all on Inkling 2.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.5rc2/oMLX-0.8.5rc2-macos15-sequoia.dmg)
> <img width="2400" height="1350" alt="release-0 8 5rc1" src="https://github.com/user-attachments/assets/0324539a-594b-4444-9603-d942478e1187" />
> …

### [v0.8.5.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.5.dev1) — 0.8.5.dev1
<sub>2026-11-28 · 9d ago</sub>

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
| 2026-12-07 | [formula: bump to 0.8.6rc1](https://github.com/jundot/omlx/commit/3cd3ec7c1d8fa3ab833a22b1be8cc2b0b028db76) | github-actions[bot] |
| 2026-12-07 | [chore: bump version to 0.8.6rc1](https://github.com/jundot/omlx/commit/9f86abb63f5c23066933cc9a96e0f35e4b3c40c7) | jundot |
| 2026-12-06 | [fix(omlx-mac): stop truncating the Splash launcher path buttons (#6091)](https://github.com/jundot/omlx/commit/7ddbe4bc0b529c7bb52d184f2b1f34e6c262598f) | ngutech21 |
| 2026-12-06 | [perf(mtp): bound recent match allocation in context-copy proposals (#…](https://github.com/jundot/omlx/commit/193367ea859fb5693501f9f6dc94033ba138317a) | DeeStiz |
| 2026-12-06 | [perf(dflash): keep the nucleus verify on predrafted sampled steps (#6…](https://github.com/jundot/omlx/commit/4fb81c921ea520b6187284792a60370288ccfaa2) | dkrisman |
| 2026-12-06 | [fix(splash): count Qwen4's streamed PLE table as Splash's row cache (…](https://github.com/jundot/omlx/commit/4721b303fe7201deb0a1833e8268ada7d48c42ec) | zekaizer |
| 2026-12-06 | [feat: add an HTTPS listener with TLS settings (#5835)](https://github.com/jundot/omlx/commit/ec8ba8e1a8056df5afd9151443247c105075d0dc) | wkornewald |
| 2026-12-06 | [feat(ane): admit the qwen4_exp family to the qwen ANE prefill backend…](https://github.com/jundot/omlx/commit/546aa6816acd65c378ea48fa76dc66f35188c5f8) | joshuaswarren |
| 2026-12-06 | [fix(cuda-helper): register qwen4_moe in the helper's family table (#6…](https://github.com/jundot/omlx/commit/f84798f507dc40487af43273b5219311e18562f1) | joshuaswarren |
| 2026-12-06 | [fix(cluster): bound the multicast rebuild backoff exponent (#6007)](https://github.com/jundot/omlx/commit/30b0dc68096923b2956bfa6b981b12fe8f13ce15) | joshuaswarren |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
