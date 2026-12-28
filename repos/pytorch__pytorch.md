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
| ⭐ **Stars** | 106.5k |
| 🍴 **Forks** | 30.4k |
| 🐞 **Open issues + PRs** | [19.9k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1763.8 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 10d ago</sub>

> **PyTorch 2.16.0 Release Notes**
> - [Highlights](#highlights)
> - [Backwards Incompatible Changes](#backwards-incompatible-changes)
> - [Deprecations](#deprecations)
> - [New Features](#new-features)
> - [Improvements](#improvements)
> …

### [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — PyTorch 2.15.0 Release
<sub>2026-10-28 · 2mo ago</sub>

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
| 2026-12-28 | [[Testcase Refactoring][FSDP] Gate device-specific tests by capability…](https://github.com/pytorch/pytorch/commit/d304b28900a71299de90591ffdf44257630a9037) | danieldale2026 |
| 2026-12-28 | [[Testcase Refactoring] Add HardwareClassification to test_state_dict.…](https://github.com/pytorch/pytorch/commit/8155a0e0d68e9e83ea64ac2540a8e9464284b511) | Nicholasyhr |
| 2026-12-28 | [[Testcase Refactoring] Refactor fusion regions tests with hw_classifi…](https://github.com/pytorch/pytorch/commit/e531378d2a042fc799532e115aa112c4a069e830) | leewayx |
| 2026-12-28 | [[Test] Decouple unbacked SymInt tests from device selection (#193343)](https://github.com/pytorch/pytorch/commit/8b8543737ee7c652a089bbc9656a5b635015ad9e) | ll-pen |
| 2026-12-28 | [[Testcase Refactoring][FSDP] Exercise PrivateUse1 test coverage (#191…](https://github.com/pytorch/pytorch/commit/c7c4fbe27fb83ec65749ad1ca8a0ef77f72ee143) | danieldale2026 |
| 2026-12-28 | [[Testcase Refactoring] Add hardware classification for test_local_ten…](https://github.com/pytorch/pytorch/commit/5bbc02e694ce24c545b5bd0890fe0314de7ec4f5) | kurt739910017 |
| 2026-12-28 | [[pr-review] Honor sandbox opt-in for the person requesting a review (…](https://github.com/pytorch/pytorch/commit/c1f5e66c405dab9668dbc68a2c67a39ad7e2968f) | huydhn |
| 2026-12-28 | [[CUDA] Give torch.cuda.graph a default capture stream per device (#21…](https://github.com/pytorch/pytorch/commit/cda404e42133df945d2656018d3b72411449998f) | sujuyu |
| 2026-12-28 | [[Testcase Refactoring] Migrate test_efficient_conv_bn_eval from copy_…](https://github.com/pytorch/pytorch/commit/a40966056786ca47391b16e7c6d5e33afe025699) | leewayx |
| 2026-12-28 | [[Test][XPU] Remove XPU skip on test_memcpy_synchronization (torch-xpu…](https://github.com/pytorch/pytorch/commit/0ebfdf9a3218406eb14b9a3523660e4f907d529e) | daisyden |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
