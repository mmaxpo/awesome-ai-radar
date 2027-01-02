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
| 🐞 **Open issues + PRs** | [403](https://github.com/PyO3/pyo3/issues) |
| 💻 **Languages** | Rust 96% · Python 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `rust` `python` `binding` `ffi` `python-c-api` |
| 🕒 **Last activity** | 2026-12-31 (yesterday) |
| 📅 **Created** | 2017-05-13 |
| 📦 **Latest release** | [v0.30.1](https://github.com/PyO3/pyo3/releases/tag/v0.30.1) — 2026-10-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 63.5 MB |
| 🌐 **Website** | https://pyo3.rs |

## 📦 Recent releases

### [v0.30.1](https://github.com/PyO3/pyo3/releases/tag/v0.30.1) — PyO3 0.30.1
<sub>2026-10-14 · 2mo ago</sub>

> PyO3 0.30.1 is a re-release of PyO3 0.30.0 after investments in CI security unfortunately led to a failed crates.io publish. Rather than delete the failed tag, this new tag comes after the CI issues have (hopefully) been corrected.
> Thanks to @davidhewitt @Tpt and @viicos for the investigation and fixes.

### [v0.30.0](https://github.com/PyO3/pyo3/releases/tag/v0.30.0) — PyO3 0.30.0
<sub>2026-10-13 · 2mo ago</sub>

> This release brings confirmed testing against Python 3.15.0 final. Support for Python 3.8 has been dropped. The minimum supported Rust version has also been increased to 1.85.
> The largest sets of improvements come to PyO3 0.29.0's `experimental-inspect` feature, which has received substantial feedback since 0.29.0 and subsequently has seen many refinements to improve the quality and coverage to the generated stubs. Thank you to everyone who has helped to continue to drive this feature towards completion.
> New safe wrappers for `PyFrozenDict` (3.15+) and `PyContext` have been added.
> PyO3 now contains meson build files, which should make it possible for projects using meson-python to more straightforwardly use Rust and PyO3 for additional components.
> Additionally, a number of small optimizations have landed, including:
> - simplifications to core implementations of `PyAnyMethods`,
> …

### [v0.29.3](https://github.com/PyO3/pyo3/releases/tag/v0.29.3) — PyO3 0.29.3
<sub>2026-09-30 · 3mo ago</sub>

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
<sub>2026-08-02 · 5mo ago</sub>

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
| 2026-12-31 | [docs: update the limited API section of the free-threading guide for …](https://github.com/PyO3/pyo3/commit/3631fed458af2d4e6a733ff16f6ac55864aec48e) | guidodinello |
| 2026-12-31 | [deprecate `#[pyclass(unsendable)]` (#6631)](https://github.com/PyO3/pyo3/commit/2751082f3569886cd84bec28e737bc2c9e5efd57) | davidhewitt |
| 2026-12-31 | [Add z/OS (s390x-ibm-zos) cross-compilation support (#6314)](https://github.com/PyO3/pyo3/commit/c5fd37904bda72aae968715e094985cc799e4be7) | IgorTodorovskiIBM |
| 2026-12-31 | [build(deps): bump @isaacs/nonrecursive-glob-match in /ci/tools/netlif…](https://github.com/PyO3/pyo3/commit/07f89f3abf1da0ef53996cd777043d4858598b86) | dependabot[bot] |
| 2026-12-31 | [build(deps): bump the github-actions group across 2 directories with …](https://github.com/PyO3/pyo3/commit/15bb5f8dceb972b14e4efbda3a6147f3255bb6f6) | dependabot[bot] |
| 2026-12-31 | [convert ffi examples to uv, add cache keys (#6741)](https://github.com/PyO3/pyo3/commit/160c3ee62efa75b13ce95e4e0c96241b22e7d0dc) | davidhewitt |
| 2026-12-30 | [build(deps): bump ws from 8.23.1 to 8.23.4 in /ci/tools/netlify (#6740)](https://github.com/PyO3/pyo3/commit/0a4d10c485b42d26f718d14f7a346c1cbb69d841) | dependabot[bot] |
| 2026-12-30 | [build(deps): bump the github-actions group across 2 directories with …](https://github.com/PyO3/pyo3/commit/a33ccb0c552cb15b9dda3c193dab4298ad121777) | dependabot[bot] |
| 2026-12-30 | [build(deps): bump netlify-cli (#6739)](https://github.com/PyO3/pyo3/commit/24ffe99df84a82a4e1826105bc9fea58f0dbe63d) | dependabot[bot] |
| 2026-12-30 | [docs: describe PyBackedStr and PyBackedBytes in the guide (#6690)](https://github.com/PyO3/pyo3/commit/c86da3fc558024a193d5af36379f6fa9edca7aa7) | VyankateshRohokale |

[See all commits ↗](https://github.com/PyO3/pyo3/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PyO3/pyo3.git
```
