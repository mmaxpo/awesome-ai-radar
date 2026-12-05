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
| 🐞 **Open issues + PRs** | [9](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 82% · HTML 18% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.12.4](https://github.com/pypa/pipenv/releases/tag/v2026.12.4) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 236.3 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.12.4](https://github.com/pypa/pipenv/releases/tag/v2026.12.4) — Release v2026.12.4
<sub>2026-12-03 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup characters in `PipenvCmdError` output to prevent formatting errors when error messages contain markup-like syntax
> - Preserve explicit Git revisions (e.g., `@ git+https://...@<revision>`) in requirements exports instead of stripping them
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.3...v2026.12.4

### [v2026.12.3](https://github.com/pypa/pipenv/releases/tag/v2026.12.3) — Release v2026.12.3
<sub>2026-12-03 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Resolve current working directory before comparing drives when determining relative paths, fixing path resolution issues on Windows
> - Handle invalid TOML metadata types gracefully during package name discovery to prevent errors with non-standard packages
> - Avoid duplicating VCS prefixes when exporting entries from Pipfile, preventing malformed dependency strings
> - Parse whitespace consistently in Pipenv category lists to ensure reliable dependency grouping
> …

### [v2026.12.2](https://github.com/pypa/pipenv/releases/tag/v2026.12.2) — Release v2026.12.2
<sub>2026-12-01 · 4d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Resolved crash when encountering malformed entries in `[scripts]` section of Pipfile; errors are now reported gracefully
> - Fixed shorthand Pipfile marker keys being silently dropped during dependency resolution
> - Corrected grouping of `or`-markers before joining shorthand marker keys to ensure accurate dependency evaluation
> - Fixed extra markers being incorrectly translated when processing dependencies
> …

### [v2026.12.1](https://github.com/pypa/pipenv/releases/tag/v2026.12.1) — Release v2026.12.1
<sub>2026-11-25 · 9d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Preserve shorthand markers (e.g., `; sys_platform == 'win32'`) in requirements when using `--no-lock`
> - Normalize package names written to `pylock.toml` to ensure consistent formatting
> - Display pip's stderr output when a package uninstall fails during `pipenv clean`, improving error visibility
> ---
> …

### [v2026.12.0](https://github.com/pypa/pipenv/releases/tag/v2026.12.0) — Release v2026.12.0
<sub>2026-11-25 · 10d ago</sub>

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
| 2026-12-04 | [Merge pull request #6835 from pcbeingused33/fix/requirements-normaliz…](https://github.com/pypa/pipenv/commit/98a18869c5172ff400fc58625b06f55449e976bf) | matteius |
| 2026-12-04 | [Merge pull request #6830 from Lushiyao5/fix/open-compiled-module-suff…](https://github.com/pypa/pipenv/commit/7585e84f2451dcd61c49605f443643f73105298b) | matteius |
| 2026-12-04 | [fix(requirements): match normalized Pipfile package names](https://github.com/pypa/pipenv/commit/b8059238e905c67d306979471c24e3e8d8951e59) | pcbeingused33 |
| 2026-12-03 | [Merge pull request #6832 from Lushiyao5/fix/scripts-literal-markup-20…](https://github.com/pypa/pipenv/commit/b9406c43e767c246e37682b00f4dc9ee5ba3e1a7) | matteius |
| 2026-12-03 | [Merge pull request #6834 from Lushiyao5/fix/pylock-full-python-preced…](https://github.com/pypa/pipenv/commit/5a4f683681921c92c68dfc8a78d187e99bcd6c6c) | matteius |
| 2026-12-03 | [Merge pull request #6833 from Lushiyao5/fix/pylock-skeleton-distribut…](https://github.com/pypa/pipenv/commit/e49ad548f47d22a1341a92c319b071caa3a5650b) | matteius |
| 2026-12-03 | [Preserve the exact Python version when generating pylock.toml](https://github.com/pypa/pipenv/commit/962a029e6d6dc192eb2b4fda141558f216e0376d) | Lushiyao5 |
| 2026-12-03 | [Normalize package names in pylock skeletons](https://github.com/pypa/pipenv/commit/123cf24935eeae1528821f915bff9d93edc071ca) | Lushiyao5 |
| 2026-12-03 | [Preserve bracketed text in pipenv scripts](https://github.com/pypa/pipenv/commit/90cd056b42b745c42e09f931399e03fb3ea82846) | Lushiyao5 |
| 2026-12-03 | [Preserve module filenames in pipenv open](https://github.com/pypa/pipenv/commit/81702500740f0d7aeb58bc0f4b11114c2ab9f89e) | Lushiyao5 |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
