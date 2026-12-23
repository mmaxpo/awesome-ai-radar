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
| ⭐ **Stars** | 106.3k |
| 🍴 **Forks** | 30.4k |
| 🐞 **Open issues + PRs** | [19.6k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1757.9 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 5d ago</sub>

> **PyTorch 2.16.0 Release Notes**
> - [Highlights](#highlights)
> - [Backwards Incompatible Changes](#backwards-incompatible-changes)
> - [Deprecations](#deprecations)
> - [New Features](#new-features)
> - [Improvements](#improvements)
> …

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [[inductor] fix cudagraph generation during backward (#209084)](https://github.com/pytorch/pytorch/commit/2636f08be9e6934bba077f67b5e7ef335455aedc) | khushi-411 |
| 2026-12-23 | [[Titan][inductor] Compile coordinate descent candidates in the compil…](https://github.com/pytorch/pytorch/commit/34d4f6914bcf952eae364d9711a5a14ca34f44bd) | felipemello1 |
| 2026-12-23 | [[dynamo] fix recompilations caused by 0/1 specialization of dynamic s…](https://github.com/pytorch/pytorch/commit/5324316c7a29feae561b60bc704624faa2e6946b) | khushi-411 |
| 2026-12-23 | [[MPS] Extend gemv t2d to support multiple input rows (#207589)](https://github.com/pytorch/pytorch/commit/5b2cb7c3b1046312e3949560e5cdde960cbb9310) | Isalia20 |
| 2026-12-23 | [[Testcase Refactoring] Add hardware classification labels to test_fsd…](https://github.com/pytorch/pytorch/commit/f40f04d1bcfe6f57eb6d1561f5e242d4b715f62c) | lixing-he |
| 2026-12-23 | [[Titan][inductor] key the FX graph and AOTAutograd caches on custom o…](https://github.com/pytorch/pytorch/commit/fc06b46475a3557e402400ae50edbc7311c55a90) | felipemello1 |
| 2026-12-23 | [Avoid introducing input-output or output-output aliasing in joint_gra…](https://github.com/pytorch/pytorch/commit/40769101ec3e1170ce9ecbda5a26c64edb2d8823) | Nidhish36 |
| 2026-12-23 | [[XPU] un-skip `test_triton_gemm` test case from `test_multi_kernel.py…](https://github.com/pytorch/pytorch/commit/036a0086b249930fcce887eec727e8d7fba7ad23) | BBBela |
| 2026-12-23 | [[CooR] Read a collective's ProcessGroup from its graph input (#209351)](https://github.com/pytorch/pytorch/commit/cd3ca8ebae2117cb0879edf227eba6ace9768153) | bobrenjc93 |
| 2026-12-23 | [[inductor] fix cpu codegen for flex attention (#208464)](https://github.com/pytorch/pytorch/commit/1b239e6a4a811e274c936efae0c6902c534a4757) | khushi-411 |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
