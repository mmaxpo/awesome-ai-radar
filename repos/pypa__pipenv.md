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
| 🐞 **Open issues + PRs** | [6](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 83% · HTML 17% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.15.0](https://github.com/pypa/pipenv/releases/tag/v2026.15.0) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 237.3 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.15.0](https://github.com/pypa/pipenv/releases/tag/v2026.15.0) — Release v2026.15.0
<sub>2026-12-24 · today</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Audit locked dependency groups and persist verified dependency fixes to the lock file
> - Support project-aware audit that targets the active interpreter and rolls back paired lock writes on failure
> **Fixed**
> - Reject malformed pylock fields (non-string values, empty arrays, invalid nested paths) during both validation and direct conversion
> …

### [v2026.14.5](https://github.com/pypa/pipenv/releases/tag/v2026.14.5) — Release v2026.14.5
<sub>2026-12-23 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escaped Rich markup in CLI path and package name output to prevent formatting errors when paths or names contain markup-like characters
> - Escaped Rich markup in `check`, `scan`, and `audit` command output to prevent rendering issues with special characters
> - Preserved packages whose environment marker joins an `extra` condition with `or`, preventing incorrect package exclusion
> - Preserved decisive marker clauses that appear alongside unsupported marker comparisons
> …

### [v2026.14.4](https://github.com/pypa/pipenv/releases/tag/v2026.14.4) — Release v2026.14.4
<sub>2026-12-22 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup in virtualenv paths, exception messages, and error output to prevent rendering artifacts
> - Print install output, script output, pylock paths, and errors without Rich markup parsing
> - Prefer CPython over PyPy when interpreter versions tie during environment resolution
> - Run `EDITOR` directly without a shell, and correctly handle editor values that include arguments
> …

### [v2026.14.3](https://github.com/pypa/pipenv/releases/tag/v2026.14.3) — Release v2026.14.3
<sub>2026-12-21 · 3d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup in PEP 508 parse failure output to prevent formatting errors during `check` and `scan` commands
> - Print PEP 508 parse failure messages without markup or emoji processing for cleaner error output
> - Reject pylock files that are missing a `packages` array during `clean` operations
> - Read the correct lock file before inspecting installed packages during `clean` and `sync --clean`
> …

### [v2026.14.2](https://github.com/pypa/pipenv/releases/tag/v2026.14.2) — Release v2026.14.2
<sub>2026-12-18 · 5d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Support for `pylock.toml` as the only lock file format via new `lock_format` option
> - `pylock.toml` is now read during `check`, `scan`, and `audit` commands when it is the only lock file present
> - Build `pylock.toml` from the pure-python resolver's files
> **Fixed**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [Release v2026.15.0](https://github.com/pypa/pipenv/commit/ac6bd462421c7f7c7446859532f37413336acb85) | matteius |
| 2026-12-24 | [Bumped version to 2026.15.0.](https://github.com/pypa/pipenv/commit/9148b868c69f5e35c3b37cd89f56f7ded84f7cb8) | matteius |
| 2026-12-24 | [Merge pull request #6976 from jimmyallinai/fix/pylock-convert-malform…](https://github.com/pypa/pipenv/commit/a30796df71ca6a8cb5d7d0fc4a822119f25bb751) | matteius |
| 2026-12-24 | [Merge pull request #6975 from pypa/feat/project-aware-audit](https://github.com/pypa/pipenv/commit/66d4139f7b1268fc284f826769811926e28de34b) | matteius |
| 2026-12-24 | [fix: reject malformed pylock before reading extras/groups](https://github.com/pypa/pipenv/commit/3c747973e0d88060cb89b478034d947c31b8e4bb) | jimmyallinai |
| 2026-12-24 | [fix: reject empty audit dry runs and honor explicit pin-only scans](https://github.com/pypa/pipenv/commit/50dd1fd37a9b376eae641630df65d764003e54de) | matteius |
| 2026-12-24 | [fix: reject malformed pylock fields in direct conversion](https://github.com/pypa/pipenv/commit/4bff0c509f8c6c2ca45b88bd511d26c560c40437) | jimmyallinai |
| 2026-12-24 | [fix: audit the target interpreter and roll back paired lock writes](https://github.com/pypa/pipenv/commit/3217fddf3e68ab573e2fdd2611d495253608d48d) | matteius |
| 2026-12-24 | [Merge remote-tracking branch 'origin/main' into feat/project-aware-audit](https://github.com/pypa/pipenv/commit/80a9048f26135b5d860eea6c3754b94dcf704312) | matteius |
| 2026-12-24 | [Merge pull request #6974 from jimmyallinai/fix/pylock-archive-tool-ha…](https://github.com/pypa/pipenv/commit/38cb022c614445ff9f809ca8fdd5dc92fa407a28) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
