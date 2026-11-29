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
| ⭐ **Stars** | 79.1k |
| 🍴 **Forks** | 5.3k |
| 🐞 **Open issues + PRs** | [257](https://github.com/colbymchenry/codegraph/issues) |
| 💻 **Languages** | TypeScript 89% · Rust 5% · JavaScript 2% · Svelte 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2026-01-18 |
| 📦 **Latest release** | [v1.6.5](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.5) — 2026-11-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 63.4 MB |
| 🌐 **Website** | https://colbymchenry.github.io/codegraph/ |

## 📦 Recent releases

### [v1.6.5](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.5)
<sub>2026-11-28 · yesterday</sub>

> **[1.6.5] - 2026-11-28**
> **Highlights**
> - **Large files no longer stall indexing.** A big source file now indexes in seconds in every supported language, framework and router, where one past about a megabyte could run out its time and end up with no symbols at all.
> - **More of your code in the graph.** Source files up to 4 MB are now indexed, up from 1 MB, and `codegraph status` names any file still left out for its size instead of leaving it out with nothing said.
> - **Long caller lists can be paged.** `codegraph_callers` and `codegraph_callees` take an `offset`, and callers outside tests are listed before tests.
> - **Faster `codegraph init` on large projects.** The workers that link references start sooner and no longer wait on the indexer's writes.
> …

### [v1.6.4](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.4)
<sub>2026-11-20 · 8d ago</sub>

> **[1.6.4] - 2026-11-20**
> **Highlights**
> - **Small questions cost less.** Ask your agent what a function or constant is, or who calls it, and `codegraph_explore` now answers with the definition and every line that uses it, instead of a long answer about related files.
> - **Faster answers in Claude Code.** The prompt hook now asks the CodeGraph server already running for your project instead of loading the index again on every prompt, which matters most in large projects, and `codegraph impact` is as fast as it was in 1.6.2 again.
> - **Safer on a shared computer.** Each agent session now checks that the background server it connects to runs as you before sending it anything.
> - **More of your code in the graph.** Elysia (Bun) routes, PHP includes built from the web server's root or the file's own folder, Dart 3.13 primary constructors and newer Kotlin syntax are now read, and ASP.NET Core routes are named the way ASP.NET serves them.
> …

### [v1.6.3](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.3)
<sub>2026-11-17 · 11d ago</sub>

> **[1.6.3] - 2026-11-17**
> **Highlights**
> - **Nine more agents and editors.** `codegraph install` now sets up IBM Bob, Factory Droid, Windsurf, Qwen Code, DeepSeek Harness, Grok Build, Kimi Code, the Qoder CLI and Pi.
> - **Security fixes.** A sensitive folder such as `~/.ssh` can no longer be opened as a project through a link, a junction or another spelling of its path, and the bundled Node.js moves to 24.22.1, which fixes CVE-2026-111497.
> - **More accurate links in every language.** Hundreds of fixes help calls, imports and types reach the code they mean, most of all in JavaScript and TypeScript, Go, C and C++, Rust, Python, C#, Java and Dart. Tauri, CodeIgniter 3, Drupal services and plugins, Next.js middleware and MediatR handlers are now covered too.
> - **Better answers for your agent.** `codegraph_explore` no longer stalls on a large project, answers a pasted log or file in seconds, finds code named in Chinese, Japanese or Korean, and its Flow reaches every symbol your query names.
> …

### [v1.6.2](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.2)
<sub>2026-10-03 · 1mo ago</sub>

> **[1.6.2] - 2026-10-03**
> **Highlights**
> - **Far fewer wrong links, in every language.** A call, import or type now resolves the way its language scopes names — through imports, packages, namespaces and the class it is written in — so it stops landing on an unrelated symbol that only shares its name. This covers TypeScript and JavaScript, Python, Java, Kotlin, Scala, C#, VB.NET, Swift, Objective-C, Go, Rust, C and C++, PHP, Ruby, Dart, Lua, R and more, and makes callers, impact and `codegraph_explore` answers more trustworthy.
> - **Overloads, `super` and recursion resolve correctly.** A call reaches the overload its arguments fit, a `super` call reaches the parent's method, and a method that calls another overload, or another object's method of the same name, no longer looks like it calls itself.
> - **Routes for more frameworks.** Angular (including Nx libraries), Vue Router admin apps, Rails nested routes, Flask's `add_url_rule`, ASP.NET FastEndpoints, Play subprojects, Vapor closure routes and Expo Router API routes are found. NestJS and Laravel routes are named by the path a request actually takes, and a Spring or Laravel test that calls a route by URL counts as covering it.
> - **More of your code in the graph.** Vue Options API components, Java and Kotlin enum constants with bodies, Flow-typed JavaScript, Kotlin infix calls, React Native native views and events, Expo modules, tag-based CFML and Delphi `.inc` files are all indexed now.
> …

### [v1.6.1](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.1)
<sub>2026-09-29 · 2mo ago</sub>

> **[1.6.1] - 2026-09-29**
> **Highlights**
> - **Sharper answers from `codegraph_explore`.** It returns the functions and methods you name — even from a very large file, or one full of same-named overrides — honours line numbers in a query, and says when it shortened an answer instead of calling it complete.
> - **Your app's navigation and requests are in the graph.** Expo Router, Next.js, React Router, TanStack Router, Vue Router / Nuxt and SvelteKit pages and the links between them are routes and `navigates` edges, and a page's `fetch` reaches the route that serves it, so "where does this go" and "what calls this endpoint" are one question to `codegraph_explore`.
> - **Explore says when a call happens.** Each hop in `codegraph_explore`'s Flow section carries the condition it runs under, for JavaScript, TypeScript, Swift, Python, Java, Kotlin, C#, Go and C.
> - **Fewer wrong links.** Many fixes to how calls, imports and inheritance resolve in TypeScript, JavaScript, Python, Java, Kotlin, Go, Rust, Scala, PHP and C/C++, so a call stops landing on an unrelated symbol that happens to share its name.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [Merge pull request #3518 from colbymchenry/changelog-thirteen-fixes](https://github.com/colbymchenry/codegraph/commit/a60b4120864ba7c9be145725dc73425e867194bf) | colbymchenry |
| 2026-11-29 | [fix(python): three receiver-typing fixes (#3525)](https://github.com/colbymchenry/codegraph/commit/e645e4296eb7ca00816b08071cf45bf62e0bf15b) | colbymchenry |
| 2026-11-29 | [test(regression): keep the engine project's graph with typed member-c…](https://github.com/colbymchenry/codegraph/commit/89342bd23f58f82ba2f2a15e09f55f1447b60d02) | colbymchenry |
| 2026-11-29 | [fix(resolution): a TS parameter typed by its function's declared type…](https://github.com/colbymchenry/codegraph/commit/9d798f01e3c58820d197915ae00eba6293fbdd78) | colbymchenry |
| 2026-11-29 | [fix(resolution): a TS/JS local holding a DOM value reached in more th…](https://github.com/colbymchenry/codegraph/commit/6fcc19bacc4fe22ab7baf59a204cca1047d96b7c) | colbymchenry |
| 2026-11-29 | [fix(resolution): a TS local a member call fills in takes the type the…](https://github.com/colbymchenry/codegraph/commit/5c902e3e8421a2361f217602623852e676b92cb7) | colbymchenry |
| 2026-11-29 | [fix(resolution): a TS/JS value named like a class does not call that …](https://github.com/colbymchenry/codegraph/commit/3959757cf187b194150c0f27e466aee11c82d757) | colbymchenry |
| 2026-11-29 | [fix(daemon): bind the socket where the prompt hook accepts it under a…](https://github.com/colbymchenry/codegraph/commit/4bea54750f4a298d8036cdc6deecbae2dfb2fe97) | colbymchenry |
| 2026-11-29 | [fix(go): a local given what a local closure returns has the type the …](https://github.com/colbymchenry/codegraph/commit/41cd7759053d26879a1f18b6024ce9089ea3625f) | colbymchenry |
| 2026-11-29 | [fix(indexing): a FIFO under a name CodeGraph reads is skipped, not wa…](https://github.com/colbymchenry/codegraph/commit/22865d0fe1e41d192de902c5b6535e9e68d65edd) | colbymchenry |

[See all commits ↗](https://github.com/colbymchenry/codegraph/commits)

## ⬇️ Get it

```bash
git clone https://github.com/colbymchenry/codegraph.git
```
