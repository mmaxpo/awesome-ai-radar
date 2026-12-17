# JustVugg/colibri

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/JustVugg/colibri)

> A hierarchical inference engine for frontier MoE models: hot experts on the GPU (CUDA, Vulkan), warm ones in RAM, cold ones streamed from NVMe. Written in C, runs on the hardware you already own.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Run huge MoE models with GPU/RAM/NVMe expert offloading |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 56.9k |
| 🍴 **Forks** | 6.9k |
| 🐞 **Open issues + PRs** | [283](https://github.com/JustVugg/colibri/issues) |
| 💻 **Languages** | C 55% · Python 30% · Cuda 8% · Shell 3% · HTML 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-15 (yesterday) |
| 📅 **Created** | 2026-07-01 |
| 📦 **Latest release** | [v2.4.0](https://github.com/JustVugg/colibri/releases/tag/v2.4.0) — 2026-12-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 65.5 MB |
| 🌐 **Website** | https://justvugg.github.io/colibri |

## 📦 Recent releases

### [v2.4.0](https://github.com/JustVugg/colibri/releases/tag/v2.4.0) — colibri v2.4.0
<sub>2026-12-06 · 10d ago</sub>

> colibri 2.4.0: Qwen4-35B-A3B with CUDA, Vulkan and on the CPU, and pictures on the GPU. 13 pull requests, 11 of them from 4 contributors. The full list is in [CHANGELOG.md](https://github.com/JustVugg/colibri/blob/v2.4.0/CHANGELOG.md).
> Measured on an RTX PRO 4000 Blackwell (24 GB) with an i5-13500 and 62 GB of RAM.
> **Qwen4-35B-A3B**
> 35 billion parameters, 3 billion of them at work for each token: 256 experts in each of its 40 layers, 8 of them a token. Qwen4 runs in the Qwen3.8 engine with its n-gram table, its vision tower and its MTP head, its chat template with `reasoning_effort` from `off` to `xhigh`, and its XML tool calls.
> ```
> ./start-here.sh --model qwen4-35b        # unsloth's UD-Q4_K_XL
> …

### [v2.3.0](https://github.com/JustVugg/colibri/releases/tag/v2.3.0) — colibri v2.3.0
<sub>2026-12-03 · 13d ago</sub>

> colibri 2.3.0: everything since 2.2.0 (2026-11-22), 189 pull requests, 144 of them from 23 contributors. The full list is in [CHANGELOG.md](https://github.com/JustVugg/colibri/blob/v2.3.0/CHANGELOG.md).
> colibri is a hierarchical inference engine: what fits stays on the card and in RAM, the rest streams from the SSD, and the CPU computes beside the GPU. This release made every level of that hierarchy faster.
> **Faster at every level**
> Measured on an RTX PRO 4000 Blackwell (24 GB) with an i5-13500 and 62 GB of RAM unless another machine is named.
> - **Streaming from RAM and the SSD** (#3168): the CUDA tier gathers a step's rows on the card, keeps its RAM slots pinned, prefetches beside a step instead of inside it, and lets the CPU compute its experts while the card is busy. An agent's prompt of about 10K tokens: GLM-5.3 Flash UD-IQ2_XXS 115.8 -> 40 s, DeepSeek V4.1 107.4 -> 54-55 s (decode 9.1-9.4 -> 9.7-9.9 tok/s), and Qwen3.8-Flash-Next with 32 GB of RAM 309 -> 22.5 s.
> - **The GPU**: DeepSeek V4 Flash and MiMo-V2.6 run their layers on the CUDA chain while the routed experts stay on the tier. V4 Flash UD-IQ1_S reads a 1000-token prompt at 54.6-59.2 tok/s instead of 27.4-28.0 and decodes its fourth answer at 11.13-11.32; MiMo-V2.6 reads a 2,832-token prompt in 86.9 s instead of 296.5. Qwen-Image runs its denoising and its VAE on the card: 1024x1024 in 23.7 s (46.6 with Vulkan). Inkling-2-Mini's prompt chunks run in the frame: 1,212 tok/s with CUDA (333 before) and 830 with Vulkan (290).
> …

### [v2.2.0](https://github.com/JustVugg/colibri/releases/tag/v2.2.0) — colibri v2.2.0
<sub>2026-11-22 · 24d ago</sub>

> colibri 2.2.0: everything since 2.1.0 (2026-10-31). The full list is in [CHANGELOG.md](https://github.com/JustVugg/colibri/blob/v2.2.0/CHANGELOG.md).
> **New models**
> - **Inkling-2-Small** (594B, 17B active, Apache 2.0): text, pictures and tools, from unsloth's GGUFs (UD-IQ1_S 171.7 GB to UD-Q4_K_XL 354 GB, pictures through the mmproj) or our int4 g64 converted from the NVFP4 release; CUDA and Vulkan, an MTP drafter (`INK2_MTP=1`).
> - **Inkling-2-Mini** (26.4B, 3.4B active, Apache 2.0), whose middle layers run three passes: text and pictures from unsloth's GGUFs (UD-IQ2_XXS 8.5 GB to UD-Q4_K_XL 17.6 GB; their root files and the `Mainline_Support` ones, mainline llama.cpp's `inkling2_loop` layout, alike) or our int4 g64 from the NVFP4 release; Vulkan and CUDA with a decode step in one frame of their dense chains (the routed experts on the card, the attention split over its positions), and the CPU. UD-Q4_K_XL decodes at 40.9-41.1 tok/s with CUDA, 39.2-39.4 with Vulkan and 8.0-8.1 on the CPU, and reads a 570-token prompt at 285-289 tok/s with CUDA and 270-277 with Vulkan.
> - **Qwen3.8-27B** (dense): text and images on CUDA, Vulkan and the CPU, its MTP head from a GGUF, and speculative decoding on CUDA with DFlash2.
> - **Kimi K3.1 Pro**: K3's weights with sparse attention past 2048 tokens, on the CPU, Vulkan and a new CUDA chain.
> …

### [v2.1.0](https://github.com/JustVugg/colibri/releases/tag/v2.1.0) — colibri v2.1.0
<sub>2026-10-31 · 1mo ago</sub>

> **Huge open models on the machine you already have**: on the CPU, on any GPU through Vulkan, on NVIDIA cards through CUDA. Pure C, one file per model family.
> 387 pull requests since v2.0.0, 208 of them from 35 contributors. GGUF files now run natively on every engine, read exactly as published. Four new models arrive, Mistral-Large-4 (1T) among them. CUDA gets device chains of its own and a routed-expert tier for every engine. Qwen3.8-Flash-Next runs a 256k context at the speed of 64k, an agent's turns read only what is new, and there is a new chat UI.
> <p align="center">
>   <img src="https://raw.githubusercontent.com/JustVugg/colibri/v2.1.0/docs/media/ui/ui-experts.png" width="900" alt="the new chat UI with the expert map open">
> </p>
> **Highlights**
> …

### [v2.0.0](https://github.com/JustVugg/colibri/releases/tag/v2.0.0) — colibri v2.0.0
<sub>2026-10-06 · 2mo ago</sub>

> 169 pull requests since v1.12.1, 88 of them from contributors. Every MoE
> engine now runs on any GPU a Vulkan driver can see: the routed experts on a
> shared device tier, the dense layers on a device chain (all of them, or the
> first N that fit), and a second GPU for more experts. Three model families
> arrive (MiMo-V2.6, Qwen3-Coder, Qwen-Image-2.1) and one dense checkpoint
> (Qwen3.8-27B). Qwen3.8 Flash Next gets int4 experts and speculative decoding
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Merge pull request #3286 from JustVugg/dev](https://github.com/JustVugg/colibri/commit/3f367b9bd0b426db1856948c0df94219e1b1a0b7) | JustVugg |
| 2026-12-06 | [Merge pull request #3283 from JustVugg/batch/2026-12-06-kvplan](https://github.com/JustVugg/colibri/commit/4ef6dc7c3dd425964d14d1f8e4591f81d16d0ff0) | JustVugg |
| 2026-12-06 | [Merge pull request #3282 from JustVugg/batch/2026-12-06-qwen4](https://github.com/JustVugg/colibri/commit/3232a46dee2153aff837aa29e8ce4d0d64086eab) | JustVugg |
| 2026-12-06 | [colibri 2.4.0](https://github.com/JustVugg/colibri/commit/5ef1c8a974367011c4b3c05238d31fdbefe8d818) | JustVugg |
| 2026-12-06 | [CHANGELOG: the KV plan's fixes for small cards (#3249, #3247)](https://github.com/JustVugg/colibri/commit/9adabbf1befdb48c424f0997575bf734cc18090a) | JustVugg |
| 2026-12-06 | [qwen36: a card short of its experts keeps room for 2048-row prompt ch…](https://github.com/JustVugg/colibri/commit/4f5ac6c687fa29d4c71bd05fd4990b364f717ff6) | JustVugg |
| 2026-12-06 | [Vulkan: the frame governor at 1500 ms, a level back under half of it …](https://github.com/JustVugg/colibri/commit/81d6f752651fff0b9c8ee24caae6d9c96566829d) | JustVugg |
| 2026-12-06 | [qwen36: planned places only from the room past every expert (#3247)](https://github.com/JustVugg/colibri/commit/95682ac5e06ff3a3db425f59d2fd1dcbf9d4d6ea) | JustVugg |
| 2026-12-06 | [CUDA: the trunk is placed against the KV mirrors at their least, not …](https://github.com/JustVugg/colibri/commit/906f329a0ea8ce584971a032067cd4e476cd4b3c) | JustVugg |
| 2026-12-06 | [batch: the loader's ABI tripwire counts the two vision entries (76 ex…](https://github.com/JustVugg/colibri/commit/75568d85a0b056305d2202162cfb22cdd0edf69d) | JustVugg |

[See all commits ↗](https://github.com/JustVugg/colibri/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JustVugg/colibri.git
```
