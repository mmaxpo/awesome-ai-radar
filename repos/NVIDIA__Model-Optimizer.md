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
| 🍴 **Forks** | 878 |
| 🐞 **Open issues + PRs** | [672](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 181.2 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — ModelOpt 0.48.1 Release
<sub>2026-12-09 · 6d ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.48.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1rc0) _(pre-release)_
<sub>2026-12-09 · 6d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.48.1rc0/nvidia_modelopt-0.48.1rc0-py3-none-any.whl"
> ```

### [0.49.0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0) — ModelOpt 0.49.0 Release
<sub>2026-12-09 · 6d ago</sub>

> **New Features**
> **Quantization - ONNX**
> - The Windows ONNX LLM quantization example supports text calibration for hybrid decoder inputs, including embedding-only exports and linear-attention states, and keeps small constants inline when exporting external weights. Install the example requirements with Transformers `>=5.5,<5.19` (previously `<5.0.0`).
> - Add opt-in `awqlite_reuse_activations` (default: False) to share calibration activations across adjacent weights with the same input in per-node ONNX AWQ Lite/Full. For stochastic graphs, enabling reuse shares captured samples across those weights.
> - ONNX AutoTune can now upload its remote safety engine to a chosen path with `autotune_remote_model_path` / `--autotune_remote_model_path` (`--remote_model_path` in the AutoTune CLI); its unique temporary filename remains the default.
> - On Linux x86-64, the ONNX extra now selects ONNX Runtime 1.30.x and CUDA 13 packages by default. GPU calibration requires a compatible CUDA 13 runtime and driver; other platforms retain their existing dependency selections.
> …

### [0.49.0rc2](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc2) _(pre-release)_
<sub>2026-12-08 · 7d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc2/nvidia_modelopt-0.49.0rc2-py3-none-any.whl"
> ```

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · 14d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [[OMNIML-6479] Fix evaluation guide links in the KTO tutorial (#3877)](https://github.com/NVIDIA/Model-Optimizer/commit/040c7ec5460e09a37b462310bd73c82b0a816310) | danielkorzekwa |
| 2026-12-16 | [docs: Add DeepSeek-V4-Flash IQ2_XXS PTQ and QAD announcement (#3726)](https://github.com/NVIDIA/Model-Optimizer/commit/8cff1f6ffe517d0cc551871fdcbee8d46cc713f1) | hychiang-git |
| 2026-12-16 | [[1/12] Replace legacy DLA helpers with an IR foundation (#3181)](https://github.com/NVIDIA/Model-Optimizer/commit/966971a9bbd18b5b0112f2d4c838bb4c508adb0e) | mgohil-png |
| 2026-12-16 | [[Speculative Decoding] LiLiCorr: an acceptance-length (TV) loss for t…](https://github.com/NVIDIA/Model-Optimizer/commit/7936eaf2b3766c05770bee70569eb918066c4011) | mrusanovsky |
| 2026-12-16 | [Search PRQ codewords with one thread per vector (#3863)](https://github.com/NVIDIA/Model-Optimizer/commit/5a73f28388d900cc59db128c67bb4bc94a9a62ff) | Fridah-nv |
| 2026-12-15 | [Use Bridge dtype-preserving API for fake-quantized HF export (#3812)](https://github.com/NVIDIA/Model-Optimizer/commit/7a500d7434a5dde7756ac19f490d461f66f3651d) | hychiang-git |
| 2026-12-15 | [Calibrate each weight once in max calibration (#3854)](https://github.com/NVIDIA/Model-Optimizer/commit/745d9a3b6bb3096801e7d47085f8c1e8a7f12616) | nvegesna-netizen |
| 2026-12-15 | [[2/4] Tool-neutral evaluation guidance and per-tool references (#3529)](https://github.com/NVIDIA/Model-Optimizer/commit/7926de3fbfa742484cab7e3799e5d4fe07c55da1) | juhi10071998 |
| 2026-12-15 | [[5/5] Export boosted DeepSeek-V4 native MTP checkpoints (#3621)](https://github.com/NVIDIA/Model-Optimizer/commit/840b6cb494fc05339cca5ac69dba346126b87b0b) | talorabr |
| 2026-12-15 | [Move the shared conditional top-k KL code to modelopt.eval (#3829)](https://github.com/NVIDIA/Model-Optimizer/commit/a862a9a3231b5391718f058772a93853a88ad87a) | ajrasane |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
