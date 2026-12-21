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
| ⭐ **Stars** | 106.2k |
| 🍴 **Forks** | 30.4k |
| 🐞 **Open issues + PRs** | [19.5k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1756.8 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 3d ago</sub>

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
| 2026-12-21 | [[Testcase Refactoring] Label test_fsdp_apply and decouple from hard-c…](https://github.com/pytorch/pytorch/commit/81f338ddff1c20cb88d1f2b3981e972a2e51194b) | twthighd |
| 2026-12-21 | [[xpu] Support torch.accelerator.ipc_collect on XPU (#210559)](https://github.com/pytorch/pytorch/commit/e30391df4393479c2aea3b86f2486fd9b6957747) | guangyey |
| 2026-12-21 | [[Testcase Refactoring] Add hardware classification for test_tp_transf…](https://github.com/pytorch/pytorch/commit/63d622091ed91c0f065b2e25aaefc81b087a35ec) | kurt739910017 |
| 2026-12-21 | [[Testcase Refactoring] fix test_dropout_align_random_eager (#192589)](https://github.com/pytorch/pytorch/commit/8b09731820ac01145b97f4b1d5c1e32debbdbec0) | leewayx |
| 2026-12-21 | [[Testcase Refactoring][FSDP] Decouple multiple-forward tests from acc…](https://github.com/pytorch/pytorch/commit/d945131ad0069a7bc0330af0caf7b4e2da293b4b) | danieldale2026 |
| 2026-12-21 | [[xpu] Clean up all privilege errors on telemetry API (#210575)](https://github.com/pytorch/pytorch/commit/b42b51a1b38ef2e68d0a444e69f1476b9339e108) | guangyey |
| 2026-12-21 | [Avoid reference leak in tree_flatten (#208771)](https://github.com/pytorch/pytorch/commit/2b0942671cc2d4775fb185bc160edf6b9f10701c) | ppwwyyxx |
| 2026-12-21 | [[xpu] fix the privilege error from torch.xpu.utilization (#210574)](https://github.com/pytorch/pytorch/commit/506a8d40adde3329da39e72cc5f4e3a13e47969e) | guangyey |
| 2026-12-21 | [[Testcase Refactoring] Add hardware classification for test_fsdp_tp_c…](https://github.com/pytorch/pytorch/commit/48fc93fa070f160a431efd21f7dd3379a4fd0a49) | kurt739910017 |
| 2026-12-21 | [Fix PackageImporter.load_pickle for directory packages with tensors (…](https://github.com/pytorch/pytorch/commit/9841e22c47153b9f82efc655085289ed6f09ab1b) | dingsheng758 |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
