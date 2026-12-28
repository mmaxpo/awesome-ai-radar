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
| ⭐ **Stars** | 26.5k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [695](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 83% · Swift 7% · HTML 4% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.10.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev1) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 111.5 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.10.dev1](https://github.com/jundot/omlx/releases/tag/v0.8.10.dev1) — 0.8.10.dev1
<sub>2026-12-27 · today</sub>

> **oMLX 0.8.10.dev1**
> > This is a development release. Please report any bugs through [GitHub Issues](https://github.com/jundot/omlx/issues/new/choose). If you need a stable release, please use [oMLX 0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9).
> oMLX 0.8.10.dev1 speeds up Qwen4, DeepSeek V4.1 Flash and Muse Glimmer, and runs MoE models that stream their experts from the SSD about 1.5x faster.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.10.dev1/oMLX-0.8.10.dev1-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.10.dev1/oMLX-0.8.10.dev1-macos15-sequoia.dmg)
> **Faster decoding and prefill**
> **Qwen4** runs four requests up to 57% faster, and M2 Macs read prompts 28% faster (#6955, #6956, #7061).
> …

### [v0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9) — 0.8.9
<sub>2026-12-23 · 5d ago</sub>

> **oMLX 0.8.9**
> oMLX 0.8.9 brings Prefill Accelerator V2, which makes prefill 1.9x faster with the same 10 GB GPU. Muse Glimmer and Qwen4 decode faster, most of all with several requests at once, and long sessions need less memory.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.9/oMLX-0.8.9-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.9/oMLX-0.8.9-macos15-sequoia.dmg)
> https://github.com/user-attachments/assets/f67e9a3f-0784-4005-890e-cc34f9456a7b
> **Prefill Accelerator V2**
> One 10 GB NVIDIA GPU is enough, even for a 100 GB model. Put it in a PC next to your Mac, and it takes over a big part of reading your long prompts.
> …

### [v0.8.8](https://github.com/jundot/omlx/releases/tag/v0.8.8) — 0.8.8
<sub>2026-12-21 · 6d ago</sub>

> **oMLX 0.8.8**
> oMLX 0.8.8 is a short follow-up to 0.8.7. It makes Mistral 5 NemoChonk and Muse Glimmer faster and more stable, cuts NemoChonk Flash memory by 30 GB, and lets one loaded model switch LoRA adapters per request.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.8/oMLX-0.8.8-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.8/oMLX-0.8.8-macos15-sequoia.dmg)
> **Mistral 5 NemoChonk**
> NemoChonk Nano decodes faster on every Mac. M1 to M4 Macs get their own fast kernels for decode and prefill, and two requests at once now share Lightning MTP (@onthehub97 in #6729).
> > NemoChonk Nano oQ4e, Lightning MTP, sampled, decode tok/s, mean of 2 runs, before and after #6729.
> …

### [v0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7) — 0.8.7
<sub>2026-12-18 · 9d ago</sub>

> > **Hotfix release:** Fixes NemoChonk using too much memory on long prompts in hot cache only mode (#6605), and maps its `reasoning_effort` to the levels the model knows (#6607). The rest of the notes are the same as 0.8.6.
> **oMLX 0.8.7**
> oMLX 0.8.7 adds Mistral 5 NemoChonk, brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes decoding faster with DFlash and with several requests at once. Requests that arrive together now share their prompt prefix. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos15-sequoia.dmg)
> These notes cover everything since [0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5). If you already run 0.8.6rc2, the new changes are under **Since 0.8.6rc2**. The full lists for the release candidates are in the [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) and [0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) notes.
> <img width="2400" height="1350" alt="image-1797598331584" src="https://github.com/user-attachments/assets/5fc6eec1-b608-47b3-9ba2-1ec41629fcbe" />
> …

### [v0.8.6](https://github.com/jundot/omlx/releases/tag/v0.8.6) — 0.8.6
<sub>2026-12-18 · 10d ago</sub>

> > **A hotfix, [oMLX 0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7), is out.** It fixes NemoChonk using too much memory on long prompts in hot cache only mode (#6605). The download links below get 0.8.7.
> **oMLX 0.8.6**
> oMLX 0.8.6 adds Mistral 5 NemoChonk, brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes decoding faster with DFlash and with several requests at once. Requests that arrive together now share their prompt prefix. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos15-sequoia.dmg)
> These notes cover everything since [0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5). If you already run 0.8.6rc2, the new changes are under **Since 0.8.6rc2**. The full lists for the release candidates are in the [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) and [0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) notes.
> <img width="2400" height="1350" alt="image-1797598331584" src="https://github.com/user-attachments/assets/5fc6eec1-b608-47b3-9ba2-1ec41629fcbe" />
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [feat(hy4): load the Hy4.1 Flash INT4 release and use the short verify…](https://github.com/jundot/omlx/commit/2aa6f365e7c83c3632824dbe2afb6b3a1a7e8d77) | jundot |
| 2026-12-27 | [chore: bump version to 0.8.10.dev1](https://github.com/jundot/omlx/commit/3c6dee197e2ad15d8c8ddced4c96f82e1f5b230f) | jundot |
| 2026-12-27 | [fix(hy4): let go of a finished request's cache when Lightning MTP is on](https://github.com/jundot/omlx/commit/61d993cc5673383c030ad2e9bd1ae36ed23d90dc) | jundot |
| 2026-12-27 | [fix(cache): stop unread offsets from piling up buffers in long batche…](https://github.com/jundot/omlx/commit/8862ba98ab0aa1e6be278bc35c07a94a6e5eb235) | jundot |
| 2026-12-27 | [feat(hy4): support the Hy4.1 Flash DFly2.1 drafter (#7000)](https://github.com/jundot/omlx/commit/40941fb1a84750edd86aaca2c522abfd6ba3ca80) | Hygaard |
| 2026-12-27 | [fix(muse_glimmer): keep long-context image requests from failing with…](https://github.com/jundot/omlx/commit/cc16b807c461df005efc600fedd48161fca6090f) | jundot |
| 2026-12-27 | [fix(oq): bypass the M5 expert and attention kernels while measuring s…](https://github.com/jundot/omlx/commit/93727dc2679706d2e53e986a860b0f3b301cb7fc) | jundot |
| 2026-12-27 | [fix(mistral_large5): avoid >2^31 GPU zeroing and BF16 precision loss …](https://github.com/jundot/omlx/commit/3cde1c8447b54d009306b2611767cbfe2e551c77) | Willhong |
| 2026-12-27 | [docs: qualify Homebrew formula names so the new homebrew-cask `omlx` …](https://github.com/jundot/omlx/commit/88c2c784a6dadc2203ea411f7e514d0dccecbb93) | Githantao |
| 2026-12-27 | [fix(muse_glimmer): keep the vision weights in bf16 under Float16 Acti…](https://github.com/jundot/omlx/commit/918d4a1985c1f31c84bf99b8daf369cb8410b83f) | pierou |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
