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
| 🍴 **Forks** | 975 |
| 🐞 **Open issues + PRs** | [168](https://github.com/casey/just/issues) |
| 💻 **Languages** | Rust 98% |
| 📜 **License** | CC0-1.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-20 (yesterday) |
| 📅 **Created** | 2016-06-17 |
| 📦 **Latest release** | [1.60.0](https://github.com/casey/just/releases/tag/1.60.0) — 2026-12-20 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 18.2 MB |
| 🌐 **Website** | https://just.systems |

## 📦 Recent releases

### [1.60.0](https://github.com/casey/just/releases/tag/1.60.0)
<sub>2026-12-20 · yesterday</sub>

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
| 2026-12-20 | [Release 1.60.0 (#3813)](https://github.com/casey/just/commit/debd90f78f42da6b74bfd405435ed4c9fe5d84dd) | casey |
| 2026-12-20 | [Add glob imports (#3812)](https://github.com/casey/just/commit/fe998bc218a4c68334e1f55d2a2b303520132f3c) | casey |
| 2026-12-19 | [Allow defaults with `${FOO:-default}` in `.env` files (#3811)](https://github.com/casey/just/commit/4aadabce262a9e35618a86e8863d23996c62ebef) | casey |
| 2026-12-19 | [Improve dotenv variable substitution error messages (#3810)](https://github.com/casey/just/commit/a1d8e8490427309c487f080192fe9018d1babe4c) | casey |
| 2026-12-19 | [Fix dotenv command parse error message (#3809)](https://github.com/casey/just/commit/123648c0b44572024437bf6ead5b816fd4543580) | casey |
| 2026-12-19 | [Remove dev dependency on `dotenvy` (#3808)](https://github.com/casey/just/commit/b9521d1827692ee0ccb71fd0c0ec256b30a78193) | casey |
| 2026-12-19 | [Replace `dotenvy` with a recursive descent parser (#3807)](https://github.com/casey/just/commit/15c878758e531209ae8bc2db71876537c616a0bd) | casey |
| 2026-12-16 | [Use `mdbook-linkcheck2` in release workflow (#3806)](https://github.com/casey/just/commit/856a2d59d7994413b01884f0b40f606b3034b4c8) | casey |
| 2026-12-15 | [Mention if working directory is inaccessible in spawn errors (#3805)](https://github.com/casey/just/commit/a120f06083f70e45dba2960330339ae36da1e427) | casey |
| 2026-12-15 | [Switch to `mdbook-linkcheck2` (#3804)](https://github.com/casey/just/commit/9af87da37057f56389297c09247ccdcf0e41e735) | casey |

[See all commits ↗](https://github.com/casey/just/commits)

## ⬇️ Get it

```bash
git clone https://github.com/casey/just.git
```
