# tensorflow/tensorflow

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/tensorflow/tensorflow)

> An Open Source Machine Learning Framework for Everyone

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Google's end-to-end machine-learning framework |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 201.4k |
| 🍴 **Forks** | 77.3k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1422.6 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 5d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 19d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an ImportError.
> In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc0) — TensorFlow 2.22.0-rc0 _(pre-release)_
<sub>2026-09-24 · 2mo ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an ImportError.
> In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.21.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.21.0) — TensorFlow 2.21.0
<sub>2026-03-06 · 9mo ago</sub>

> **Release 2.21.0**
> **TensorFlow**
> **Breaking Changes**
> * Support for Python 3.9 has been removed starting with TF 2.21.
> * The TensorBoard (TB) dependency has been removed starting with TF 2.21.
> **Major Features and Improvements**
> …

### [v2.21.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.21.0-rc1) — TensorFlow 2.21.0-rc1 _(pre-release)_
<sub>2026-03-02 · 9mo ago</sub>

> **Release 2.21.0**
> **TensorFlow**
> **Breaking Changes**
> * Support for Python 3.9 has been removed starting with TF 2.21.
> **Major Features and Improvements**
> * `tf.lite`
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Update GraphDef version to 2798.](https://github.com/tensorflow/tensorflow/commit/8c65409533cb2035bf903ef2495b3db0b5a2f56c) | tensorflower-gardener |
| 2026-12-06 | [compat: Update forward compatibility horizon to 2026-12-06](https://github.com/tensorflow/tensorflow/commit/8b43b3f3c8650542392883b00f246334c34b3d3f) | tensorflower-gardener |
| 2026-12-06 | [Support bool attributes in PJRT C API device/topology attributes](https://github.com/tensorflow/tensorflow/commit/52899802e81f5b84862fe445c1fc2e546733999d) | junwhanahn |
| 2026-12-06 | [Integrate LLVM at llvm/llvm-project@d97c4a496eea](https://github.com/tensorflow/tensorflow/commit/44377682906a74a8d54646dbd4bcee2fbeeebe1c) | nigham |
| 2026-12-05 | [Move kernel_reuse_cache to xla/backends/gpu/thunk_emitter](https://github.com/tensorflow/tensorflow/commit/b67ca283fe7367ec695b6c9a6d6814ac9d3baa2e) | pifon2a |
| 2026-12-05 | [[XLA:GPU][NFC] Move target_util to backends/gpu/codegen](https://github.com/tensorflow/tensorflow/commit/327c932c9112a2d499dd7abaaf7a35d10d2c9bfa) | pifon2a |
| 2026-12-05 | [Automated rollback of changelist 1037153766: [XLA:CPU] Lower pow to v…](https://github.com/tensorflow/tensorflow/commit/c65d9bad8591f4a371a0ca6a2c79257cdb4e894a) | tensorflower-gardener |
| 2026-12-05 | [[XLA:CPU] Lower pow to vectorized YNNPACK bitcode intrinsics](https://github.com/tensorflow/tensorflow/commit/2d56684a23b7a6b0def5e19fa7c42f86aed6a366) | kodlan |
| 2026-12-05 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/ebc5882b6b60e967407007fcef2f2c861c3c1a70) | tensorflower-gardener |
| 2026-12-05 | [Update XLA hlo_dump_ui_bin_sanitized.js golden for meter attributes.](https://github.com/tensorflow/tensorflow/commit/9538f394f089f6f0017f3f60b2bf39773c199617) | tensorflower-gardener |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
