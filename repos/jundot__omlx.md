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
| ⭐ **Stars** | 26.3k |
| 🍴 **Forks** | 2.5k |
| 🐞 **Open issues + PRs** | [729](https://github.com/jundot/omlx/issues) |
| 💻 **Languages** | Python 83% · Swift 7% · HTML 4% · JavaScript 2% · C++ 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `apple-silicon` `inference-server` `llm` `macos` `mlx` `openai-api` |
| 🕒 **Last activity** | 2026-12-23 (yesterday) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 109.3 MB |
| 🌐 **Website** | https://omlx.ai |

## 📦 Recent releases

### [v0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9) — 0.8.9
<sub>2026-12-23 · 2d ago</sub>

> **oMLX 0.8.9**
> oMLX 0.8.9 brings Prefill Accelerator V2, which makes prefill 1.9x faster with the same 10 GB GPU. Muse Glimmer and Qwen4 decode faster, most of all with several requests at once, and long sessions need less memory.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.9/oMLX-0.8.9-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.9/oMLX-0.8.9-macos15-sequoia.dmg)
> https://github.com/user-attachments/assets/f67e9a3f-0784-4005-890e-cc34f9456a7b
> **Prefill Accelerator V2**
> One 10 GB NVIDIA GPU is enough, even for a 100 GB model. Put it in a PC next to your Mac, and it takes over a big part of reading your long prompts.
> …

### [v0.8.8](https://github.com/jundot/omlx/releases/tag/v0.8.8) — 0.8.8
<sub>2026-12-21 · 3d ago</sub>

