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
| 🐞 **Open issues + PRs** | [7](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 85% · HTML 15% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2027.0.7](https://github.com/pypa/pipenv/releases/tag/v2027.0.7) — 2027-01-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 241.7 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2027.0.7](https://github.com/pypa/pipenv/releases/tag/v2027.0.7) — Release v2027.0.7
<sub>2027-01-02 · today</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - Restore `pyproject.toml` to its original state after a failed upgrade
> - Check `pyproject.toml` edits immediately before replacing the file to avoid partial writes
> - Edit the correct named group when using `--categories` in `pyproject.toml` projects
> - Resolve `--categories dev` correctly for `pyproject.toml` projects
> …

### [v2027.0.6](https://github.com/pypa/pipenv/releases/tag/v2027.0.6) — Release v2027.0.6
<sub>2027-01-01 · today</sub>

> **🤖 AI-Generated Changelog**
> **What's New**
> **Bug Fixes**
> - **Script migration**: Callable scripts are now correctly preserved when migrating existing projects.
> - **Project scaffolding**: New projects are scaffolded in the current directory instead of the parent project directory.
> - **Extras resolution**: All transitive extras are now retained when generating pure-Python lock files, preventing extras from being silently dropped.
> …

### [v2027.0.5](https://github.com/pypa/pipenv/releases/tag/v2027.0.5) — Release v2027.0.5
<sub>2027-01-01 · today</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - Fixed an error that now properly fails when a path or URL dependency entry names a different package than expected.
> - Fixed the changelog publication step to only run after a successful PyPI upload.
> **Documentation**
> - Updated the start pages for `pyproject.toml`-based projects.
> …

### [v2027.0.4](https://github.com/pypa/pipenv/releases/tag/v2027.0.4) — Release v2027.0.4
<sub>2027-01-01 · today</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> **Local & File Paths**
> - Preserve `#` characters and percent-encoded sequences in local paths
> - Preserve percent escapes in explicit file URLs
> **Git / VCS**
> …

### [v2027.0.3](https://github.com/pypa/pipenv/releases/tag/v2027.0.3) — Release v2027.0.3
<sub>2027-01-01 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - Fixed an issue where bare directory dependencies were incorrectly resolved as non-local during `lock` and `sync` operations, ensuring they are properly treated as local dependencies.
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2027.0.2...v2027.0.3

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [Release v2027.0.7](https://github.com/pypa/pipenv/commit/da2b3665bf0807a509c199964d25a9f09bda70b2) | matteius |
| 2027-01-02 | [Bumped version to 2027.0.7.](https://github.com/pypa/pipenv/commit/7c6f6821dd81c5c3ea1c76ad1c54ab4b725aaa20) | matteius |
| 2027-01-02 | [Merge pull request #7269 from GGGODLIN/fix/restore-pyproject-after-fa…](https://github.com/pypa/pipenv/commit/d3f8d051a1332ff507a5b00401130c29285fb3b9) | matteius |
| 2027-01-02 | [Merge pull request #7266 from baimocn/fix/bom-pypirc-netrc](https://github.com/pypa/pipenv/commit/aaba7122ea89968114a1e5445e0bf6604f714c85) | matteius |
| 2027-01-02 | [test: isolate resolver BOM lookup from local netrc files](https://github.com/pypa/pipenv/commit/24d94ad7be67d472f5ed5a3238253cf3d1c36933) | matteius |
| 2027-01-02 | [fix: check pyproject edits immediately before replacement](https://github.com/pypa/pipenv/commit/732c6366fb8ed7d96f81fe884e30d4752ddc0061) | matteius |
| 2027-01-02 | [fix: refuse a .pypirc with a BOM and read such a netrc in the resolver](https://github.com/pypa/pipenv/commit/1fc11d3d0623d31e3996437618d9fd96e88518ff) | matteius |
| 2027-01-02 | [Merge pull request #7265 from CR4ZYJZ/fix/windows-manifest-path](https://github.com/pypa/pipenv/commit/5ce8094c80a845daf4c4b89bbee98b418c756e78) | matteius |
| 2027-01-02 | [fix: protect long Windows paths when clearing the cache](https://github.com/pypa/pipenv/commit/bb557109be2236ea6280eddf37bc2d5c4c5b8e63) | matteius |
| 2027-01-02 | [Merge pull request #7270 from pypa/fix/upgrade-branch-limit](https://github.com/pypa/pipenv/commit/91f56bc2e5a33db76cfbd5531931c25b1d910301) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
