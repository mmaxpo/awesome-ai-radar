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
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.12.2](https://github.com/pypa/pipenv/releases/tag/v2026.12.2) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 235.9 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.12.2](https://github.com/pypa/pipenv/releases/tag/v2026.12.2) — Release v2026.12.2
<sub>2026-12-01 · today</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Resolved crash when encountering malformed entries in `[scripts]` section of Pipfile; errors are now reported gracefully
> - Fixed shorthand Pipfile marker keys being silently dropped during dependency resolution
> - Corrected grouping of `or`-markers before joining shorthand marker keys to ensure accurate dependency evaluation
> - Fixed extra markers being incorrectly translated when processing dependencies
> …

### [v2026.12.1](https://github.com/pypa/pipenv/releases/tag/v2026.12.1) — Release v2026.12.1
<sub>2026-11-25 · 6d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Preserve shorthand markers (e.g., `; sys_platform == 'win32'`) in requirements when using `--no-lock`
> - Normalize package names written to `pylock.toml` to ensure consistent formatting
> - Display pip's stderr output when a package uninstall fails during `pipenv clean`, improving error visibility
> ---
> …

### [v2026.12.0](https://github.com/pypa/pipenv/releases/tag/v2026.12.0) — Release v2026.12.0
<sub>2026-11-25 · 6d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Dropped `cache-dir` value from constraint files to prevent invalid constraint file generation
> - Kept extras on file and path dependencies in requirements output
> - Kept `sys_platform` markers on path/file entries when using `--from-pipfile`
> - Preserved literal percent escapes in local file URL conversion; fixed double-decoding of file URLs
> …

### [v2026.11.0](https://github.com/pypa/pipenv/releases/tag/v2026.11.0) — Release v2026.11.0
<sub>2026-11-09 · 22d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Added a new `uv` resolver backend as an alternative to the default pip-based resolver, providing faster dependency resolution
> **Changed**
> - Vendored pip 26.3 with rebased Pipenv patches
> **Fixed**
> …

### [v2026.10.6](https://github.com/pypa/pipenv/releases/tag/v2026.10.6) — Release v2026.10.6
<sub>2026-11-05 · 26d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Exit with a non-zero status code when `safety` cannot be installed or run during `check`/`scan`, ensuring failures are properly signaled to calling processes
> - Read `Pipfile` as UTF-8 in `check`, `scan`, and `--support` commands, preventing errors with non-ASCII characters in Pipfile content
> - Render dependency graph using only characters supported by the terminal's stdout encoding, avoiding display errors in non-UTF-8 environments
> **Removed**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Release v2026.12.2](https://github.com/pypa/pipenv/commit/14482a8d47db7525de4c7ec5886f4d720c52bcfa) | matteius |
| 2026-12-01 | [Bumped version to 2026.12.2.](https://github.com/pypa/pipenv/commit/823ec930bcf21ece6ff8705a29c11af7b98f1ebc) | matteius |
| 2026-12-01 | [Merge pull request #6818 from pcbeingused33/fix/shorthand-marker-grou…](https://github.com/pypa/pipenv/commit/40df60e82a4c0dff003bc28d5548c33066a80e54) | matteius |
| 2026-12-01 | [Merge pull request #6815 from adityajai119/fix-env-var-username-redac…](https://github.com/pypa/pipenv/commit/09c65af0dc5c04fe239502defbde981593ff7ebb) | matteius |
| 2026-12-01 | [Merge pull request #6813 from pcbeingused33/fix/requirements-categori…](https://github.com/pypa/pipenv/commit/c644436e6bb8f751a574d1254cabefa745b3729d) | matteius |
| 2026-12-01 | [Merge pull request #6814 from adityajai119/fix-shorthand-pipfile-markers](https://github.com/pypa/pipenv/commit/be1e67d70069c54dff5f7a7d55621a1bd6488824) | matteius |
| 2026-11-30 | [fix(dependencies): group or-markers before joining shorthand marker keys](https://github.com/pypa/pipenv/commit/ccb7a8e96e9902c580235d33b8e13cdfbf021153) | pcbeingused33 |
| 2026-11-30 | [Preserve env-var username placeholders in redacted URLs](https://github.com/pypa/pipenv/commit/65a033a8203776b0a281fb576ac3e7256133fa8d) | adityajai119 |
| 2026-11-30 | [Fix shorthand Pipfile marker keys being dropped](https://github.com/pypa/pipenv/commit/960cc5638cd1b6abdf17cec91bbd0d3588a168c1) | adityajai119 |
| 2026-11-29 | [Merge pull request #6812 from qianeric-backup/fix/scripts-malformed-e…](https://github.com/pypa/pipenv/commit/81ad2dba3e1966d433aab53215929b7429e1fa30) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
