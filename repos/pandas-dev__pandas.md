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
| 🍴 **Forks** | 20.8k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 418.6 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 7d ago</sub>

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
| 2026-12-08 | [BUG: to_json raising for pyarrow date32/date64 with epoch format (#72…](https://github.com/pandas-dev/pandas/commit/b38d356c4ab4817bb9e13345f2b8890b87d4ff9d) | rayo5o |
| 2026-12-08 | [DEPR: errors -> encoding_errors in to_csv, to_hdf, HDFStore.put/appen…](https://github.com/pandas-dev/pandas/commit/531177f1bbd10ac1ba456e90e56134f03c360efa) | jbrockmendel |
| 2026-12-08 | [DEPR: rename HDF nan_rep keyword to na_rep (#72544)](https://github.com/pandas-dev/pandas/commit/64c75037e3be906ba9d9545ff314f5ad931f3ed6) | jbrockmendel |
| 2026-12-07 | [REF: Use unsigned take_2d_multi variants in take.py  (#72642)](https://github.com/pandas-dev/pandas/commit/9ce2cf4acc3b2701d3a8af30d57575d0ad91d675) | mroeschke |
| 2026-12-07 | [TST: cover bool-dtype operand in object NA logical op commutativity t…](https://github.com/pandas-dev/pandas/commit/f42d2364f10c582bcad68b16d936ca81fa537b87) | me59629 |
| 2026-12-07 | [REF: Remove some reference cycles in pandas source and tests (#72663)](https://github.com/pandas-dev/pandas/commit/27dbbfe24b143ef8536c9d54af0d2a6e4f59ade6) | mroeschke |
| 2026-12-07 | [BUG: Fix merged cell spans when writing MultiIndex to ODS (GH#49779) …](https://github.com/pandas-dev/pandas/commit/58a9f552359a09c688718f8de3ce07bf08239e22) | Noxtimo |
| 2026-12-07 | [BUG: Raise ValueError for >=3D ndarray in DataFrame.__setitem__ (GH#5…](https://github.com/pandas-dev/pandas/commit/c4c354395b2a667163ae75942a2c4f7c13633d32) | rohith24576 |
| 2026-12-07 | [DOC: clarify accepted input types in pd.unique docstring (#72656)](https://github.com/pandas-dev/pandas/commit/2b83dedefef28f117bc17703668b71f629c77406) | mdinaya |
| 2026-12-07 | [[pre-commit.ci] pre-commit autoupdate (#72890)](https://github.com/pandas-dev/pandas/commit/ef3e4e9b10e7b0c3f33f04a5a9b9a3329f79567f) | pre-commit-ci[bot] |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
