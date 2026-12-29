# NVIDIA/Model-Optimizer

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/NVIDIA/Model-Optimizer)

> A unified library of SOTA model optimization techniques like quantization, distillation, pruning, neural architecture search, speculative decoding, etc. It compresses deep learning models for downstream deployment frameworks like TensorRT-LLM, TensorRT, vLLM, etc. to optimize inference speed.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Quantize and optimize models for local hardware |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 5.9k |
| 🍴 **Forks** | 905 |
| 🐞 **Open issues + PRs** | [715](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 193.3 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — ModelOpt 0.48.1 Release
<sub>2026-12-09 · 19d ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.48.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1rc0) _(pre-release)_
<sub>2026-12-09 · 19d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.48.1rc0/nvidia_modelopt-0.48.1rc0-py3-none-any.whl"
> ```

### [0.49.0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0) — ModelOpt 0.49.0 Release
<sub>2026-12-09 · 19d ago</sub>

> **New Features**
> **Quantization - ONNX**
> - The Windows ONNX LLM quantization example supports text calibration for hybrid decoder inputs, including embedding-only exports and linear-attention states, and keeps small constants inline when exporting external weights. Install the example requirements with Transformers `>=5.5,<5.19` (previously `<5.0.0`).
> - Add opt-in `awqlite_reuse_activations` (default: False) to share calibration activations across adjacent weights with the same input in per-node ONNX AWQ Lite/Full. For stochastic graphs, enabling reuse shares captured samples across those weights.
> - ONNX AutoTune can now upload its remote safety engine to a chosen path with `autotune_remote_model_path` / `--autotune_remote_model_path` (`--remote_model_path` in the AutoTune CLI); its unique temporary filename remains the default.
> - On Linux x86-64, the ONNX extra now selects ONNX Runtime 1.30.x and CUDA 13 packages by default. GPU calibration requires a compatible CUDA 13 runtime and driver; other platforms retain their existing dependency selections.
> …

### [0.49.0rc2](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc2) _(pre-release)_
<sub>2026-12-08 · 20d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc2/nvidia_modelopt-0.49.0rc2-py3-none-any.whl"
> ```

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · 27d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [Sample calibration data randomly and pack each source into its own ro…](https://github.com/NVIDIA/Model-Optimizer/commit/e9aaed0351d1d684891451dc11e7d0521b3ba55b) | kevalmorabia97 |
| 2026-12-29 | [Add vLLM deploy case for Qwen4-35B-A3B-FP4-Local (#3988)](https://github.com/NVIDIA/Model-Optimizer/commit/e7cebd46d3fe6b174864eaa3eaf0d384a703c3fe) | yingguo-trt |
| 2026-12-29 | [Add TRT-LLM VisualGen deploy cases for MiniMax-H3 NVFP4 and FP8 (#3952)](https://github.com/NVIDIA/Model-Optimizer/commit/1c74ff1cb2791f3c670462ca6b86575b3b5d5d25) | yingguo-trt |
| 2026-12-23 | [Share global QKV weight scales when HF export skips the MTP head (#3959)](https://github.com/NVIDIA/Model-Optimizer/commit/bcfdb89af648fb2a474929591d7fd459c842f9ab) | meenchen |
| 2026-12-22 | [Note the Megatron export models dropped from nemo:27.02 in the change…](https://github.com/NVIDIA/Model-Optimizer/commit/ccc70515d50a70f19a6fa3cbe6b26f3c20db1ada) | kevalmorabia97 |
| 2026-12-22 | [Add NVFP4 deploy cases for Qwen4-35B, Step-3.7-Flash, and K-EXAONE-2.…](https://github.com/NVIDIA/Model-Optimizer/commit/00217cca67a2f617773ab48306cf09c12d82f890) | yingguo-trt |
| 2026-12-21 | [[NVBug 7128605] Fix Qwen3.5 W4A8 AutoQuantize QKV loading in TensorRT…](https://github.com/NVIDIA/Model-Optimizer/commit/3f0dba668941fd674db1f7b4c708453c547a93d3) | meenchen |
| 2026-12-21 | [Spec-dec validate: check the target layers the engine captures (#3949)](https://github.com/NVIDIA/Model-Optimizer/commit/9e6141594942150688392f4ecb58e123fc66765d) | Zhehao-Hu |
| 2026-12-21 | [Add deployment test cases for GLM-5.3 and GLM-5.3-Flash NVFP4 checkpo…](https://github.com/NVIDIA/Model-Optimizer/commit/6091b652ffc06a5b89681175bf79e5673ad23e4b) | yingguo-trt |
| 2026-12-19 | [Move the Megatron CI lanes to NeMo 26.12 and drop older-container wor…](https://github.com/NVIDIA/Model-Optimizer/commit/38d15677068f1d923d0066dd7c50060506a9adc2) | kevalmorabia97 |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
