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
| 🐞 **Open issues + PRs** | [3.6k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1435.2 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 11d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 24d ago</sub>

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
| 2026-12-11 | [Wrap np.issubdtype in a Python function for tf_export compatibility w…](https://github.com/tensorflow/tensorflow/commit/3c0eaed4a3ec07fd661ae06c81f80d26b8888a40) | Jake VanderPlas |
| 2026-12-11 | [Integrate LLVM at llvm/llvm-project@6e4d09c6a8ba](https://github.com/tensorflow/tensorflow/commit/7b2c49ee0c529818bdb1f9a93c70d127f6fe8d3c) | tensorflower-gardener |
| 2026-12-11 | [Reverts ae738766e519969c585aa0eb850dce3fecc041a6](https://github.com/tensorflow/tensorflow/commit/9fcd88778c109908c66c8bec98dc738cd65ccc5f) | tensorflower-gardener |
| 2026-12-11 | [[XLA:GPU] Split block groups along a chosen dimension.](https://github.com/tensorflow/tensorflow/commit/66924d0502d9bed1a0a2a7d535dc19a0e8957da5) | sohaibiftikhar |
| 2026-12-11 | [[XLA:SPMD] Check slice_strides in ProcessUpdatePiece self update check](https://github.com/tensorflow/tensorflow/commit/87f0ccee873945ee6840302d947a6aa036fb470e) | SamGinzburg |
| 2026-12-11 | [[XLA:GPU] Spread tiles evenly across blocks, starting at a chosen block.](https://github.com/tensorflow/tensorflow/commit/fd39f9aec6f7f94383a0f6c0d3dd872da4fcbe6a) | sohaibiftikhar |
| 2026-12-11 | [[XLA:GPU] Move xla/backends/gpu/cost_model to xla/backends/gpu/hlo/an…](https://github.com/tensorflow/tensorflow/commit/4838f9a3c146a6da00e3e989d04dc46fe23566f9) | pifon2a |
| 2026-12-11 | [Undefine Windows DeleteFile macro in tensor_bundle_test.cc](https://github.com/tensorflow/tensorflow/commit/2d9ea691914f155e2e3fdf806e830a8bc0796988) | dmiltr3 |
| 2026-12-11 | [Sanitize module_name with xla::SanitizeFileName in pjrt::GetDumpSubdi…](https://github.com/tensorflow/tensorflow/commit/43ea50f9bd0215fbed75048d14a287fa0ad8e8df) | tensorflower-gardener |
| 2026-12-11 | [Use one cuDNN handle per active CUDA stream in CudnnAccess.](https://github.com/tensorflow/tensorflow/commit/4aed0788531fa3b27e7d91605fac4800ae99c192) | derdrdirk |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
