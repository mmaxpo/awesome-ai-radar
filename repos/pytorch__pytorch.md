# pytorch/pytorch

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/pytorch/pytorch)

> Tensors and Dynamic neural networks in Python with strong GPU acceleration

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | The leading deep-learning framework |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 106.1k |
| 🍴 **Forks** | 30.3k |
| 🐞 **Open issues + PRs** | [19.4k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — 2026-10-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1751.4 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — PyTorch 2.15.0 Release
<sub>2026-10-28 · 1mo ago</sub>

> **PyTorch 2.15.0 Release Notes**
> - [Highlights](#highlights)
> - [Backwards Incompatible Changes](#backwards-incompatible-changes)
> - [Deprecations](#deprecations)
> - [New Features](#new-features)
> - [Improvements](#improvements)
> …

### [v2.14.1](https://github.com/pytorch/pytorch/releases/tag/v2.14.1) — PyTorch 2.14.1 Release
<sub>2026-09-30 · 2mo ago</sub>

> This release is meant to fix the following regressions and silent correctness issues:
> **Silent correctness fixes**
> - Fix incorrect `torch.linalg.lstsq` solutions on MPS for complex batched underdetermined systems ([#196113](https://github.com/pytorch/pytorch/issues/196113)), fixed by [#196128](https://github.com/pytorch/pytorch/pull/196128)
> - Fix non-orthogonal `U` and inaccurate small singular values from `torch.linalg.svd` on MPS for rank-deficient and ill-conditioned inputs ([#196112](https://github.com/pytorch/pytorch/issues/196112)), fixed by [#196139](https://github.com/pytorch/pytorch/pull/196139) and [#199063](https://github.com/pytorch/pytorch/pull/199063)
> - Update the CUDA 13.2 Linux binaries to CUDA 13.2.2 ([#196351](https://github.com/pytorch/pytorch/pull/196351)). This NVIDIA update resolves two critical issues that could produce incorrect results ([CUDA 13.2.2 release notes](https://docs.nvidia.com/cuda/archive/13.2.2/cuda-toolkit-release-notes/index.html#overview)):
>   - cuBLAS: `cublasLtMatmul()` could ignore tensor-wide scaling for NVFP4 matrix multiplications (introduced in CUDA 13.2 Update 1)
> …

### [v2.14.0](https://github.com/pytorch/pytorch/releases/tag/v2.14.0) — PyTorch 2.14.0 Release
<sub>2026-09-02 · 3mo ago</sub>

> **PyTorch 2.14.0 Release Notes**
> - [Highlights](#highlights)
> - [Backwards Incompatible Changes](#backwards-incompatible-changes)
> - [Deprecations](#deprecations)
> - [New Features](#new-features)
> - [Improvements](#improvements)
> …

### [v2.13.0](https://github.com/pytorch/pytorch/releases/tag/v2.13.0) — PyTorch 2.13.0 Release
<sub>2026-07-08 · 5mo ago</sub>

> **PyTorch 2.13.0 Release Notes**
> - [Highlights](#highlights)
> - [Backwards Incompatible Changes](#backwards-incompatible-changes)
> - [Deprecations](#deprecations)
> - [New Features](#new-features)
> - [Improvements](#improvements)
> …

### [v2.12.1](https://github.com/pytorch/pytorch/releases/tag/v2.12.1) — PyTorch 2.12.1 Release, bug fix release
<sub>2026-06-18 · 6mo ago</sub>

> This release is meant to fix the following regressions and silent correctness issues:
> **Regression fixes**
> - Fix nondeterministic outputs in test_batch_invariance with FLASH_ATTN on NVIDIA B200 GPUs ([#181248](https://github.com/pytorch/pytorch/issues/181248)), fixed by updating Triton to 3.7.1 ([#186814](https://github.com/pytorch/pytorch/pull/186814))
> - Fix illegal memory access in the Triton convolution2d_bwd_weight kernel on B100/B200 (sm100) GPUs ([#187081](https://github.com/pytorch/pytorch/issues/187081)), fixed by updating Triton to 3.7.1 ([#186814](https://github.com/pytorch/pytorch/pull/186814))
> - Fix fill_ on byte-dtype views with misaligned storage offset ([#186821](https://github.com/pytorch/pytorch/pull/186821))
> **Releng / Build**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [[inductor] Fix _sfdp_pattern_24 mixed-dtype bmm for bf16 (#208582)](https://github.com/pytorch/pytorch/commit/fe39f43d06bfb47a8c4e98b44a8b32c6e7565604) | BartoszKokoszko |
| 2026-12-17 | [[Testcase Refactoring] Add hw_classification to test_shmem_triton (#1…](https://github.com/pytorch/pytorch/commit/3a47c68aec2578a63db136151731a22358908922) | twthighd |
| 2026-12-17 | [[Inductor][XPU] Enable the mm/addmm descriptor templates for addmm (#…](https://github.com/pytorch/pytorch/commit/1084186f0dd172d22b451e0a9df120fc5af9b398) | chunhuanMeng |
| 2026-12-17 | [[inductor][test] Keep reduction codegen tests working on small GPUs (…](https://github.com/pytorch/pytorch/commit/ce287b1dc1dc1e36192b6cfd0c0db57e2d188c40) | fjankovi |
| 2026-12-17 | [[Windows] Check `_WIN32` instead of `WIN32` for better compatibility …](https://github.com/pytorch/pytorch/commit/bc117a359e22d546f8999e4f2b1b76ed2ecaaefc) | ScottTodd |
| 2026-12-17 | [[Testcase Refactoring] Decouple test_autoheuristic.py from CUDA-speci…](https://github.com/pytorch/pytorch/commit/6212803074e1854554741e316dcc9fe7838a151a) | pengyeqing |
| 2026-12-17 | [[inductor] sdpa fusion for attention with learned sinks (#207581)](https://github.com/pytorch/pytorch/commit/d2496a1799d5903640c33f6003d54a90bc85cf62) | khushi-411 |
| 2026-12-17 | [[CI] Add GB300 distributed tests (4 shards) to the unstable workflow …](https://github.com/pytorch/pytorch/commit/890b5b3111004476c8b64ccf53322194ca487258) | nWEIdia |
| 2026-12-17 | [[dynamic shapes] fix precision loss in `CeilToInt` and `FloorToInt` (…](https://github.com/pytorch/pytorch/commit/dfcd01b6e11a1139d36f111a8823e8087f65be10) | khushi-411 |
| 2026-12-17 | [[ROCm] Gate test_index_add_large_inputs on device memory (#210013)](https://github.com/pytorch/pytorch/commit/3ccb4e611ae5752ff4b220682f9ab7b18f0ab39e) | jeffdaily |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
