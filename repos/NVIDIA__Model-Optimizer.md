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
| 🍴 **Forks** | 841 |
| 🐞 **Open issues + PRs** | [622](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — 2026-11-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 233.3 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.49.0rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc0) _(pre-release)_
<sub>2026-11-16 · 13d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc0/nvidia_modelopt-0.49.0rc0-py3-none-any.whl"
> ```

### [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — ModelOpt 0.47.1 Release
<sub>2026-11-06 · 23d ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.47.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1rc0) _(pre-release)_
<sub>2026-11-05 · 25d ago</sub>

> -

### [0.48.0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.0) — ModelOpt 0.48.0 Release
<sub>2026-11-02 · 28d ago</sub>

> **New Features**
> **Sparsity**
> - Add skip-softmax calibration through vLLM for FlashAttention and FlashInfer, requiring `--validation_prompts_file` and validating serving sparsity on calibration and held-out prompts before exporting prefill/decode fits and their validation scope as `sparse_attention_config`. Calibration uses single-sequence, unchunked eager execution; serving preserves the calibrated 128-token KV-tile granularity and 128-row prefill Q tiles, autotunes only its execution schedule, and uses a smaller Q tile for one-token decode.
> - Sparse-only vLLM installs now reject unsupported DCP, DBO/ubatching, speculative decoding, and FULL mixed-batch CUDA graphs; calibrated decode also rejects FULL decode graphs.
> **Quantization**
> - Add metadata-only export specifications and non-mutating per-weight quantizer-state capture.
> …

### [0.48.0rc2](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.0rc2) _(pre-release)_
<sub>2026-10-28 · 1mo ago</sub>

> Install this pre-release version using:
> ```
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.48.0rc2/nvidia_modelopt-0.48.0rc2-py3-none-any.whl"
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [Bump NeMo CI container to 26.10.01 and drop the TE sm_120 workaround …](https://github.com/NVIDIA/Model-Optimizer/commit/174d62d88844c7cb78d32b567377e49b6368e30e) | kevalmorabia97 |
| 2026-11-30 | [[OMNIML-6102] Add QAKTO tutorial and training example (#3504)](https://github.com/NVIDIA/Model-Optimizer/commit/997d98618270142e3e2cb96ce11eea8b03546cc4) | danielkorzekwa |
| 2026-11-30 | [[chore]: weekly bump of uv.lock on main (2026-11-30) (#3624)](https://github.com/NVIDIA/Model-Optimizer/commit/0cd8b8e021ce48444cb8af44c5dc2bd4ebf5a864) | github-actions[bot] |
| 2026-11-27 | [Improve the TensorRT custom-layer introspection diagnostic (#2734)](https://github.com/NVIDIA/Model-Optimizer/commit/d6b941ee97d3277fd957c0e092a0c55ecfd66ff0) | v0ropaev |
| 2026-11-26 | [[OMNIML-5967] [1/6] Preserve buffer persistence through Accelerate of…](https://github.com/NVIDIA/Model-Optimizer/commit/ba1366ec59052cbf03d57fea58060ef4df4e0695) | Separius |
| 2026-11-26 | [Fix ONNX AWQ-Lite get_weight_scale mixing rows from different blocks …](https://github.com/NVIDIA/Model-Optimizer/commit/6838419c83471fad1a51ffe28f57df45d0af27d1) | SID-6921 |
| 2026-11-26 | [Do not leave 'trt' in the autocast providers default after one conver…](https://github.com/NVIDIA/Model-Optimizer/commit/c7cc60801bbbb62f3a7f00b5be8ce6b6596b2d95) | v0ropaev |
| 2026-11-26 | [[2/2] refactor(speculative): train DSpark and Domino through the shar…](https://github.com/NVIDIA/Model-Optimizer/commit/49e04f77434d35489550c3098d69074c059eb428) | h-guo18 |
| 2026-11-25 | [Fix FSDP2 load of Qwen3.5 VLM checkpoints on Transformers 5.5 (#3559)](https://github.com/NVIDIA/Model-Optimizer/commit/f8597abcde0f1ececa76aa41c1721f0abbc05188) | sugunav14 |
| 2026-11-25 | [[NVBug 7128605] Add an opt-in W4A8 AWQ recipe for dense Qwen3.5 on Te…](https://github.com/NVIDIA/Model-Optimizer/commit/10a884d8fe0fbf1c21326fab205b3b61d3c02623) | meenchen |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
