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
| 🐞 **Open issues + PRs** | [788](https://github.com/catboost/catboost/issues) |
| 💻 **Languages** | C++ 78% · Python 11% · Cuda 3% · CMake 3% · Scala 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `machine-learning` `decision-trees` `gradient-boosting` `gbm` `gbdt` `python` `r` `kaggle` `gpu-computing` `catboost` `tutorial` `categorical-features` `gpu` `coreml` `data-science` `big-data` `cuda` `data-mining` |
| 🕒 **Last activity** | 2026-12-31 (yesterday) |
| 📅 **Created** | 2017-07-18 |
| 📦 **Latest release** | [node-package-v1.27.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.27.0) — 2026-02-21 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1702.3 MB |
| 🌐 **Website** | https://catboost.ai |

## 📦 Recent releases

### [node-package-v1.27.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.27.0) — Node package release 1.27.0 
<sub>2026-02-21 · 10mo ago</sub>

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
| 2026-12-31 | [Bump org.xerial.snappy:snappy-java from 1.1.10.4 to 1.1.10.9 in /catb…](https://github.com/catboost/catboost/commit/64427a29c129c223978c0fed89d79a0b12d3c472) | dependabot[bot] [49699333+dependabot |
| 2026-12-31 | [Bump com.google.guava:guava from 32.0.0-jre to 33.7.2-jre in /catboos…](https://github.com/catboost/catboost/commit/54fec40530a2193ad1b8f5201e1b4c83e5287b38) | dependabot[bot] [49699333+dependabot |
| 2026-12-31 | [Don't sync contrib/crates.](https://github.com/catboost/catboost/commit/4dc89263441059ff4ae2d9917b38ac171d7442ba) | andrey-khropov |
| 2026-12-31 | [Don't sync build/sysincl.](https://github.com/catboost/catboost/commit/5ef208b0d607886d2a48c64e6399a94cf9092c47) | andrey-khropov |
| 2026-12-31 | [Exclude python 3.9 and 3.10 packages from releases.](https://github.com/catboost/catboost/commit/8a1627e176c97111e67439728f61c3a505088584) | andrey-khropov |
| 2026-12-31 | [Use multliple JDK versions for Spark deployment.](https://github.com/catboost/catboost/commit/c64971a7a60bafb87554c70868d9c6795e8d6b60) | andrey-khropov |
| 2026-12-31 | [Retry in PortManager.get_tcp_and_udp_port when the UDP port is busy](https://github.com/catboost/catboost/commit/8aac9b2683c3bd199dab2be5eba4c4a1dc640045) | shadchin |
| 2026-12-31 | [[Rust] Pass the macOS SDK to build scripts targeting macOS](https://github.com/catboost/catboost/commit/cf958fd4065202099327e90df2bb0c83278af28d) | 4JustMe4 |
| 2026-12-30 | [Bump ws from 8.23.1 to 8.23.4 in /catboost/python-package/catboost/wi…](https://github.com/catboost/catboost/commit/f7575ed5a3e4b5e3756c2f22c174dc19e10ac67a) | dependabot[bot] [49699333+dependabot |
| 2026-12-30 | [Bump postcss-selector-parser from 6.1.5 to 6.1.6 in /catboost/python-…](https://github.com/catboost/catboost/commit/7872247e8343ea7ee1ca7bb240815e74801e56c1) | dependabot[bot] [49699333+dependabot |

[See all commits ↗](https://github.com/catboost/catboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/catboost/catboost.git
```
