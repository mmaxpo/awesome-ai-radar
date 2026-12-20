# Comfy-Org/ComfyUI

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/Comfy-Org/ComfyUI)

> The most powerful and modular diffusion model GUI, api and backend with a graph/nodes interface. The fastest local inference engine in the world.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖼 Image & video generation |
| **Project** | — |
| **Why it's worth a look** | Node-based diffusion GUI/API — image & video pipelines |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 152.1k |
| 🍴 **Forks** | 18.3k |
| 🐞 **Open issues + PRs** | [5.9k](https://github.com/Comfy-Org/ComfyUI/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | GPL-3.0 |
| 🏷 **Topics** | `stable-diffusion` `pytorch` `ai` `python` `comfy` `comfyui` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2023-01-17 |
| 📦 **Latest release** | [v0.49.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.49.0) — 2026-12-15 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 109.5 MB |
| 🌐 **Website** | https://www.comfy.org/ |

## 📦 Recent releases

### [v0.49.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.49.0)
<sub>2026-12-15 · 5d ago</sub>

> **Highlights**
> * ACE Music V1 Flash
> * Seemless Tiling nodes that work on many modern models to generate seemless textures. Use the "Seemless Tiling" and "Seemless Tiling (VAE)" nodes. Supported model families: Flux, Ideogram, Krea, MOSS, Qwen Image, Z image, Minimax Image.
> * Spark attention now works on GPUs as old as the 20 and 16 series. If you don't know what spark attention is try the "Model Sparse Attention" node in your favourite video workflow and enjoy the speed boost at the cost of some quality.
> * Various fixes, improvements and optimizations.
> **What's Changed**
> …

### [v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)
<sub>2026-12-09 · 10d ago</sub>

> **Highlights**
> * Ideogram 4.6
> * Spark attention on both Nvidia and AMD: use the "Model Sparse Attention" node.
> * Fast PAN2
> * [38 layers yue 2 finetune](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B)
> * Direct3D-V3
> …

### [v0.47.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.47.0)
<sub>2026-12-02 · 18d ago</sub>

> **What's Changed**
> * Add Partner Node PR title check by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/16918
> * Preserve frontend contract evidence in CodeRabbit reviews by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/17173
> * [Partner Nodes] feat(Tripo): add Smart UV node by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17827
> * [Partner Nodes] feat(Ideogram): add Ideogram 4.6 to the Ideogram Text to Image, Edit and Precise Edit nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17854
> * Update workflow templates to v0.11.112 by @comfyui-wiki in https://github.com/Comfy-Org/ComfyUI/pull/17856
> …

### [v0.46.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.46.0)
<sub>2026-11-18 · 1mo ago</sub>

> **What's Changed**
> * [Partner Nodes] feat(LTX): add AlphaGen, SDR to HDR, Reframe and Upscale nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17664
> * [Partner Nodes] feat(MiniMax): add MiniMax H3 Image node by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17661
> * Update workflow templates to v0.11.106 by @comfyui-wiki in https://github.com/Comfy-Org/ComfyUI/pull/17668
> * Fix for some workflows not working properly. by @comfyanonymous in https://github.com/Comfy-Org/ComfyUI/pull/17675
> * Conform Concatenate Video clips to the first clip's frame rate and audio (FRONT-3775) by @jtydhr88 in https://github.com/Comfy-Org/ComfyUI/pull/17621
> …

### [v0.45.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.45.0)
<sub>2026-11-10 · 1mo ago</sub>

> **What's Changed**
> * Bump comfyui-frontend-package to 1.58.5 by @comfy-pr-bot in https://github.com/Comfy-Org/ComfyUI/pull/17442
> * Add better error for when pixel_space VAE wrongly selected. by @comfyanonymous in https://github.com/Comfy-Org/ComfyUI/pull/17518
> * Make SeedVR2 VAE slice length adaptive to free memory by @kijai in https://github.com/Comfy-Org/ComfyUI/pull/17508
> * [Partner Nodes] feat(Pika): add Pika H3 Flex nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17509
> * [Partner Nodes] feat(Pika): add Pika Soundtrack, SFX and Music nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17328
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [Fallback to conv2d if possible. It's faster on AMD and some Nvidia GP…](https://github.com/Comfy-Org/ComfyUI/commit/3c786618c44d24ee483cc5a5ca9f943e10a8ee3a) | comfyanonymous |
| 2026-12-19 | [bump manager version to 4.7 (#18592)](https://github.com/Comfy-Org/ComfyUI/commit/aedb322f9891a5360c6bbca79790f03b40c0b40f) | ltdrdata |
| 2026-12-19 | [Fix lora training issues on some models. (#18576)](https://github.com/Comfy-Org/ComfyUI/commit/3345662d7ab15b79fad722a618152b8d3d4dc7a7) | comfyanonymous |
| 2026-12-18 | [Batch a whole tile row per decoder call for MiniMax H3 stills (#18572)](https://github.com/Comfy-Org/ComfyUI/commit/677c36e228969ff3bb537731f0bda10aad67c355) | kijai |
| 2026-12-18 | [[Partner Nodes] feat(OpenAI): move nodes to Comfy Router (#18552)](https://github.com/Comfy-Org/ComfyUI/commit/f87f531462dd4dab331ee3ae66eeae4e21b73cd1) | bigcat88 |
| 2026-12-18 | [Update workflow templates to v0.11.142 (#18567)](https://github.com/Comfy-Org/ComfyUI/commit/36fc6480c8f2bc23c6e4f63d7a6d6323368437ce) | comfyui-wiki |
| 2026-12-18 | [[Partner Nodes] chore(Mirelo): update SFX price badges (#18568)](https://github.com/Comfy-Org/ComfyUI/commit/354a01e1febf82433e5b3639c777f90ec3dca8f9) | bigcat88 |
| 2026-12-18 | [[Partner Nodes] feat(ByteDance): add Seedance 2.6 model (#18565)](https://github.com/Comfy-Org/ComfyUI/commit/05a9c9af3146b32e49de607bde0b268eeb929067) | bigcat88 |
| 2026-12-18 | [[Partner Nodes] chore(Tencent): update Hy3D 3.6 price badges (#18541)](https://github.com/Comfy-Org/ComfyUI/commit/c4af008f71b4fc03ee2c9c168895dc0816355c55) | bigcat88 |
| 2026-12-18 | [[Partner Nodes] feat(Wan): add 4K and 4K HDR to HappyWan Prime (#18545)](https://github.com/Comfy-Org/ComfyUI/commit/35788a336db4f4e7b8f1cc6ce3d90ac851f6346c) | bigcat88 |

[See all commits ↗](https://github.com/Comfy-Org/ComfyUI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Comfy-Org/ComfyUI.git
```
