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
| 🍴 **Forks** | 851 |
| 🐞 **Open issues + PRs** | [621](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — 2026-11-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 238.8 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · 2d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

### [0.49.0rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc0) _(pre-release)_
<sub>2026-11-16 · 17d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc0/nvidia_modelopt-0.49.0rc0-py3-none-any.whl"
> ```

### [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — ModelOpt 0.47.1 Release
<sub>2026-11-06 · 27d ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.47.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1rc0) _(pre-release)_
<sub>2026-11-05 · 28d ago</sub>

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
| 2026-12-04 | [Support Minitron pruning of Qwen3.5-VL's hybrid language model (Megat…](https://github.com/NVIDIA/Model-Optimizer/commit/8667e5dff0629dc0e7546e4ef73d416c2ffe4d46) | kevalmorabia97 |
| 2026-12-04 | [[7/7] [OMNIML-5967] Manage native IQ repair lifecycle and publication…](https://github.com/NVIDIA/Model-Optimizer/commit/53d36b54c1f49aab6fc68fa73b890e75c4d3c4e2) | Separius |
| 2026-12-04 | [[6/7] [OMNIML-5967] Plan native IQ repair ownership (#3592)](https://github.com/NVIDIA/Model-Optimizer/commit/3ef84ecd95b4ffa8fa8f972b2dde8231ca0fe8e2) | Separius |
| 2026-12-04 | [Add --kld_eval to hf_ptq: KL divergence of the quantized model before…](https://github.com/NVIDIA/Model-Optimizer/commit/b05e6096ae058f99971680b2bd16f0ee1b55c02c) | ajrasane |
| 2026-12-04 | [[5/7] [OMNIML-5967] Refresh GPT-OSS expert quantizers and clean cache…](https://github.com/NVIDIA/Model-Optimizer/commit/8923e32b22e9c7a03ad7e2cefe33c44c243ee475) | Separius |
| 2026-12-04 | [[4/7] Recover composite native Accelerate weight access (#3599)](https://github.com/NVIDIA/Model-Optimizer/commit/5db72b5245350e1d4be876de782897cb69842293) | Separius |
| 2026-12-04 | [[OMNIML-5897] Add kld_eval_vllm.py: conditional top-k KL of an export…](https://github.com/NVIDIA/Model-Optimizer/commit/cb8730cd9e90753f0f6ef6b629c240742a042c49) | ajrasane |
| 2026-12-04 | [[OMNIML-6666] [2/4] Move hf_ptq's VLM calibration, preview and loader…](https://github.com/NVIDIA/Model-Optimizer/commit/2dea685d69c3da2c7e0d07b3ac905c65fdec6d5a) | shengliangxu |
| 2026-12-03 | [launcher: clean up the Qwen3-8B DFlash2 streaming example (#2932)](https://github.com/NVIDIA/Model-Optimizer/commit/073eceb541c75574f4b4046990cc6c3c3be13408) | Zhehao-Hu |
| 2026-12-03 | [Keep Megatron test harness green on Megatron-Core 0.21 (#3697)](https://github.com/NVIDIA/Model-Optimizer/commit/6bb8f696144a7b3a8d7db7fedf2daca7957e58ef) | kevalmorabia97 |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
