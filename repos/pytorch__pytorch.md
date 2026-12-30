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
| ⭐ **Stars** | 106.6k |
| 🍴 **Forks** | 30.4k |
| 🐞 **Open issues + PRs** | [20.1k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1767.2 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 12d ago</sub>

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
<sub>2026-09-30 · 3mo ago</sub>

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
| 2026-12-30 | [[Inductor] Preserve CPU scalars broadcast to a singleton in nested lo…](https://github.com/pytorch/pytorch/commit/f451d4e76f46f1dc217f85acc97e4de2096d6d43) | luochao-dev |
| 2026-12-30 | [[Testcase Refactoring] Add HardwareClassification.GENERIC to dynamo t…](https://github.com/pytorch/pytorch/commit/08e23a1149024696c79f7b78099ec8d92e3d5b3b) | littlexiaozhang |
| 2026-12-30 | [[pr-review] Encode the PR conversation so example credentials don't b…](https://github.com/pytorch/pytorch/commit/64f35ecaa7ddf477dc4890ef3997e8a5b7056fb2) | izaitsevfb |
| 2026-12-30 | [Eliminate a DtoH transfer in `Tensor.bincount` (#208673)](https://github.com/pytorch/pytorch/commit/037e016241647a875de6fbe139ce2a004813a2c7) | lakshayg |
| 2026-12-30 | [[Testcase Refactoring] Make test_sharder device-generic and add hw_cl…](https://github.com/pytorch/pytorch/commit/52a7719f0c5e530d6077668789e9ff6adc2a010b) | youlituao |
| 2026-12-30 | [[caffe2] Validate state_steps dtype, count and device in CUDA fused o…](https://github.com/pytorch/pytorch/commit/cd778f3c6a80c5c0a632a9fa78c03c05d631d0d7) | leimao |
| 2026-12-30 | [Pass llvm-bolt flags to nvcc and restrict their scope to target (#210…](https://github.com/pytorch/pytorch/commit/366bbabd01996d29703ddd154e9a05631910a646) | lakshayg |
| 2026-12-30 | [[Testcase Refactoring] Add hw_classification tags to test_max_autotun…](https://github.com/pytorch/pytorch/commit/6c1afa9b41fed427a88b4feba386273c35e607ff) | leewayx |
| 2026-12-30 | [[test] Keep tau in [-2, 2] for householder_product OpInfo samples (#2…](https://github.com/pytorch/pytorch/commit/5443800400e014ac2ceaac0a2d821999fee62f3a) | yimoj |
| 2026-12-30 | [[FakeTensor] Make constructing a FakeTensor cheaper (#202555)](https://github.com/pytorch/pytorch/commit/9eae0747a5986de0613f33a9794bfa885aa29c08) | aorenste |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
