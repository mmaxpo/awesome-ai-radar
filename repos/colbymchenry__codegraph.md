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
| ⭐ **Stars** | 79.4k |
| 🍴 **Forks** | 5.3k |
| 🐞 **Open issues + PRs** | [253](https://github.com/colbymchenry/codegraph/issues) |
| 💻 **Languages** | TypeScript 87% · Rust 8% · JavaScript 2% · Svelte 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-01-18 |
| 📦 **Latest release** | [v1.6.7](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.7) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 70.5 MB |
| 🌐 **Website** | https://colbymchenry.github.io/codegraph/ |

## 📦 Recent releases

### [v1.6.7](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.7)
<sub>2026-11-30 · 2d ago</sub>

> **[1.6.7] - 2026-11-30**
> **Highlights**
> - **Codex CLI gets CodeGraph context on your prompt.** `codegraph install` now offers Codex the prompt hook Claude Code has: ask how something works or what a change affects, and Codex is handed the relevant code before it picks a tool. Open Codex and type `/hooks` once after installing to review it.
> - **Settings and translation keys can be found.** In JavaScript and TypeScript, a field of an object is found by its name, by a word of its name, or by the comment above it, and `codegraph_explore` answers with the lines around it. This holds for a `const`, a default export, `module.exports`, an object handed to a call such as `defineConfig({…})`, and a class property. These used to answer "No relevant code found" for code that was there.
> - **A setting is shown beside the code that uses it.** Ask `session idle` and you get the function and the `sessionIdleMinutes` setting, where you used to get the function alone.
> - **Quicker answers about very large classes and objects.** A question that lands on a class of 10,000 methods is answered in about a third of the time.
> …

### [v1.6.6](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.6)
<sub>2026-11-30 · 3d ago</sub>

> **[1.6.6] - 2026-11-30**
> **Highlights**
> - **Indexing no longer stops on ordinary code.** A common Kotlin pattern ended the whole index build with "Maximum call stack size exceeded", and a minified JavaScript file that registers event listeners could stall it for minutes.
> - **`codegraph upgrade` works from PowerShell 7 on Windows.** It downloaded the new version and then failed to unpack it. If you are on 1.6.5 or older, run this one upgrade from Windows PowerShell or `cmd`: the fix is in the version you are upgrading to.
> - **Answers stay on what you asked for.** `codegraph_explore` asked about two or more symbols answers with those symbols and the code around them, and a question about one symbol no longer lists lines that only read a field of the same name.
> - **Express apps get their routes whatever the router is called.** Routes were found only on a variable named `app` or `router`.
> …

### [v1.6.5](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.5)
<sub>2026-11-28 · 5d ago</sub>

> **[1.6.5] - 2026-11-28**
> **Highlights**
> - **Large files no longer stall indexing.** A big source file now indexes in seconds in every supported language, framework and router, where one past about a megabyte could run out its time and end up with no symbols at all.
> - **More of your code in the graph.** Source files up to 4 MB are now indexed, up from 1 MB, and `codegraph status` names any file still left out for its size instead of leaving it out with nothing said.
> - **Long caller lists can be paged.** `codegraph_callers` and `codegraph_callees` take an `offset`, and callers outside tests are listed before tests.
> - **Faster `codegraph init` on large projects.** The workers that link references start sooner and no longer wait on the indexer's writes.
> …

### [v1.6.4](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.4)
<sub>2026-11-20 · 12d ago</sub>

> **[1.6.4] - 2026-11-20**
> **Highlights**
> - **Small questions cost less.** Ask your agent what a function or constant is, or who calls it, and `codegraph_explore` now answers with the definition and every line that uses it, instead of a long answer about related files.
> - **Faster answers in Claude Code.** The prompt hook now asks the CodeGraph server already running for your project instead of loading the index again on every prompt, which matters most in large projects, and `codegraph impact` is as fast as it was in 1.6.2 again.
> - **Safer on a shared computer.** Each agent session now checks that the background server it connects to runs as you before sending it anything.
> - **More of your code in the graph.** Elysia (Bun) routes, PHP includes built from the web server's root or the file's own folder, Dart 3.13 primary constructors and newer Kotlin syntax are now read, and ASP.NET Core routes are named the way ASP.NET serves them.
> …

### [v1.6.3](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.3)
<sub>2026-11-17 · 15d ago</sub>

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
| 2026-12-03 | [feat(kernel): CFScript and CFQuery are read by the native Rust kernel…](https://github.com/colbymchenry/codegraph/commit/44609ef6eb03dbe9e1cd2b0b8d7f9b437b1c69ac) | colbymchenry |
| 2026-12-03 | [feat(kernel): the native Rust kernel reads a Go tree with errors itse…](https://github.com/colbymchenry/codegraph/commit/e51cc5954437662c1c73d08f49abc8667c26812b) | colbymchenry |
| 2026-12-03 | [feat(kernel): the native Rust kernel reads a C or C++ tree with error…](https://github.com/colbymchenry/codegraph/commit/61d02f648fa003ab5ed936487d95e6c8f85f5f6c) | colbymchenry |
| 2026-12-02 | [feat(kernel): the native Rust kernel reads a Java tree with errors it…](https://github.com/colbymchenry/codegraph/commit/9a536020d9b72510dd39a9304287e3599e3d9951) | colbymchenry |
| 2026-12-02 | [feat(kernel): the native Rust kernel reads a Python tree with errors …](https://github.com/colbymchenry/codegraph/commit/02187677089c002a843bc645192aa6e9f44f6fea) | colbymchenry |
| 2026-12-02 | [feat(cfml): ColdFusion parses with tree-sitter-cfml 0.26.46 (#3588)](https://github.com/colbymchenry/codegraph/commit/0ae1ecd9ac240c8fc4ba32a2c6e24a0742f2f74f) | colbymchenry |
| 2026-12-02 | [fix(mcp): a server publishes that it has caught up even when Windows …](https://github.com/colbymchenry/codegraph/commit/2bb69fd3be504b0d304cc6d1441e581df6bbbfd4) | colbymchenry |
| 2026-12-02 | [feat(mcp): a server that holds a project on its own steps aside for c…](https://github.com/colbymchenry/codegraph/commit/1e09f1e9a2f8749faca5e43989acc922804e3d39) | colbymchenry |
| 2026-12-02 | [feat(kernel): a CFScript and CFQuery walker in the native Rust kernel…](https://github.com/colbymchenry/codegraph/commit/05d73582007ef357688b54c48b5887badcd9f88d) | colbymchenry |
| 2026-12-02 | [test(kernel): the Erlang backslash-path case asserts what each platfo…](https://github.com/colbymchenry/codegraph/commit/5850714cacb472b0d2172cf24bc074c98b0904fa) | colbymchenry |

[See all commits ↗](https://github.com/colbymchenry/codegraph/commits)

## ⬇️ Get it

```bash
git clone https://github.com/colbymchenry/codegraph.git
```
