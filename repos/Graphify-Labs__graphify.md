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
| ⭐ **Stars** | 156.4k |
| 🍴 **Forks** | 15.0k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.125](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.125) — 2026-12-02 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 38.1 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.125](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.125)
<sub>2026-12-02 · today</sub>

> A faster cold build with byte-identical output, two TypeScript/incremental resolution reworks, generic-type-parameter accuracy, and a wide robustness pass that hardens the export, report, serve and post-processing paths against malformed graph data. The TypeScript and Python generic-parameter changes alter extraction output, so the AST cache schema bumps (60 to 61) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Performance**
> - **build** cold `graphify update` is faster (about 1.4x on the repos measured) with byte-identical `graph.json`: each source file is read once per build, each Python file is parsed once, Python symbol-resolution facts fan out to a worker pool on large corpora, the networkx-Louvain fallback uses an exact integer port, and the garbage collector is frozen during the graph phases (#5698, thanks @nothariharan). A networkx < 3.7 guard keeps the Louvain port's output identical to stock networkx on every supported interpreter.
> - **export** the `to_json` sort key reuses a prebuilt JSON encoder (#5702) and `_obsidian_safe_stem` precompiles its regexes (#5664). Thanks @Gaurav-meena95.
> **Extractor fixes**
> - **typescript** a call resolves through a purely-local function alias (`const log = debug; log()`), failing closed on reassignment, shadowing and redeclaration (#5659, thanks @Komorebi-GZM); a generic type parameter (`class Box<T>`) is no longer emitted as a spurious type reference (#5689, thanks @m3lonxd).
> …

### [v0.9.124](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.124)
<sub>2026-11-30 · 2d ago</sub>

> Extractor accuracy across Swift, Apex, Python, TypeScript and Bash, a new GitHub Actions surface, incremental-extraction correctness, and a batch of export/report hardening and performance work, landed from twenty-eight community pull requests. The Swift, Apex, Python, Bash and GitHub Actions changes alter extraction output, so the AST cache schema bumps (59 to 60) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **yaml** GitHub Actions workflow `run:` steps are parsed as bash, so a step that invokes a repo script or `source`s a file gets the same call and import edges a real script would, with `${{ }}` expressions neutralized and non-bash shells, windows runners and composite default steps skipped (#5603, thanks @m3lonxd).
> - **detect** Smarty `.tpl` templates are classified as documents (#5625, thanks @azizur100389).
> - **html** the community legend remembers its drag and arrow-key order, persisted per page (#5624, thanks @azizur100389).
> - **install** MiniMax Code is available as an install platform (#5642, thanks @SaladDay).
> …

### [v0.9.123](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.123)
<sub>2026-11-28 · 4d ago</sub>

> TypeScript, C++ and Bash extractor accuracy, incremental-extraction correctness, several new surfaces (an import-cycles tool, native plugin manifests, sharded semantic cache), and robustness/perf work across thirty community pull requests. The TypeScript, C++ and Bash changes alter extraction output, so the AST cache schema bumps (58 to 59) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **cli,mcp** import cycles are exposed via `graphify cycles` and an `import_cycles` MCP tool, reported shortest-first (#5513 thanks @Gaurav-meena95, ordering #5487 thanks @azizur100389).
> - **plugins** native Claude Code and Codex plugin manifests are shipped (additive; a `sync_plugin_manifests.py` keeps the version pin in step) (#5509, thanks @Gaurav-meena95).
> - **cache** semantic cache entries are sharded by hash prefix for faster lookup on large graphs; keys and values are unchanged (storage layout only, no rebuild) (#5503, thanks @azizur100389).
> - **claude-cli** `GRAPHIFY_CLAUDE_CLI_ARGS` passes extra arguments through to Claude (#5502, thanks @azizur100389).
> …

### [v0.9.122](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.122)
<sub>2026-11-28 · 5d ago</sub>

> A new Shopify/Liquid theme extractor, TypeScript and C++ extractor accuracy, incremental-extraction correctness (two silent-corruption/data-loss fixes), and a batch of robustness and performance work across sixteen community pull requests. The TypeScript, C++, Markdown and Shopify-theme changes alter extraction output, so the AST cache schema bumps (57 to 58) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **shopify** a Shopify theme is turned into a graph: the Liquid extractor reads `.liquid` templates and their `render`/`include`/section references, `templates/*.json` wires sections to blocks, and CSS classes, settings, custom elements and metafields are linked. Pure-stdlib scanners (no new dependencies), gated to a theme root (`layout/theme.liquid`) so non-theme `.css`/`.json` files are unaffected (#5553, #5554, #5555, #5557, thanks @dalexhd).
> **Extractor fixes**
> - **typescript** a named object type alias extracts its direct function-typed properties (`type Port = { cb: () => void }`) as members alongside method signatures, kept out of bare-call/module lookup (#5525, thanks @rvitaliy).
> - **typescript** a call through a local `const` bound to an explicitly-typed parameter property (`const a = ports.authority; a.m()`) resolves to the property type's exact method, including through closures, fail-closed on unknown/ambiguous/reassigned receivers (#5529, thanks @rvitaliy).
> …

### [v0.9.121](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.121)
<sub>2026-11-26 · 6d ago</sub>

> A large batch across community pull requests: extractor accuracy (C#, TypeScript, Rust, COBOL, Python), node-id and edge correctness on incremental rebuilds, a self-contained Canvas renderer for large graphs, and a wave of byte-identical performance work. The C#, TypeScript, Rust, COBOL and Python changes alter node/edge output, so the AST cache schema bumps (56 to 57) and those languages re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **serve/viz** `graph.html` gains a self-contained Canvas 2D renderer for large graphs: above the vis-network comfort threshold (and within `--node-limit`/`GRAPHIFY_VIZ_NODE_LIMIT`) it emits a deterministic, community-packed Canvas view with viewport culling and sparse labels at low zoom, embedded as a base64 payload with no external scripts. Small graphs keep the existing vis-network output (#5521, thanks @GwungTz).
> **Extractor fixes**
> - **csharp** a call through a namespace-qualified receiver (`Acme.Audio.Mixer.Instance.Play()`, `Acme.Audio.Mixer.Reset()`, or a `var m = Acme.Audio.Mixer.Instance; m.Play()` chain, plus null-conditional forms) resolves through the named type the same way the short name under `using` already did, binding the exact namespace and failing closed on an unknown or ambiguous path (#5473, thanks @aliyapici).
> - **typescript** a named object type alias (`type Port = { read(): number }`, including an unqualified `Readonly<{...}>`) retains its method signatures as method nodes so a typed-receiver call resolves to them, while the signatures stay out of bare-call, static-call and module-symbol lookup (#5455, thanks @rvitaliy).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [chore(release): 0.9.125 — schema 61, 20 community PRs](https://github.com/Graphify-Labs/graphify/commit/9d5aaf128f36a4b58fdff617434b3fb114dbbd19) | safishamsi |
| 2026-12-02 | [fix(cluster): coerce numeric-string edge weights before the Louvain f…](https://github.com/Graphify-Labs/graphify/commit/16b10d99c62b4c455b66c7c5a6a7d4cddbe5eacd) | safishamsi |
| 2026-12-02 | [fix(cluster): guard null, non-numeric, and non-finite edge weights in…](https://github.com/Graphify-Labs/graphify/commit/3eb6785abb27e6d310a8fab893c06efcb0d2c39d) | m3lonxd |
| 2026-12-02 | [chore(schema): bump 60->61 for TS/Python generic type-parameter skip …](https://github.com/Graphify-Labs/graphify/commit/3b94d2c9cffb38f69daf83aa1c3682284d7b20c5) | safishamsi |
| 2026-12-02 | [fix(python): skip PEP 695 generic type parameters when collecting typ…](https://github.com/Graphify-Labs/graphify/commit/c341a42f4600a88af5525dbdf4445da9338358ab) | m3lonxd |
| 2026-12-02 | [fix(typescript): skip generic type parameters when collecting type re…](https://github.com/Graphify-Labs/graphify/commit/2360070c095f6b1cd60c0651d68941d53cd9c1b8) | m3lonxd |
| 2026-12-02 | [fix(typescript): resolve calls through local function aliases via sco…](https://github.com/Graphify-Labs/graphify/commit/3532f01eca9e06c008e3ade978d7b3481218d028) | Komorebi-GZM |
| 2026-12-02 | [perf(export): reuse prebuilt JSONEncoder in to_json sort key](https://github.com/Graphify-Labs/graphify/commit/e56526f859169fcb7ad0de46c2d257479ea6477b) | Gaurav-meena95 |
| 2026-12-02 | [fix(export): sanitize non-finite floats to null in to_json](https://github.com/Graphify-Labs/graphify/commit/546e62c97d34f595a1f3c779a51b09ce6c49616e) | m3lonxd |
| 2026-12-02 | [fix(report): preserve falsy zero hyperedge id when label is absent (#…](https://github.com/Graphify-Labs/graphify/commit/6213d2c193a1043da9af0ef30e67646ba3e2a2a4) | Gaurav-meena95 |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
