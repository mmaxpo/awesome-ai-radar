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
| ⭐ **Stars** | 16.4k |
| 🍴 **Forks** | 1.1k |
| 🐞 **Open issues + PRs** | [405](https://github.com/PyO3/pyo3/issues) |
| 💻 **Languages** | Rust 96% · Python 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `rust` `python` `binding` `ffi` `python-c-api` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2017-05-13 |
| 📦 **Latest release** | [v0.30.1](https://github.com/PyO3/pyo3/releases/tag/v0.30.1) — 2026-10-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 61.9 MB |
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
<sub>2026-08-05 · 3mo ago</sub>

> This patch fixes a regression in PyO3 0.29.1 which broke PyPy 3.11 compatibility (`#[pyclass]` types would crash PyPy on instance deletion).
> A few further fixes have also landed with similar themes to PyO3 0.29.1: fixes to minor reference counting bugs, rough edges which would cause crashes, issues which would cause failed builds, and fixes to `experimental-inspect` type stub generation.
> For a full list of the exact fixes please consult the CHANGELOG.
> Thank you to the following contributors for the improvements:
> @davidhewitt
> @dependabot[bot]
> …

### [v0.29.1](https://github.com/PyO3/pyo3/releases/tag/v0.29.1) — PyO3 0.29.1
<sub>2026-08-02 · 3mo ago</sub>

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
| 2026-11-30 | [Fix GC tracking and capacity of pyclass freelists (#6442)](https://github.com/PyO3/pyo3/commit/6e0d714cbb8aaeb38bae39d0446b1d485c05b5df) | Zaczero |
| 2026-11-30 | [avoid dangling pointer in `PyErr::new_type` (#6638)](https://github.com/PyO3/pyo3/commit/07d51eb4fba86fad257e19725a83536dc878f1c1) | davidhewitt |
| 2026-11-30 | [build(deps): bump the cargo-dependencies group across 1 directory wit…](https://github.com/PyO3/pyo3/commit/4186f422bcfdd17b8cfd6330fd1b9a464e372339) | dependabot[bot] |
| 2026-11-29 | [build(deps): bump the github-actions group across 2 directories with …](https://github.com/PyO3/pyo3/commit/a684bd059f7bbbba78cf50277468b5286ce35d22) | dependabot[bot] |
| 2026-11-29 | [refactor: clean up `eq` generated code (#6630)](https://github.com/PyO3/pyo3/commit/4cde8530840e2a1301fc331c03a6b99a87f4ab73) | davidhewitt |
| 2026-11-29 | [remove functionality deprecated in PyO3 0.29 (#6633)](https://github.com/PyO3/pyo3/commit/76c7e2a6548a6a475211fa34068b18e91a038aad) | davidhewitt |
| 2026-11-29 | [feat(introspection): support WebAssembly modules (#6570)](https://github.com/PyO3/pyo3/commit/9952bcf8c888b59bec76a05731c4594e0fe6a29c) | Tpt |
| 2026-11-29 | [mark `BuildFlag` as `#[non_exhaustive]` (#6634)](https://github.com/PyO3/pyo3/commit/0cc263f671580a82e9833d2b535ab6cc43b3a764) | davidhewitt |
| 2026-11-28 | [ci: use `thread::scope` in tests (#6626)](https://github.com/PyO3/pyo3/commit/b1302c6958895014519c78f8ffb05bbbc4b68929) | davidhewitt |
| 2026-11-28 | [docs: clarify #[pyclass(eq_int)] behavior on simple enums (#6628)](https://github.com/PyO3/pyo3/commit/31a931d8d56754e9043cc66720a320cc873f9fee) | M-Colley |

[See all commits ↗](https://github.com/PyO3/pyo3/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PyO3/pyo3.git
```
