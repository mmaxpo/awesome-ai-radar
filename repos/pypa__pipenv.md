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
| 🐞 **Open issues + PRs** | [4](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 82% · HTML 18% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.12.3](https://github.com/pypa/pipenv/releases/tag/v2026.12.3) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 236.1 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.12.3](https://github.com/pypa/pipenv/releases/tag/v2026.12.3) — Release v2026.12.3
<sub>2026-12-03 · today</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Resolve current working directory before comparing drives when determining relative paths, fixing path resolution issues on Windows
> - Handle invalid TOML metadata types gracefully during package name discovery to prevent errors with non-standard packages
> - Avoid duplicating VCS prefixes when exporting entries from Pipfile, preventing malformed dependency strings
> - Parse whitespace consistently in Pipenv category lists to ensure reliable dependency grouping
> …

### [v2026.12.2](https://github.com/pypa/pipenv/releases/tag/v2026.12.2) — Release v2026.12.2
<sub>2026-12-01 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Resolved crash when encountering malformed entries in `[scripts]` section of Pipfile; errors are now reported gracefully
> - Fixed shorthand Pipfile marker keys being silently dropped during dependency resolution
> - Corrected grouping of `or`-markers before joining shorthand marker keys to ensure accurate dependency evaluation
> - Fixed extra markers being incorrectly translated when processing dependencies
> …

### [v2026.12.1](https://github.com/pypa/pipenv/releases/tag/v2026.12.1) — Release v2026.12.1
<sub>2026-11-25 · 7d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Preserve shorthand markers (e.g., `; sys_platform == 'win32'`) in requirements when using `--no-lock`
> - Normalize package names written to `pylock.toml` to ensure consistent formatting
> - Display pip's stderr output when a package uninstall fails during `pipenv clean`, improving error visibility
> ---
> …

### [v2026.12.0](https://github.com/pypa/pipenv/releases/tag/v2026.12.0) — Release v2026.12.0
<sub>2026-11-25 · 8d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Dropped `cache-dir` value from constraint files to prevent invalid constraint file generation
> - Kept extras on file and path dependencies in requirements output
> - Kept `sys_platform` markers on path/file entries when using `--from-pipfile`
> - Preserved literal percent escapes in local file URL conversion; fixed double-decoding of file URLs
> …

### [v2026.11.0](https://github.com/pypa/pipenv/releases/tag/v2026.11.0) — Release v2026.11.0
<sub>2026-11-09 · 24d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Added a new `uv` resolver backend as an alternative to the default pip-based resolver, providing faster dependency resolution
> **Changed**
> - Vendored pip 26.3 with rebased Pipenv patches
> **Fixed**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [Merge pull request #6828 from pcbeingused33/fix/escape-cmd-error-markup](https://github.com/pypa/pipenv/commit/0b9889ff228365109b73afc0d7299637c80e0615) | matteius |
| 2026-12-03 | [Merge pull request #6827 from Lushiyao5/fix-pipenv-export-revision-ne…](https://github.com/pypa/pipenv/commit/aa28938672582f65cb68b456395519674205cd2f) | matteius |
| 2026-12-03 | [Preserve explicit Git revisions in requirements exports](https://github.com/pypa/pipenv/commit/61e8db9ff5f9354bffb73bd95a35a8de5cfcccc7) | Lushiyao5 |
| 2026-12-03 | [fix: escape Rich markup in PipenvCmdError output](https://github.com/pypa/pipenv/commit/c690fe8fdad02e46e1cc91b0c7097ce4917b83b1) | pcbeingused33 |
| 2026-12-03 | [Release v2026.12.3](https://github.com/pypa/pipenv/commit/f5039d443cb516329fae2dfe59b55f70329db7cf) | matteius |
| 2026-12-03 | [Bumped version to 2026.12.3.](https://github.com/pypa/pipenv/commit/d1904c4d64b2305cb1488a537c4efe6a93438036) | matteius |
| 2026-12-02 | [Merge pull request #6824 from Lushiyao5/fix-pipenv-toml-package-name](https://github.com/pypa/pipenv/commit/5bc5f0dba108017545cfdda193486da028a4ad1c) | matteius |
| 2026-12-02 | [Merge pull request #6825 from Lushiyao5/fix-pipenv-vcs-export-prefix](https://github.com/pypa/pipenv/commit/22e7bd7797210473564465ec9fcb58ea55411bb4) | matteius |
| 2026-12-02 | [Merge pull request #6826 from Lushiyao5/fix-pipenv-category-whitespace](https://github.com/pypa/pipenv/commit/38a981487547230261b708ae229bd2d1ad3aabd1) | matteius |
| 2026-12-02 | [Merge pull request #6823 from pcbeingused33/fix/c8197-markers-or-grou…](https://github.com/pypa/pipenv/commit/b8fa28ae9d108aacb80c74a8451369380f4ef5bf) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
