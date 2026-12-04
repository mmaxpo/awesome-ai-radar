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
| ⭐ **Stars** | 106.0k |
| 🍴 **Forks** | 30.7k |
| 🐞 **Open issues + PRs** | [19.0k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 27% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — 2026-10-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1717.4 MB |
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
<sub>2026-07-08 · 4mo ago</sub>

> **PyTorch 2.13.0 Release Notes**
> - [Highlights](#highlights)
> - [Backwards Incompatible Changes](#backwards-incompatible-changes)
> - [Deprecations](#deprecations)
> - [New Features](#new-features)
> - [Improvements](#improvements)
> …

### [v2.12.1](https://github.com/pytorch/pytorch/releases/tag/v2.12.1) — PyTorch 2.12.1 Release, bug fix release
<sub>2026-06-18 · 5mo ago</sub>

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
| 2026-12-04 | [[dtensor] Redistribute convolution inputs before running the local op…](https://github.com/pytorch/pytorch/commit/50fb4a4500ce6a11fd5d2e92ffde50966f859ff4) | White-Reaper0 |
| 2026-12-04 | [[FSDP2] Stop implicit backward prefetch at forward boundaries (#200476)](https://github.com/pytorch/pytorch/commit/4de127580d4af748fccbab317df539b75399bad0) | weifengpy |
| 2026-12-04 | [[FSDP2] Slice predecessor groups in _backward_prefetch using param gr…](https://github.com/pytorch/pytorch/commit/c2b7385cc8b8871e0df7b0685c9cd161cc150709) | weifengpy |
| 2026-12-04 | [[Testcase Refactoring][quantization][fx] Decouple CUDA tests in test_…](https://github.com/pytorch/pytorch/commit/4810d5278c40caef4a6fc11ca25de53441f8430c) | SlipRiders |
| 2026-12-04 | [[FSDP2][test] Trim excessive GPU sleeps, iteration counts, oversized …](https://github.com/pytorch/pytorch/commit/e154b071431c13ba5952569cd0cf8739d0a4c0c4) | weifengpy |
| 2026-12-04 | [torch.load: reject weights_only=True for the legacy format (#204437)](https://github.com/pytorch/pytorch/commit/4b4cc04096a2adb30bbc1db4f794ca3531c39ee4) | malfet |
| 2026-12-04 | [Reland "[6/6][inductor][XPU] Enable batch_linear_lhs by default on XP…](https://github.com/pytorch/pytorch/commit/4719967be3a12563b622baede37d9f3d85efa531) | xuhancn |
| 2026-12-04 | [[Inductor] Fix coordinate-descent negative timings, inline-asm clobbe…](https://github.com/pytorch/pytorch/commit/2153a28673d0715e6830a19f752663cf7f6bf973) | zjliu-amd |
| 2026-12-04 | [[XPU] Add caching_allocator_alloc/delete and port explicit-stream gra…](https://github.com/pytorch/pytorch/commit/0e8c6fe2b69c3a1adfad7a85a09a2f80e81b5fc1) | pbielak |
| 2026-12-04 | [[Test] Decouple Triton syntax test from device selection (#193341)](https://github.com/pytorch/pytorch/commit/c94e89079f7a2ce6bd1323cdbe592fb66d119014) | ll-pen |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
