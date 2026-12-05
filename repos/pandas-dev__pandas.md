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
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 417.8 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 4d ago</sub>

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
| 2026-12-05 | [PERF: Astype dict 63433 (#69751)](https://github.com/pandas-dev/pandas/commit/a498f7d986d8948cdfbb51dcc006c8f09f7798d5) | furqan-khan07 |
| 2026-12-05 | [BUG: Index.get_loc raising TypeError for missing 0-dim iterable key (…](https://github.com/pandas-dev/pandas/commit/6a5ad6da25e7e16bc928db2102b9c5a2bae21275) | shahwazreza |
| 2026-12-05 | [BUG: make read_html with lxml accept encoding names like "latin-1" (#…](https://github.com/pandas-dev/pandas/commit/94e70eb548ff63d45066566a80cd3f2378cdb529) | safaahmedd |
| 2026-12-05 | [DOC: pass key and mode by keyword in AttributeConflictWarning example…](https://github.com/pandas-dev/pandas/commit/05c0c5a98cc8693c844c05932943b447b3485fbf) | MannXo |
| 2026-12-05 | [BUG: Fix future.python_scalars for to_dict with object dtype (#72454)](https://github.com/pandas-dev/pandas/commit/473ca062e6c0caf442bcdaeff9fb88308867bf99) | rhshadrach |
| 2026-12-05 | [CLN: Remove unused StringVector (#72641)](https://github.com/pandas-dev/pandas/commit/cff1e99912bb7a782034a6010f65e69c346488dd) | mroeschke |
| 2026-12-04 | [PERF: Speed up doc build (#72448)](https://github.com/pandas-dev/pandas/commit/9e7ee32b457cb92db2fe40712e0a6596b81a7d8a) | mroeschke |
| 2026-12-04 | [DEPS: Bump Cython and Meson & consolidate Meson configurations (#72453)](https://github.com/pandas-dev/pandas/commit/259a6d9a6cc82cccdd1183b6f8cf2b6f4038bbec) | mroeschke |
| 2026-12-04 | [DEPR: pinning group key to name attribute in groupby UDFs (#64660)](https://github.com/pandas-dev/pandas/commit/5922b2f010f37c67f526d47803c200ca48026cc2) | jbrockmendel |
| 2026-12-04 | [TST: fix false leak in JSON test under branch coverage (#72638)](https://github.com/pandas-dev/pandas/commit/47e45cb47f1fa3daf861cbd274e4d49dc5109104) | rhshadrach |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
