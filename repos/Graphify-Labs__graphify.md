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
| ⭐ **Stars** | 157.3k |
| 🍴 **Forks** | 15.1k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-12-03 (yesterday) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.126](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.126) — 2026-12-03 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 38.2 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.126](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.126)
<sub>2026-12-03 · yesterday</sub>

> Legacy-language resolution (Java interface dispatch, VB.NET cross-file calls), generic-type-parameter accuracy for Dart and Rust, more TypeScript and incremental-extraction correctness, and a batch of same-output performance work, from twenty community pull requests. The Dart, Rust, Java, VB.NET and TypeScript extractor changes alter extraction output, so the AST cache schema bumps (61 to 62) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Extractor fixes**
> - **java** an interface method call additively dispatches to its implementers, arity-matched and constructor-excluded, matching the C#/Kotlin/Go/Swift dispatch passes (#5323, thanks @livingforelvis).
> - **vbnet** a call resolves cross-file to a Module member, a typed local's member, or a C# static, fail-closed on ambiguity, with a cross-language guard so a bare C# name never falsely reaches a VB Module member (#4573, thanks @Deepjyoti-Sarmah).
> - **dart** a generic type parameter (`class Box<T extends Base>`) is no longer emitted as a spurious type reference (#5683, thanks @m3lonxd).
> - **rust** a generic type parameter (`struct Box<T: Trait>`, including associated items under an `impl`/`trait`) is skipped when collecting type references, leaving lifetimes and const generics alone (#5680, thanks @Max17190).
> …

### [v0.9.125](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.125)
<sub>2026-12-02 · 3d ago</sub>

> A faster cold build with byte-identical output, two TypeScript/incremental resolution reworks, generic-type-parameter accuracy, and a wide robustness pass that hardens the export, report, serve and post-processing paths against malformed graph data. The TypeScript and Python generic-parameter changes alter extraction output, so the AST cache schema bumps (60 to 61) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Performance**
> - **build** cold `graphify update` is faster (about 1.4x on the repos measured) with byte-identical `graph.json`: each source file is read once per build, each Python file is parsed once, Python symbol-resolution facts fan out to a worker pool on large corpora, the networkx-Louvain fallback uses an exact integer port, and the garbage collector is frozen during the graph phases (#5698, thanks @nothariharan). A networkx < 3.7 guard keeps the Louvain port's output identical to stock networkx on every supported interpreter.
> - **export** the `to_json` sort key reuses a prebuilt JSON encoder (#5702) and `_obsidian_safe_stem` precompiles its regexes (#5664). Thanks @Gaurav-meena95.
> **Extractor fixes**
> - **typescript** a call resolves through a purely-local function alias (`const log = debug; log()`), failing closed on reassignment, shadowing and redeclaration (#5659, thanks @Komorebi-GZM); a generic type parameter (`class Box<T>`) is no longer emitted as a spurious type reference (#5689, thanks @m3lonxd).
> …

### [v0.9.124](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.124)
<sub>2026-11-30 · 4d ago</sub>

> Extractor accuracy across Swift, Apex, Python, TypeScript and Bash, a new GitHub Actions surface, incremental-extraction correctness, and a batch of export/report hardening and performance work, landed from twenty-eight community pull requests. The Swift, Apex, Python, Bash and GitHub Actions changes alter extraction output, so the AST cache schema bumps (59 to 60) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **yaml** GitHub Actions workflow `run:` steps are parsed as bash, so a step that invokes a repo script or `source`s a file gets the same call and import edges a real script would, with `${{ }}` expressions neutralized and non-bash shells, windows runners and composite default steps skipped (#5603, thanks @m3lonxd).
> - **detect** Smarty `.tpl` templates are classified as documents (#5625, thanks @azizur100389).
> - **html** the community legend remembers its drag and arrow-key order, persisted per page (#5624, thanks @azizur100389).
> - **install** MiniMax Code is available as an install platform (#5642, thanks @SaladDay).
> …

### [v0.9.123](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.123)
<sub>2026-11-28 · 6d ago</sub>

> TypeScript, C++ and Bash extractor accuracy, incremental-extraction correctness, several new surfaces (an import-cycles tool, native plugin manifests, sharded semantic cache), and robustness/perf work across thirty community pull requests. The TypeScript, C++ and Bash changes alter extraction output, so the AST cache schema bumps (58 to 59) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **cli,mcp** import cycles are exposed via `graphify cycles` and an `import_cycles` MCP tool, reported shortest-first (#5513 thanks @Gaurav-meena95, ordering #5487 thanks @azizur100389).
> - **plugins** native Claude Code and Codex plugin manifests are shipped (additive; a `sync_plugin_manifests.py` keeps the version pin in step) (#5509, thanks @Gaurav-meena95).
> - **cache** semantic cache entries are sharded by hash prefix for faster lookup on large graphs; keys and values are unchanged (storage layout only, no rebuild) (#5503, thanks @azizur100389).
> - **claude-cli** `GRAPHIFY_CLAUDE_CLI_ARGS` passes extra arguments through to Claude (#5502, thanks @azizur100389).
> …

### [v0.9.122](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.122)
<sub>2026-11-28 · 7d ago</sub>

> A new Shopify/Liquid theme extractor, TypeScript and C++ extractor accuracy, incremental-extraction correctness (two silent-corruption/data-loss fixes), and a batch of robustness and performance work across sixteen community pull requests. The TypeScript, C++, Markdown and Shopify-theme changes alter extraction output, so the AST cache schema bumps (57 to 58) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **shopify** a Shopify theme is turned into a graph: the Liquid extractor reads `.liquid` templates and their `render`/`include`/section references, `templates/*.json` wires sections to blocks, and CSS classes, settings, custom elements and metafields are linked. Pure-stdlib scanners (no new dependencies), gated to a theme root (`layout/theme.liquid`) so non-theme `.css`/`.json` files are unaffected (#5553, #5554, #5555, #5557, thanks @dalexhd).
> **Extractor fixes**
> - **typescript** a named object type alias extracts its direct function-typed properties (`type Port = { cb: () => void }`) as members alongside method signatures, kept out of bare-call/module lookup (#5525, thanks @rvitaliy).
> - **typescript** a call through a local `const` bound to an explicitly-typed parameter property (`const a = ports.authority; a.m()`) resolves to the property type's exact method, including through closures, fail-closed on unknown/ambiguous/reassigned receivers (#5529, thanks @rvitaliy).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [chore(release): 0.9.126 — schema 62, 20 community PRs](https://github.com/Graphify-Labs/graphify/commit/32836e2b92d7e5e65f709f6d920e4c13af5e59f6) | safishamsi |
| 2026-12-03 | [fix(rust): index Rust file nodes by path once per rewiring pass (#5711)](https://github.com/Graphify-Labs/graphify/commit/d046816c5379fd55f014775bd9d2aab6930d3772) | Deepjyoti-Sarmah |
| 2026-12-03 | [Perf: index AST file labels during mention deduplication](https://github.com/Graphify-Labs/graphify/commit/308680175c93626de62788bbfba631524c713e54) | sdivyanshu90 |
| 2026-12-03 | [perf(analyze): vectorize sampled betweenness with numpy, same bits](https://github.com/Graphify-Labs/graphify/commit/f05a8326bf8bd2e17dd18f996e5a51d9ee393098) | Max17190 |
| 2026-12-03 | [chore(schema): bump 61->62 for Dart/Rust/Java/VB.NET/TS extractor cha…](https://github.com/Graphify-Labs/graphify/commit/c076e056b9b8345a29c3b799dd5d4ccca5aa24c3) | safishamsi |
| 2026-12-03 | [feat(java): dispatch interface method calls to their implementers (#5…](https://github.com/Graphify-Labs/graphify/commit/554d23c83ccd533c50dbaaffe455c269d0919b1c) | livingforelvis |
| 2026-12-03 | [fix(vbnet): resolve cross-file calls to Module members, typed locals …](https://github.com/Graphify-Labs/graphify/commit/8d42c6194893e4b169104e277fec1d3975d5d6fa) | Deepjyoti-Sarmah |
| 2026-12-03 | [fix(typescript): resolve calls through optional typed properties (#5655)](https://github.com/Graphify-Labs/graphify/commit/3f072acc1b3838512177532b5c0b425af081e8a8) | rvitaliy |
| 2026-12-03 | [fix(csharp): resolve nested type names; keep new X() calls (#5249)](https://github.com/Graphify-Labs/graphify/commit/36ec491135989f3a12500301a7b74ae641e55128) | JensD-git |
| 2026-12-03 | [fix(rust): skip generic type parameters when collecting type referenc…](https://github.com/Graphify-Labs/graphify/commit/ad53de2ef7d5e5ec00eff1f5c993064fbb190073) | Max17190 |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
