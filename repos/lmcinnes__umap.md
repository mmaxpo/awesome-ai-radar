# lmcinnes/umap

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/lmcinnes/umap)

> Uniform Manifold Approximation and Projection

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | UMAP: fast dimensionality reduction and visualization |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 8.4k |
| 🍴 **Forks** | 904 |
| 🐞 **Open issues + PRs** | [535](https://github.com/lmcinnes/umap/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `umap` `dimensionality-reduction` `visualization` `machine-learning` `topological-data-analysis` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2017-07-02 |
| 📦 **Latest release** | [release-0.6.0](https://github.com/lmcinnes/umap/releases/tag/release-0.6.0) — 2026-11-10 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 107.9 MB |
| 🌐 **Website** | https://umap-learn.readthedocs.io |

## 📦 Recent releases

### [release-0.6.0](https://github.com/lmcinnes/umap/releases/tag/release-0.6.0)
<sub>2026-11-10 · 1mo ago</sub>

> **What's Changed**
> * Embed combined models without densMAP instead of failing with KeyError by @raashish1601 in https://github.com/lmcinnes/umap/pull/1304
> * Read neighbours straight from the CSR arrays in breadth_first_search() by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1326
> * Initialise new points in update() from the same neighbours as the graph by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1325
> * Allow plot.show() to display interactive plots with search by @Don-Yin in https://github.com/lmcinnes/umap/pull/1321
> * 0.6.0 release version by @lmcinnes in https://github.com/lmcinnes/umap/pull/1333
> …

### [release-0.6.0rc1](https://github.com/lmcinnes/umap/releases/tag/release-0.6.0rc1) _(pre-release)_
<sub>2026-11-03 · 1mo ago</sub>

> **What's Changed**
> * Preserve input dtype in transform and fit_transform output by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1253
> * Add py.typed marker for type checkers by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1252
> * Fix _select_font_color ValueError on hex backgrounds by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1251
> * Remove fastmath=True from layouts.py optimization functions by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1255
> * Update pipelines to use uv and turn off macOS builds by @gclendenning in https://github.com/lmcinnes/umap/pull/1258
> …

### [release-0.5.12](https://github.com/lmcinnes/umap/releases/tag/release-0.5.12)
<sub>2026-04-08 · 8mo ago</sub>

> **What's Changed**
> * Remove nomic atlas reference from plotting.rst by @cakiki in https://github.com/lmcinnes/umap/pull/1238
> * [MINOR] Update README.rst by @cakiki in https://github.com/lmcinnes/umap/pull/1241
> * Remove more atlas references / fix doc build warnings by @cakiki in https://github.com/lmcinnes/umap/pull/1243
> * Fix for #1180 and #1200 - NaN loss on Parametric UMAP retraining. by @jacobgolding in https://github.com/lmcinnes/umap/pull/1244
> * Edit distance fixes + fast short ascii method (Myers) by @jh83775 in https://github.com/lmcinnes/umap/pull/1247
> …

### [release-0.5.11](https://github.com/lmcinnes/umap/releases/tag/release-0.5.11)
<sub>2026-01-12 · 11mo ago</sub>

> **What's Changed**
> * Deterministic sort for fast_knn_indices by @bohemian-miser in https://github.com/lmcinnes/umap/pull/1236
> **New Contributors**
> * @bohemian-miser made their first contribution in https://github.com/lmcinnes/umap/pull/1236
> **Full Changelog**: https://github.com/lmcinnes/umap/compare/release-0.5.10.post2...release-0.5.11

### [release-0.5.10.post2](https://github.com/lmcinnes/umap/releases/tag/release-0.5.10.post2)
<sub>2025-12-11 · 1y ago</sub>

> **Full Changelog**: https://github.com/lmcinnes/umap/compare/release-0.5.10.post1...release-0.5.10.post2

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [Merge pull request #1386 from lmcinnes/layout-rework-speedups2](https://github.com/lmcinnes/umap/commit/b204ffd12c9c81a51d8a5e276452320a21c8848b) | lmcinnes |
| 2026-12-11 | [Optimize row permutation and stateful schedule handling in layout fun…](https://github.com/lmcinnes/umap/commit/3d3575a44c6c5005fcaef490a9024b6a4e072d18) | lmcinnes |
| 2026-12-10 | [Merge branch 'master' into layout-rework-speedups2](https://github.com/lmcinnes/umap/commit/f8a62b6aa7ca29609f56852afde07a76d5fbb219) | lmcinnes |
| 2026-12-10 | [Ensure count does not go below zero](https://github.com/lmcinnes/umap/commit/284708141bb5c616227ed175dc0f53d2ef32c426) | lmcinnes |
| 2026-12-10 | [Avoid non finite values messing up PCA](https://github.com/lmcinnes/umap/commit/4d80b8c059da2078fa1190694724df670337cb88) | lmcinnes |
| 2026-12-10 | [Merge pull request #1385 from lmcinnes/newton-smooth-knn-dist](https://github.com/lmcinnes/umap/commit/00b07ed378ac0e3a54cf29c89002a994c76aa7dd) | lmcinnes |
| 2026-12-10 | [Add optimized scatter and unpermute functions for row operations](https://github.com/lmcinnes/umap/commit/e64d021c5a8ac9091154c258bddd7a6252bf06d6) | lmcinnes |
| 2026-12-10 | [Loosen test_umap_update_large tolerance to 3.5](https://github.com/lmcinnes/umap/commit/7cca24801176e01254a595c920a2994f8774e6c7) | lmcinnes |
| 2026-12-10 | [Keep bisection smooth_knn_dist for compatibility_layout=True](https://github.com/lmcinnes/umap/commit/ed0d3d115a3147d8602f04150893af907095e0fa) | lmcinnes |
| 2026-12-10 | [Parallelize the single-threaded steps around the kNN search and layout](https://github.com/lmcinnes/umap/commit/1005e9f2cc2110720512b055b317b1975a61facc) | lmcinnes |

[See all commits ↗](https://github.com/lmcinnes/umap/commits)

## ⬇️ Get it

```bash
git clone https://github.com/lmcinnes/umap.git
```
