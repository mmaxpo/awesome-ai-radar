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
| ⭐ **Stars** | 54.9k |
| 🍴 **Forks** | 6.6k |
| 🐞 **Open issues + PRs** | [142](https://github.com/JustVugg/colibri/issues) |
| 💻 **Languages** | C 55% · Python 30% · Cuda 8% · Shell 3% · HTML 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-03 (2d ago) |
| 📅 **Created** | 2026-07-01 |
| 📦 **Latest release** | [v2.3.0](https://github.com/JustVugg/colibri/releases/tag/v2.3.0) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.9 MB |
| 🌐 **Website** | https://justvugg.github.io/colibri |

## 📦 Recent releases

### [v2.3.0](https://github.com/JustVugg/colibri/releases/tag/v2.3.0) — colibri v2.3.0
<sub>2026-12-03 · 2d ago</sub>

> colibri 2.3.0: everything since 2.2.0 (2026-11-22), 189 pull requests, 144 of them from 23 contributors. The full list is in [CHANGELOG.md](https://github.com/JustVugg/colibri/blob/v2.3.0/CHANGELOG.md).
> colibri is a hierarchical inference engine: what fits stays on the card and in RAM, the rest streams from the SSD, and the CPU computes beside the GPU. This release made every level of that hierarchy faster.
> **Faster at every level**
> Measured on an RTX PRO 4000 Blackwell (24 GB) with an i5-13500 and 62 GB of RAM unless another machine is named.
> - **Streaming from RAM and the SSD** (#3168): the CUDA tier gathers a step's rows on the card, keeps its RAM slots pinned, prefetches beside a step instead of inside it, and lets the CPU compute its experts while the card is busy. An agent's prompt of about 10K tokens: GLM-5.3 Flash UD-IQ2_XXS 115.8 -> 40 s, DeepSeek V4.1 107.4 -> 54-55 s (decode 9.1-9.4 -> 9.7-9.9 tok/s), and Qwen3.8-Flash-Next with 32 GB of RAM 309 -> 22.5 s.
> - **The GPU**: DeepSeek V4 Flash and MiMo-V2.6 run their layers on the CUDA chain while the routed experts stay on the tier. V4 Flash UD-IQ1_S reads a 1000-token prompt at 54.6-59.2 tok/s instead of 27.4-28.0 and decodes its fourth answer at 11.13-11.32; MiMo-V2.6 reads a 2,832-token prompt in 86.9 s instead of 296.5. Qwen-Image runs its denoising and its VAE on the card: 1024x1024 in 23.7 s (46.6 with Vulkan). Inkling-2-Mini's prompt chunks run in the frame: 1,212 tok/s with CUDA (333 before) and 830 with Vulkan (290).
> …

### [v2.2.0](https://github.com/JustVugg/colibri/releases/tag/v2.2.0) — colibri v2.2.0
<sub>2026-11-22 · 12d ago</sub>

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
<sub>2026-10-06 · 1mo ago</sub>

> 169 pull requests since v1.12.1, 88 of them from contributors. Every MoE
> engine now runs on any GPU a Vulkan driver can see: the routed experts on a
> shared device tier, the dense layers on a device chain (all of them, or the
> first N that fit), and a second GPU for more experts. Three model families
> arrive (MiMo-V2.6, Qwen3-Coder, Qwen-Image-2.1) and one dense checkpoint
> (Qwen3.8-27B). Qwen3.8 Flash Next gets int4 experts and speculative decoding
> …

### [v1.12.1](https://github.com/JustVugg/colibri/releases/tag/v1.12.1) — colibri 1.12.1
<sub>2026-09-24 · 2mo ago</sub>

> 96 pull requests since v1.12.0, 80 of them from contributors. Two tokenizers
> brought back to the reference, brio on the ninth engine, `coli chat` working
> again at the default context on two families, and a placement decision that
> is now measured on the card in front of it instead of predicted.
> **Tokenizers, measured against the reference**
> - **#1654**: qwen36 tokenized differently from HF `tokenizers` in two ways.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [Merge pull request #3018 from JustVugg/dev](https://github.com/JustVugg/colibri/commit/2a89b1db88c2dac71d365c11385522da45e2e3b3) | JustVugg |
| 2026-12-03 | [Merge pull request #3226 from JustVugg/batch/2026-12-02-vkfma](https://github.com/JustVugg/colibri/commit/c8c281865b6c3cacb289fa470755c3083d45e8db) | JustVugg |
| 2026-12-02 | [vulkan: a pipelines' cache shorter than its header after the data cal…](https://github.com/JustVugg/colibri/commit/75608d14adec5eee7c9929d2b299c1ec04db6dd1) | JustVugg |
| 2026-12-02 | [vulkan: the pipelines' cache keeps the driver's results, the test ski…](https://github.com/JustVugg/colibri/commit/f76842045187be3efc511834e2586dbd3e23da97) | JustVugg |
| 2026-12-02 | [vulkan: a driver that hands back no pipeline cache data keeps no file…](https://github.com/JustVugg/colibri/commit/b310185d132fce9895263e7811746b8e81c0ad10) | JustVugg |
| 2026-12-02 | [vulkan: DeepSeek V4's index scores in mode 10 as written-out fused mu…](https://github.com/JustVugg/colibri/commit/b8e20be06ebb7e891b6ad4fca62e00ceb2ea6e99) | JustVugg |
| 2026-12-02 | [Merge pull request #3219 from JustVugg/batch/2026-12-02-site](https://github.com/JustVugg/colibri/commit/73d918d5c4721eb4996224e9289471fcb2ac4578) | JustVugg |
| 2026-12-02 | [Merge pull request #3218 from JustVugg/batch/2026-12-02-api](https://github.com/JustVugg/colibri/commit/9f352193452bb8b30c7a4776ef76475c91b04cbd) | JustVugg |
| 2026-12-02 | [changelog: the CUDA tier's streaming work of #3168 in 2.3.0](https://github.com/JustVugg/colibri/commit/1562c475fda1d112ab47e42188ae59a4904c84f7) | JustVugg |
| 2026-12-02 | [Merge pull request #3217 from JustVugg/batch/2026-12-02-rel23](https://github.com/JustVugg/colibri/commit/6a9b516c91a757574cb7f14429fbcd3e1607bacb) | JustVugg |

[See all commits ↗](https://github.com/JustVugg/colibri/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JustVugg/colibri.git
```
