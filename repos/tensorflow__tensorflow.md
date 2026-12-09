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
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1429.9 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 9d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 22d ago</sub>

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
| 2026-12-09 | [Integrate LLVM at llvm/llvm-project@eec153d7cb0f](https://github.com/tensorflow/tensorflow/commit/cbe168d2e1efc950859dee0c92c96d688e314641) | tensorflower-gardener |
| 2026-12-09 | [[XLA:GPU] Use GPU verifier settings for user HLO transforms](https://github.com/tensorflow/tensorflow/commit/5f999970dea8564f3bec16f5cdd23f795c07b600) | chsigg |
| 2026-12-09 | [[XLA:GPU] Fix barrier placement and 64-bit offsets in TopK kernels.](https://github.com/tensorflow/tensorflow/commit/5978377bd44cdc574f75d77ad5f7fd0b0076db7f) | apivovarov |
| 2026-12-09 | [Add LZ4 raw block shim in TSL](https://github.com/tensorflow/tensorflow/commit/24ec24212fd89eaaca1d557900e2e308e93358e2) | beckerhe |
| 2026-12-09 | [[XLA] Add scale_subdimensions to BlockScalingConfig.](https://github.com/tensorflow/tensorflow/commit/a75e6d95ffae0bad63e10ab38a6aa870670ea283) | mooskagh |
| 2026-12-09 | [Convert computation_shape elements to int before calling _ring_3d.](https://github.com/tensorflow/tensorflow/commit/75f886e2a6668ee5acc254750d5c4a67b375c636) | Jake VanderPlas |
| 2026-12-09 | [Add non-virtual DeviceMgr::ClearResourceMgrs() helper to clear every …](https://github.com/tensorflow/tensorflow/commit/446ff68b890afdb3cfaf1242e00075e40e664ac5) | tensorflower-gardener |
| 2026-12-09 | [[XLA:OSS] Update Intel XPU Triton `intel_build.patch` for `NVVM::MmaO…](https://github.com/tensorflow/tensorflow/commit/3b2586b94c8c4e5c432acd4077d2686e9a9a6900) | tensorflower-gardener |
| 2026-12-09 | [[XLA:GPU] Preserve block/thread ID ranges in virtualized sub-kernels.](https://github.com/tensorflow/tensorflow/commit/648a7289160fd6060197e3ffbb46641de21c8645) | olegshyshkov |
| 2026-12-09 | [[XLA:GPU] NFC: Skip matmul BF16 FloatNormalization on Ampere and newer](https://github.com/tensorflow/tensorflow/commit/b8efd427f9ee67c874880338dfd276ddbe5acc0a) | chsigg |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
