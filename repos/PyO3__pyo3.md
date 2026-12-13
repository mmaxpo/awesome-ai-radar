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
| 🐞 **Open issues + PRs** | [408](https://github.com/PyO3/pyo3/issues) |
| 💻 **Languages** | Rust 96% · Python 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `rust` `python` `binding` `ffi` `python-c-api` |
| 🕒 **Last activity** | 2026-12-12 (yesterday) |
| 📅 **Created** | 2017-05-13 |
| 📦 **Latest release** | [v0.30.1](https://github.com/PyO3/pyo3/releases/tag/v0.30.1) — 2026-10-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.7 MB |
| 🌐 **Website** | https://pyo3.rs |

## 📦 Recent releases

### [v0.30.1](https://github.com/PyO3/pyo3/releases/tag/v0.30.1) — PyO3 0.30.1
<sub>2026-10-14 · 1mo ago</sub>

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
| 2026-12-12 | [build(deps): bump the github-actions group across 2 directories with …](https://github.com/PyO3/pyo3/commit/0c932d0a1530b84331f911699423c6a17ef31b30) | dependabot[bot] |
| 2026-12-11 | [build(deps-dev): bump the uv-tools group with 3 updates (#6674)](https://github.com/PyO3/pyo3/commit/89b82b1e1a70dbac64e1b94edfee984c309ef79d) | dependabot[bot] |
| 2026-12-11 | [build(deps): bump netlify-cli (#6673)](https://github.com/PyO3/pyo3/commit/36ede7a56465d2bab2f2bec5dec458dcac209fe8) | dependabot[bot] |
| 2026-12-11 | [ci: Test python `3.16-dev` (#6668)](https://github.com/PyO3/pyo3/commit/7aa17401508740099be0c5108644a3dc6c3d2955) | bschoenmaeckers |
| 2026-12-11 | [ci: commit lockfiles for `pyo3-benches` and `pyo3-ffi-check` (#6669)](https://github.com/PyO3/pyo3/commit/da00fd5664a26d423cec95459bcd23d29b46e3a0) | davidhewitt |
| 2026-12-11 | [ci: Use 3.15 as default on ci runs (#6667)](https://github.com/PyO3/pyo3/commit/131aeb3c566f243b50f98c36a29ed2e56356ca74) | bschoenmaeckers |
| 2026-12-11 | [Add workclock package to README (#6665)](https://github.com/PyO3/pyo3/commit/25a5ba9bd15c2eb8f6d2ed5d7831680613d6bb44) | Karthik-beta |
| 2026-12-09 | [Implemented FromPyObject for std Ipv4Addr and Ipv6Addr (#6666)](https://github.com/PyO3/pyo3/commit/d80549bda2d2844a84a69cc83d915438ffb90276) | Scevenate |
| 2026-12-08 | [Add `type_hint_literal` macro (#6398)](https://github.com/PyO3/pyo3/commit/b5fff20a9d02e2eeb7e2b569c00614d27f78aa05) | bschoenmaeckers |
| 2026-12-08 | [internal: hide `FromPyObject::as_local_tz` in the docs (#6664)](https://github.com/PyO3/pyo3/commit/081a51d49f67b0c5f47b76243f500795be949f32) | bschoenmaeckers |

[See all commits ↗](https://github.com/PyO3/pyo3/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PyO3/pyo3.git
```
