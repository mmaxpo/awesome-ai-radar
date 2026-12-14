# pandas-dev/pandas

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/pandas-dev/pandas)

> Flexible and powerful data analysis / manipulation library for Python, providing labeled data structures similar to R data.frame objects, statistical functions, and much more

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🐍 Python & backend tooling |
| **Project** | — |
| **Why it's worth a look** | The standard Python data-analysis library (cheat sheet in doc/cheatsheet) |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 50.8k |
| 🍴 **Forks** | 20.9k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 422.7 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 14d ago</sub>

> We are pleased to announce the release of pandas 3.1.2.
> This is a patch release in the 3.1.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.1.x series upgrade to this version.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.1.2.html) for a list of all the changes.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.1.*
> Or from conda-forge
> …

### [v3.1.1](https://github.com/pandas-dev/pandas/releases/tag/v3.1.1) — pandas 3.1.1
<sub>2026-11-04 · 1mo ago</sub>

> We are pleased to announce the release of pandas 3.1.1.
> This is a patch release in the 3.1.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.1.x series upgrade to this version.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.1.1.html) for a list of all the changes.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.1.*
> Or from conda-forge
> …

### [v3.1.0](https://github.com/pandas-dev/pandas/releases/tag/v3.1.0) — pandas 3.1.0
<sub>2026-10-22 · 1mo ago</sub>

> We are pleased to announce the release of pandas 3.1.0.
> This release includes some new features, bug fixes, and performance improvements. We recommend that all users upgrade to this version.
> Highlights include:
> - [New `DataFrame.select()` and updated `DataFrame.filter()` method](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html#new-method-dataframe-select)
> - [Faster `pd.read_csv()`, with parallel reads of large files](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html#whatsnew-310-enhancements-read-csv)
> See the [detailed release notes](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html) for a list of all the changes.
> …

### [v3.1.0rc0](https://github.com/pandas-dev/pandas/releases/tag/v3.1.0rc0) — pandas 3.1.0rc0 _(pre-release)_
<sub>2026-09-30 · 2mo ago</sub>

> We are pleased to announce a release candidate for pandas 3.1.0.
> See the [whatsnew](https://pandas.pydata.org/docs/dev/whatsnew/v3.1.0.html) for a list of all the changes.
> The release can be installed from PyPI:
>     python -m pip install --upgrade --pre pandas==3.1.0rc0
> Or from conda-forge
>     conda install -c conda-forge/label/pandas_rc pandas==3.1.0rc0
> …

### [v3.0.6](https://github.com/pandas-dev/pandas/releases/tag/v3.0.6) — pandas 3.0.6
<sub>2026-09-17 · 2mo ago</sub>

> We are pleased to announce the release of pandas 3.0.6.
> This is a patch release in the 3.0.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.0.x series upgrade to this version. This is also the first release to support Python 3.15.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.0.6.html) for a list of all the changes.
> Pandas 3.0 supports Python 3.11 and higher.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.0.*
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [BUG: MultiIndex with NaN sorted last treated as unsorted (GH#17931) (…](https://github.com/pandas-dev/pandas/commit/a60a28236003ade24dcd784d2ef59f30155eb6c9) | jbrockmendel |
| 2026-12-14 | [CI: Bump Github runner image labels (#72661)](https://github.com/pandas-dev/pandas/commit/eeff6af9ae4495bab4036a7fb2966ea8205fd270) | mroeschke |
| 2026-12-14 | [DOC: remove the unused PDF (LaTeX) build of the documentation (#73069)](https://github.com/pandas-dev/pandas/commit/c025f65a99fd410460f946079b0f457f84c793ed) | afeld |
| 2026-12-14 | [DOC: cross-reference plot(kind=)/plot.<kind>() and inline regex flags…](https://github.com/pandas-dev/pandas/commit/ff15da46f9a53438d22011abf12ced1e0f808338) | jbrockmendel |
| 2026-12-14 | [CLN: default axis=0 in Series.sum/prod/std/var/sem (#73014)](https://github.com/pandas-dev/pandas/commit/bf6fba2761eed51ec5aeac368c95b787b3962890) | jbrockmendel |
| 2026-12-14 | [CI: Restrict pyarrow-nightly pixi environment to linux-64 (#73001)](https://github.com/pandas-dev/pandas/commit/f04a032f62cbbabfa30b0d9d9dc181b7fd8c469d) | jbrockmendel |
| 2026-12-13 | [PERF: Vectorize overflow check in tz_localize_to_utc (#72291)](https://github.com/pandas-dev/pandas/commit/22ff13eded5624aa8592b72b16c42be273a3fb93) | rhshadrach |
| 2026-12-13 | [ENH: future.python_scalars for Series.combine (#72455)](https://github.com/pandas-dev/pandas/commit/b87a4d58b174fca016311ffaded6e0428a1c8527) | rhshadrach |
| 2026-12-13 | [BLD: Remove unused copy of __init__.py into the build directory (#73051)](https://github.com/pandas-dev/pandas/commit/1d66fbc43ad17ac08e46c443f4ce8abb552bf0e7) | rhshadrach |
| 2026-12-13 | [PERF: DataFrame.stack via a single take (#72640)](https://github.com/pandas-dev/pandas/commit/b1bd4eda6a5e57199b1d9c1ac8564baa2cc5a944) | rhshadrach |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
