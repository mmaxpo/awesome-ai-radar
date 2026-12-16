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
| 🍴 **Forks** | 77.2k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1436.6 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 15d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 29d ago</sub>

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
| 2026-12-16 | [Make sublane_mask a dynamic vector value on tpu.load and tpu.store](https://github.com/tensorflow/tensorflow/commit/08f925dcb47bf5e8025d18a6f2dba5679bc80015) | tensorflower-gardener |
| 2026-12-16 | [[XLA:GPU] Allow non-adjacent batch dims in GemmFusion transpose checks.](https://github.com/tensorflow/tensorflow/commit/282742fbd0aa10a38bf9f2c5df517c5e9003ef73) | ilya-biryukov |
| 2026-12-16 | [PR #55261: [ROCm] Build ROCm dir from Spack prefixes and add custom r…](https://github.com/tensorflow/tensorflow/commit/78e98105930a110d13951dad28eac61adb9ad8ab) | afzpatel |
| 2026-12-16 | [[XLA:GPU] Remove dead targets from xla/stream_executor](https://github.com/tensorflow/tensorflow/commit/5efc2621bfde3357186d175d9f9abf49cb6a00aa) | pifon2a |
| 2026-12-16 | [[XLA:GPU] Fix Triton minimum contracting tile bitwidth to 256 bits on…](https://github.com/tensorflow/tensorflow/commit/4b976d8b21f259d366f76c22528fee084052093b) | oToToT |
| 2026-12-16 | [[XLA:GPU] Reject backward convolutions with more than 3 spatial dimen…](https://github.com/tensorflow/tensorflow/commit/5d6fd0f22d04608ff535cd02c654d00252ea6fd1) | chsigg |
| 2026-12-16 | [[XLA:GPU] Assign default layouts to block-scaling custom calls in Gpu…](https://github.com/tensorflow/tensorflow/commit/4023de2bba5969ed4947e3c9e975f1cf5bdc4be3) | ilya-biryukov |
| 2026-12-16 | [[XLA:GPU] Stop explicitly disabling multi-phase fusion in GPU tests.](https://github.com/tensorflow/tensorflow/commit/eacd64ed5b220b3078d6c5861b2c8caaa78d680c) | thomasjoerg |
| 2026-12-16 | [Add `SharedObjectFunctionLibrary` to load XLA:CPU shared objects with…](https://github.com/tensorflow/tensorflow/commit/d276415af75f5db2aa62995be55278aa07b5057f) | EusebioDM |
| 2026-12-16 | [PR #55557: Add F8E5M3FNU to GPU float normalization pass.](https://github.com/tensorflow/tensorflow/commit/06ce1927908ebc27554f2433216aa56abda5a715) | patrikf |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
