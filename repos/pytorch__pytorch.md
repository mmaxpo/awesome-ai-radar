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
| ⭐ **Stars** | 105.7k |
| 🍴 **Forks** | 30.6k |
| 🐞 **Open issues + PRs** | [18.7k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 27% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — 2026-10-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1706.8 MB |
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
<sub>2026-09-30 · 1mo ago</sub>

> This release is meant to fix the following regressions and silent correctness issues:
> **Silent correctness fixes**
> - Fix incorrect `torch.linalg.lstsq` solutions on MPS for complex batched underdetermined systems ([#196113](https://github.com/pytorch/pytorch/issues/196113)), fixed by [#196128](https://github.com/pytorch/pytorch/pull/196128)
> - Fix non-orthogonal `U` and inaccurate small singular values from `torch.linalg.svd` on MPS for rank-deficient and ill-conditioned inputs ([#196112](https://github.com/pytorch/pytorch/issues/196112)), fixed by [#196139](https://github.com/pytorch/pytorch/pull/196139) and [#199063](https://github.com/pytorch/pytorch/pull/199063)
> - Update the CUDA 13.2 Linux binaries to CUDA 13.2.2 ([#196351](https://github.com/pytorch/pytorch/pull/196351)). This NVIDIA update resolves two critical issues that could produce incorrect results ([CUDA 13.2.2 release notes](https://docs.nvidia.com/cuda/archive/13.2.2/cuda-toolkit-release-notes/index.html#overview)):
>   - cuBLAS: `cublasLtMatmul()` could ignore tensor-wide scaling for NVFP4 matrix multiplications (introduced in CUDA 13.2 Update 1)
> …

### [v2.14.0](https://github.com/pytorch/pytorch/releases/tag/v2.14.0) — PyTorch 2.14.0 Release
<sub>2026-09-02 · 2mo ago</sub>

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
| 2026-11-29 | [[Testcase Refactoring] Classify test/test_sort_and_select.py for the …](https://github.com/pytorch/pytorch/commit/2165062aa9792e443ed93ec49de3652d144f1305) | can-gaa-hou |
| 2026-11-29 | [Restore submodule training modes in swa_utils.update_bn (#205939)](https://github.com/pytorch/pytorch/commit/05aa5e89dbec5928ba7a9c2b666ca8f8e8108f7f) | Nas01010101 |
| 2026-11-29 | [[stable] Add Generator conversion to/from Python objects (#205958)](https://github.com/pytorch/pytorch/commit/398c7d3b1b0eb3e782f09bccd33eda40d30b1e51) | janeyx99 |
| 2026-11-29 | [Preserve Generator Python wrappers through GeneratorImpl (#205951)](https://github.com/pytorch/pytorch/commit/caec43bb5989ae10ed5492f1bb00f80ce6bbb28b) | janeyx99 |
| 2026-11-29 | [[stable] Add std::vector/HeaderOnlyArrayRef conversion to/from Python…](https://github.com/pytorch/pytorch/commit/63d8b97bdd6d992ffcfe224b0155bf216213dc62) | janeyx99 |
| 2026-11-29 | [[stable] Add generic from_pyobject/to_pyobject with std::optional sup…](https://github.com/pytorch/pytorch/commit/ce2d86c5b974d479b24eccc6d56dd56214c0f81e) | janeyx99 |
| 2026-11-29 | [[MPS] Optimize SDPA for wide heads (#206767)](https://github.com/pytorch/pytorch/commit/a3968f4da62c133feaaa9c183269a07cbc5d4f01) | Isalia20 |
| 2026-11-29 | [[Testcase Refactoring] Classify test/test_sparse.py for the test-case…](https://github.com/pytorch/pytorch/commit/63dc8e789ed64d4f168848718524b566d3768cd1) | can-gaa-hou |
| 2026-11-29 | [[Testcase Refactoring] Classify test/test_autocast.py for the test-ca…](https://github.com/pytorch/pytorch/commit/52ca66282fe6632cbc91cc1095777c96e4398249) | can-gaa-hou |
| 2026-11-29 | [[Testcase Refactoring] Classify test/test_reductions.py for the test-…](https://github.com/pytorch/pytorch/commit/563deca1f4cb3664aa253ec8cbe0f462aa413e09) | can-gaa-hou |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
