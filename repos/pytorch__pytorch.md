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
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1766.5 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 11d ago</sub>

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
| 2026-12-29 | [[Testcase Refactoring] Make test/test_nn.py pass the test-case linter…](https://github.com/pytorch/pytorch/commit/80f386d37d1c6b8319e2726b56eaef3ab33de67c) | KarhouTam |
| 2026-12-29 | [[Testcase Refactoring] Classify TestNN as GENERIC and isolate its acc…](https://github.com/pytorch/pytorch/commit/2cdd2518bc216bb18c34a498289eb890711be739) | KarhouTam |
| 2026-12-29 | [[Testcase Refactoring] Extract the CPU-only test/test_nn.py tests int…](https://github.com/pytorch/pytorch/commit/c01c2bfedfaafb266e4021c0785fd149b79f4067) | KarhouTam |
| 2026-12-29 | [[Testcase Refactoring] Move the CUDA-specific test/test_nn.py tests i…](https://github.com/pytorch/pytorch/commit/a8e763ddbe25d7fb0cc42910ef85114c873f534c) | KarhouTam |
| 2026-12-29 | [[Testcase Refactoring] Widen the historical @onlyCUDA decorators in t…](https://github.com/pytorch/pytorch/commit/8a873e00c1434c0b7bf92ac58c8ff5cc9f1f42b4) | KarhouTam |
| 2026-12-29 | [[inductor][EZ] Tighten decomposition table typing (#209870)](https://github.com/pytorch/pytorch/commit/0f9d44b4239dcaba9c0eddf78fe24e3fef23d4dc) | KarhouTam |
| 2026-12-29 | [[Testcase Refactoring] Migrate test_inductor_annotations and test_ind…](https://github.com/pytorch/pytorch/commit/687dc8120f5ed0bdd5da63cc2ea1eb8016a47999) | leewayx |
| 2026-12-29 | [[Testcase Refactoring]Make test_binary_cmp device-generic and add hw_…](https://github.com/pytorch/pytorch/commit/78f7afd24fcde9ab3711a62ec337a9d6485f2613) | youlituao |
| 2026-12-29 | [[debug mode] Do not hash functional collectives before their wait (#2…](https://github.com/pytorch/pytorch/commit/2d9d11f4e79f30eff5ca3eea4064b900cde27c68) | PrakharSingh42 |
| 2026-12-29 | [[Testcase Refactoring] Add hardware classification for test_tp_checkp…](https://github.com/pytorch/pytorch/commit/960246543a8509e00f29131d09e7865327b16239) | kurt739910017 |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
