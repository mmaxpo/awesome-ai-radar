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
| 🐞 **Open issues + PRs** | [350](https://github.com/keras-team/keras/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `tensorflow` `neural-networks` `machine-learning` `data-science` `python` `jax` `pytorch` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2015-03-28 |
| 📦 **Latest release** | [v3.16.0](https://github.com/keras-team/keras/releases/tag/v3.16.0) — 2026-12-03 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 58.6 MB |
| 🌐 **Website** | http://keras.io/ |

## 📦 Recent releases

### [v3.16.0](https://github.com/keras-team/keras/releases/tag/v3.16.0) — Keras 3.16.0
<sub>2026-12-03 · today</sub>

> **Keras 3.16.0 Release Notes**
> <p align="center">
>   <a href="https://pypi.org/project/keras/3.16.0/"><img alt="PyPI" src="https://img.shields.io/badge/keras-3.16.0-d00000"></a>
>   <a href="https://pypistats.org/packages/keras"><img alt="Downloads" src="https://img.shields.io/pypi/dm/keras?color=d00000"></a>
>   <a href="https://pypi.org/project/keras/"><img alt="Python" src="https://img.shields.io/pypi/pyversions/keras"></a>
>   <a href="https://github.com/keras-team/keras/compare/v3.15.0...v3.16.0"><img alt="Diff" src="https://img.shields.io/badge/diff-v3.15.0...v3.16.0-blue"></a>
> …

### [v3.16.0.dev0](https://github.com/keras-team/keras/releases/tag/v3.16.0.dev0) — Keras 3.16.0.dev0 _(pre-release)_
<sub>2026-12-03 · today</sub>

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
| 2026-12-04 | [Require the 3.17 dev backends in the openvino and mlx extras (#24485)](https://github.com/keras-team/keras/commit/a4bedd9550e4f2ff6da55e5a149b140b749d915c) | laxmareddyp |
| 2026-12-03 | [Bump dev version to 3.17.0.dev0 (#24483)](https://github.com/keras-team/keras/commit/d45d582a12652a003d4fc6a9e6d894d453a2a838) | laxmareddyp |
| 2026-12-03 | [Use the backend-agnostic argpartition and histogram on TensorFlow (#2…](https://github.com/keras-team/keras/commit/97ac5be970d7d4c28e906decac3bd57d64ed63b2) | SamanehSaadat |
| 2026-12-02 | [Upgrade Python version to 3.12 for TPU tests. (#24469)](https://github.com/keras-team/keras/commit/447c5c3d277f6b62c9e42798fa59bc9860db4a67) | hertschuh |
| 2026-12-02 | [Introduce `ElementwiseBinaryOperation` base class and refactor ops. (…](https://github.com/keras-team/keras/commit/d2009c3a4517502273e4bbbcf0cb8175a77fdd1a) | james77777778 |
| 2026-12-02 | [Speed up backend-agnostic `angle` for real inputs (#24442)](https://github.com/keras-team/keras/commit/6fda5eac6af4f59a8482c4f9fc917bf468761282) | SamanehSaadat |
| 2026-12-02 | [Use the backend-agnostic nanquantile, nanmedian and nanpercentile on …](https://github.com/keras-team/keras/commit/5499aec34090446762ff4bd2d70836a5b3f1716a) | SamanehSaadat |
| 2026-12-02 | [Build(deps): Bump the github-actions group with 2 updates (#24454)](https://github.com/keras-team/keras/commit/7a69983b9f51dc2108ce9e29fe1299a0293d669e) | dependabot[bot] |
| 2026-12-02 | [Treat 64-bit inputs as 32-bit under x64_mode off (#24308)](https://github.com/keras-team/keras/commit/715194ab5ea97cedbcaf07c6aebe8442c4eef8dd) | gaga1313 |
| 2026-12-02 | [Run the import test flow against the installed wheel (#24458)](https://github.com/keras-team/keras/commit/b36e4b80bc5f1483d0247506de5ebae3c5f96412) | laxmareddyp |

[See all commits ↗](https://github.com/keras-team/keras/commits)

## ⬇️ Get it

```bash
git clone https://github.com/keras-team/keras.git
```