> **oMLX 0.8.8**
> oMLX 0.8.8 is a short follow-up to 0.8.7. It makes Mistral 5 NemoChonk and Muse Glimmer faster and more stable, cuts NemoChonk Flash memory by 30 GB, and lets one loaded model switch LoRA adapters per request.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.8/oMLX-0.8.8-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.8/oMLX-0.8.8-macos15-sequoia.dmg)
> **Mistral 5 NemoChonk**
> NemoChonk Nano decodes faster on every Mac. M1 to M4 Macs get their own fast kernels for decode and prefill, and two requests at once now share Lightning MTP (@onthehub97 in #6729).
> > NemoChonk Nano oQ4e, Lightning MTP, sampled, decode tok/s, mean of 2 runs, before and after #6729.
> …

### [v0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7) — 0.8.7
<sub>2026-12-18 · 6d ago</sub>

> > **Hotfix release:** Fixes NemoChonk using too much memory on long prompts in hot cache only mode (#6605), and maps its `reasoning_effort` to the levels the model knows (#6607). The rest of the notes are the same as 0.8.6.
> **oMLX 0.8.7**
> oMLX 0.8.7 adds Mistral 5 NemoChonk, brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes decoding faster with DFlash and with several requests at once. Requests that arrive together now share their prompt prefix. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos15-sequoia.dmg)
> These notes cover everything since [0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5). If you already run 0.8.6rc2, the new changes are under **Since 0.8.6rc2**. The full lists for the release candidates are in the [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) and [0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) notes.
> <img width="2400" height="1350" alt="image-1797598331584" src="https://github.com/user-attachments/assets/5fc6eec1-b608-47b3-9ba2-1ec41629fcbe" />
> …

### [v0.8.6](https://github.com/jundot/omlx/releases/tag/v0.8.6) — 0.8.6
<sub>2026-12-18 · 6d ago</sub>

> > **A hotfix, [oMLX 0.8.7](https://github.com/jundot/omlx/releases/tag/v0.8.7), is out.** It fixes NemoChonk using too much memory on long prompts in hot cache only mode (#6605). The download links below get 0.8.7.
> **oMLX 0.8.6**
> oMLX 0.8.6 adds Mistral 5 NemoChonk, brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes decoding faster with DFlash and with several requests at once. Requests that arrive together now share their prompt prefix. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.7/oMLX-0.8.7-macos15-sequoia.dmg)
> These notes cover everything since [0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5). If you already run 0.8.6rc2, the new changes are under **Since 0.8.6rc2**. The full lists for the release candidates are in the [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1) and [0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) notes.
> <img width="2400" height="1350" alt="image-1797598331584" src="https://github.com/user-attachments/assets/5fc6eec1-b608-47b3-9ba2-1ec41629fcbe" />
> …

### [v0.8.6rc2](https://github.com/jundot/omlx/releases/tag/v0.8.6rc2) — 0.8.6rc2
<sub>2026-12-13 · 12d ago</sub>

> **oMLX 0.8.6rc2**
> > This is a release candidate. If you need a stable release, please use [oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5).
> oMLX 0.8.6rc2 brings oQh trellis (v2), which keeps much more of the original model at the same size, and makes DFlash faster on five model families. Ready-made oQh builds are in the [oQh collection](https://huggingface.co/collections/Jundot/omlx-oqh-high-quality-trellis-quants) on Hugging Face.
> **Download:** [macOS 26 / 27](https://github.com/jundot/omlx/releases/download/v0.8.6rc2/oMLX-0.8.6rc2-macos26-27.dmg) | [macOS 15 Sequoia](https://github.com/jundot/omlx/releases/download/v0.8.6rc2/oMLX-0.8.6rc2-macos15-sequoia.dmg)
> These notes cover what changed since [0.8.6rc1](https://github.com/jundot/omlx/releases/tag/v0.8.6rc1), which added DFlash for Qwen4, faster multi-request decoding, Kimi K3.1 Pro and HTTPS.
> <img width="2400" height="1350" alt="omlx_0 8 6rc2_page1" src="https://github.com/user-attachments/assets/859d3261-6108-47d2-8857-650c18c59f65" />
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [fix(cuda-helper): pin tokenizers below 1.0 and release 0.1.12 (#6954)](https://github.com/jundot/omlx/commit/dca25f1d6b5a893ea03c25af6f0dd971508b0a38) | jundot |
| 2026-12-23 | [fix(cluster): name the Mac that has no SSH host key when pairing fails](https://github.com/jundot/omlx/commit/257ec9940d2de38df2386bca353d9fca11b049e7) | jundot |
| 2026-12-23 | [formula: bump to 0.8.9](https://github.com/jundot/omlx/commit/77e1ba9d6ab69de43ea56142cad7c37ae4f59f23) | github-actions[bot] |
| 2026-12-23 | [chore: bump version to 0.8.9](https://github.com/jundot/omlx/commit/7053ba8ec993290e17856c317e184a20a4a016f7) | jundot |
| 2026-12-23 | [feat(prefill): run Muse Glimmer 1.5 on the Prefill Accelerator (#6927)](https://github.com/jundot/omlx/commit/c0a2f81707c437e6f624258a100e5570ed05a9a3) | jundot |
| 2026-12-23 | [fix(mac): show the bind address in the server status label (#6926)](https://github.com/jundot/omlx/commit/5dbd5502d6d7c1958339655f99ddbf38379075a4) | nonpapfif |
| 2026-12-23 | [feat(cuda-helper): run layers that do not fit in GPU memory (#6925)](https://github.com/jundot/omlx/commit/c39ce3b259a7b7f3338a309768a6e6a439484697) | jundot |
| 2026-12-23 | [feat(cluster): let a helper Mac run more layers than its memory holds…](https://github.com/jundot/omlx/commit/7ab06651548396d3ec251dbaa3968eab4d7dee22) | jundot |
| 2026-12-23 | [perf(cuda-helper): speed up prefill with 2, 3, 5 and 6-bit MoE expert…](https://github.com/jundot/omlx/commit/356a2727e855921422a8f9f6ccaf3ab6f4321d75) | jundot |
| 2026-12-23 | [fix(qwen4): continue a partial assistant message instead of raising (…](https://github.com/jundot/omlx/commit/a7dc5e279503565c7c42b74311bed0ce4a5e59d7) | zviratko |

[See all commits ↗](https://github.com/jundot/omlx/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jundot/omlx.git
```
