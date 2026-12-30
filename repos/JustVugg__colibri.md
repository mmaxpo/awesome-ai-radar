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
| ⭐ **Stars** | 58.0k |
| 🍴 **Forks** | 7.0k |
| 🐞 **Open issues + PRs** | [154](https://github.com/JustVugg/colibri/issues) |
| 💻 **Languages** | C 50% · Python 27% · Cuda 8% · C++ 8% · HTML 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-07-01 |
| 📦 **Latest release** | [v2.5.0](https://github.com/JustVugg/colibri/releases/tag/v2.5.0) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 83.1 MB |
| 🌐 **Website** | https://justvugg.github.io/colibri |

## 📦 Recent releases

### [v2.5.0](https://github.com/JustVugg/colibri/releases/tag/v2.5.0) — colibri v2.5.0
<sub>2026-12-28 · yesterday</sub>

> colibri 2.5.0: a desktop app, prebuilt engine packages for every system, Intel GPUs, Apple's GPU for the chain engines, DGX Spark, and four new model families. The full list is in [CHANGELOG.md](https://github.com/JustVugg/colibri/blob/v2.5.0/CHANGELOG.md).
> **Install**
> - **The desktop app**: a `setup.exe` for Windows, a `.dmg` for macOS on Apple silicon, a `.deb` and an AppImage for Linux. The terminal is inside; nothing else to install. Not signed yet.
> - **The terminal**: `colibri launch` takes the engine package this computer needs from the release (CUDA 13, ROCm, Metal, Vulkan or the CPU), measures the backends where the faster is not plain, and can tune colibri for the computer. Nothing is compiled on it.
> **New models**
> - **NemoChonk-Nano (Mistral 5 Nano 95B-A7B)**: CPU, CUDA (down to V100) and HIP, Metal in a build on the Mac, with pictures, its prefix store and the experts read whole from the disk.
> …

### [v2.4.0](https://github.com/JustVugg/colibri/releases/tag/v2.4.0) — colibri v2.4.0
<sub>2026-12-06 · 23d ago</sub>

> colibri 2.4.0: Qwen4-35B-A3B with CUDA, Vulkan and on the CPU, and pictures on the GPU. 13 pull requests, 11 of them from 4 contributors. The full list is in [CHANGELOG.md](https://github.com/JustVugg/colibri/blob/v2.4.0/CHANGELOG.md).
> Measured on an RTX PRO 4000 Blackwell (24 GB) with an i5-13500 and 62 GB of RAM.
> **Qwen4-35B-A3B**
> 35 billion parameters, 3 billion of them at work for each token: 256 experts in each of its 40 layers, 8 of them a token. Qwen4 runs in the Qwen3.8 engine with its n-gram table, its vision tower and its MTP head, its chat template with `reasoning_effort` from `off` to `xhigh`, and its XML tool calls.
> ```
> ./start-here.sh --model qwen4-35b        # unsloth's UD-Q4_K_XL
> …

### [v2.3.0](https://github.com/JustVugg/colibri/releases/tag/v2.3.0) — colibri v2.3.0
<sub>2026-12-03 · 27d ago</sub>

> colibri 2.3.0: everything since 2.2.0 (2026-11-22), 189 pull requests, 144 of them from 23 contributors. The full list is in [CHANGELOG.md](https://github.com/JustVugg/colibri/blob/v2.3.0/CHANGELOG.md).
> colibri is a hierarchical inference engine: what fits stays on the card and in RAM, the rest streams from the SSD, and the CPU computes beside the GPU. This release made every level of that hierarchy faster.
> **Faster at every level**
> Measured on an RTX PRO 4000 Blackwell (24 GB) with an i5-13500 and 62 GB of RAM unless another machine is named.
> - **Streaming from RAM and the SSD** (#3168): the CUDA tier gathers a step's rows on the card, keeps its RAM slots pinned, prefetches beside a step instead of inside it, and lets the CPU compute its experts while the card is busy. An agent's prompt of about 10K tokens: GLM-5.3 Flash UD-IQ2_XXS 115.8 -> 40 s, DeepSeek V4.1 107.4 -> 54-55 s (decode 9.1-9.4 -> 9.7-9.9 tok/s), and Qwen3.8-Flash-Next with 32 GB of RAM 309 -> 22.5 s.
> - **The GPU**: DeepSeek V4 Flash and MiMo-V2.6 run their layers on the CUDA chain while the routed experts stay on the tier. V4 Flash UD-IQ1_S reads a 1000-token prompt at 54.6-59.2 tok/s instead of 27.4-28.0 and decodes its fourth answer at 11.13-11.32; MiMo-V2.6 reads a 2,832-token prompt in 86.9 s instead of 296.5. Qwen-Image runs its denoising and its VAE on the card: 1024x1024 in 23.7 s (46.6 with Vulkan). Inkling-2-Mini's prompt chunks run in the frame: 1,212 tok/s with CUDA (333 before) and 830 with Vulkan (290).
> …

### [v2.2.0](https://github.com/JustVugg/colibri/releases/tag/v2.2.0) — colibri v2.2.0
<sub>2026-11-22 · 1mo ago</sub>

> colibri 2.2.0: everything since 2.1.0 (2026-10-31). The full list is in [CHANGELOG.md](https://github.com/JustVugg/colibri/blob/v2.2.0/CHANGELOG.md).
> **New models**
> - **Inkling-2-Small** (594B, 17B active, Apache 2.0): text, pictures and tools, from unsloth's GGUFs (UD-IQ1_S 171.7 GB to UD-Q4_K_XL 354 GB, pictures through the mmproj) or our int4 g64 converted from the NVFP4 release; CUDA and Vulkan, an MTP drafter (`INK2_MTP=1`).
> - **Inkling-2-Mini** (26.4B, 3.4B active, Apache 2.0), whose middle layers run three passes: text and pictures from unsloth's GGUFs (UD-IQ2_XXS 8.5 GB to UD-Q4_K_XL 17.6 GB; their root files and the `Mainline_Support` ones, mainline llama.cpp's `inkling2_loop` layout, alike) or our int4 g64 from the NVFP4 release; Vulkan and CUDA with a decode step in one frame of their dense chains (the routed experts on the card, the attention split over its positions), and the CPU. UD-Q4_K_XL decodes at 40.9-41.1 tok/s with CUDA, 39.2-39.4 with Vulkan and 8.0-8.1 on the CPU, and reads a 570-token prompt at 285-289 tok/s with CUDA and 270-277 with Vulkan.
> - **Qwen3.8-27B** (dense): text and images on CUDA, Vulkan and the CPU, its MTP head from a GGUF, and speculative decoding on CUDA with DFlash2.
> - **Kimi K3.1 Pro**: K3's weights with sparse attention past 2048 tokens, on the CPU, Vulkan and a new CUDA chain.
> …

### [v2.1.0](https://github.com/JustVugg/colibri/releases/tag/v2.1.0) — colibri v2.1.0
<sub>2026-10-31 · 2mo ago</sub>

> **Huge open models on the machine you already have**: on the CPU, on any GPU through Vulkan, on NVIDIA cards through CUDA. Pure C, one file per model family.
> 387 pull requests since v2.0.0, 208 of them from 35 contributors. GGUF files now run natively on every engine, read exactly as published. Four new models arrive, Mistral-Large-4 (1T) among them. CUDA gets device chains of its own and a routed-expert tier for every engine. Qwen3.8-Flash-Next runs a 256k context at the speed of 64k, an agent's turns read only what is new, and there is a new chat UI.
> <p align="center">
>   <img src="https://raw.githubusercontent.com/JustVugg/colibri/v2.1.0/docs/media/ui/ui-experts.png" width="900" alt="the new chat UI with the expert map open">
> </p>
> **Highlights**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [Merge pull request #3644 from JustVugg/dev](https://github.com/JustVugg/colibri/commit/250de8cee0a18a2fb5c4fb6ce5cf5a0d8532b5ca) | JustVugg |
| 2026-12-28 | [Merge pull request #3641 from JustVugg/release/2.5.0](https://github.com/JustVugg/colibri/commit/db94e336f967309e16c40a5bfccea81757460bfb) | JustVugg |
| 2026-12-28 | [ci: the macOS gate gets 75 minutes](https://github.com/JustVugg/colibri/commit/67bfd034f0cd22dbb90f0e53158f317f553f0641) | JustVugg |
| 2026-12-27 | [ui: /doc/extract reads a small body before it refuses](https://github.com/JustVugg/colibri/commit/8b2ad2888d2648b85b5501633444d429a737f6bc) | JustVugg |
| 2026-12-27 | [colibri 2.5.0](https://github.com/JustVugg/colibri/commit/073b17e87ee70eab7cfaf973df33ff0f0a0b3114) | JustVugg |
| 2026-12-27 | [Merge pull request #3634 from JustVugg/batch/2026-12-27-contrib](https://github.com/JustVugg/colibri/commit/eafb64f2b89bc019d9f141d10d5fddb9efbd221f) | JustVugg |
| 2026-12-27 | [test_installer_feed: the saved folder is the same folder, whatever it…](https://github.com/JustVugg/colibri/commit/645ce500165af4decbbeb0d3ddcc19cda1258843) | JustVugg |
| 2026-12-27 | [Merge dev into batch/2026-12-27-contrib](https://github.com/JustVugg/colibri/commit/b643acd141feece1223e9a6a5b9cd8d09e5d7c8b) | JustVugg |
| 2026-12-27 | [Merge pull request #3633 from JustVugg/fix/2026-12-27-issues](https://github.com/JustVugg/colibri/commit/a90e4ee183891afcb8e17ee46029deedb5b88bd1) | JustVugg |
| 2026-12-27 | [Merge pull request #2922 from mrighini/sycl/dnnl-attn](https://github.com/JustVugg/colibri/commit/8301bd22931112ea16f0402f2d47ff02ea19f4f2) | JustVugg |

[See all commits ↗](https://github.com/JustVugg/colibri/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JustVugg/colibri.git
```
