# PyO3/pyo3

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/PyO3/pyo3)

> Rust bindings for the Python interpreter

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🐍 Python & backend tooling |
| **Project** | — |
| **Why it's worth a look** | Write fast Python extensions in Rust |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 16.5k |
| 🍴 **Forks** | 1.1k |
| 🐞 **Open issues + PRs** | [406](https://github.com/PyO3/pyo3/issues) |
| 💻 **Languages** | Rust 96% · Python 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `rust` `python` `binding` `ffi` `python-c-api` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2017-05-13 |
| 📦 **Latest release** | [v0.30.1](https://github.com/PyO3/pyo3/releases/tag/v0.30.1) — 2026-10-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.8 MB |
| 🌐 **Website** | https://pyo3.rs |

## 📦 Recent releases

### [v0.30.1](https://github.com/PyO3/pyo3/releases/tag/v0.30.1) — PyO3 0.30.1
<sub>2026-10-14 · 1mo ago</sub>

> PyO3 0.30.1 is a re-release of PyO3 0.30.0 after investments in CI security unfortunately led to a failed crates.io publish. Rather than delete the failed tag, this new tag comes after the CI issues have (hopefully) been corrected.
> Thanks to @davidhewitt @Tpt and @viicos for the investigation and fixes.

### [v0.30.0](https://github.com/PyO3/pyo3/releases/tag/v0.30.0) — PyO3 0.30.0
<sub>2026-10-13 · 1mo ago</sub>

> This release brings confirmed testing against Python 3.15.0 final. Support for Python 3.8 has been dropped. The minimum supported Rust version has also been increased to 1.85.
> The largest sets of improvements come to PyO3 0.29.0's `experimental-inspect` feature, which has received substantial feedback since 0.29.0 and subsequently has seen many refinements to improve the quality and coverage to the generated stubs. Thank you to everyone who has helped to continue to drive this feature towards completion.
> New safe wrappers for `PyFrozenDict` (3.15+) and `PyContext` have been added.
> PyO3 now contains meson build files, which should make it possible for projects using meson-python to more straightforwardly use Rust and PyO3 for additional components.
> Additionally, a number of small optimizations have landed, including:
> - simplifications to core implementations of `PyAnyMethods`,
> …

### [v0.29.3](https://github.com/PyO3/pyo3/releases/tag/v0.29.3) — PyO3 0.29.3
<sub>2026-09-30 · 2mo ago</sub>

> This release is a series of fixes worth landing to the PyO3 0.29 series; the PyO3 0.30 release is planned to follow within a few weeks, however during the development cycle a number of rough edges were discovered which were deemed worth a backport.
> The patch broadly includes:
> - a further fix the to the opt-out of `raw-dylib` linking for Windows introduced in PyO3 0.29.1 (the switch to `raw-dylib` linking was introduced in PyO3 0.29.0),
> - fixes to support GraalPy on windows,
> - a handful of small performance optimizations,
> - a number of non-breaking fixes to the `experimental-inspect` type stub generation (expect more improvements in 0.30), and
> …

### [v0.29.2](https://github.com/PyO3/pyo3/releases/tag/v0.29.2) — PyO3 0.29.2
<sub>2026-08-05 · 4mo ago</sub>

> This patch fixes a regression in PyO3 0.29.1 which broke PyPy 3.11 compatibility (`#[pyclass]` types would crash PyPy on instance deletion).
> A few further fixes have also landed with similar themes to PyO3 0.29.1: fixes to minor reference counting bugs, rough edges which would cause crashes, issues which would cause failed builds, and fixes to `experimental-inspect` type stub generation.
> For a full list of the exact fixes please consult the CHANGELOG.
> Thank you to the following contributors for the improvements:
> @davidhewitt
> @dependabot[bot]
> …

### [v0.29.1](https://github.com/PyO3/pyo3/releases/tag/v0.29.1) — PyO3 0.29.1
<sub>2026-08-02 · 4mo ago</sub>

> This patch is a stack of fixes for PyO3 0.29. Particular themes include:
> - Fixes addressing build failures with newer interpreters such as GraalPy 3.13 and CPython 3.15
> - Fixes resolving potential memory leaks inside `#[pyclass]` implementation internals
> - Fixes to the new `experimental-inspect` type stub machinery
> For a full list of the fixes in these above themes and more, please consult the CHANGELOG.
> Thank you to the following contributors for the improvements:
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [Fix type_hint_union scoping (#6656)](https://github.com/PyO3/pyo3/commit/f9ae184b5c991b6b1267535c02e32411e6c0cb64) | ihincks |
| 2026-12-03 | [build(deps): bump ws from 8.21.3 to 8.23.1 in /ci/tools/netlify (#6654)](https://github.com/PyO3/pyo3/commit/cf534c2e51a8e7a6023e1fb186a6074e4770d1d5) | dependabot[bot] |
| 2026-12-03 | [build(deps): bump cross-spawn from 7.0.6 to 7.1.2 in /ci/tools/netlif…](https://github.com/PyO3/pyo3/commit/707d452a8bcc4ae5143927841d8d2b23a4c6046f) | dependabot[bot] |
| 2026-12-02 | [build(deps): bump http-proxy-middleware in /ci/tools/netlify (#6648)](https://github.com/PyO3/pyo3/commit/c3fc590c044d6c29847c73aad46877b04b4f30d7) | dependabot[bot] |
| 2026-12-02 | [ci: drop redundant black_box in extract_int_cast_fail (#6650)](https://github.com/PyO3/pyo3/commit/aeff15beb4f8bf5d7c79456ae7f7d90c60851657) | ddxwzc-boop |
| 2026-12-01 | [ fix panics from incorrect handling of PyBytes_Resize in `PyBytesWrit…](https://github.com/PyO3/pyo3/commit/d9a8b2b9bef8d44c5ec4651de46381d38c7ab3c1) | davidhewitt |
| 2026-12-01 | [refactor: use `Option::map_or` to cast to pointers (#6642)](https://github.com/PyO3/pyo3/commit/41908cd6f2e2233e7c74b5ec59d389196a8dd77e) | davidhewitt |
| 2026-11-30 | [build(deps): bump glob from 13.0.6 to 13.0.7 in /ci/tools/netlify (#6…](https://github.com/PyO3/pyo3/commit/5db49623a31becd5ee7ca8405237ca47cc614c39) | dependabot[bot] |
| 2026-11-30 | [require all `pyo3-ffi` types to be `repr(C)` (#6644)](https://github.com/PyO3/pyo3/commit/3cb4427982498039b7ee20105af3b4b91d64397b) | davidhewitt |
| 2026-11-30 | [docs: No std example (#6441)](https://github.com/PyO3/pyo3/commit/a171d083702f3b5ec0dde6b89582643f1d998d9f) | Person-93 |

[See all commits ↗](https://github.com/PyO3/pyo3/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PyO3/pyo3.git
```
