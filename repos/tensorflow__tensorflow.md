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
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1439.8 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 16d ago</sub>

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
| 2026-12-17 | [PR #54642: [ROCM][XLA:GPU] Fix group_size tile reordering for ragged …](https://github.com/tensorflow/tensorflow/commit/c4c02d4c86f22f6aa3b5e24a2ec0a744a98b3c02) | jayfurmanek |
| 2026-12-17 | [Update NCCL Bazel build and patches for newer NCCL and Clang/CUDA com…](https://github.com/tensorflow/tensorflow/commit/dcbf7847a4ae0c38dc6fe08a557dd7055ed54dbc) | tensorflower-gardener |
| 2026-12-17 | [[XLA:GPU] Support non-default layouts in TreeReductionRewriter.](https://github.com/tensorflow/tensorflow/commit/8c111224e3721fd35e08f2ae46a592c1e9a2e5e4) | ilya-biryukov |
| 2026-12-17 | [PR #52432: [XLA:GPU] Include memory bus width in cuDNN device properties](https://github.com/tensorflow/tensorflow/commit/38e9d39078858a5085e29f4d84a101c127172118) | yeliu-oss |
| 2026-12-17 | [PR #51541: [XLA] Add ml_dtypes complex32 and bcomplex32 to xla::types](https://github.com/tensorflow/tensorflow/commit/b7fa4c54de862b4aef1bd9d73201b484bd7d884d) | DeanTMaxim |
| 2026-12-17 | [PR #55669: [ROCm profiler] Restore step timing in XProf](https://github.com/tensorflow/tensorflow/commit/a91fd854f00d33fbd1df1990480bdf02ee643508) | cj401-amd |
| 2026-12-17 | [Unify ARM v8.2a-dotprod detection in HasArmNeonDotprod without uncond…](https://github.com/tensorflow/tensorflow/commit/07b696e68fcefb1062d735531c6e54b342369607) | lrdxgm |
| 2026-12-17 | [[XLA:GPU] Use CUPTI_DRIVER_TRACE_CBID_cuInit in HloOpProfiler.](https://github.com/tensorflow/tensorflow/commit/14db728a9e41d7dff2c9422eeacbe2b869adda97) | IllogicalMoose |
| 2026-12-17 | [Python rules now enable static type checking by default. Explicitly s…](https://github.com/tensorflow/tensorflow/commit/f879c78e96b0d8c0faea68c30b7465fd17740df8) | h-joo |
| 2026-12-17 | [Update GraphDef version to 2809.](https://github.com/tensorflow/tensorflow/commit/92f9616916e3e527dc3cb876dff81d2f72868957) | tensorflower-gardener |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
