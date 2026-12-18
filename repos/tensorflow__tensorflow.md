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
| ⭐ **Stars** | 200.2k |
| 🍴 **Forks** | 76.8k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1442.7 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 17d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 1mo ago</sub>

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
| 2026-12-18 | [[XLA:GPU] Add an API for cuFuncGetParamInfo to stream executor.](https://github.com/tensorflow/tensorflow/commit/e33f7ebc74b455584db568e91fa35c9cb0ed9393) | PatriosTheGreat |
| 2026-12-18 | [Move GpuComputeCapability and proto out of device_description](https://github.com/tensorflow/tensorflow/commit/38c054d505b49f379d49954249b61906bd9187e9) | beckerhe |
| 2026-12-18 | [[XLA:GPU] Batch output phases and pick how many tiles each block load…](https://github.com/tensorflow/tensorflow/commit/9c69a35cfdb78280e4f78c7193b97621f047aea7) | sohaibiftikhar |
| 2026-12-18 | [PR #55798: [XLA:FFI] Support std::variant of buffer types for argumen…](https://github.com/tensorflow/tensorflow/commit/f677e31950e6cb1023281c0a09033062b8d8f0f4) | ezhulenev |
| 2026-12-18 | [PR #55310: Fix cpu unit dim codegen](https://github.com/tensorflow/tensorflow/commit/0bf0a5e274a501e4233405421b3f5093ee0333a2) | ankitxvx |
| 2026-12-18 | [[XLA:GPU] Reserve some copy streams for ready transfers in PJRT.](https://github.com/tensorflow/tensorflow/commit/644b1465471bca1341c97891ee00cfe10c6757d5) | sohaibiftikhar |
| 2026-12-18 | [Update GraphDef version to 2810.](https://github.com/tensorflow/tensorflow/commit/41e30efd85d35cb3f6ca541a2a0fff51aa54483d) | tensorflower-gardener |
| 2026-12-18 | [compat: Update forward compatibility horizon to 2026-12-18](https://github.com/tensorflow/tensorflow/commit/dbcfca38288baed29e6c2b0328547600ccb5847a) | tensorflower-gardener |
| 2026-12-18 | [PR #55804: [oneAPI] Skip scatter bf16 tests on Ubuntu 22.04](https://github.com/tensorflow/tensorflow/commit/784f94b140b25a6a0644f1a59c88dbe716d95bf7) | mraunak |
| 2026-12-18 | [Restrict GemmRewriter matrix-bias matchers to GEMMs with beta == 0.](https://github.com/tensorflow/tensorflow/commit/7adda4e12cb81d8afdff9c79d6baa0da8d86a8bd) | tensorflower-gardener |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
