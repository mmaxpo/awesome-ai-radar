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
| 🍴 **Forks** | 845 |
| 🐞 **Open issues + PRs** | [631](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — 2026-11-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 241.8 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · today</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

### [0.49.0rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc0) _(pre-release)_
<sub>2026-11-16 · 15d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc0/nvidia_modelopt-0.49.0rc0-py3-none-any.whl"
> ```

### [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — ModelOpt 0.47.1 Release
<sub>2026-11-06 · 25d ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.47.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1rc0) _(pre-release)_
<sub>2026-11-05 · 26d ago</sub>

> -

### [0.48.0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.0) — ModelOpt 0.48.0 Release
<sub>2026-11-02 · 29d ago</sub>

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
| 2026-12-01 | [[OMNIML-5967] [2/6] [1/2] Coordinate FSDP2 owner access and failure c…](https://github.com/NVIDIA/Model-Optimizer/commit/98a852cb5a941131f11f96a1cb0519b9d2f91033) | Separius |
| 2026-12-01 | [[OMNIML-6461] [3/7] Synchronize a distributed AutoQuantize search's s…](https://github.com/NVIDIA/Model-Optimizer/commit/81baaee27b4c888d52c3e6e9bfc3f35425213ca5) | shengliangxu |
| 2026-12-01 | [Export quantized Megatron checkpoints through Megatron-Bridge in the …](https://github.com/NVIDIA/Model-Optimizer/commit/ff31f614739253a2a883719d21014bb344b19bec) | kevalmorabia97 |
| 2026-12-01 | [Fix ZeRO-3 loading of quantized models on transformers 5.23 (#3653)](https://github.com/NVIDIA/Model-Optimizer/commit/7b3e7db8ebefe018b6b44a1a07886eae79193a9e) | kevalmorabia97 |
| 2026-12-01 | [Restore a gated linear_fc1's per-row quantizer state at another TP si…](https://github.com/NVIDIA/Model-Optimizer/commit/2f5a932c2f8cb5b86ebce0fa9d9b13b9aab9853b) | kevalmorabia97 |
| 2026-12-01 | [Read a pruned Mamba mixer's decode -exp(A_log) from its active heads …](https://github.com/NVIDIA/Model-Optimizer/commit/35887ff5d8f9ff5f297bb164be1288243aea9532) | kevalmorabia97 |
| 2026-12-01 | [build(deps): Bump the github-actions group across 1 directory with 2 …](https://github.com/NVIDIA/Model-Optimizer/commit/28b1cb2be72bb8c530cd88154be50425b1ba2c1d) | dependabot[bot] |
| 2026-12-01 | [[NVBug 6965719] Reshape pinned GGML payloads when restoring at anothe…](https://github.com/NVIDIA/Model-Optimizer/commit/a028a2304d52515c42d4231314ae5d7c864c4cbd) | kevalmorabia97 |
| 2026-12-01 | [Fix two multi-GPU calibration crashes, retry GPTQ Hessians that do no…](https://github.com/NVIDIA/Model-Optimizer/commit/38946f7cd69b942355d01a7d746d855901f53f0e) | cjluo-nv |
| 2026-12-01 | [[NVBug 7107845] [1/2] Fix exports missing tokenizer.json with hugging…](https://github.com/NVIDIA/Model-Optimizer/commit/4898c655cdf15adc6e2372b27209bebfe7be8a2c) | shengliangxu |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
