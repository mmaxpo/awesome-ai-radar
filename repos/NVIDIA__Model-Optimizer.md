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
| ⭐ **Stars** | 5.8k |
| 🍴 **Forks** | 873 |
| 🐞 **Open issues + PRs** | [643](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 245.4 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — ModelOpt 0.48.1 Release
<sub>2026-12-09 · yesterday</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.48.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1rc0) _(pre-release)_
<sub>2026-12-09 · yesterday</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.48.1rc0/nvidia_modelopt-0.48.1rc0-py3-none-any.whl"
> ```

### [0.49.0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0) — ModelOpt 0.49.0 Release
<sub>2026-12-09 · today</sub>

> **New Features**
> **Quantization - ONNX**
> - The Windows ONNX LLM quantization example supports text calibration for hybrid decoder inputs, including embedding-only exports and linear-attention states, and keeps small constants inline when exporting external weights. Install the example requirements with Transformers `>=5.5,<5.19` (previously `<5.0.0`).
> - Add opt-in `awqlite_reuse_activations` (default: False) to share calibration activations across adjacent weights with the same input in per-node ONNX AWQ Lite/Full. For stochastic graphs, enabling reuse shares captured samples across those weights.
> - ONNX AutoTune can now upload its remote safety engine to a chosen path with `autotune_remote_model_path` / `--autotune_remote_model_path` (`--remote_model_path` in the AutoTune CLI); its unique temporary filename remains the default.
> - On Linux x86-64, the ONNX extra now selects ONNX Runtime 1.30.x and CUDA 13 packages by default. GPU calibration requires a compatible CUDA 13 runtime and driver; other platforms retain their existing dependency selections.
> …

### [0.49.0rc2](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc2) _(pre-release)_
<sub>2026-12-08 · yesterday</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc2/nvidia_modelopt-0.49.0rc2-py3-none-any.whl"
> ```

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · 8d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [Warn when exporting MoE experts quantized in more than one format (#3…](https://github.com/NVIDIA/Model-Optimizer/commit/377b40e7e0052f3e5dc71d5b3cd26bb2ea7bdb65) | kevalmorabia97 |
| 2026-12-10 | [[NVBug 7221487] Update torch and transformers versions in Windows exa…](https://github.com/NVIDIA/Model-Optimizer/commit/b6362e853541b5ac8b6b576c76302749648eedb5) | aimee-hou |
| 2026-12-10 | [fix: name LiLiCorr reranker MLPs as the serving loaders do (#3061)](https://github.com/NVIDIA/Model-Optimizer/commit/bdccf223ec8334c6dd15d78ad91d7777683ed9b2) | yeyu-nvidia |
| 2026-12-10 | [fix(quantization): hand TE attention one Q/K/V layout under KV-cache …](https://github.com/NVIDIA/Model-Optimizer/commit/3f8465d33a633bc3c253260012a2431df1741050) | yeyu-nvidia |
| 2026-12-10 | [fix: make the VLM pixel cap bind for images, and warn on an empty ass…](https://github.com/NVIDIA/Model-Optimizer/commit/9fa4c5620d10a75c2beebc2037788ebd856ef05b) | yeyu-nvidia |
| 2026-12-10 | [Add a held-out eval split for sparse-policy external draft training (…](https://github.com/NVIDIA/Model-Optimizer/commit/f10a8b4863a3891dc7c78a5506d9faaa464a3e0c) | phicksy |
| 2026-12-10 | [[3/5] Add DeepSeek-V4 native MTP adapter (#3575)](https://github.com/NVIDIA/Model-Optimizer/commit/2be754f91b8ac22d3754f7d2cfb28c1c771d0580) | talorabr |
| 2026-12-10 | [Add offline acceptance length evaluation for external drafts (#3729)](https://github.com/NVIDIA/Model-Optimizer/commit/989ba297bfaabb181bb9a8ef897bc00fd664d25f) | phicksy |
| 2026-12-10 | [NVBug 7137329: Save the tokenizer to the llm_qat QLoRA base_model exp…](https://github.com/NVIDIA/Model-Optimizer/commit/c65c9964b3ef4a997e9fbd617ae599baa51aa101) | jzh26 |
| 2026-12-10 | [test(onnx): expand unit test coverage for quantization and graph surg…](https://github.com/NVIDIA/Model-Optimizer/commit/356b061dd30b18bba1c6d18463f39821b87ca097) | joe-nv |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
