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
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1761.1 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 9d ago</sub>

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
| 2026-12-27 | [[aot_autograd] Don't import Inductor's lowerings in the partitioner (…](https://github.com/pytorch/pytorch/commit/46732ab04d80d52c377974c6cdcfb906fb889a84) | bobrenjc93 |
| 2026-12-27 | [[dynamo] Compile the expression of a source once (#211239)](https://github.com/pytorch/pytorch/commit/d19a859247051cf4d5d625267f183717b9fab84b) | bobrenjc93 |
| 2026-12-27 | [[dynamo] Don't import torch.distributed.tensor.experimental in every …](https://github.com/pytorch/pytorch/commit/aac45eb560e5211ad55f00d58bca63fefba031bb) | bobrenjc93 |
| 2026-12-27 | [[partitioner] Don't search the list of inputs for every node (#211237)](https://github.com/pytorch/pytorch/commit/50ee84d60a045df8272a376b9e5389eddbd06316) | bobrenjc93 |
| 2026-12-27 | [[dynamo] Don't use a regex to skip the frames of nn.Module (#211236)](https://github.com/pytorch/pytorch/commit/4fa23d9c962bdaed459a81f709e7dc6750b1c032) | bobrenjc93 |
| 2026-12-27 | [[dynamo] Check once per inlined call if a function allows nested grap…](https://github.com/pytorch/pytorch/commit/537b07d8d33a85f817495d4235e91008c4ecb7f2) | bobrenjc93 |
| 2026-12-27 | [[symbolic shapes] Don't format skipped guards for a disabled log (#21…](https://github.com/pytorch/pytorch/commit/99bbb47698fbd3a88aa70075a0808153806c3ed3) | bobrenjc93 |
| 2026-12-27 | [[dynamo] Don't parse source files for a disabled log (#211233)](https://github.com/pytorch/pytorch/commit/6edd71f5dd4960269510f8afa1a5d9889d270ca2) | bobrenjc93 |
| 2026-12-26 | [[decomp] Preserve memory format in channel_shuffle and register nativ…](https://github.com/pytorch/pytorch/commit/c792f82ce5588d9711eff7a29e785bdeec23976e) | AlienBTw |
| 2026-12-26 | [[aot_autograd] Don't import Inductor's debug module when debugging is…](https://github.com/pytorch/pytorch/commit/5414c75efea646528a7de8135d506ea3a6960fb6) | bobrenjc93 |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
