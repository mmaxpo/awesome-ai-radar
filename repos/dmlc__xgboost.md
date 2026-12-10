# dmlc/xgboost

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/dmlc/xgboost)

> Scalable, Portable and Distributed Gradient Boosting (GBDT, GBRT or GBM) Library,  for Python, R, Java, Scala, C and more. Runs on single machine, Hadoop, Spark, Dask, Flink and DataFlow

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | Gradient boosting that wins tabular-data competitions |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 29.1k |
| 🍴 **Forks** | 9.0k |
| 🐞 **Open issues + PRs** | [464](https://github.com/dmlc/xgboost/issues) |
| 💻 **Languages** | C++ 46% · Python 21% · Cuda 16% · R 7% · Scala 5% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `gbdt` `gbrt` `gbm` `distributed-systems` `xgboost` `machine-learning` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2014-02-06 |
| 📦 **Latest release** | [v3.3.1](https://github.com/dmlc/xgboost/releases/tag/v3.3.1) — 2026-09-15 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 38.6 MB |
| 🌐 **Website** | https://xgboost.readthedocs.io/ |

## 📦 Recent releases

### [v3.3.1](https://github.com/dmlc/xgboost/releases/tag/v3.3.1) — 3.3.1 Patch Release
<sub>2026-09-15 · 2mo ago</sub>

> This release is identical to 3.3.0 release, except that it now support Python 3.11.

### [v3.4.2](https://github.com/dmlc/xgboost/releases/tag/v3.4.2) — 3.4.2 Patch Release
<sub>2026-09-15 · 2mo ago</sub>

> This release is identical to 3.4.1 release, except that it now supports Python 3.11.

### [v3.4.1](https://github.com/dmlc/xgboost/releases/tag/v3.4.1) — 3.4.1 Patch Release
<sub>2026-08-15 · 3mo ago</sub>

> **What's Changed**
> * [jvm] Fix batch predict for SparseVector features (#12347)
> *  Fix model slicing with category container. (#12462)
> **Full Changelog**: https://github.com/dmlc/xgboost/compare/v3.4.0...v3.4.1
> **Additional artifacts**
> You can verify the downloaded packages by running the following command on your Unix shell:
> …

### [v3.4.0](https://github.com/dmlc/xgboost/releases/tag/v3.4.0) — Release 3.4.0 stable
<sub>2026-08-04 · 4mo ago</sub>

> **Release notes**
> https://xgboost.readthedocs.io/en/latest/changes/v3.4.0.html
> **Additional artifacts**
> You can verify the downloaded packages by running the following command on your Unix shell:
> ``` sh
> echo "<hash> <artifact>" | shasum -a 256 --check
> …

### [v3.3.0](https://github.com/dmlc/xgboost/releases/tag/v3.3.0) — Release 3.3.0 stable
<sub>2026-06-17 · 5mo ago</sub>

> **Release notes**
> https://xgboost.readthedocs.io/en/latest/changes/v3.3.0.html
> **Additional artifacts:**
> You can verify the downloaded packages by running the following command on your Unix shell:
> ``` sh
> echo "<hash> <artifact>" | shasum -a 256 --check
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [Reuse parent histogram buffer for CUDA updaters. (#12962)](https://github.com/dmlc/xgboost/commit/32c8085aa733e7a3102365248eaa70161194c9b6) | trivialfis |
| 2026-12-10 | [[GPU] Compute interaction constraints during split evaluation (#12960)](https://github.com/dmlc/xgboost/commit/694e08c4e13c091175fdb779da434b9533d7496f) | RAMitchell |
| 2026-12-09 | [[GPU] Size the histogram cache by histogram width (#12957)](https://github.com/dmlc/xgboost/commit/25e5bddc4d4dfb6eb29b1b40c814d9969ad34626) | RAMitchell |
| 2026-12-09 | [Replace OpenMP with threadpool for macos (#12954)](https://github.com/dmlc/xgboost/commit/dd3fe11e2cc3534953e06aa27e63b2bc20c3c360) | trivialfis |
| 2026-12-09 | [Add Python 3.15 to pyproject. (#12947)](https://github.com/dmlc/xgboost/commit/99c8a1173859cf67d8627f1abf889071af3e5de0) | trivialfis |
| 2026-12-08 | [[GPU] Per-feature symbol widths in the dense ELLPACK. (#12937)](https://github.com/dmlc/xgboost/commit/4a3fe4cd809fcae7402572c43d2b704813fed445) | RAMitchell |
| 2026-12-07 | [[GPU] Parallelize split finalization across targets (#12945)](https://github.com/dmlc/xgboost/commit/2477de6c0c9d014c486a894239d48c91af842fe4) | RAMitchell |
| 2026-12-07 | [[python] Add type hints to the Spark utils test and type-check the cr…](https://github.com/dmlc/xgboost/commit/43b673e25497361bcbd2fe32cadffa399f85f7d4) | leninworld |
| 2026-12-07 | [Unify cuda evaluate kernels (#12893)](https://github.com/dmlc/xgboost/commit/4ba91e68fe742c0e554c41098f305a46bd006534) | trivialfis |
| 2026-12-06 | [Fix typos in comments and docs (#12941)](https://github.com/dmlc/xgboost/commit/78be07884116707f50d265089546543582b3b406) | JayPokale |

[See all commits ↗](https://github.com/dmlc/xgboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/dmlc/xgboost.git
```
