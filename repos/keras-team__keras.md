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
| 🐞 **Open issues + PRs** | [540](https://github.com/keras-team/keras/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `tensorflow` `neural-networks` `machine-learning` `data-science` `python` `jax` `pytorch` |
| 🕒 **Last activity** | 2027-01-01 (yesterday) |
| 📅 **Created** | 2015-03-28 |
| 📦 **Latest release** | [v3.16.0](https://github.com/keras-team/keras/releases/tag/v3.16.0) — 2026-12-03 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 59.1 MB |
| 🌐 **Website** | http://keras.io/ |

## 📦 Recent releases

### [v3.16.0](https://github.com/keras-team/keras/releases/tag/v3.16.0) — Keras 3.16.0
<sub>2026-12-03 · 29d ago</sub>

> **Keras 3.16.0 Release Notes**
> <p align="center">
>   <a href="https://pypi.org/project/keras/3.16.0/"><img alt="PyPI" src="https://img.shields.io/badge/keras-3.16.0-d00000"></a>
>   <a href="https://pypistats.org/packages/keras"><img alt="Downloads" src="https://img.shields.io/pypi/dm/keras?color=d00000"></a>
>   <a href="https://pypi.org/project/keras/"><img alt="Python" src="https://img.shields.io/pypi/pyversions/keras"></a>
>   <a href="https://github.com/keras-team/keras/compare/v3.15.0...v3.16.0"><img alt="Diff" src="https://img.shields.io/badge/diff-v3.15.0...v3.16.0-blue"></a>
> …

### [v3.16.0.dev0](https://github.com/keras-team/keras/releases/tag/v3.16.0.dev0) — Keras 3.16.0.dev0 _(pre-release)_
<sub>2026-12-03 · 29d ago</sub>

> **What's Changed**
> * Bump GPU tests timeout to 3 hours. by @hertschuh in https://github.com/keras-team/keras/pull/23156
> * Update keras dev version to 3.16.0 by @laxmareddyp in https://github.com/keras-team/keras/pull/23158
> * Restrict unpickling when loading IMDB and Reuters datasets by @LinZiyuu in https://github.com/keras-team/keras/pull/23047
> * Verify all intermediary H5 groups when navigating H5 files. by @hertschuh in https://github.com/keras-team/keras/pull/23168
> * [Distribution] Implement native sharding support for Keras NumPy adapter by @buildwithsuhana in https://github.com/keras-team/keras/pull/23046
> …

### [v3.12.4](https://github.com/keras-team/keras/releases/tag/v3.12.4) — Keras 3.12.4
<sub>2026-07-29 · 5mo ago</sub>

> **Keras 3.12.4**
> Keras 3.12.4 is a security patch release that hardens dataset loading and model file handling against insecure deserialization and decompression-bomb attacks.
> **Security Fixes**
> * **Restrict unpickling when loading IMDB and Reuters datasets** — Replaces `np.load(allow_pickle=True)` with a restricted unpickler that only permits numpy array reconstruction, preventing arbitrary code execution via crafted `.npz` files (CWE-502). ([#23047](https://github.com/keras-team/keras/pull/23047)) by @LinZiyuu
> * **Verify all intermediary H5 groups when navigating H5 files** — Manually resolves nested H5 group paths to verify group types at each step, preventing potential path traversal. ([#23168](https://github.com/keras-team/keras/pull/23168)) by @hertschuh
> * **Reject decompression-bomb members on the `.keras` asset extraction path** — Adds per-member decompression-ratio checks before extracting `.keras` archives to disk, preventing disk-exhaustion attacks via crafted archives. ([#23101](https://github.com/keras-team/keras/pull/23101)) by @LinZiyuu
> …

### [v3.15.1](https://github.com/keras-team/keras/releases/tag/v3.15.1) — Keras 3.15.1
<sub>2026-07-29 · 5mo ago</sub>

> **Release Notes**
> Keras 3.15.1 is a patch release containing important security hardening, bug fixes, and Python 3.14 compatibility improvements.
> **Security Fixes**
> * **Restrict unpickling when loading IMDB and Reuters datasets** — Prevents insecure deserialization (CWE-502) by replacing bare `np.load(allow_pickle=True)` with a restricted unpickler that only permits numpy array reconstruction. ([#23047](https://github.com/keras-team/keras/pull/23047)) by @LinZiyuu
> * **Verify all intermediary H5 groups when navigating H5 files** — Manually resolves nested H5 group paths to verify group types at each step, preventing potential path traversal issues. ([#23168](https://github.com/keras-team/keras/pull/23168)) by @hertschuh
> * **Reject decompression-bomb members on the `.keras` asset extraction path** — Adds per-member decompression-ratio checks before extracting `.keras` archives to disk, preventing disk-exhaustion attacks via crafted archives. ([#23101](https://github.com/keras-team/keras/pull/23101)) by @LinZiyuu
> …

### [v3.12.3](https://github.com/keras-team/keras/releases/tag/v3.12.3)
<sub>2026-06-26 · 6mo ago</sub>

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
| 2026-12-31 | [Use tensordot for high-rank dot in JAX and NumPy backends (#24828)](https://github.com/keras-team/keras/commit/0394b2f2b4727a615785bc4bb2a59cf94c1dfdb9) | JyotinderSingh |
| 2026-12-30 | [Use float32 CPU inference for the OpenVINO unused-input export test (…](https://github.com/keras-team/keras/commit/534a33b2860538fcf0e4081d46a7b4fa62f8fb89) | JyotinderSingh |
| 2026-12-29 | [Validate custom layers and quantization strategies before use (#24799)](https://github.com/keras-team/keras/commit/56da88a8abd1bf0fda352b376ce17c91761f04b3) | JyotinderSingh |
| 2026-12-29 | [Fix duplicated 'if' in hard_sigmoid and hard_silu docstrings (#24796)](https://github.com/keras-team/keras/commit/db1b5e41a823f168f1f3739526dae2b74dbd4ddd) | shivamkm55 |
| 2026-12-29 | [Fix regularization losses in a stateless scope that does not map the …](https://github.com/keras-team/keras/commit/0156b9e836c8051570fddf7b35d8a90470813946) | MarcosAsh |
| 2026-12-29 | [Update EMA on optimizer steps with gradient accumulation (#24750)](https://github.com/keras-team/keras/commit/0dbfe29f9107140bffe9daf7d75b00699fd0b89d) | ely2ba |
| 2026-12-29 | [Fix spelling mistakes in API docstrings (#24730)](https://github.com/keras-team/keras/commit/8954416bf433551be4d0cf69346e1594c4e875a8) | js10-beep |
| 2026-12-29 | [Fix SwapEMAWeights(swap_on_epoch=True) on early termination (#24643)](https://github.com/keras-team/keras/commit/302746c4286a8815c4346aad904ed0968078165f) | vnayakde |
| 2026-12-29 | [Write model saves only from process 0 in multi-process PyTorch runs (…](https://github.com/keras-team/keras/commit/7c1e24c2c54444f2495fcb9d90582b9d327ed9ce) | JyotinderSingh |
| 2026-12-29 | [Delegate JAX cap to jax2onnx>=0.22.0 and link TF NumPy 2.6 PR (#24808)](https://github.com/keras-team/keras/commit/7c7a990461bf284865ec88c3e32ebb1acc16d4e5) | JyotinderSingh |

[See all commits ↗](https://github.com/keras-team/keras/commits)

## ⬇️ Get it

```bash
git clone https://github.com/keras-team/keras.git
```
