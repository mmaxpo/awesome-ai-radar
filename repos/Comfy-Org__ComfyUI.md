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
| ⭐ **Stars** | 154.1k |
| 🍴 **Forks** | 18.6k |
| 🐞 **Open issues + PRs** | [6.0k](https://github.com/Comfy-Org/ComfyUI/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | GPL-3.0 |
| 🏷 **Topics** | `stable-diffusion` `pytorch` `ai` `python` `comfy` `comfyui` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2023-01-17 |
| 📦 **Latest release** | [v0.50.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.50.0) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 110.2 MB |
| 🌐 **Website** | https://www.comfy.org/ |

## 📦 Recent releases

### [v0.50.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.50.0)
<sub>2026-12-23 · 7d ago</sub>

> **What's Changed**
> * Optimize resident quantized weights for GEMM by @rattus128 in https://github.com/Comfy-Org/ComfyUI/pull/17861
> * Fix portable release CI. by @comfyanonymous in https://github.com/Comfy-Org/ComfyUI/pull/18461
> * Update workflow templates to v0.11.136 by @comfyui-wiki in https://github.com/Comfy-Org/ComfyUI/pull/18463
> * Use comfy-kitchen mesh ops on HIP as well as CUDA by @0xDELUXA in https://github.com/Comfy-Org/ComfyUI/pull/17581
> * Support bundled DFlash M8/M16 decoding for Qwen by @rattus128 in https://github.com/Comfy-Org/ComfyUI/pull/18078
> …

### [v0.49.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.49.0)
<sub>2026-12-15 · 16d ago</sub>

> **Highlights**
> * ACE Music V1 Flash
> * Seemless Tiling nodes that work on many modern models to generate seemless textures. Use the "Seemless Tiling" and "Seemless Tiling (VAE)" nodes. Supported model families: Flux, Ideogram, Krea, MOSS, Qwen Image, Z image, Minimax Image.
> * Spark attention now works on GPUs as old as the 20 and 16 series. If you don't know what spark attention is try the "Model Sparse Attention" node in your favourite video workflow and enjoy the speed boost at the cost of some quality.
> * Various fixes, improvements and optimizations.
> **What's Changed**
> …

### [v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)
<sub>2026-12-09 · 21d ago</sub>

> **Highlights**
> * Ideogram 4.6
> * Spark attention on both Nvidia and AMD: use the "Model Sparse Attention" node.
> * Fast PAN2
> * [38 layers yue 2 finetune](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B)
> * Direct3D-V3
> …

### [v0.47.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.47.0)
<sub>2026-12-02 · 29d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [Update PyTorch installation commands for CUDA and ROCm (#18784)](https://github.com/Comfy-Org/ComfyUI/commit/507b58302b1a4c466d64be50aca5173c88c30da6) | comfyanonymous |
| 2026-12-31 | [[Partner Nodes] feat(Qwen): add Qwen-Image 3.5 (#18770)](https://github.com/Comfy-Org/ComfyUI/commit/d23ff2d42f8eefd28f2a5bba77f7faf04ec22676) | bigcat88 |
| 2026-12-31 | [[Partner Nodes] feat(Quiver,Google): move nodes to Comfy Router (#18740)](https://github.com/Comfy-Org/ComfyUI/commit/986ebad894a52a442c6ead08f3522d582cb48f3b) | bigcat88 |
| 2026-12-30 | [Make ImageInvert work with masks. (#18777)](https://github.com/Comfy-Org/ComfyUI/commit/efec4b05cdedf766eaa4cb76135dc22fc35a6a48) | comfyanonymous |
| 2026-12-29 | [Make Morphology node work on masks. (#18748)](https://github.com/Comfy-Org/ComfyUI/commit/b1236404b5548be324833da7504bf4152eface82) | comfyanonymous |
| 2026-12-29 | [bump manager version to 4.8 (#18737)](https://github.com/Comfy-Org/ComfyUI/commit/506bd3abf689504ee720b8da51b72b1247eb72c4) | ltdrdata |
| 2026-12-29 | [[Partner Nodes] chore(Bria): update image editing price badges (#18742)](https://github.com/Comfy-Org/ComfyUI/commit/b4856d12a93d5521c5722d80b903a47550947e9a) | bigcat88 |
| 2026-12-28 | [Make GetImageSize work with images and masks. (#18719)](https://github.com/Comfy-Org/ComfyUI/commit/cf82f2ac9899a04303c1b7cdbbfb17e5c74d0733) | comfyanonymous |
| 2026-12-28 | [[Partner Nodes] fix(Tencent): return GLB from Hy3D 3D Part and add Po…](https://github.com/Comfy-Org/ComfyUI/commit/f0c5e28f8d8e083bff003c144175964b94e40eaf) | bigcat88 |
| 2026-12-28 | [[Partner Nodes] feat(Google): move Nano Banana nodes to Comfy Router …](https://github.com/Comfy-Org/ComfyUI/commit/f62c5509f4d076c5981c37f3c1289c53bced039a) | bigcat88 |

[See all commits ↗](https://github.com/Comfy-Org/ComfyUI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Comfy-Org/ComfyUI.git
```
