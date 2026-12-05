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
| ⭐ **Stars** | 5.7k |
| 🍴 **Forks** | 854 |
| 🐞 **Open issues + PRs** | [624](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — 2026-11-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 242.0 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · 3d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

### [0.49.0rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc0) _(pre-release)_
<sub>2026-11-16 · 18d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc0/nvidia_modelopt-0.49.0rc0-py3-none-any.whl"
> ```

### [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — ModelOpt 0.47.1 Release
<sub>2026-11-06 · 28d ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.47.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1rc0) _(pre-release)_
<sub>2026-11-05 · 1mo ago</sub>

> -

### [0.48.0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.0) — ModelOpt 0.48.0 Release
<sub>2026-11-02 · 1mo ago</sub>

> **New Features**
> **Sparsity**
> - Add skip-softmax calibration through vLLM for FlashAttention and FlashInfer, requiring `--validation_prompts_file` and validating serving sparsity on calibration and held-out prompts before exporting prefill/decode fits and their validation scope as `sparse_attention_config`. Calibration uses single-sequence, unchunked eager execution; serving preserves the calibrated 128-token KV-tile granularity and 128-row prefill Q tiles, autotunes only its execution schedule, and uses a smaller Q tile for one-token decode.
> - Sparse-only vLLM installs now reject unsupported DCP, DBO/ubatching, speculative decoding, and FULL mixed-batch CUDA graphs; calibrated decode also rejects FULL decode graphs.
> **Quantization**
> - Add metadata-only export specifications and non-mutating per-weight quantizer-state capture.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [[1/4] Apply checked Megatron checkpoint layouts (#3734)](https://github.com/NVIDIA/Model-Optimizer/commit/d63def425b15f7f2a158617acf74a6b030bbc066) | hychiang-git |
| 2026-12-05 | [[OMNIML-6666] [4/4] Document the move of hf_ptq's helpers into the li…](https://github.com/NVIDIA/Model-Optimizer/commit/58f6a438e295ddc50beb0a3f034633a1474537e8) | shengliangxu |
| 2026-12-04 | [Follow up on evaluation guide review feedback (#3721)](https://github.com/NVIDIA/Model-Optimizer/commit/6af89b6a61cd961ba5976bad2f18b95f240359e1) | danielkorzekwa |
| 2026-12-04 | [Export INT8 weight-only checkpoints through Megatron-Bridge (#3689)](https://github.com/NVIDIA/Model-Optimizer/commit/9c49ed1c6f69762734df993dbc9fd9016a3e3877) | kevalmorabia97 |
| 2026-12-04 | [[1/4] [6466805] Support canonical Dynamo weight packing and finalizat…](https://github.com/NVIDIA/Model-Optimizer/commit/91fb8a9a272b488e265cdd089fb421bb48d67233) | ajrasane |
| 2026-12-04 | [[OMNIML-6340] Restore forwards and free GPTQ Hessians when calibratio…](https://github.com/NVIDIA/Model-Optimizer/commit/1127ee69232f8119609c0a825d2873028c761289) | ajrasane |
| 2026-12-04 | [[OMNIML-6666] [3/4] Move hf_ptq's layerwise-config helpers and MXFP4 …](https://github.com/NVIDIA/Model-Optimizer/commit/09137c28a9ed9bb84d7b73b021a5563f67419993) | shengliangxu |
| 2026-12-04 | [[6323490] Give autotune benchmark candidates realistic activation sca…](https://github.com/NVIDIA/Model-Optimizer/commit/f23dfdf4a6ac43a368ba25c0b539f631a6bbfeee) | arata-miyamoto |
| 2026-12-04 | [Export GGML / IQ formats through Megatron-Bridge (#3719)](https://github.com/NVIDIA/Model-Optimizer/commit/b018e68b33b1989b446c23942b7464363f064822) | kevalmorabia97 |
| 2026-12-04 | [Fix INT4 AWQ DequantizeLinear axis for Gemm with transB=1 (#3531)](https://github.com/NVIDIA/Model-Optimizer/commit/012480e1471650c9e97c9fa20becadf20f117211) | Bndrwe |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
