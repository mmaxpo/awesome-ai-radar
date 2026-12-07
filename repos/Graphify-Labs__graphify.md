# Graphify-Labs/graphify

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/Graphify-Labs/graphify)

> Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge explained, no vector store.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | TCOS |
| **Why it's worth a look** | Turn a codebase + docs + schemas into a queryable knowledge graph |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 158.1k |
| 🍴 **Forks** | 15.2k |
| 🐞 **Open issues + PRs** | [1.9k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-12-06 (yesterday) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.127](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.127) — 2026-12-05 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 38.6 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.127](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.127)
<sub>2026-12-05 · yesterday</sub>

> A new set of terse `file:line` lookup commands (with agent instructions that route precise lookups to them), plus twenty-five community pull requests across extractor accuracy, incremental correctness, same-output performance, and robustness. The C++, bash, JavaScript, Python, Dart and Rust extractor changes alter extraction output, so the AST cache schema bumps (62 to 63) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **cli** new terse lookup subcommands that return `file:line` answers in tens of tokens, a cheaper alternative to `graphify query` for precise structural lookups: `graphify def/callers/callees/chain/importers/tests/outline`. `callers` runs an rg cross-check and reports the call sites the graph has no edge for, so a lookup never silently under-reports. The install templates and skill now route precise lookups to these commands and keep `query` for broad "how does this feature span files" questions.
> **Extractor fixes**
> - **cpp** a project-qualified type reference (`ns::Clock::duration`) binds only to a matching definition instead of over-binding onto an unrelated same-named symbol (#5776, thanks @ishyverma).
> - **bash** a `source` resolves through a variable a loaded file itself sets, last-load-wins and fail-closed on unknown bases (#5775, thanks @ishyverma).
> …

### [v0.9.126](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.126)
<sub>2026-12-03 · 3d ago</sub>

> Legacy-language resolution (Java interface dispatch, VB.NET cross-file calls), generic-type-parameter accuracy for Dart and Rust, more TypeScript and incremental-extraction correctness, and a batch of same-output performance work, from twenty community pull requests. The Dart, Rust, Java, VB.NET and TypeScript extractor changes alter extraction output, so the AST cache schema bumps (61 to 62) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Extractor fixes**
> - **java** an interface method call additively dispatches to its implementers, arity-matched and constructor-excluded, matching the C#/Kotlin/Go/Swift dispatch passes (#5323, thanks @livingforelvis).
> - **vbnet** a call resolves cross-file to a Module member, a typed local's member, or a C# static, fail-closed on ambiguity, with a cross-language guard so a bare C# name never falsely reaches a VB Module member (#4573, thanks @Deepjyoti-Sarmah).
> - **dart** a generic type parameter (`class Box<T extends Base>`) is no longer emitted as a spurious type reference (#5683, thanks @m3lonxd).
> - **rust** a generic type parameter (`struct Box<T: Trait>`, including associated items under an `impl`/`trait`) is skipped when collecting type references, leaving lifetimes and const generics alone (#5680, thanks @Max17190).
> …

### [v0.9.125](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.125)
<sub>2026-12-02 · 5d ago</sub>

> A faster cold build with byte-identical output, two TypeScript/incremental resolution reworks, generic-type-parameter accuracy, and a wide robustness pass that hardens the export, report, serve and post-processing paths against malformed graph data. The TypeScript and Python generic-parameter changes alter extraction output, so the AST cache schema bumps (60 to 61) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Performance**
> - **build** cold `graphify update` is faster (about 1.4x on the repos measured) with byte-identical `graph.json`: each source file is read once per build, each Python file is parsed once, Python symbol-resolution facts fan out to a worker pool on large corpora, the networkx-Louvain fallback uses an exact integer port, and the garbage collector is frozen during the graph phases (#5698, thanks @nothariharan). A networkx < 3.7 guard keeps the Louvain port's output identical to stock networkx on every supported interpreter.
> - **export** the `to_json` sort key reuses a prebuilt JSON encoder (#5702) and `_obsidian_safe_stem` precompiles its regexes (#5664). Thanks @Gaurav-meena95.
> **Extractor fixes**
> - **typescript** a call resolves through a purely-local function alias (`const log = debug; log()`), failing closed on reassignment, shadowing and redeclaration (#5659, thanks @Komorebi-GZM); a generic type parameter (`class Box<T>`) is no longer emitted as a spurious type reference (#5689, thanks @m3lonxd).
> …

### [v0.9.124](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.124)
<sub>2026-11-30 · 7d ago</sub>

> Extractor accuracy across Swift, Apex, Python, TypeScript and Bash, a new GitHub Actions surface, incremental-extraction correctness, and a batch of export/report hardening and performance work, landed from twenty-eight community pull requests. The Swift, Apex, Python, Bash and GitHub Actions changes alter extraction output, so the AST cache schema bumps (59 to 60) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **yaml** GitHub Actions workflow `run:` steps are parsed as bash, so a step that invokes a repo script or `source`s a file gets the same call and import edges a real script would, with `${{ }}` expressions neutralized and non-bash shells, windows runners and composite default steps skipped (#5603, thanks @m3lonxd).
> - **detect** Smarty `.tpl` templates are classified as documents (#5625, thanks @azizur100389).
> - **html** the community legend remembers its drag and arrow-key order, persisted per page (#5624, thanks @azizur100389).
> - **install** MiniMax Code is available as an install platform (#5642, thanks @SaladDay).
> …

### [v0.9.123](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.123)
<sub>2026-11-28 · 8d ago</sub>

> TypeScript, C++ and Bash extractor accuracy, incremental-extraction correctness, several new surfaces (an import-cycles tool, native plugin manifests, sharded semantic cache), and robustness/perf work across thirty community pull requests. The TypeScript, C++ and Bash changes alter extraction output, so the AST cache schema bumps (58 to 59) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **cli,mcp** import cycles are exposed via `graphify cycles` and an `import_cycles` MCP tool, reported shortest-first (#5513 thanks @Gaurav-meena95, ordering #5487 thanks @azizur100389).
> - **plugins** native Claude Code and Codex plugin manifests are shipped (additive; a `sync_plugin_manifests.py` keeps the version pin in step) (#5509, thanks @Gaurav-meena95).
> - **cache** semantic cache entries are sharded by hash prefix for faster lookup on large graphs; keys and values are unchanged (storage layout only, no rebuild) (#5503, thanks @azizur100389).
> - **claude-cli** `GRAPHIFY_CLAUDE_CLI_ARGS` passes extra arguments through to Claude (#5502, thanks @azizur100389).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Merge pull request #5859 from nothariharan/docs/contributing-analyze-…](https://github.com/Graphify-Labs/graphify/commit/da1245e367935c31d41d6ec99d9d9b6f6f213134) | safishamsi |
| 2026-12-06 | [Merge pull request #5860 from nothariharan/docs/translations-apt-python3](https://github.com/Graphify-Labs/graphify/commit/df0f6d3acc9774174fade858f42a79027a7663ed) | safishamsi |
| 2026-12-06 | [Merge pull request #5868 from nothariharan/docs/docker-mcp-toolkit-link](https://github.com/Graphify-Labs/graphify/commit/37c340b6b8aaba68367e11594bb161fb49886307) | safishamsi |
| 2026-12-06 | [Merge pull request #5869 from nothariharan/docs/how-it-works-concept-…](https://github.com/Graphify-Labs/graphify/commit/42b845b8b47034f0d7c088b99e3793c664391583) | safishamsi |
| 2026-12-06 | [docs(how-it-works): list concept among the node file types](https://github.com/Graphify-Labs/graphify/commit/ca3449a15264697e8dea76da8016bd0c665dc7d4) | nothariharan |
| 2026-12-06 | [docs(docker): point the MCP Toolkit link at Docker's current page](https://github.com/Graphify-Labs/graphify/commit/5d4f1686b5d1c073ba142c07a7cc720ee79be212) | nothariharan |
| 2026-12-06 | [docs(translations): install python3, not python3.12, on Ubuntu/Debian](https://github.com/Graphify-Labs/graphify/commit/27a304286b69bd57e2a47406c447a4cc9c74263a) | nothariharan |
| 2026-12-06 | [docs(contributing): drop the analyze() step that does not exist](https://github.com/Graphify-Labs/graphify/commit/d314cf9922a601c158d0f898cc1e1d44734d8aec) | nothariharan |
| 2026-12-05 | [chore(release): 0.9.127 — schema 63, terse lookup commands + 25 commu…](https://github.com/Graphify-Labs/graphify/commit/0d369afe6710eb9dd22366fcca1ee28024083235) | safishamsi |
| 2026-12-05 | [perf(watch): memoize per-source lookups in the incremental-partner sc…](https://github.com/Graphify-Labs/graphify/commit/839d8db1e3fd857707f3e1be4838a377560bb792) | Max17190 |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
