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
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1431.5 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 10d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 23d ago</sub>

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
| 2026-12-10 | [[XLA:GPU] Add peer op rewrite flag and backend config.](https://github.com/tensorflow/tensorflow/commit/53f697ea4ee8ace544668772fd3a4fc9637acb80) | sohaibiftikhar |
| 2026-12-10 | [[XLA:GPU] Clean up stream_executor_util and move it to backends/gpu/r…](https://github.com/tensorflow/tensorflow/commit/1f281dedd0b03dcbada3ce3954b64a0c8a0789e5) | pifon2a |
| 2026-12-10 | [[XLA] Memoize (HloInstruction*, ShapeIndex) in async chain walks](https://github.com/tensorflow/tensorflow/commit/01e27ca4f0a51540dd4e9f3c99884760b0ab347a) | tensorflower-gardener |
| 2026-12-10 | [[XLA:GPU][NFC] Move float_support_test and custom_call_test to xla/ba…](https://github.com/tensorflow/tensorflow/commit/b99ce6afbcbbe2339993d18727d8dd606fd97b73) | pifon2a |
| 2026-12-10 | [[XLA:GPU] Account for non-default layouts in GemmFusion shape tracking](https://github.com/tensorflow/tensorflow/commit/6c14b22242af12a5c8bcc4899ccd6e3b1aeec6a2) | ilya-biryukov |
| 2026-12-10 | [[XLA:GPU] Add process-unique monotonic id() to GpuCommunicator.](https://github.com/tensorflow/tensorflow/commit/20c79a3d5d4a332e234fd4e2b33bef26f42ee7e7) | PatriosTheGreat |
| 2026-12-10 | [[XLA:GPU] Derive the kernel epoch from the block's own barrier signal…](https://github.com/tensorflow/tensorflow/commit/d10b19397558c4d8fbe026dd2b8e402748d9cf21) | sohaibiftikhar |
| 2026-12-10 | [Update gRPC to 1.83.2 and BoringSSL to 0.20261105.0 in TensorFlow.](https://github.com/tensorflow/tensorflow/commit/2978225e52217ed5e675493126160fdd3447b77f) | allanrenucci |
| 2026-12-10 | [Split cublas_cudnn.{h,cc} into cublas, cudnn, and cub support utils](https://github.com/tensorflow/tensorflow/commit/752f29bc4a47af2a33fe8cf3ffe8bfbe2bf50095) | pifon2a |
| 2026-12-10 | [[TSL] Fix broken NUMA node cpusets and empty-bitmap affinity checks i…](https://github.com/tensorflow/tensorflow/commit/46bff870d84fe92a587b51f148852763688e1193) | hawkinsp |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
