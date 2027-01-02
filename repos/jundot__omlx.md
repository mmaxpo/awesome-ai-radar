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
| ⭐ **Stars** | 26.7k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [684](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 83% · Swift 7% · HTML 4% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.10rc1](https://github.com/jundot/omlx/releases/tag/v0.8.10rc1) — 2027-01-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 117.0 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.10rc1](https://github.com/jundot/omlx/releases/tag/v0.8.10rc1) — 0.8.10rc1
<sub>2027-01-01 · today</sub>

> **oMLX 0.8.10rc1**
> > This is a release candidate. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9).
> oMLX 0.8.10rc1 speeds up DeepSeek V4.1 Flash, NemoChonk and Qwen4, handles large models better when memory is tight, and cleans up the web UI. These are the changes since [0.8.10.dev2](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev2). If you come from 0.8.9, the highlights of dev1 and dev2 near the end are new to you as well.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.10rc1/oMLX-0.8.10rc1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.10rc1/oMLX-0.8.10rc1-macos15-sequoia.dmg)
> **Faster DeepSeek V4.1 Flash, NemoChonk and Qwen4**
> **DeepSeek V4.1 Flash** decodes 12% to 20% faster on an M5 Ultra. Rewriting a file that is already in the chat is up to 2.8x as fast there, and about twice as fast on an M3 Ultra (#7347).
> …

### [v0.8.10.dev2](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev2) — 0.8.10.dev2
<sub>2026-12-30 · 2d ago</sub>

> **oMLX 0.8.10.dev2**
> > This is a development release. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9).
> oMLX 0.8.10.dev2 speeds up Qwen4, DeepSeek V4.1 Flash and NemoChonk, and cuts the wait for long prompts with MoE Expert Offload. It also writes less to the SSD cache and fixes a GPU hang with Qwen4 on M2 Macs. These are the changes since [0.8.10.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev1).
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.10.dev2/oMLX-0.8.10.dev2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.10.dev2/oMLX-0.8.10.dev2-macos15-sequoia.dmg)
> **Faster Qwen4, DeepSeek V4.1 Flash and NemoChonk**
> **Qwen4** stays fast in very long chats, with up to 31% faster decoding at 1M tokens. Short chats with Lightning MTP gain up to 11% (@dennis777 in #7133, #7134, #7136, #7157).
> …

### [v0.8.10.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev1) — 0.8.10.dev1
<sub>2026-12-27 · 5d ago</sub>

> **oMLX 0.8.10.dev1**
> > This is a development release. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9).
> oMLX 0.8.10.dev1 speeds up Qwen4, DeepSeek V4.1 Flash and Muse Glimmer, and runs MoE models that stream their experts from the SSD about 1.5x faster.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.10.dev1/oMLX-0.8.10.dev1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.10.dev1/oMLX-0.8.10.dev1-macos15-sequoia.dmg)
> **Faster decoding and prefill**
> **Qwen4** runs four requests up to 57% faster, and M2 Macs read prompts 28% faster (#6955, #6956, #7061).
> …

### [v0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9) — 0.8.9
<sub>2026-12-23 · 10d ago</sub>

> **oMLX 0.8.9**
> oMLX 0.8.9 brings Prefill Accelerator V2, which makes prefill 1.9x faster with the same 10 GB GPU. Muse Glimmer and Qwen4 decode faster, most of all with several requests at once, and long sessions need less memory.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.9/oMLX-0.8.9-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.9/oMLX-0.8.9-macos15-sequoia.dmg)
> https://github.com/user-attachments/assets/f67e9a3f-0784-4005-890e-cc34f9456a7b
> **Prefill Accelerator V2**
> One 10 GB NVIDIA GPU is enough, even for a 100 GB model. Put it in a PC next to your Mac, and it takes over a big part of reading your long prompts.
> …

### [v0.8.8](https://github.com/jundot/omlx/releases/tag/v0.8.8) — 0.8.8
<sub>2026-12-21 · 11d ago</sub>

> **oMLX 0.8.8**
> oMLX 0.8.8 is a short follow-up to 0.8.7. It makes Mistral 5 NemoChonk and Muse Glimmer faster and more stable, cuts NemoChonk Flash memory by 30 GB, and lets one loaded model switch LoRA adapters per request.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.8/oMLX-0.8.8-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.8/oMLX-0.8.8-macos15-sequoia.dmg)
> **Mistral 5 NemoChonk**
> NemoChonk Nano decodes faster on every Mac. M1 to M4 Macs get their own fast kernels for decode and prefill, and two requests at once now share Lightning MTP (@onthehub97 in #6729).
> > NemoChonk Nano oQ4e, Lightning MTP, sampled, decode tok/s, mean of 2 runs, before and after #6729.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [perf(qwen4): hand a finished turn's cache to the next turn (#7435)](https://github.com/jundot/omlx/commit/edc6dcfe4972eb9442d543394d9ce4eb504f3865) | phaedrus1992 |
| 2027-01-02 | [feat(bench): hold other requests during a Performance Benchmark (#7333)](https://github.com/jundot/omlx/commit/20602f1bad30bc2eddccd5ab9814f2e1abbfa564) | crschm |
| 2027-01-02 | [fix(admin): strip model directory paths on settings update (#7356)](https://github.com/jundot/omlx/commit/50ea18ee66abf85d8e2709e5e0a93f7c29077058) | samfenwick |
| 2027-01-02 | [fix(engine): extract shared system prefix IDs from TokenizedPrompt (#…](https://github.com/jundot/omlx/commit/95523e36d6da5235d414409108227952c61840d2) | Luckycat133 |
| 2027-01-02 | [fix(gdn): use the exponential of MLX's softplus in the fused kernels …](https://github.com/jundot/omlx/commit/bff7f493747d010a8b4b62827a2b0d71caa3f051) | phaedrus1992 |
| 2027-01-02 | [fix(api): reject file-referenced content parts on /v1/responses inste…](https://github.com/jundot/omlx/commit/e4e7d49cf5558cd9889d066395bcc960fc9463b4) | samfenwick |
| 2027-01-02 | [perf(qwen4): read MoE prompts with the grouped kernels on M1 (#7437)](https://github.com/jundot/omlx/commit/b275c33aedff5fc4b6b4616d7631cfa31d8c2f02) | phaedrus1992 |
| 2027-01-02 | [perf(hy4): support 16-head dsa_decode_scores for CompressedIndexer (#…](https://github.com/jundot/omlx/commit/17cd4477b0a7bc467307f997ae7dcfb99ae4f041) | DT-HJ |
| 2027-01-02 | [perf(muse_glimmer): run long prefill attention in INT8 with A8 prefil…](https://github.com/jundot/omlx/commit/0cee3a17aa8584e18a53e19cc189a1c4c1cb50ae) | ystone1200 |
| 2027-01-02 | [fix(memory-guard): price prefill chunks at their peak on every model …](https://github.com/jundot/omlx/commit/fa0416f91686f8810f600615cf2c684c7452e3a4) | nonpapfif |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
