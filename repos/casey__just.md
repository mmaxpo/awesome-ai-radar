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
| ⭐ **Stars** | 37.0k |
| 🍴 **Forks** | 1.0k |
| 🐞 **Open issues + PRs** | [175](https://github.com/casey/just/issues) |
| 💻 **Languages** | Rust 98% |
| 📜 **License** | CC0-1.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2016-06-17 |
| 📦 **Latest release** | [1.59.0](https://github.com/casey/just/releases/tag/1.59.0) — 2026-10-15 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 17.7 MB |
| 🌐 **Website** | https://just.systems |

## 📦 Recent releases

### [1.59.0](https://github.com/casey/just/releases/tag/1.59.0)
<sub>2026-10-15 · 1mo ago</sub>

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
<sub>2026-07-19 · 4mo ago</sub>

> **Changed**
> - Pass arguments to `cmd.exe` without escaping ([#3636](https://github.com/casey/just/pull/3636) by [casey](https://github.com/casey))
> - `split('')` splits into characters ([#3650](https://github.com/casey/just/pull/3650) by [casey](https://github.com/casey))
> - Accept markdown justfiles found by name ([#3648](https://github.com/casey/just/pull/3648) by [casey](https://github.com/casey))
> - Make `[env]` variables visible to `shell()` invocations ([#3631](https://github.com/casey/just/pull/3631) by [casey](https://github.com/casey))
> - Forbid duplicate groups ([#3626](https://github.com/casey/just/pull/3626) by [casey](https://github.com/casey))
> …

### [1.56.0](https://github.com/casey/just/releases/tag/1.56.0)
<sub>2026-07-10 · 4mo ago</sub>

> **Fixed**
> - Omit authorization header in install script if GITHUB_TOKEN is empty ([#3595](https://github.com/casey/just/pull/3595) by [casey](https://github.com/casey))
> - Evaluate assignments in dependency order ([#3591](https://github.com/casey/just/pull/3591) by [casey](https://github.com/casey))
> - Do not run `shell()` commands during dry run ([#3588](https://github.com/casey/just/pull/3588) by [casey](https://github.com/casey))
> - List aliases for recipes in other modules ([#3581](https://github.com/casey/just/pull/3581) by [casey](https://github.com/casey))
> - Don't unindent format strings twice ([#3579](https://github.com/casey/just/pull/3579) by [casey](https://github.com/casey))
> …

### [1.55.1](https://github.com/casey/just/releases/tag/1.55.1)
<sub>2026-06-30 · 5mo ago</sub>

> **Fixed**
> - Fix panic when empty path is passed to `--show` and `--usage` ([#3511](https://github.com/casey/just/pull/3511) by [casey](https://github.com/casey))
> **Misc**
> - Upgrade sha2 to 0.11.0 ([#3512](https://github.com/casey/just/pull/3512) by [casey](https://github.com/casey))
> - Remove `Test::test_round_trip()` ([#3509](https://github.com/casey/just/pull/3509) by [casey](https://github.com/casey))
> - Remove round-trip testing ([#3508](https://github.com/casey/just/pull/3508) by [casey](https://github.com/casey))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Only accept overrides, a search directory, or arguments when they are…](https://github.com/casey/just/commit/3af006f7758d7fe43d5048f0ad593b583fb50519) | casey |
| 2026-12-05 | [Use kebab-case for subcommand names (#3787)](https://github.com/casey/just/commit/9c9cb3e0b1cf1e5d5fae214fc9aed5dbd959189c) | casey |
| 2026-12-05 | [Format multiple files with `--fmt-files` (#3786)](https://github.com/casey/just/commit/416c1769d0ac8ed49cd83d8bd486d414e3bce32e) | casey |
| 2026-11-15 | [Remove unused `target_rustflags` variables from release workflow (#3779)](https://github.com/casey/just/commit/62784c2a6e169b8ca5f32bd69d5cfeb1d6b5e1fe) | casey |
| 2026-11-14 | [Ignore comments inside delimiters (#3778)](https://github.com/casey/just/commit/c716a272efbfb9796e86fd33a088a70fb2bab951) | casey |
| 2026-11-13 | [Use `just.systems` as homepage in Cargo.toml (#3777)](https://github.com/casey/just/commit/168c8e288dc8a591ca851b4ef070cada64f43c35) | casey |
| 2026-11-11 | [Preserve trailing comments on attributes (#3776)](https://github.com/casey/just/commit/2f9dfaec10fb6125931e830a748a544f158dc206) | casey |
| 2026-11-11 | [Preserve trailing comments on recipes (#3775)](https://github.com/casey/just/commit/dc13f8b277f9e18bc75df0a20397c3c2c3e6e7e7) | casey |
| 2026-11-02 | [Various refactors (#3768)](https://github.com/casey/just/commit/7b7b51bec9359a5b4a76321018db65d07978fecc) | casey |
| 2026-11-02 | [Move caching into `Recipe::cache_status()` (#3767)](https://github.com/casey/just/commit/57979da6e3d64a127624bcef7e8bd117d3621e97) | casey |

[See all commits ↗](https://github.com/casey/just/commits)

## ⬇️ Get it

```bash
git clone https://github.com/casey/just.git
```
