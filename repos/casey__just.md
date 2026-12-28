# casey/just

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/casey/just)

> 🤖 Just a command runner

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🐍 Python & backend tooling |
| **Project** | — |
| **Why it's worth a look** | Handy command runner: a simpler Makefile for project tasks |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 37.2k |
| 🍴 **Forks** | 910 |
| 🐞 **Open issues + PRs** | [168](https://github.com/casey/just/issues) |
| 💻 **Languages** | Rust 98% |
| 📜 **License** | CC0-1.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2016-06-17 |
| 📦 **Latest release** | [1.60.0](https://github.com/casey/just/releases/tag/1.60.0) — 2026-12-20 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 18.4 MB |
| 🌐 **Website** | https://just.systems |

## 📦 Recent releases

### [1.60.0](https://github.com/casey/just/releases/tag/1.60.0)
<sub>2026-12-20 · 8d ago</sub>

> **Changed**
> - Replace `dotenvy` with a recursive descent parser ([#3807](https://github.com/casey/just/pull/3807) by [casey](https://github.com/casey))
> - Preserve trailing comments on attributes ([#3776](https://github.com/casey/just/pull/3776) by [casey](https://github.com/casey))
> - Preserve trailing comments on recipes ([#3775](https://github.com/casey/just/pull/3775) by [casey](https://github.com/casey))
> - Invalidate cache when outputs are modified ([#3763](https://github.com/casey/just/pull/3763) by [casey](https://github.com/casey))
> - Print recipe usage when `--help` or `-h` is passed to a recipe with options ([#3755](https://github.com/casey/just/pull/3755) by [casey](https://github.com/casey))
> …

### [1.59.0](https://github.com/casey/just/releases/tag/1.59.0)
<sub>2026-10-15 · 2mo ago</sub>

> **Breaking**
> - Require unicode paths ([#3708](https://github.com/casey/just/pull/3708) by [casey](https://github.com/casey))
> **Added**
> - Allow `--working-directory` without `--justfile` ([#3720](https://github.com/casey/just/pull/3720) by [casey](https://github.com/casey))
> - Allow `--usage` with module path to show usage for all recipes in module ([#3718](https://github.com/casey/just/pull/3718) by [casey](https://github.com/casey))
> - Add `[cache(environment)]` to add and remove variables from cache key ([#3696](https://github.com/casey/just/pull/3696) by [casey](https://github.com/casey))
> …

### [1.58.0](https://github.com/casey/just/releases/tag/1.58.0)
<sub>2026-08-03 · 4mo ago</sub>

> **Changed**
> - Surround interoplation expressions with spaces when formatting ([#3685](https://github.com/casey/just/pull/3685) by [casey](https://github.com/casey))
> - Accept multiple `,`-separated values in `--justfile-name` ([#3676](https://github.com/casey/just/pull/3676) by [casey](https://github.com/casey))
> **Added**
> - Add format argument to `[timestamp]` attribute ([#3681](https://github.com/casey/just/pull/3681) by [casey](https://github.com/casey))
> - Add `[timestamp]` recipe attribute ([#3680](https://github.com/casey/just/pull/3680) by [casey](https://github.com/casey))
> …

### [1.57.0](https://github.com/casey/just/releases/tag/1.57.0)
<sub>2026-07-19 · 5mo ago</sub>

> **Changed**
> - Pass arguments to `cmd.exe` without escaping ([#3636](https://github.com/casey/just/pull/3636) by [casey](https://github.com/casey))
> - `split('')` splits into characters ([#3650](https://github.com/casey/just/pull/3650) by [casey](https://github.com/casey))
> - Accept markdown justfiles found by name ([#3648](https://github.com/casey/just/pull/3648) by [casey](https://github.com/casey))
> - Make `[env]` variables visible to `shell()` invocations ([#3631](https://github.com/casey/just/pull/3631) by [casey](https://github.com/casey))
> - Forbid duplicate groups ([#3626](https://github.com/casey/just/pull/3626) by [casey](https://github.com/casey))
> …

### [1.56.0](https://github.com/casey/just/releases/tag/1.56.0)
<sub>2026-07-10 · 5mo ago</sub>

> **Fixed**
> - Omit authorization header in install script if GITHUB_TOKEN is empty ([#3595](https://github.com/casey/just/pull/3595) by [casey](https://github.com/casey))
> - Evaluate assignments in dependency order ([#3591](https://github.com/casey/just/pull/3591) by [casey](https://github.com/casey))
> - Do not run `shell()` commands during dry run ([#3588](https://github.com/casey/just/pull/3588) by [casey](https://github.com/casey))
> - List aliases for recipes in other modules ([#3581](https://github.com/casey/just/pull/3581) by [casey](https://github.com/casey))
> - Don't unindent format strings twice ([#3579](https://github.com/casey/just/pull/3579) by [casey](https://github.com/casey))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [Include complete alias target path in JSON output (#3828)](https://github.com/casey/just/commit/49b3ff4ba76476d8a8e18cb9fdbca0ab45826de0) | casey |
| 2026-12-25 | [Don't take completion prefix from arguments after current (#3826)](https://github.com/casey/just/commit/d3ddfb5f461a56d4ff12682e00365f039e536ca8) | casey |
| 2026-12-25 | [Handle completions with a search dir prefix correctly (#3825)](https://github.com/casey/just/commit/50874795302673d3b7faa28eae6386984e4cd031) | casey |
| 2026-12-24 | [Fix single-quoted string escape example (#3824)](https://github.com/casey/just/commit/13b12753ba88e0b978f66139e8468e7d8a43672b) | casey |
| 2026-12-24 | [Remove Chinese readme translation (#3823)](https://github.com/casey/just/commit/64490128bf3421a165004dafa61921759b19e098) | casey |
| 2026-12-23 | [Remove escape sequence evaluation output from readme (#3822)](https://github.com/casey/just/commit/5258f30542b5dc5bcffbfca44907327a8df744f8) | casey |
| 2026-12-22 | [Allow inline modules to be empty (#3819)](https://github.com/casey/just/commit/297b1d92cd497218137a1f040d20b62f2b0f64e7) | casey |
| 2026-12-22 | [Allow modules to be defined inline (#3818)](https://github.com/casey/just/commit/a2c3d495ab336d27ad48fc1012ae535ec6cb043d) | casey |
| 2026-12-22 | [Store AST on parser (#3817)](https://github.com/casey/just/commit/7b1914ed7d48aae02c006fb7067b5bfb81eee209) | casey |
| 2026-12-22 | [Store origin on parser (#3816)](https://github.com/casey/just/commit/ed40657e88ae3591540334d153246722ff7cfafa) | casey |

[See all commits ↗](https://github.com/casey/just/commits)

## ⬇️ Get it

```bash
git clone https://github.com/casey/just.git
```
