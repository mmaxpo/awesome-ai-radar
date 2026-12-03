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
| 🐞 **Open issues + PRs** | [459](https://github.com/dmlc/xgboost/issues) |
| 💻 **Languages** | C++ 46% · Python 21% · Cuda 17% · R 7% · Scala 5% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `gbdt` `gbrt` `gbm` `distributed-systems` `xgboost` `machine-learning` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2014-02-06 |
| 📦 **Latest release** | [v3.3.1](https://github.com/dmlc/xgboost/releases/tag/v3.3.1) — 2026-09-15 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 38.5 MB |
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
| 2026-12-02 | [Unify the CUDA root sum calculation. (#12921)](https://github.com/dmlc/xgboost/commit/7adb2746bfd05d31056568a1325ae0f2f151dc01) | trivialfis |
| 2026-12-02 | [Avoid duplicated mono constrain copy in GPU. (#12920)](https://github.com/dmlc/xgboost/commit/88a34d947fbfa17818412b8ad53a7c0df5c30801) | trivialfis |
| 2026-12-01 | [Unify CUDA evaluator gain calculation and histogram sort. (#12908)](https://github.com/dmlc/xgboost/commit/def498b6c64773c05b10b4b56d5ce91bb2906cda) | trivialfis |
| 2026-12-01 | [Remove nightly test for RMM (#12916)](https://github.com/dmlc/xgboost/commit/a6b6871455cdd8fd5521d5e225b6050dec71eeda) | chyunsu3 |
| 2026-12-01 | [[python] Add type hints to the tree updater tests (#12913)](https://github.com/dmlc/xgboost/commit/db38d2ab10b506c1c7c5b937393c9b39653f4cc4) | leninworld |
| 2026-12-01 | [Raise an error for approximate feature interactions (#12873)](https://github.com/dmlc/xgboost/commit/f408bbf3580345a08a0bb73baa1f8f299eb268a3) | sebastianbreguel |
| 2026-12-01 | [Cleanup unused code in the CPU partitioner. (#12904)](https://github.com/dmlc/xgboost/commit/3a2778d721d3956b2e03e0c968011d294efb8dc3) | trivialfis |
| 2026-12-01 | [[R] Use original row indices for stratified cross-validation (#12906)](https://github.com/dmlc/xgboost/commit/2941acf5fc90d567f7f12b835b72e8c4c0d4ef6d) | yqia03 |
| 2026-12-01 | [Validate model tree group index. (#12903)](https://github.com/dmlc/xgboost/commit/3e18d9d72daf00a731fa1ee7a6344dbe9f1dadbe) | trivialfis |
| 2026-11-30 | [[CPU] Use the bin index already read when partitioning rows on a cate…](https://github.com/dmlc/xgboost/commit/12f5367658ded54fac339f5b7b62b870b6df7513) | gganzerli-prima |

[See all commits ↗](https://github.com/dmlc/xgboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/dmlc/xgboost.git
```
