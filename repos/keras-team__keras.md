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
| 🐞 **Open issues + PRs** | [431](https://github.com/keras-team/keras/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `tensorflow` `neural-networks` `machine-learning` `data-science` `python` `jax` `pytorch` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2015-03-28 |
| 📦 **Latest release** | [v3.16.0](https://github.com/keras-team/keras/releases/tag/v3.16.0) — 2026-12-03 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 59.1 MB |
| 🌐 **Website** | http://keras.io/ |

## 📦 Recent releases

### [v3.16.0](https://github.com/keras-team/keras/releases/tag/v3.16.0) — Keras 3.16.0
<sub>2026-12-03 · 14d ago</sub>

> **Keras 3.16.0 Release Notes**
> <p align="center">
>   <a href="https://pypi.org/project/keras/3.16.0/"><img alt="PyPI" src="https://img.shields.io/badge/keras-3.16.0-d00000"></a>
>   <a href="https://pypistats.org/packages/keras"><img alt="Downloads" src="https://img.shields.io/pypi/dm/keras?color=d00000"></a>
>   <a href="https://pypi.org/project/keras/"><img alt="Python" src="https://img.shields.io/pypi/pyversions/keras"></a>
>   <a href="https://github.com/keras-team/keras/compare/v3.15.0...v3.16.0"><img alt="Diff" src="https://img.shields.io/badge/diff-v3.15.0...v3.16.0-blue"></a>
> …

### [v3.16.0.dev0](https://github.com/keras-team/keras/releases/tag/v3.16.0.dev0) — Keras 3.16.0.dev0 _(pre-release)_
<sub>2026-12-03 · 14d ago</sub>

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
| 2026-12-18 | [Reduce false positives in Gemini code review (#24228)](https://github.com/keras-team/keras/commit/7970e62021ff01b9a091f1c9ed0c237b4ca22561) | SamanehSaadat |
| 2026-12-17 | [Raise an error for a negative `dropout_rate` in MobileNetV3 (#24492)](https://github.com/keras-team/keras/commit/c21b5831cef060df634728129814db250edf9aae) | javierdejesusda |
| 2026-12-17 | [Refactor remaining unary and binary ops to use shared base classes (#…](https://github.com/keras-team/keras/commit/b353b5bfce60795503c2f5cc962df4b23f770607) | james77777778 |
| 2026-12-17 | [Create missing cache_dir in get_file instead of falling back to /tmp …](https://github.com/keras-team/keras/commit/22face0ebd216dbfe17621150b064938f34f68dd) | pandeyshub-byte |
| 2026-12-17 | [Fix sparse crossentropy docs (#24523)](https://github.com/keras-team/keras/commit/bccfe112c0f4a5965de90bbf72ff52fcd58e585b) | Lui-hhub |
| 2026-12-17 | [Fix ScheduleFreeAdamW reading the updated momentum as the old one on …](https://github.com/keras-team/keras/commit/40d794312a5f32d72d0e7cd335b421f3cda0382b) | harshaljanjani |
| 2026-12-17 | [Scale the lower bound of Solarization factors to the pixel range (#24…](https://github.com/keras-team/keras/commit/bedbb3223c26e9e77a66a84928535e1500115e2e) | sshivensolanki |
| 2026-12-17 | [Migrate ops.* to backend.ops.* in keras/src/layers/convolutional (#24…](https://github.com/keras-team/keras/commit/141a14289363f1dd77326c05e23f1b171937a41b) | Ph0enix22 |
| 2026-12-17 | [Remove nonexistent `count_mode` arg from ProgbarLogger docstring (#24…](https://github.com/keras-team/keras/commit/3bf7f60fce9402c86044febb133923e09476f5fb) | 2khs21 |
| 2026-12-17 | [Add backend-agnostic implementation for `slogdet` (#24637)](https://github.com/keras-team/keras/commit/bfc4d2b16b7a593b7d05268bb17930739e984083) | SamanehSaadat |

[See all commits ↗](https://github.com/keras-team/keras/commits)

## ⬇️ Get it

```bash
git clone https://github.com/keras-team/keras.git
```
