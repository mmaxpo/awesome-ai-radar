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
| ⭐ **Stars** | 201.6k |
| 🍴 **Forks** | 77.3k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1429.4 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 2d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 16d ago</sub>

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
| 2026-12-03 | [Integrate LLVM at llvm/llvm-project@cdf514d84f59](https://github.com/tensorflow/tensorflow/commit/50e56b2dd2db00f8ec9656b4e3449dd85394a3db) | alinas |
| 2026-12-03 | [Reject mismatched zero-sized named dimensions in EinsumOp.](https://github.com/tensorflow/tensorflow/commit/25210bb179fc09ce367f6bed234f65557ac91daa) | Paul McMullin |
| 2026-12-03 | [[tflite] Constant-fold GELU.](https://github.com/tensorflow/tensorflow/commit/570069b967f5b40bffe564a09658770c95a95610) | tensorflower-gardener |
| 2026-12-03 | [Support BlockwiseQuantizationV2 in the TFLite YNNPACK delegate.](https://github.com/tensorflow/tensorflow/commit/57a905b18a14f71d4bb34d61b7c3340febdb400d) | dsharletg |
| 2026-12-03 | [Fix use-after-free in tensor_pjrt_buffer_util_test by passing the tes…](https://github.com/tensorflow/tensorflow/commit/4f897b065979d4ff20c1701e5f9d7cf7408e7012) | dmiltr3 |
| 2026-12-03 | [Support CopySlice and UpdateSlice for SwapMemorySpace](https://github.com/tensorflow/tensorflow/commit/9933f92861c9cb3ffe9d212cc5256e03210659e0) | junwhanahn |
| 2026-12-03 | [Cap GPU BFC preallocation to 0.1 on multi-GPU PJRT tests.](https://github.com/tensorflow/tensorflow/commit/af0bb545817581d3895c3a5e8ab715a60e10aeaf) | IllogicalMoose |
| 2026-12-02 | [[XLA:CPU] Partition eligible scatter fusions in ParallelTaskAssigner](https://github.com/tensorflow/tensorflow/commit/c78bc6cf1939ff11509fa71d81c0ff752a3cbd95) | majnemer |
| 2026-12-02 | [relax cuda version comparison for acf db](https://github.com/tensorflow/tensorflow/commit/02d8aadb28bc9cbef1a8cdba12e187d5e4b37f0b) | ermilovmaxim |
| 2026-12-02 | [[XLA:SPMD] Preserve frontend_attributes in CanonicalizeAllGatherForCSE](https://github.com/tensorflow/tensorflow/commit/111c08ce3dc10b3c940588fa2507a30122691df2) | SamGinzburg |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
