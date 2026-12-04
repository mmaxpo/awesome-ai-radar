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
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 417.6 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 3d ago</sub>

> We are pleased to announce the release of pandas 3.1.2.
> This is a patch release in the 3.1.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.1.x series upgrade to this version.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.1.2.html) for a list of all the changes.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.1.*
> Or from conda-forge
> …

### [v3.1.1](https://github.com/pandas-dev/pandas/releases/tag/v3.1.1) — pandas 3.1.1
<sub>2026-11-04 · 29d ago</sub>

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
| 2026-12-04 | [BUG: DataFrame.plot.hist with by raising when columns have different …](https://github.com/pandas-dev/pandas/commit/4e25e60b8bf6b16f6c871a757c8b6d55f54f8629) | jbrockmendel |
| 2026-12-04 | [BUG: reject invalid date_format in to_json (GH#72530) (#72589)](https://github.com/pandas-dev/pandas/commit/f1f6fcfea86adb30c5ecb0930b54bbbce8752572) | Pyeong-an |
| 2026-12-04 | [ENH: add DatetimeIndex.fold and Series.dt.fold (GH#47130) (#72357)](https://github.com/pandas-dev/pandas/commit/c1f65013c90a85d019a1cc0fbc85e9af5bdbfd06) | jbrockmendel |
| 2026-12-04 | [ENH: add dtype argument to json_normalize (GH#33414) (#71101)](https://github.com/pandas-dev/pandas/commit/fec8fae9a2f3442e6610f40776f0e214de5411a9) | jbrockmendel |
| 2026-12-04 | [API: use **kwargs for numpy-compat keywords in Index reductions (#72429)](https://github.com/pandas-dev/pandas/commit/2e82c4ed4bdeec5ed13253a20421e25b8571955d) | jbrockmendel |
| 2026-12-04 | [BUG: sample with replacement in bootstrap_plot (GH#45634) (#72494)](https://github.com/pandas-dev/pandas/commit/95cef4ae7320a656124885d34d3d44b01ebd4651) | jbrockmendel |
| 2026-12-04 | [DEPR: unit-less datetime64/timedelta64 dtype in to_numpy (GH#59772) (…](https://github.com/pandas-dev/pandas/commit/20144bb711c96d67deeb92d46aeaf1d8d71af9e4) | jbrockmendel |
| 2026-12-04 | [PERF: avoid copying Series.dt results (GH#52510) (#72323)](https://github.com/pandas-dev/pandas/commit/dce5c022399b6e63f54a39d436c356913b3fc806) | jbrockmendel |
| 2026-12-04 | [BUG: read_csv(sep=None) sniffing a letter, digit or quote as the sepa…](https://github.com/pandas-dev/pandas/commit/6a748183dea7d278ebdcecf7b2e48d1bef70e846) | jbrockmendel |
| 2026-12-04 | [BUG: scatter_matrix ignoring grid=True (GH#50818) (#72495)](https://github.com/pandas-dev/pandas/commit/abc02dd721a38bb6ec81ef9bbf21913ca2e8d189) | jbrockmendel |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
