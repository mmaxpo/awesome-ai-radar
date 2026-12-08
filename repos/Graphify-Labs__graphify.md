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
| ⭐ **Stars** | 158.5k |
| 🍴 **Forks** | 15.3k |
| 🐞 **Open issues + PRs** | [1.9k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.128](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.128) — 2026-12-07 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 38.6 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.128](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.128)
<sub>2026-12-07 · today</sub>

> Follow-ups to the new terse lookup commands (a Windows-path fix for the `callers` rg cross-check), Go and Python extractor accuracy, incremental-extraction correctness, and same-output performance work. The Python `@overload` and Go vendored-package/blank-function changes alter extraction output, so the AST cache schema bumps (63 to 65) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Terse command fixes**
> - **terse** the `callers` rg cross-check now handles Windows drive paths and colons in file paths, normalizing both the rg hits and the graph's own call sites so a known caller is never mis-reported as a graph-miss (#5863, thanks @samyyy2311), and runs over the target's whole language family so a cross-extension caller is no longer hidden (#5848, thanks @imsoumya18). The commands are documented in the README (#5885, thanks @Gaurav-meena95).
> - **cli** `--graph=PATH` (the equals form) is honored in `query`, `path` and `explain` (#5898, thanks @StuartMVG).
> **Extractor fixes**
> - **python** an `@overload`-ed function or method is located at its implementation rather than the first `@overload` stub (#5892, thanks @hementhu).
> …

### [v0.9.127](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.127)
<sub>2026-12-05 · 2d ago</sub>

> A new set of terse `file:line` lookup commands (with agent instructions that route precise lookups to them), plus twenty-five community pull requests across extractor accuracy, incremental correctness, same-output performance, and robustness. The C++, bash, JavaScript, Python, Dart and Rust extractor changes alter extraction output, so the AST cache schema bumps (62 to 63) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **cli** new terse lookup subcommands that return `file:line` answers in tens of tokens, a cheaper alternative to `graphify query` for precise structural lookups: `graphify def/callers/callees/chain/importers/tests/outline`. `callers` runs an rg cross-check and reports the call sites the graph has no edge for, so a lookup never silently under-reports. The install templates and skill now route precise lookups to these commands and keep `query` for broad "how does this feature span files" questions.
> **Extractor fixes**
> - **cpp** a project-qualified type reference (`ns::Clock::duration`) binds only to a matching definition instead of over-binding onto an unrelated same-named symbol (#5776, thanks @ishyverma).
> - **bash** a `source` resolves through a variable a loaded file itself sets, last-load-wins and fail-closed on unknown bases (#5775, thanks @ishyverma).
> …

### [v0.9.126](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.126)
<sub>2026-12-03 · 4d ago</sub>

> Legacy-language resolution (Java interface dispatch, VB.NET cross-file calls), generic-type-parameter accuracy for Dart and Rust, more TypeScript and incremental-extraction correctness, and a batch of same-output performance work, from twenty community pull requests. The Dart, Rust, Java, VB.NET and TypeScript extractor changes alter extraction output, so the AST cache schema bumps (61 to 62) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Extractor fixes**
> - **java** an interface method call additively dispatches to its implementers, arity-matched and constructor-excluded, matching the C#/Kotlin/Go/Swift dispatch passes (#5323, thanks @livingforelvis).
> - **vbnet** a call resolves cross-file to a Module member, a typed local's member, or a C# static, fail-closed on ambiguity, with a cross-language guard so a bare C# name never falsely reaches a VB Module member (#4573, thanks @Deepjyoti-Sarmah).
> - **dart** a generic type parameter (`class Box<T extends Base>`) is no longer emitted as a spurious type reference (#5683, thanks @m3lonxd).
> - **rust** a generic type parameter (`struct Box<T: Trait>`, including associated items under an `impl`/`trait`) is skipped when collecting type references, leaving lifetimes and const generics alone (#5680, thanks @Max17190).
> …

### [v0.9.125](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.125)
<sub>2026-12-02 · 6d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [chore(release): 0.9.128 — schema 65, terse fixes + 14 community PRs](https://github.com/Graphify-Labs/graphify/commit/b2d70c5cfb1c125f26d323da933844a23802487d) | safishamsi |
| 2026-12-07 | [chore(schema): bump 64->65 for Go vendored-package and blank-func ext…](https://github.com/Graphify-Labs/graphify/commit/8d4e63ba74f6c9e0eb111a50ea1e0b2c754d1a1b) | safishamsi |
| 2026-12-07 | [fix(incremental): keep a definition over a same-id copy](https://github.com/Graphify-Labs/graphify/commit/5c5fbe0bef2729033984766a23dbe6d60783334e) | Max17190 |
| 2026-12-07 | [fix(incremental): find collision partners for files the widening adds](https://github.com/Graphify-Labs/graphify/commit/9e1ea4f08c0446b21f93db9e47b3953119aadbe4) | Max17190 |
| 2026-12-07 | [fix(incremental): hand Go embeds to the resolver context](https://github.com/Graphify-Labs/graphify/commit/c4aa764652617364df319f30c384defb8f9a9a5a) | Max17190 |
| 2026-12-07 | [fix(go): keep the file node when a file declares func _()](https://github.com/Graphify-Labs/graphify/commit/b92216fb288e6a51b90eeb28988c3d91445352db) | Max17190 |
| 2026-12-07 | [fix(go): resolve vendored packages by their import path](https://github.com/Graphify-Labs/graphify/commit/1310f9e8b636ea5ded519c549b80295380bde21e) | Max17190 |
| 2026-12-07 | [fix(go): match imported types against Go declarations only](https://github.com/Graphify-Labs/graphify/commit/8cb8b5c157fc47fa23035fc064e9ee0b90924d39) | Max17190 |
| 2026-12-07 | [perf(labels): index previous community members once when checking sav…](https://github.com/Graphify-Labs/graphify/commit/171461983ee779d53c116212706912b90278818e) | Max17190 |
| 2026-12-07 | [perf(watch): skip Markdown link reconcile when no Markdown was re-ext…](https://github.com/Graphify-Labs/graphify/commit/71699890035b6f2c8d938acc2498596c158db123) | Max17190 |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
