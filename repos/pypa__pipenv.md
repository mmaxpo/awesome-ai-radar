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
| 💻 **Languages** | Python 82% · HTML 18% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.12.6](https://github.com/pypa/pipenv/releases/tag/v2026.12.6) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 237.1 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.12.6](https://github.com/pypa/pipenv/releases/tag/v2026.12.6) — Release v2026.12.6
<sub>2026-12-08 · 5d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Exit with a non-zero status code when `pipenv run` fails to execute a `[scripts]` entry, ensuring scripts and CI pipelines correctly detect execution failures
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.5...v2026.12.6

### [v2026.12.5](https://github.com/pypa/pipenv/releases/tag/v2026.12.5) — Release v2026.12.5
<sub>2026-12-07 · 6d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup in subprocess output and error paths to prevent formatting corruption
> - Normalize package names in reverse dependency map during updates
> - Normalize Pipfile package names when detecting modified entries during upgrades
> - Match normalized Pipfile package names in requirements generation
> …

### [v2026.12.4](https://github.com/pypa/pipenv/releases/tag/v2026.12.4) — Release v2026.12.4
<sub>2026-12-03 · 10d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup characters in `PipenvCmdError` output to prevent formatting errors when error messages contain markup-like syntax
> - Preserve explicit Git revisions (e.g., `@ git+https://...@<revision>`) in requirements exports instead of stripping them
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.3...v2026.12.4

### [v2026.12.3](https://github.com/pypa/pipenv/releases/tag/v2026.12.3) — Release v2026.12.3
<sub>2026-12-03 · 10d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Resolve current working directory before comparing drives when determining relative paths, fixing path resolution issues on Windows
> - Handle invalid TOML metadata types gracefully during package name discovery to prevent errors with non-standard packages
> - Avoid duplicating VCS prefixes when exporting entries from Pipfile, preventing malformed dependency strings
> - Parse whitespace consistently in Pipenv category lists to ensure reliable dependency grouping
> …

### [v2026.12.2](https://github.com/pypa/pipenv/releases/tag/v2026.12.2) — Release v2026.12.2
<sub>2026-12-01 · 12d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Resolved crash when encountering malformed entries in `[scripts]` section of Pipfile; errors are now reported gracefully
> - Fixed shorthand Pipfile marker keys being silently dropped during dependency resolution
> - Corrected grouping of `or`-markers before joining shorthand marker keys to ensure accurate dependency evaluation
> - Fixed extra markers being incorrectly translated when processing dependencies
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [Merge branch 'main' of github.com:pypa/pipenv](https://github.com/pypa/pipenv/commit/4a1f110e051fdebd038756bb549e456ce599c726) | matteius |
| 2026-12-13 | [Merge pull request #6876 from luxiaoyu070/dot-pipenv-extra-current](https://github.com/pypa/pipenv/commit/15ea674ca593611779b404ed88a734640ffb7da3) | matteius |
| 2026-12-13 | [Docs: replace obsolete pip flags in --extra-pip-args examples](https://github.com/pypa/pipenv/commit/5a7ec2b0440ad7e883ceb18398dbafe8280fea73) | luxiaoyu070 |
| 2026-12-13 | [Preserve editable local paths and environment markers](https://github.com/pypa/pipenv/commit/c7ab017b4af02dc51200b4d2bcf34b1803dc7aa4) | matteius |
| 2026-12-13 | [Merge pull request #6875 from pypa/pure-python-resolver-correctness](https://github.com/pypa/pipenv/commit/0cd0398f24914146a3c43f5ee31dfe3b01aaf09d) | matteius |
| 2026-12-13 | [Merge pull request #6874 from jaeminbird/fix/scripts-windows-backslashes](https://github.com/pypa/pipenv/commit/5486f9d0021cea5a2ec699893659e002d1da43a6) | matteius |
| 2026-12-13 | [Merge pull request #6871 from jaeminbird/fix/editable-path-space-requ…](https://github.com/pypa/pipenv/commit/d60c9fab154b329130943d1c0b3ee9d1a706618e) | matteius |
| 2026-12-13 | [Fix conditional for setting OS name in test](https://github.com/pypa/pipenv/commit/e5564756fb621ef4fd8a38256c4e208a891ee64f) | matteius |
| 2026-12-13 | [Fix pure-Python resolution for local indexes and category constraints](https://github.com/pypa/pipenv/commit/6aef21a00510b69b0abbb5775995f4f2e534c55d) | matteius |
| 2026-12-13 | [Merge pull request #6873 from jaeminbird/fix/activate-powershell-non-…](https://github.com/pypa/pipenv/commit/1567da15ae96918387adf8c97d64062732a209df) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
