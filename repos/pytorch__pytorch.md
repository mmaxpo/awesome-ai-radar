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
| 🍴 **Forks** | 30.3k |
| 🐞 **Open issues + PRs** | [19.4k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1756.5 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · yesterday</sub>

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
| 2026-12-19 | [[CUDA] Use explicit std::fma in tanh_backward for layout invariance (…](https://github.com/pytorch/pytorch/commit/90d27a71a448fc2790b4cdae028a64ba5da70e56) | ngimel |
| 2026-12-19 | [[accelerator] Add get_allocator_settings and set_allocator_settings (…](https://github.com/pytorch/pytorch/commit/4255d0856895abd2da05f42ed7047179783fb703) | kapilsh |
| 2026-12-19 | [[c10] Typed dict get/set for the CUDA and MPS allocator options (#209…](https://github.com/pytorch/pytorch/commit/23a2e68c567321787a1560d4663d5818c2acbf1b) | kapilsh |
| 2026-12-19 | [[c10] Typed dict get/set for the shared allocator options (#209202)](https://github.com/pytorch/pytorch/commit/c902ab56f93a4e8372fcde8b94ae7d036c6ebf4c) | kapilsh |
| 2026-12-19 | [[c10] Parse device allocator config keys from key/value entries (#209…](https://github.com/pytorch/pytorch/commit/21ff1c792988a8a6a1e008435515126708cd8190) | kapilsh |
| 2026-12-19 | [[c10] Parse allocator config strings into key/value entries (#209200)](https://github.com/pytorch/pytorch/commit/beb89b665e23f4639df1e10c05e9f6519b5e9dbc) | kapilsh |
| 2026-12-19 | [clean up cmake config warning (#206568)](https://github.com/pytorch/pytorch/commit/0f6296d23c0b9d9320db9e26a57b7136f4c15445) | guangyey |
| 2026-12-19 | [Update Metamates merge rule (#210317)](https://github.com/pytorch/pytorch/commit/9d0fc4608fe29356e1d64707c6340fb4282ff9f5) | pytorchupdatebot |
| 2026-12-19 | [[xpu] Fix Remove expectedFailure for test_type_promotion on max/min o…](https://github.com/pytorch/pytorch/commit/105cd3017cea06449ffefb3f430514c17d407ea4) | guangyey |
| 2026-12-19 | [[PyObject dispatch] Hand calls to __torch_function__ handlers directl…](https://github.com/pytorch/pytorch/commit/1228aed680bd6ff6acc1d426b6d5911664d19e90) | aorenste |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
