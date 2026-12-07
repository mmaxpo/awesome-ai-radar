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
| 🐞 **Open issues + PRs** | [19.2k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 27% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — 2026-10-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1723.8 MB |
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
| 2026-12-07 | [[inductor] Add mix-order reductions over row groups (#208218)](https://github.com/pytorch/pytorch/commit/4c56d50078def7d0580c54a01c6afed3775b0c82) | warrendeng |
| 2026-12-07 | [[DTensor] Fix Partial max/min casts in out= and copy_ (#207901)](https://github.com/pytorch/pytorch/commit/c2549503282fe731f6c157f1f5ad5ff68a348e78) | IvanKobzarev |
| 2026-12-07 | [[prims][DTensor] Align reduction meta with eager (#208121)](https://github.com/pytorch/pytorch/commit/bbfca65ac8f5136564a9ed9e485d560bfd3f90c9) | IvanKobzarev |
| 2026-12-07 | [[DTensor] Preserve zero-size dimensions in squeeze (#208119)](https://github.com/pytorch/pytorch/commit/b44396c5eb85d67f0676abffcc4509556f92d981) | IvanKobzarev |
| 2026-12-07 | [Generalize ensureDeviceGuardSet to any device type (#206196)](https://github.com/pytorch/pytorch/commit/9bcd1488991ebcc0e36004beccc7da3b12ac3d47) | guangyey |
| 2026-12-07 | [[DTensor] Include scalar arguments in register_sharding cache keys (#…](https://github.com/pytorch/pytorch/commit/01f5ee9bb5236d05d1d89da118f768929248670d) | IvanKobzarev |
| 2026-12-07 | [Revert "[CUDA][cuBLASLt] torch.addmm - improve numerics of bias fusio…](https://github.com/pytorch/pytorch/commit/675a2300da5d343a4af7a88ab7af272e90cf0f6e) | pytorchmergebot |
| 2026-12-07 | [[inductor] Load run-constant values once per run in mix-order kernels…](https://github.com/pytorch/pytorch/commit/93f823d8cc9627b08190dea2445068a794124f6c) | warrendeng |
| 2026-12-07 | [[Testcase Refactoring] Classify device-specific test classes for test…](https://github.com/pytorch/pytorch/commit/dedc4fe2e16c7bdb585e04431705fb0d2ede810e) | pengyeqing |
| 2026-12-07 | [[inductor] Skip fusion benchmarking for mix-order reductions (#208373)](https://github.com/pytorch/pytorch/commit/9bf5be99f155efc31cfa835563732061d5defa9a) | warrendeng |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
