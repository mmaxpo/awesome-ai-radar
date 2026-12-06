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
| 🐞 **Open issues + PRs** | [5](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 82% · HTML 18% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.12.4](https://github.com/pypa/pipenv/releases/tag/v2026.12.4) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 236.1 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.12.4](https://github.com/pypa/pipenv/releases/tag/v2026.12.4) — Release v2026.12.4
<sub>2026-12-03 · 3d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup characters in `PipenvCmdError` output to prevent formatting errors when error messages contain markup-like syntax
> - Preserve explicit Git revisions (e.g., `@ git+https://...@<revision>`) in requirements exports instead of stripping them
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.3...v2026.12.4

### [v2026.12.3](https://github.com/pypa/pipenv/releases/tag/v2026.12.3) — Release v2026.12.3
<sub>2026-12-03 · 3d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Resolve current working directory before comparing drives when determining relative paths, fixing path resolution issues on Windows
> - Handle invalid TOML metadata types gracefully during package name discovery to prevent errors with non-standard packages
> - Avoid duplicating VCS prefixes when exporting entries from Pipfile, preventing malformed dependency strings
> - Parse whitespace consistently in Pipenv category lists to ensure reliable dependency grouping
> …

### [v2026.12.2](https://github.com/pypa/pipenv/releases/tag/v2026.12.2) — Release v2026.12.2
<sub>2026-12-01 · 5d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Resolved crash when encountering malformed entries in `[scripts]` section of Pipfile; errors are now reported gracefully
> - Fixed shorthand Pipfile marker keys being silently dropped during dependency resolution
> - Corrected grouping of `or`-markers before joining shorthand marker keys to ensure accurate dependency evaluation
> - Fixed extra markers being incorrectly translated when processing dependencies
> …

### [v2026.12.1](https://github.com/pypa/pipenv/releases/tag/v2026.12.1) — Release v2026.12.1
<sub>2026-11-25 · 10d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Preserve shorthand markers (e.g., `; sys_platform == 'win32'`) in requirements when using `--no-lock`
> - Normalize package names written to `pylock.toml` to ensure consistent formatting
> - Display pip's stderr output when a package uninstall fails during `pipenv clean`, improving error visibility
> ---
> …

### [v2026.12.0](https://github.com/pypa/pipenv/releases/tag/v2026.12.0) — Release v2026.12.0
<sub>2026-11-25 · 11d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Dropped `cache-dir` value from constraint files to prevent invalid constraint file generation
> - Kept extras on file and path dependencies in requirements output
> - Kept `sys_platform` markers on path/file entries when using `--from-pipfile`
> - Preserved literal percent escapes in local file URL conversion; fixed double-decoding of file URLs
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Merge pull request #6843 from JayPokale/fix-typos-20261206](https://github.com/pypa/pipenv/commit/e9c75d93490f81e0f50e8972c887cb9c52b7a7a5) | matteius |
| 2026-12-06 | [Merge pull request #6836 from farisbasha/fix-vcs-ref-before-fragment](https://github.com/pypa/pipenv/commit/c5f3a9ca80ad317c2b9a5328fd7cb40de9e57602) | matteius |
| 2026-12-06 | [Merge pull request #6829 from jaeminbird/fix/activate-script-windows-…](https://github.com/pypa/pipenv/commit/32d176c504ad81844049df594e8bd75db9f29c88) | matteius |
| 2026-12-06 | [Fix typos in comments](https://github.com/pypa/pipenv/commit/b7f89079ac506a7fcf77ba38ff5e22a13c51c260) | JayPokale |
| 2026-12-06 | [fix(shells): emit a usable activation line on Windows](https://github.com/pypa/pipenv/commit/a34d5632dab9521e9002ca9f36425334530a7480) | jaeminbird |
| 2026-12-06 | [Merge pull request #6837 from Lushiyao5/fix/outdated-url-filenames-20…](https://github.com/pypa/pipenv/commit/48cdcd14739eac9a813a8aa6716dfe48a690850a) | matteius |
| 2026-12-06 | [Merge pull request #6838 from Lushiyao5/fix/pylock-archive-subdir-202…](https://github.com/pypa/pipenv/commit/b8365977929003d09422c7608d282026c6a8329e) | matteius |
| 2026-12-06 | [Merge pull request #6841 from pypa/system_which](https://github.com/pypa/pipenv/commit/c9215f089d2de4511ae93631120ef21b4bf34ea7) | matteius |
| 2026-12-06 | [Merge pull request #6842 from pcbeingused33/fix/update-reverse-deps-n…](https://github.com/pypa/pipenv/commit/6d8b29d22ef3d450ea6ad4b094652c8ddf9b88c1) | matteius |
| 2026-12-06 | [fix(update): normalize package names in reverse dependency map](https://github.com/pypa/pipenv/commit/2da145a990df21c4f10659c01024a2f821b3b523) | pcbeingused33 |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
