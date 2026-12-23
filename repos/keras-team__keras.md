# keras-team/keras

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/keras-team/keras)

> Deep Learning for humans

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | High-level deep-learning API (runs on JAX, TensorFlow or PyTorch) |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 64.5k |
| 🍴 **Forks** | 19.8k |
| 🐞 **Open issues + PRs** | [461](https://github.com/keras-team/keras/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `tensorflow` `neural-networks` `machine-learning` `data-science` `python` `jax` `pytorch` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2015-03-28 |
| 📦 **Latest release** | [v3.16.0](https://github.com/keras-team/keras/releases/tag/v3.16.0) — 2026-12-03 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 59.1 MB |
| 🌐 **Website** | http://keras.io/ |

## 📦 Recent releases

### [v3.16.0](https://github.com/keras-team/keras/releases/tag/v3.16.0) — Keras 3.16.0
<sub>2026-12-03 · 19d ago</sub>

> **Keras 3.16.0 Release Notes**
> <p align="center">
>   <a href="https://pypi.org/project/keras/3.16.0/"><img alt="PyPI" src="https://img.shields.io/badge/keras-3.16.0-d00000"></a>
>   <a href="https://pypistats.org/packages/keras"><img alt="Downloads" src="https://img.shields.io/pypi/dm/keras?color=d00000"></a>
>   <a href="https://pypi.org/project/keras/"><img alt="Python" src="https://img.shields.io/pypi/pyversions/keras"></a>
>   <a href="https://github.com/keras-team/keras/compare/v3.15.0...v3.16.0"><img alt="Diff" src="https://img.shields.io/badge/diff-v3.15.0...v3.16.0-blue"></a>
> …

### [v3.16.0.dev0](https://github.com/keras-team/keras/releases/tag/v3.16.0.dev0) — Keras 3.16.0.dev0 _(pre-release)_
<sub>2026-12-03 · 19d ago</sub>

> **What's Changed**
> * Bump GPU tests timeout to 3 hours. by @hertschuh in https://github.com/keras-team/keras/pull/23156
> * Update keras dev version to 3.16.0 by @laxmareddyp in https://github.com/keras-team/keras/pull/23158
> * Restrict unpickling when loading IMDB and Reuters datasets by @LinZiyuu in https://github.com/keras-team/keras/pull/23047
> * Verify all intermediary H5 groups when navigating H5 files. by @hertschuh in https://github.com/keras-team/keras/pull/23168
> * [Distribution] Implement native sharding support for Keras NumPy adapter by @buildwithsuhana in https://github.com/keras-team/keras/pull/23046
> …

### [v3.12.4](https://github.com/keras-team/keras/releases/tag/v3.12.4) — Keras 3.12.4
<sub>2026-07-29 · 4mo ago</sub>

> **Keras 3.12.4**
> Keras 3.12.4 is a security patch release that hardens dataset loading and model file handling against insecure deserialization and decompression-bomb attacks.
> **Security Fixes**
> * **Restrict unpickling when loading IMDB and Reuters datasets** — Replaces `np.load(allow_pickle=True)` with a restricted unpickler that only permits numpy array reconstruction, preventing arbitrary code execution via crafted `.npz` files (CWE-502). ([#23047](https://github.com/keras-team/keras/pull/23047)) by @LinZiyuu
> * **Verify all intermediary H5 groups when navigating H5 files** — Manually resolves nested H5 group paths to verify group types at each step, preventing potential path traversal. ([#23168](https://github.com/keras-team/keras/pull/23168)) by @hertschuh
> * **Reject decompression-bomb members on the `.keras` asset extraction path** — Adds per-member decompression-ratio checks before extracting `.keras` archives to disk, preventing disk-exhaustion attacks via crafted archives. ([#23101](https://github.com/keras-team/keras/pull/23101)) by @LinZiyuu
> …

### [v3.15.1](https://github.com/keras-team/keras/releases/tag/v3.15.1) — Keras 3.15.1
<sub>2026-07-29 · 4mo ago</sub>

> **Release Notes**
> Keras 3.15.1 is a patch release containing important security hardening, bug fixes, and Python 3.14 compatibility improvements.
> **Security Fixes**
> * **Restrict unpickling when loading IMDB and Reuters datasets** — Prevents insecure deserialization (CWE-502) by replacing bare `np.load(allow_pickle=True)` with a restricted unpickler that only permits numpy array reconstruction. ([#23047](https://github.com/keras-team/keras/pull/23047)) by @LinZiyuu
> * **Verify all intermediary H5 groups when navigating H5 files** — Manually resolves nested H5 group paths to verify group types at each step, preventing potential path traversal issues. ([#23168](https://github.com/keras-team/keras/pull/23168)) by @hertschuh
> * **Reject decompression-bomb members on the `.keras` asset extraction path** — Adds per-member decompression-ratio checks before extracting `.keras` archives to disk, preventing disk-exhaustion attacks via crafted archives. ([#23101](https://github.com/keras-team/keras/pull/23101)) by @LinZiyuu
> …

### [v3.12.3](https://github.com/keras-team/keras/releases/tag/v3.12.3)
<sub>2026-06-26 · 5mo ago</sub>

> Keras 3.12.3 is a security patch release that hardens model saving, loading, and deserialization against a range of attack vectors.
> **HDF5 Hardening**
> * **Eject ExternalLink/SoftLink groups in KerasFileEditor** (#22899)
>   * Prevents HDF5 external/soft links from being exploited to read arbitrary files during model editing.
> * **Reject ExternalLink/SoftLink on legacy `.h5` dispatcher** (#22900)
>   * Extends HDF5 link rejection to the legacy `load_weights` path for `.h5` files.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [Add backend-agnostic implementation for `signbit` (#24628)](https://github.com/keras-team/keras/commit/dc01a0a3028eaec3e9e14ed2f105831895de3681) | SamanehSaadat |
| 2026-12-23 | [Build(deps): Bump the github-actions group with 5 updates (#24705)](https://github.com/keras-team/keras/commit/9d7a1faf230862fa622b3d651eb1e42567b50845) | dependabot[bot] |
| 2026-12-22 | [Delegate `SwapEMAWeights` updates to the backend optimizer (#24671)](https://github.com/keras-team/keras/commit/45dad1dcc965ed473b4a3add5d41c80b0585ffde) | SamanehSaadat |
| 2026-12-22 | [Score AWQ by layer output error and match reference grids (#24713)](https://github.com/keras-team/keras/commit/a91143febb13a325b11be6e8d415e6bdc1e01bf3) | JyotinderSingh |
| 2026-12-22 | [Compare the logspace endpoint to the backend's power in test_logspace…](https://github.com/keras-team/keras/commit/55a3b7fbe4bdd5b1532baef49ca10b08daafa4f0) | MarcosAsh |
| 2026-12-22 | [Make BackupAndRestore saves atomic and fall back on corrupted metadat…](https://github.com/keras-team/keras/commit/f6886c429339543a320a3b94c8719d7f2a90ea19) | maitry63 |
| 2026-12-21 | [Add backend-agnostic implementation for `unravel_index` (#24666)](https://github.com/keras-team/keras/commit/8028a56e344097bcd3ffd7cd2076c07cce5f0524) | SamanehSaadat |
| 2026-12-21 | [Introduce `ReductionOperation` base class and refactor ops. (#24652)](https://github.com/keras-team/keras/commit/17f89bffd536d044c0c2ae41914dfd4131d1fc71) | james77777778 |
| 2026-12-21 | [Add backend-agnostic implementation for `sinc` (#24627)](https://github.com/keras-team/keras/commit/8a549abede64bc7686c73a16edddf78b2593df9a) | SamanehSaadat |
| 2026-12-19 | [Relax TPU tolerances in GPTQReferenceTest for bfloat16 matmul precisi…](https://github.com/keras-team/keras/commit/de7508ed6fe112450cf9139088ee1c0795976ffc) | JyotinderSingh |

[See all commits ↗](https://github.com/keras-team/keras/commits)

## ⬇️ Get it

```bash
git clone https://github.com/keras-team/keras.git
```
