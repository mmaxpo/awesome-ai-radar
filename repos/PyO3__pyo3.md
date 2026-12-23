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
| 🐞 **Open issues + PRs** | [413](https://github.com/PyO3/pyo3/issues) |
| 💻 **Languages** | Rust 96% · Python 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `rust` `python` `binding` `ffi` `python-c-api` |
| 🕒 **Last activity** | 2026-12-21 (yesterday) |
| 📅 **Created** | 2017-05-13 |
| 📦 **Latest release** | [v0.30.1](https://github.com/PyO3/pyo3/releases/tag/v0.30.1) — 2026-10-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.8 MB |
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
| 2026-12-21 | [PYPY: pypy3.12 v8.1.2 uses CPython's macros for PyDate*_FromTimestamp…](https://github.com/PyO3/pyo3/commit/e32623c88aca68013e641ea47f052f3b8a9463fe) | mattip |
| 2026-12-21 | [Introspection: `PyStaticExpr::PyClass`/`PyClassNameStaticExpr` to `Py…](https://github.com/PyO3/pyo3/commit/f529e5691d902899e21a7754638934575d6366fa) | Tpt |
| 2026-12-21 | [Update MSRV lockfile (#6704)](https://github.com/PyO3/pyo3/commit/1bbda85c001748ea8b30c136075488bb09ce6c1c) | github-actions[bot] |
| 2026-12-21 | [build(deps): bump the github-actions group across 2 directories with …](https://github.com/PyO3/pyo3/commit/31ccec07644cbbcfa96342170ac19fd712462003) | dependabot[bot] |
| 2026-12-18 | [ci: add abi3t benches, add cast / datetime / refcount benchmarks (#6694)](https://github.com/PyO3/pyo3/commit/36518aada10072d58f85b8161f1a0499349f20b6) | davidhewitt |
| 2026-12-17 | [internal: refactor get_slot and add safety comments (#6647)](https://github.com/PyO3/pyo3/commit/c7db3b5e2b5d2dd0cc33b8ef087ab14dbcf23398) | Person-93 |
| 2026-12-17 | [docs: remove dead, unused link references from Architecture.md (#6696)](https://github.com/PyO3/pyo3/commit/1bf60f7801d456d5884b8d3c989f6a3f274420be) | alicodezx |
| 2026-12-17 | [ci: enable ffi-check for graalpy (#6643)](https://github.com/PyO3/pyo3/commit/78542305c83850ffa6d3b9e78c0b4a8f7692873b) | davidhewitt |
| 2026-12-17 | [ci: bump benchmarks to run on 3.15t (#6695)](https://github.com/PyO3/pyo3/commit/d345bea995a1f57d1417d3a6a07a6263fc2afad5) | davidhewitt |
| 2026-12-17 | [Implement `AsRef<[u8]>`, `AsMut<[u8]>`, `Index` and `IndexMut` for Py…](https://github.com/PyO3/pyo3/commit/2d0a0f554ce5ba33ad6a62aaabe2440b6a2e7473) | bschoenmaeckers |

[See all commits ↗](https://github.com/PyO3/pyo3/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PyO3/pyo3.git
```
