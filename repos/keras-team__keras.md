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
| 🐞 **Open issues + PRs** | [444](https://github.com/keras-team/keras/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `tensorflow` `neural-networks` `machine-learning` `data-science` `python` `jax` `pytorch` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2015-03-28 |
| 📦 **Latest release** | [v3.16.0](https://github.com/keras-team/keras/releases/tag/v3.16.0) — 2026-12-03 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 58.8 MB |
| 🌐 **Website** | http://keras.io/ |

## 📦 Recent releases

### [v3.16.0](https://github.com/keras-team/keras/releases/tag/v3.16.0) — Keras 3.16.0
<sub>2026-12-03 · 13d ago</sub>

> **Keras 3.16.0 Release Notes**
> <p align="center">
>   <a href="https://pypi.org/project/keras/3.16.0/"><img alt="PyPI" src="https://img.shields.io/badge/keras-3.16.0-d00000"></a>
>   <a href="https://pypistats.org/packages/keras"><img alt="Downloads" src="https://img.shields.io/pypi/dm/keras?color=d00000"></a>
>   <a href="https://pypi.org/project/keras/"><img alt="Python" src="https://img.shields.io/pypi/pyversions/keras"></a>
>   <a href="https://github.com/keras-team/keras/compare/v3.15.0...v3.16.0"><img alt="Diff" src="https://img.shields.io/badge/diff-v3.15.0...v3.16.0-blue"></a>
> …

### [v3.16.0.dev0](https://github.com/keras-team/keras/releases/tag/v3.16.0.dev0) — Keras 3.16.0.dev0 _(pre-release)_
<sub>2026-12-03 · 13d ago</sub>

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
| 2026-12-17 | [Return RandomPerspective boxes in the layer's `bounding_box_format` (…](https://github.com/keras-team/keras/commit/aea6bb379f84053c8d1a047cb31f4e7fa5b7e74a) | javierdejesusda |
| 2026-12-17 | [Fix keras.ops.slice docstring argument and return descriptions (#24540)](https://github.com/keras-team/keras/commit/ae980bf0c582dc32a9f412f0919ad8ed7218e6f7) | Yasas-Sri |
| 2026-12-17 | [Delegate distributed loss scaling to the TensorFlow backend (#24583)](https://github.com/keras-team/keras/commit/9b84e6a949e45fca19657b3cb3c2bc31fec096c8) | SamanehSaadat |
| 2026-12-17 | [Run the distribution tests on the MLX backend (#24496)](https://github.com/keras-team/keras/commit/612da9698ba7c5e3441aaff3c9d66f51e4f66a40) | MarcosAsh |
| 2026-12-16 | [Add backend-agnostic implementation for trunc (#24638)](https://github.com/keras-team/keras/commit/238b6fad010616d87b08f041394c7b12ab7f80d5) | SamanehSaadat |
| 2026-12-16 | [Add support for the `onnxruntime` backend (inference only). (#24639)](https://github.com/keras-team/keras/commit/da303c1ff92912c59aea68cc0724dce1709927f3) | hertschuh |
| 2026-12-15 | [Fix categorical crossentropy dtype handling (#23747)](https://github.com/keras-team/keras/commit/a228dc2409c775269bb60ce0f91132c915f03c75) | Deeven-Seru |
| 2026-12-15 | [Build(deps): Bump the github-actions group with 4 updates (#24631)](https://github.com/keras-team/keras/commit/f10290807279e4262eb879b234a4651ae591d61f) | dependabot[bot] |
| 2026-12-14 | [Add backend-agnostic implementation for `kron` (#24558)](https://github.com/keras-team/keras/commit/adc0ed087d2a3b55ee195e79247cab217b1edf14) | SamanehSaadat |
| 2026-12-14 | [Add backend-agnostic implementation for trapezoid (#24629)](https://github.com/keras-team/keras/commit/4dc13249af2ca82fdb8d5b0215938a6753553a8b) | SamanehSaadat |

[See all commits ↗](https://github.com/keras-team/keras/commits)

## ⬇️ Get it

```bash
git clone https://github.com/keras-team/keras.git
```
