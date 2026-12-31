# colbymchenry/codegraph

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/colbymchenry/codegraph)

> Pre-indexed code knowledge graph, auto syncs on code changes, for Claude Code, Codex, Gemini, Cursor, OpenCode, AntiGravity, Kiro, CoPilot, and Hermes Agent — fewer tokens, fewer tool calls, 100% local

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | TCOS |
| **Why it's worth a look** | Pre-indexed code knowledge graph that auto-syncs for coding agents |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 81.5k |
| 🍴 **Forks** | 5.5k |
| 🐞 **Open issues + PRs** | [492](https://github.com/colbymchenry/codegraph/issues) |
| 💻 **Languages** | TypeScript 75% · Rust 18% · JavaScript 5% · Svelte 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2026-01-18 |
| 📦 **Latest release** | [v1.6.7](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.7) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 83.0 MB |
| 🌐 **Website** | https://colbymchenry.github.io/codegraph/ |

## 📦 Recent releases

### [v1.6.7](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.7)
<sub>2026-11-30 · 1mo ago</sub>

> **[1.6.7] - 2026-11-30**
> **Highlights**
> - **Codex CLI gets CodeGraph context on your prompt.** `codegraph install` now offers Codex the prompt hook Claude Code has: ask how something works or what a change affects, and Codex is handed the relevant code before it picks a tool. Open Codex and type `/hooks` once after installing to review it.
> - **Settings and translation keys can be found.** In JavaScript and TypeScript, a field of an object is found by its name, by a word of its name, or by the comment above it, and `codegraph_explore` answers with the lines around it. This holds for a `const`, a default export, `module.exports`, an object handed to a call such as `defineConfig({…})`, and a class property. These used to answer "No relevant code found" for code that was there.
> - **A setting is shown beside the code that uses it.** Ask `session idle` and you get the function and the `sessionIdleMinutes` setting, where you used to get the function alone.
> - **Quicker answers about very large classes and objects.** A question that lands on a class of 10,000 methods is answered in about a third of the time.
> …

### [v1.6.6](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.6)
<sub>2026-11-30 · 1mo ago</sub>

> **[1.6.6] - 2026-11-30**
> **Highlights**
> - **Indexing no longer stops on ordinary code.** A common Kotlin pattern ended the whole index build with "Maximum call stack size exceeded", and a minified JavaScript file that registers event listeners could stall it for minutes.
> - **`codegraph upgrade` works from PowerShell 7 on Windows.** It downloaded the new version and then failed to unpack it. If you are on 1.6.5 or older, run this one upgrade from Windows PowerShell or `cmd`: the fix is in the version you are upgrading to.
> - **Answers stay on what you asked for.** `codegraph_explore` asked about two or more symbols answers with those symbols and the code around them, and a question about one symbol no longer lists lines that only read a field of the same name.
> - **Express apps get their routes whatever the router is called.** Routes were found only on a variable named `app` or `router`.
> …

### [v1.6.5](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.5)
<sub>2026-11-28 · 1mo ago</sub>

> **[1.6.5] - 2026-11-28**
> **Highlights**
> - **Large files no longer stall indexing.** A big source file now indexes in seconds in every supported language, framework and router, where one past about a megabyte could run out its time and end up with no symbols at all.
> - **More of your code in the graph.** Source files up to 4 MB are now indexed, up from 1 MB, and `codegraph status` names any file still left out for its size instead of leaving it out with nothing said.
> - **Long caller lists can be paged.** `codegraph_callers` and `codegraph_callees` take an `offset`, and callers outside tests are listed before tests.
> - **Faster `codegraph init` on large projects.** The workers that link references start sooner and no longer wait on the indexer's writes.
> …

### [v1.6.4](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.4)
<sub>2026-11-20 · 1mo ago</sub>

> **[1.6.4] - 2026-11-20**
> **Highlights**
> - **Small questions cost less.** Ask your agent what a function or constant is, or who calls it, and `codegraph_explore` now answers with the definition and every line that uses it, instead of a long answer about related files.
> - **Faster answers in Claude Code.** The prompt hook now asks the CodeGraph server already running for your project instead of loading the index again on every prompt, which matters most in large projects, and `codegraph impact` is as fast as it was in 1.6.2 again.
> - **Safer on a shared computer.** Each agent session now checks that the background server it connects to runs as you before sending it anything.
> - **More of your code in the graph.** Elysia (Bun) routes, PHP includes built from the web server's root or the file's own folder, Dart 3.13 primary constructors and newer Kotlin syntax are now read, and ASP.NET Core routes are named the way ASP.NET serves them.
> …

### [v1.6.3](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.3)
<sub>2026-11-17 · 1mo ago</sub>

> **[1.6.3] - 2026-11-17**
> **Highlights**
> - **Nine more agents and editors.** `codegraph install` now sets up IBM Bob, Factory Droid, Windsurf, Qwen Code, DeepSeek Harness, Grok Build, Kimi Code, the Qoder CLI and Pi.
> - **Security fixes.** A sensitive folder such as `~/.ssh` can no longer be opened as a project through a link, a junction or another spelling of its path, and the bundled Node.js moves to 24.22.1, which fixes CVE-2026-111497.
> - **More accurate links in every language.** Hundreds of fixes help calls, imports and types reach the code they mean, most of all in JavaScript and TypeScript, Go, C and C++, Rust, Python, C#, Java and Dart. Tauri, CodeIgniter 3, Drupal services and plugins, Next.js middleware and MediatR handlers are now covered too.
> - **Better answers for your agent.** `codegraph_explore` no longer stalls on a large project, answers a pasted log or file in seconds, finds code named in Chinese, Japanese or Korean, and its Flow reaches every symbol your query names.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [fix(explore): skip a redundant read when a source outgrows the index …](https://github.com/colbymchenry/codegraph/commit/de8baa1c0f81499d9e47c23f068e0a0020ecdc84) | colbymchenry |
| 2026-12-31 | [fix(status): report template changes when a Shopify marker is unreada…](https://github.com/colbymchenry/codegraph/commit/c2853529a0d29752a66e69f841cc795f96b4e962) | colbymchenry |
| 2026-12-31 | [fix(status): keep unreadable files out of reported removals (#4045)](https://github.com/colbymchenry/codegraph/commit/f3623e3f74d42693e84e160f1243ee3416dd948f) | colbymchenry |
| 2026-12-31 | [fix(status): detect directories replacing explicitly included files (…](https://github.com/colbymchenry/codegraph/commit/1dc76adfd4c912cad432ed2c80df2d85a9a9d245) | colbymchenry |
| 2026-12-31 | [fix(sync): skip missing Git entries after unstaged deletions (#4042)](https://github.com/colbymchenry/codegraph/commit/05955c3720f637365523eb6ab8feea14354bd63f) | colbymchenry |
| 2026-12-31 | [fix(status): report tracked deletions before they are staged (#4041)](https://github.com/colbymchenry/codegraph/commit/ea08dfb8d8966c53a82c7e8befbe4fc3726799ed) | colbymchenry |
| 2026-12-31 | [fix(status): retain indexed files when Git cannot list their folder (…](https://github.com/colbymchenry/codegraph/commit/f9d7c7d01f572badea224d7d2e157547b54bf48f) | colbymchenry |
| 2026-12-31 | [fix(status): retain inaccessible files during a non-Git scan (#4038)](https://github.com/colbymchenry/codegraph/commit/af3fd8efb9f2d3e3638330889feb314c932b4dc3) | colbymchenry |
| 2026-12-31 | [fix(status): keep indexed Shopify templates when a full scan cannot r…](https://github.com/colbymchenry/codegraph/commit/ec8fba76b7c730fa83d6e7b07b20f08b5510258a) | colbymchenry |
| 2026-12-31 | [fix(cfml): keep calls with quoted arguments inside SQL expressions (#…](https://github.com/colbymchenry/codegraph/commit/14b05d6f5d09f4bf5ae718335f927f74d1509258) | colbymchenry |

[See all commits ↗](https://github.com/colbymchenry/codegraph/commits)

## ⬇️ Get it

```bash
git clone https://github.com/colbymchenry/codegraph.git
```
