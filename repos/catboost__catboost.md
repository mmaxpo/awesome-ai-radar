# catboost/catboost

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/catboost/catboost)

> A fast, scalable, high performance Gradient Boosting on Decision Trees library, used for ranking, classification, regression and other machine learning tasks for Python, R, Java, C++. Supports computation on CPU and GPU.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | Gradient boosting that handles categorical features well |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 9.3k |
| 🍴 **Forks** | 1.4k |
| 🐞 **Open issues + PRs** | [773](https://github.com/catboost/catboost/issues) |
| 💻 **Languages** | C++ 78% · Python 11% · Cuda 3% · CMake 3% · Scala 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `machine-learning` `decision-trees` `gradient-boosting` `gbm` `gbdt` `python` `r` `kaggle` `gpu-computing` `catboost` `tutorial` `categorical-features` `gpu` `coreml` `data-science` `big-data` `cuda` `data-mining` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2017-07-18 |
| 📦 **Latest release** | [node-package-v1.27.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.27.0) — 2026-02-21 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1701.1 MB |
| 🌐 **Website** | https://catboost.ai |

## 📦 Recent releases

### [node-package-v1.27.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.27.0) — Node package release 1.27.0 
<sub>2026-02-21 · 9mo ago</sub>

> (uses `catboostmodel` native libraries from the main CatBoost release v1.2.10)
> * Fix prediction of type `Probability` on CPUs that do not have SSE4 instruction set (that includes all ARM CPUs).
>   Values with probability 0 have been erroneously computed as `nan`.
> * Fix a race condition in error messages in exceptions in multithreaded programs.
> * \[Performance\]\[Windows\] `__SSE__` compiler flag was not enabled for Windows builds with MSVC compiler. This affected code that relied on this flag including quantization during model inference. It is important to note that the compiler itself was configured for SSE support and could still apply automatic SSE optimizations.
> * \[Build\] Switch to Conan 2.x. #2582
> …

### [v1.2.10](https://github.com/catboost/catboost/releases/tag/v1.2.10) — 1.2.10
<sub>2026-02-19 · 10mo ago</sub>

> **New features**
> * \[JVM applier\] Add `predictTransposed` method #2927. Thanks to @levs2001.
> * \[Spark\]: Support Spark 4.0.x and 4.1.x #2946. Thanks to @jdries.

### [v1.2.9](https://github.com/catboost/catboost/releases/tag/v1.2.9) — 1.2.9
<sub>2026-02-18 · 10mo ago</sub>

> > :warning: **There are no JVM artifacts for this release due to issues with publishing.**: They are available in the next release 1.2.10.
> **Major changes**
> * \[Python-package\] Add [`polars`](https://docs.pola.rs/api/python/stable/reference/index.html) input data support. #2524.
>   `Polars` data structures are supported for features, labels and auxiliary data like `weight`, `timestamp` etc.
> **New features**
> * \[R-package\] Make 'predict' an S3 method #1657. Thanks to @david-cortes.
> …

### [v1.2.8](https://github.com/catboost/catboost/releases/tag/v1.2.8) — 1.2.8
<sub>2025-04-13 · 1y ago</sub>

> **Python package**
> * Support Python 3.13 #2748. Thanks to @jeremy010203.
> * Support NumPy 2.x. #2671
> * Drop support for obsolete Python 3.7.
> * Use the proper name of the implementation class as a string id when storing values calculated for custom metrics on GPU. #1792
> * Propagate exceptions from custom metrics code on GPU. #1792
> …

### [node-package-v1.26.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.26.0) — Node package release 1.26.0
<sub>2024-12-07 · 2y ago</sub>

> (uses `catboostmodel` native libraries from the main CatBoost release v1.2.7)
> * Fix MultiClassification models support. #1903
> * Fix predict on GPU. #1901, #1923.
> * Make specifying categorical features parameter optional.
> * Support text and embedding features. #2523
> * Add support for 'MultiProbability' prediction type
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [Add Khanty, Central Siberian Yupik, and Siberian Tatar to cpp/langs](https://github.com/catboost/catboost/commit/a5e77d720fd80bd4c805c9603b66fa382df5b252) | pszelenskaya |
| 2026-12-17 | [Improve documentation for Pool constructor.](https://github.com/catboost/catboost/commit/ec3e52eaa091988d65c224f191f42108663e718b) | andrey-khropov |
| 2026-12-17 | [faster csYandex recode (~12%)](https://github.com/catboost/catboost/commit/c40242c504d1a255e41e6a36701bb041cc4c6b7f) | ilnurkh |
| 2026-12-17 | [sysincl: add wintrust.h and softpub.h for Windows ()](https://github.com/catboost/catboost/commit/023d0e297ef0498d53b18dbc4d87404079f9418b) | shamrock |
| 2026-12-17 | [Revert commit rXXXXXX, use close_range() to speedup exec()](https://github.com/catboost/catboost/commit/11f80dc916287b76483e7b0a22311bbd50a4f823) | levushnikita |
| 2026-12-16 | [use close_range() to speedup exec()](https://github.com/catboost/catboost/commit/087adbd29ab45bd333a4cd2eea246166684a79e8) | levushnikita |
| 2026-12-16 | [Preserve Unicode paths in Windows build tools](https://github.com/catboost/catboost/commit/49c5422a1345834036b974c2694d5df65fa2fca9) | potapenkoii |
| 2026-12-16 | [Не завершать javac-daemon по таймауту простоя во время компиляции](https://github.com/catboost/catboost/commit/f807a14c9c4d777d4c2dba98c649d2ad2a7c0375) | avshev |
| 2026-12-16 | [sysincl: add WebKit, Vision, CoreML and ImageIO headers for macOS ()](https://github.com/catboost/catboost/commit/0f103e9bf283559b823bfe09526f1e902ade84af) | shamrock |
| 2026-12-16 | [sysincl: add C++/WinRT headers and oaidl.h for Windows ()](https://github.com/catboost/catboost/commit/3c9d5e99a77d9c3709f556e3dda4359770e7bb56) | shamrock |

[See all commits ↗](https://github.com/catboost/catboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/catboost/catboost.git
```
