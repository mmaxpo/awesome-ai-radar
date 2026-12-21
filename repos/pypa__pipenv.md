# pypa/pipenv

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/pypa/pipenv)

>  Python Development Workflow for Humans.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🐍 Python & backend tooling |
| **Project** | — |
| **Why it's worth a look** | Python dependency and virtualenv manager |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 25.0k |
| 🍴 **Forks** | 1.9k |
| 🐞 **Open issues + PRs** | [11](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 82% · HTML 17% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.14.3](https://github.com/pypa/pipenv/releases/tag/v2026.14.3) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 237.5 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.14.3](https://github.com/pypa/pipenv/releases/tag/v2026.14.3) — Release v2026.14.3
<sub>2026-12-21 · today</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup in PEP 508 parse failure output to prevent formatting errors during `check` and `scan` commands
> - Print PEP 508 parse failure messages without markup or emoji processing for cleaner error output
> - Reject pylock files that are missing a `packages` array during `clean` operations
> - Read the correct lock file before inspecting installed packages during `clean` and `sync --clean`
> …

### [v2026.14.2](https://github.com/pypa/pipenv/releases/tag/v2026.14.2) — Release v2026.14.2
<sub>2026-12-18 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Support for `pylock.toml` as the only lock file format via new `lock_format` option
> - `pylock.toml` is now read during `check`, `scan`, and `audit` commands when it is the only lock file present
> - Build `pylock.toml` from the pure-python resolver's files
> **Fixed**
> …

### [v2026.14.1](https://github.com/pypa/pipenv/releases/tag/v2026.14.1) — Release v2026.14.1
<sub>2026-12-16 · 5d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Fixed validation of `pylock.toml` files against PEP 751 specification
> - Fixed pure-python marker narrowing in the resolver when packages have mixed parent markers
> - Fixed Simple API metadata parsing to be more robust and keyed by SHA256 digest
> - Fixed missing type annotations for pylock packages to satisfy mypy
> …

### [v2026.14.0](https://github.com/pypa/pipenv/releases/tag/v2026.14.0) — Release v2026.14.0
<sub>2026-12-16 · 5d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Keep skipped direct references in the lock file, preserving resolution context for direct URL dependencies
> - Resolve direct references during dependency resolution and fix marker parity for more accurate environment targeting
> - Support OR branches in marker parsing, enabling correct handling of complex environment markers
> - Add `AGENTS.md` documentation to guide coding agents working in the repository
> …

### [v2026.13.1](https://github.com/pypa/pipenv/releases/tag/v2026.13.1) — Release v2026.13.1
<sub>2026-12-14 · 6d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Preserve disjoint platform pins when combining requirement categories, preventing platform-specific dependency constraints from being incorrectly merged or dropped
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.13.0...v2026.13.1

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [Merge pull request #6937 from pcbeingused33/fix/pylock-rich-markup](https://github.com/pypa/pipenv/commit/cd85b93a9117a1b0fc995f2ba25d2ebb2feb04ab) | matteius |
| 2026-12-21 | [Merge pull request #6927 from ayyan-bhatti/fix/6924-hash-local-archives](https://github.com/pypa/pipenv/commit/082a46451a2267d12f6d1ef39d5bb1163640c8d8) | matteius |
| 2026-12-21 | [Merge pull request #6929 from qwe75983/fix/requirements-project-names](https://github.com/pypa/pipenv/commit/661d52e8ded323937ba934c34aab18df14feb580) | matteius |
| 2026-12-21 | [test: stabilize pylock output checks on narrow terminals](https://github.com/pypa/pipenv/commit/4926cd837d0df4a26edf8b18387f3cfed46b918d) | matteius |
| 2026-12-21 | [fix: retain archive build arguments after group filtering](https://github.com/pypa/pipenv/commit/3577afcc9dda3ccace5ecfbc47d60c33e8af8c51) | matteius |
| 2026-12-21 | [fix: keep disjoint Python pins across requirements categories](https://github.com/pypa/pipenv/commit/8d7201ebcdd4ac20ad39e46be734521962af2dd2) | matteius |
| 2026-12-21 | [Merge main into fix/requirements-project-names](https://github.com/pypa/pipenv/commit/1428b6fbc7811ed0514f458422f14b2fd887b705) | matteius |
| 2026-12-21 | [Merge pull request #6933 from jimmyallinai/fix/clean-protect-group-ma…](https://github.com/pypa/pipenv/commit/b0291f9c7a33638ec5099c4863e7c0bcb779fbf9) | matteius |
| 2026-12-21 | [Merge pull request #6935 from Eruditi/fix/keep-dash-e-editable-path-r…](https://github.com/pypa/pipenv/commit/2cca3b1649783c6cf475d1edf61d7edb39351b78) | matteius |
| 2026-12-21 | [Merge pull request #6936 from collapsingsea/fix/requirements-editable…](https://github.com/pypa/pipenv/commit/4af2d92ac9dfca7cc6977814fe75b04c81e74aea) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
