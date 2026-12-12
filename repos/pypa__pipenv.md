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
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.12.6](https://github.com/pypa/pipenv/releases/tag/v2026.12.6) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 236.4 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.12.6](https://github.com/pypa/pipenv/releases/tag/v2026.12.6) — Release v2026.12.6
<sub>2026-12-08 · 4d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Exit with a non-zero status code when `pipenv run` fails to execute a `[scripts]` entry, ensuring scripts and CI pipelines correctly detect execution failures
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.5...v2026.12.6

### [v2026.12.5](https://github.com/pypa/pipenv/releases/tag/v2026.12.5) — Release v2026.12.5
<sub>2026-12-07 · 5d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup in subprocess output and error paths to prevent formatting corruption
> - Normalize package names in reverse dependency map during updates
> - Normalize Pipfile package names when detecting modified entries during upgrades
> - Match normalized Pipfile package names in requirements generation
> …

### [v2026.12.4](https://github.com/pypa/pipenv/releases/tag/v2026.12.4) — Release v2026.12.4
<sub>2026-12-03 · 9d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup characters in `PipenvCmdError` output to prevent formatting errors when error messages contain markup-like syntax
> - Preserve explicit Git revisions (e.g., `@ git+https://...@<revision>`) in requirements exports instead of stripping them
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.3...v2026.12.4

### [v2026.12.3](https://github.com/pypa/pipenv/releases/tag/v2026.12.3) — Release v2026.12.3
<sub>2026-12-03 · 9d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Resolve current working directory before comparing drives when determining relative paths, fixing path resolution issues on Windows
> - Handle invalid TOML metadata types gracefully during package name discovery to prevent errors with non-standard packages
> - Avoid duplicating VCS prefixes when exporting entries from Pipfile, preventing malformed dependency strings
> - Parse whitespace consistently in Pipenv category lists to ensure reliable dependency grouping
> …

### [v2026.12.2](https://github.com/pypa/pipenv/releases/tag/v2026.12.2) — Release v2026.12.2
<sub>2026-12-01 · 11d ago</sub>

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
| 2026-12-12 | [Merge pull request #6851 from pcbeingused33/fix/json-parse-error-rich…](https://github.com/pypa/pipenv/commit/69a9791ebfb6f2b1645bb0961880da6340f90564) | matteius |
| 2026-12-09 | [fix: escape Rich markup in JSONParseError.show](https://github.com/pypa/pipenv/commit/59ad3f8d2fd069ae89f42789e445cd04578f0b21) | pcbeingused33 |
| 2026-12-08 | [Merge pull request #6850 from farisbasha/editable-vcs-ref-before-frag…](https://github.com/pypa/pipenv/commit/a97b5b48cdd2b6fdb41621d86330eb371b6622ac) | matteius |
| 2026-12-08 | [Put the ref before the URL fragment for editable VCS lines](https://github.com/pypa/pipenv/commit/ea64b72e5c687318bd4824beb75180d0e7e00206) | farisbasha |
| 2026-12-08 | [Release v2026.12.6](https://github.com/pypa/pipenv/commit/b2b875a7b2ac638fe1db8b1633367d0b3745b227) | matteius |
| 2026-12-08 | [Bumped version to 2026.12.6.](https://github.com/pypa/pipenv/commit/2ffc9e57406688ff41468a14f68ea43c82589249) | matteius |
| 2026-12-07 | [Merge pull request #6849 from pcbeingused33/fix/run-invalid-script-ex…](https://github.com/pypa/pipenv/commit/ee0ee8ab4739abf758e17a31e1f62e6f31b5c6f3) | matteius |
| 2026-12-07 | [fix: exit non-zero when pipenv run can't run a [scripts] entry](https://github.com/pypa/pipenv/commit/19792918d5f5b9dc7e7095c1fd92881b3110c430) | pcbeingused33 |
| 2026-12-07 | [Release v2026.12.5](https://github.com/pypa/pipenv/commit/3f12a85cd07fe7b43f8fa8e60503c4826b6be7cf) | matteius |
| 2026-12-07 | [Bumped version to 2026.12.5.](https://github.com/pypa/pipenv/commit/88b89b0f4edede6d16bb108963bc42d6fc8b781b) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
