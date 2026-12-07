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
| 🐞 **Open issues + PRs** | [3](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 82% · HTML 18% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.12.5](https://github.com/pypa/pipenv/releases/tag/v2026.12.5) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 236.2 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.12.5](https://github.com/pypa/pipenv/releases/tag/v2026.12.5) — Release v2026.12.5
<sub>2026-12-07 · today</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup in subprocess output and error paths to prevent formatting corruption
> - Normalize package names in reverse dependency map during updates
> - Normalize Pipfile package names when detecting modified entries during upgrades
> - Match normalized Pipfile package names in requirements generation
> …

### [v2026.12.4](https://github.com/pypa/pipenv/releases/tag/v2026.12.4) — Release v2026.12.4
<sub>2026-12-03 · 4d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup characters in `PipenvCmdError` output to prevent formatting errors when error messages contain markup-like syntax
> - Preserve explicit Git revisions (e.g., `@ git+https://...@<revision>`) in requirements exports instead of stripping them
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.3...v2026.12.4

### [v2026.12.3](https://github.com/pypa/pipenv/releases/tag/v2026.12.3) — Release v2026.12.3
<sub>2026-12-03 · 4d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Resolve current working directory before comparing drives when determining relative paths, fixing path resolution issues on Windows
> - Handle invalid TOML metadata types gracefully during package name discovery to prevent errors with non-standard packages
> - Avoid duplicating VCS prefixes when exporting entries from Pipfile, preventing malformed dependency strings
> - Parse whitespace consistently in Pipenv category lists to ensure reliable dependency grouping
> …

### [v2026.12.2](https://github.com/pypa/pipenv/releases/tag/v2026.12.2) — Release v2026.12.2
<sub>2026-12-01 · 6d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Resolved crash when encountering malformed entries in `[scripts]` section of Pipfile; errors are now reported gracefully
> - Fixed shorthand Pipfile marker keys being silently dropped during dependency resolution
> - Corrected grouping of `or`-markers before joining shorthand marker keys to ensure accurate dependency evaluation
> - Fixed extra markers being incorrectly translated when processing dependencies
> …

### [v2026.12.1](https://github.com/pypa/pipenv/releases/tag/v2026.12.1) — Release v2026.12.1
<sub>2026-11-25 · 11d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Preserve shorthand markers (e.g., `; sys_platform == 'win32'`) in requirements when using `--no-lock`
> - Normalize package names written to `pylock.toml` to ensure consistent formatting
> - Display pip's stderr output when a package uninstall fails during `pipenv clean`, improving error visibility
> ---
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [Merge pull request #6849 from pcbeingused33/fix/run-invalid-script-ex…](https://github.com/pypa/pipenv/commit/ee0ee8ab4739abf758e17a31e1f62e6f31b5c6f3) | matteius |
| 2026-12-07 | [fix: exit non-zero when pipenv run can't run a [scripts] entry](https://github.com/pypa/pipenv/commit/19792918d5f5b9dc7e7095c1fd92881b3110c430) | pcbeingused33 |
| 2026-12-07 | [Release v2026.12.5](https://github.com/pypa/pipenv/commit/3f12a85cd07fe7b43f8fa8e60503c4826b6be7cf) | matteius |
| 2026-12-07 | [Bumped version to 2026.12.5.](https://github.com/pypa/pipenv/commit/88b89b0f4edede6d16bb108963bc42d6fc8b781b) | matteius |
| 2026-12-07 | [Merge pull request #6848 from pypa/dependabot/pip/pip-74cb7d61cb](https://github.com/pypa/pipenv/commit/06fe3c8342d831bed9dd96b9c4136eedb45c725c) | matteius |
| 2026-12-06 | [chore(deps): bump filelock](https://github.com/pypa/pipenv/commit/7daadd4cb093ce8c591be835aaf5d7a42fba5218) | dependabot[bot] |
| 2026-12-06 | [Merge pull request #6847 from pcbeingused33/fix/rich-markup-escape-er…](https://github.com/pypa/pipenv/commit/05f508dde2c39620e5c755e9512c884cdfd2f8ea) | matteius |
| 2026-12-06 | [Merge pull request #6831 from Lushiyao5/fix/clean-mirror-option-20261203](https://github.com/pypa/pipenv/commit/994732c3fd26bcfe325fe5373b12cb190d0f2674) | matteius |
| 2026-12-06 | [fix: escape Rich markup in subprocess output and paths on error paths](https://github.com/pypa/pipenv/commit/cb5868d03be92d5a507cd6a082d4fd2c6d8344ba) | pcbeingused33 |
| 2026-12-06 | [Merge pull request #6844 from Lushiyao5/fix/pylock-include-dependency…](https://github.com/pypa/pipenv/commit/91a0a0b3e9ec78ea772aee3f276bd736977b7b22) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
