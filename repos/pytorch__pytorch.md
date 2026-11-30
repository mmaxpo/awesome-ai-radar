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
| ⭐ **Stars** | 105.8k |
| 🍴 **Forks** | 30.6k |
| 🐞 **Open issues + PRs** | [18.8k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 27% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — 2026-10-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1706.5 MB |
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
| 2026-11-30 | [docs: add backend reset (#206599)](https://github.com/pytorch/pytorch/commit/e13c60ae00bccae6eaf2e7c4260f2c5cfd55f0d0) | rebel-huijong |
| 2026-11-30 | [[stable] Add v2 APIs to track extension target version (#205828)](https://github.com/pytorch/pytorch/commit/77ccf5adb1de9e3dd2649360fcbd0e1d1f30aaec) | janeyx99 |
| 2026-11-30 | [Count only compilations when ranks compare compile counts (#205446)](https://github.com/pytorch/pytorch/commit/cd8742827bab7a3d29b5382cf347fded0857a2cd) | xuhancn |
| 2026-11-30 | [[Testcase Refactoring] Classify test/test_out_dtype_op.py for the tes…](https://github.com/pytorch/pytorch/commit/8c6733af44caf68f3fcba82402a9ae4956a448aa) | can-gaa-hou |
| 2026-11-30 | [[Testcase Refactoring] Fix test/test_autograd.py for the test-case li…](https://github.com/pytorch/pytorch/commit/bf66f9ec2ce622f85ce655d985da539106d77d25) | KarhouTam |
| 2026-11-30 | [[Testcase Refactoring] Fix test/nn/test_pooling.py for the test-case …](https://github.com/pytorch/pytorch/commit/ddb695d0b0df1a82deaae06df86226f0db390449) | KarhouTam |
| 2026-11-30 | [[Testcase Refactoring] Split test/profiler/test_profiler_tree.py into…](https://github.com/pytorch/pytorch/commit/59a31411417719a8bfe4d1e68a5a162fed05bc98) | KarhouTam |
| 2026-11-30 | [[MPS] Keep wide contiguous softmax rows in registers (#206248)](https://github.com/pytorch/pytorch/commit/2f8ab2eccb7c08fe2db708f06968b5a7ca7226fc) | versi379 |
| 2026-11-30 | [Update torch-xpu-ops commit pin (#206823)](https://github.com/pytorch/pytorch/commit/c2b3fbc2d532c5d5e8a3609d0d5a6e0b506b8aa9) | CuiYifeng |
| 2026-11-30 | [[dynamic shapes] fix invalid NaN comparison on truncdiv (#206036)](https://github.com/pytorch/pytorch/commit/c4fb094c0306b8eb7926c96a5ff303fa5adb4bf8) | khushi-411 |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
