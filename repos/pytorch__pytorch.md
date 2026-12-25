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
| ⭐ **Stars** | 106.4k |
| 🍴 **Forks** | 30.4k |
| 🐞 **Open issues + PRs** | [19.7k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1762.5 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 7d ago</sub>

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
| 2026-12-25 | [[Testcase Refactoring] Split test_c10d_spawn_gloo by hardware classif…](https://github.com/pytorch/pytorch/commit/183d682b30d86306043fc9b5c2a1b605028dfb39) | twthighd |
| 2026-12-25 | [[XPU][Refactor] Launch cpp_wrapper and AOTI kernels with the static l…](https://github.com/pytorch/pytorch/commit/4e3e20da50388942137d47d0a3cd2511acf3fbc2) | etaf |
| 2026-12-25 | [[XPU][Refactor] Move the static launcher's kernel load/submit code in…](https://github.com/pytorch/pytorch/commit/87eaae5dbb1cf35b856ac88573d3e65e80a9066c) | etaf |
| 2026-12-25 | [[MPS] Fix `index_copy_` silently skipping writes to strided singleton…](https://github.com/pytorch/pytorch/commit/6bf32918becea946354450fe5f9b549864239daf) | Isalia20 |
| 2026-12-25 | [[Titan][inductor] Extend scatter_upon_const_tensor to single-index sc…](https://github.com/pytorch/pytorch/commit/896f17bf9aab95083004405e684908b2dbb49c53) | felipemello1 |
| 2026-12-25 | [[Testcase Refactoring] Classify test/test_ops.py for the test-case li…](https://github.com/pytorch/pytorch/commit/c06a39457507b1157856a98e9d2f5b0ce6b8e1ba) | can-gaa-hou |
| 2026-12-25 | [[Testcase Refactoring] Classify test/test_torch.py for the test-case …](https://github.com/pytorch/pytorch/commit/f2bba69e265f9895bb4529f0e9244f481d8e23ea) | can-gaa-hou |
| 2026-12-25 | [[Testcase Refactoring] Classify test/test_torch.py for the test-case …](https://github.com/pytorch/pytorch/commit/caf7d44327321e0a0aeda3ecbf83c6bb5ef0c7a8) | can-gaa-hou |
| 2026-12-25 | [[Testcase Refactoring] Classify test/test_torch.py for the test-case …](https://github.com/pytorch/pytorch/commit/3ed2fb4e11c9176ddfd3afd19a92537e0276c8e5) | can-gaa-hou |
| 2026-12-25 | [[Testcase Refactoring] Classify test/test_torch.py for the test-case …](https://github.com/pytorch/pytorch/commit/892bd9705364f3a5a606f6710174fabc236c35f9) | can-gaa-hou |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
