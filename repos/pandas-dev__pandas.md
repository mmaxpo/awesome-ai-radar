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
| ⭐ **Stars** | 50.7k |
| 🍴 **Forks** | 20.8k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 417.6 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · yesterday</sub>

> We are pleased to announce the release of pandas 3.1.2.
> This is a patch release in the 3.1.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.1.x series upgrade to this version.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.1.2.html) for a list of all the changes.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.1.*
> Or from conda-forge
> …

### [v3.1.1](https://github.com/pandas-dev/pandas/releases/tag/v3.1.1) — pandas 3.1.1
<sub>2026-11-04 · 27d ago</sub>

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
| 2026-12-01 | [PERF: Remove Python ops from IntervalTree.query and BlockIndex.lookup…](https://github.com/pandas-dev/pandas/commit/2f8a5c46573458a94accaaed8f533b53b49bf4d3) | rhshadrach |
| 2026-12-01 | [DOC: note that astype(str) formats datetimes based on their values (G…](https://github.com/pandas-dev/pandas/commit/32023e0c2da54fa11280394574e1013fa6fb87b2) | cansentay |
| 2026-12-01 | [Revert "DEPR: passing arrays as keys to DataFrame.set_index (GH#58631…](https://github.com/pandas-dev/pandas/commit/7ee1b3a086a97a4adbf9cbc62c630b90346cae92) | jbrockmendel |
| 2026-12-01 | [BUG: fix groupby ohlc for pyarrow numeric dtypes (GH#71940) (#72280)](https://github.com/pandas-dev/pandas/commit/fcbccefa710e19e0b948f571a524e03d7a553927) | pgazar |
| 2026-12-01 | [TST: add shift(freq=DateOffset) test across a DST transition (GH#5783…](https://github.com/pandas-dev/pandas/commit/81821228b14cace8f85ca46ab30e4bdc600b5c56) | Mani7527 |
| 2026-12-01 | [ENH: Modernise Pyodide testing and fix various 32-bit issues (#72415)](https://github.com/pandas-dev/pandas/commit/0d4f1a99615a5cc2e88804290abfc76f968f1338) | agriyakhetarpal |
| 2026-11-30 | [CI: retry failed GraphQL reads in the nightly Issue and PR maintenanc…](https://github.com/pandas-dev/pandas/commit/86df64e50951eb6b7b5814254c2a0d43c02c929b) | rhshadrach |
| 2026-11-30 | [DOC: start 3.1.3 whatsnew notes (#72441)](https://github.com/pandas-dev/pandas/commit/451546189d76064678c107ce7e697ccc0d622168) | jorisvandenbossche |
| 2026-11-30 | [TST: Make `test_downsample_across_dst` independent of local time zone…](https://github.com/pandas-dev/pandas/commit/997b32a53e9f192bb6d371d156e233d16d177a11) | agriyakhetarpal |
| 2026-11-30 | [DOC/CHORE: render figures as SVGs rather than PNGs (#72421)](https://github.com/pandas-dev/pandas/commit/9b6a026a04748ca6f805081b21bd503f51e840b0) | afeld |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
