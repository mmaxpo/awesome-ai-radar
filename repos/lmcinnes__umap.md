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
| 🍴 **Forks** | 912 |
| 🐞 **Open issues + PRs** | [542](https://github.com/lmcinnes/umap/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `umap` `dimensionality-reduction` `visualization` `machine-learning` `topological-data-analysis` |
| 🕒 **Last activity** | 2026-12-19 (yesterday) |
| 📅 **Created** | 2017-07-02 |
| 📦 **Latest release** | [release-0.6.1](https://github.com/lmcinnes/umap/releases/tag/release-0.6.1) — 2026-12-18 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 108.8 MB |
| 🌐 **Website** | https://umap-learn.readthedocs.io |

## 📦 Recent releases

### [release-0.6.1](https://github.com/lmcinnes/umap/releases/tag/release-0.6.1)
<sub>2026-12-18 · yesterday</sub>

> **What's Changed**
> * Make `knn_dists` contiguous in `fuzzy_simplicial_set` by @jan-glx in https://github.com/lmcinnes/umap/pull/1337
> * Pad recursive-init anchor to n_components when PCA yields fewer axes by @AnaseDouramane in https://github.com/lmcinnes/umap/pull/1338
> * Compile the inverse_transform layout kernel once instead of on every call by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1331
> * Run tests on 3.14/3.15 without parametric by @gclendenning in https://github.com/lmcinnes/umap/pull/1344
> * Limit BLAS threads around the hard-negative projection by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1343
> …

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [Merge pull request #1408 from lmcinnes/0.6.1-prep](https://github.com/lmcinnes/umap/commit/9245cfe4c33f9f67a5873dea398ef116e2af05ec) | lmcinnes |
| 2026-12-18 | [Merge pull request #1403 from AryanGurav106/fix/inverse-transform-dis…](https://github.com/lmcinnes/umap/commit/7d559769f4cddbd30f2608c6813b5a1493d972b2) | lmcinnes |
| 2026-12-18 | [Merge pull request #1405 from AryanGurav106/fix/transform-disconnecte…](https://github.com/lmcinnes/umap/commit/5b1204582e705605151a2bb7b27082c82a2b3c49) | lmcinnes |
| 2026-12-18 | [Tune RINND graph construction and support sparse inputs](https://github.com/lmcinnes/umap/commit/e51d8e230cc74e404927c11df6f96f26702aa72a) | lmcinnes |
| 2026-12-18 | [Prepare umap-learn 0.6.1 with release fixes and regression tests](https://github.com/lmcinnes/umap/commit/8850c4b57190457475007d0101c91d21af1debcf) | lmcinnes |
| 2026-12-18 | [Merge pull request #1407 from alicodezx/doc-dead-links](https://github.com/lmcinnes/umap/commit/581323487a48e1437feedd93a3ca8679d383dc8d) | lmcinnes |
| 2026-12-17 | [Fix dead links in README and docs](https://github.com/lmcinnes/umap/commit/a7b1a99ce76bcdf1fabcb3120dbfdf036d61c3bc) | alicodezx |
| 2026-12-16 | [Merge pull request #1329 from vineoy/fix/gaussian-energy-wrapped-angle](https://github.com/lmcinnes/umap/commit/d3d169e8054426c60d85a54e610d82dc279a3451) | lmcinnes |
| 2026-12-16 | [Skip disconnected training points when transforming new data](https://github.com/lmcinnes/umap/commit/443d503435f672d907a032b40c5f7024290f38e0) | AryanGurav106 |
| 2026-12-16 | [Leave disconnected vertices out of inverse_transform](https://github.com/lmcinnes/umap/commit/855d7c55e6aa6438120286a98dbbae3eb0f6dc16) | AryanGurav106 |

[See all commits ↗](https://github.com/lmcinnes/umap/commits)

## ⬇️ Get it

```bash
git clone https://github.com/lmcinnes/umap.git
```
