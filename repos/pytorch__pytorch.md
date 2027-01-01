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
| 🍴 **Forks** | 30.5k |
| 🐞 **Open issues + PRs** | [20.0k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1766.7 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 14d ago</sub>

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
<sub>2026-09-02 · 4mo ago</sub>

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
| 2027-01-01 | [Revert "[CD] Verify Linux wheels against build attestations before up…](https://github.com/pytorch/pytorch/commit/8ff5e9af377aec81921706ff342941759a8f09af) | pytorchmergebot |
| 2027-01-01 | [[inductor] fix symbolic scalars rounding like python scalars (#212146)](https://github.com/pytorch/pytorch/commit/7a693f8fe12217dc877d0ee8ec49fcc269f6b13b) | khushi-411 |
| 2027-01-01 | [[inductor] port `full` and `fmod` to accept symint args (#211979)](https://github.com/pytorch/pytorch/commit/9d9f0fe4479eccb1233e5d3adcb8cb0c612d5d81) | khushi-411 |
| 2027-01-01 | [[docs] Note that FP32 atomic additions on NVIDIA GPUs flush denormals…](https://github.com/pytorch/pytorch/commit/7cbe09277ba6657825141eb07fe5269aed90a98a) | leimao |
| 2027-01-01 | [Fix remove_identity crash on keyword-form Identity call (#195693)](https://github.com/pytorch/pytorch/commit/93dabb2f2c47e29aedbe3f73448f5840c4651a80) | xThreeh |
| 2027-01-01 | [[fx] Move the constant propagation tail of proxy_call into a named st…](https://github.com/pytorch/pytorch/commit/bd0bb3917ee40fdf5ce2d56ad315b03d1f782d3f) | bobrenjc93 |
| 2027-01-01 | [[fx] Move the opaque object branch of set_proxy_slot into a named ste…](https://github.com/pytorch/pytorch/commit/73e7c12ea1a4f46d23d866094550083a4f2bd0b7) | bobrenjc93 |
| 2027-01-01 | [[fx] Turn the fakify_leaf closure of _MakefxTracer._convert_args_to_f…](https://github.com/pytorch/pytorch/commit/c5e72f344663edb825e9036cc414789d9a95765a) | bobrenjc93 |
| 2027-01-01 | [[fx] Split entering the tracing modes and the runtime asserts out of …](https://github.com/pytorch/pytorch/commit/5f195f84e5ce8bb691036ac61b535374ee96bae6) | bobrenjc93 |
| 2027-01-01 | [[fx] Move the AttrProxy class and the submodule scan out of _ModuleSt…](https://github.com/pytorch/pytorch/commit/a653efc6db294f68225707296dd48a9a51b8836a) | bobrenjc93 |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
