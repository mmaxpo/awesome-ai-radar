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
| ⭐ **Stars** | 166.9k |
| 🍴 **Forks** | 16.1k |
| 🐞 **Open issues + PRs** | [2.1k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.138](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.138) — 2026-12-29 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 41.5 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.138](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.138) — graphify 0.9.138
<sub>2026-12-29 · today</sub>

> Call-binding accuracy fixes across several languages, a path-traversal fix in the terse CLI commands, and a bitemporal history correctness fix. The C#, PHP, Swift, Ruby, Kotlin, Java, Scala, C++, and Python changes alter AST-cached extraction output, so the AST cache schema is bumped (72 to 73) and cached extractions for those languages re-run on the first build after upgrading.
> **Security**
> - **terse** `graphify def` and `graphify chain` read a node's source line by joining the node's `source_file` field to the graph root with no confinement check, so a crafted or shared `graph.json` pointing at `../`, an absolute path, or an in-root symlink could make the command print the contents of files outside the graph root. The read now goes through the same `_resolve_inside` confinement helper the section reader uses, which resolves the path (normalizing `..` and following symlinks) and refuses anything that lands outside the root, while legitimate in-root reads are unaffected. #6379. Thanks @Ayushdevo.
> **Call graph**
> - **csharp** A same-file `new Type()` or `new Ns.Type()` bound to whichever same-named type was declared last in the file, ignoring namespaces, because the lookup used a file-wide bare-name map. It now binds to the type in scope for the caller's namespace (walking outward and failing closed when ambiguous), and qualified `new Ns.Type()` matches the full path. #6373. Thanks @Gaurav-meena95.
> - **php** A bare `foo()` call could bind to a same-named class method, and a later-defined method could shadow a real free function. PHP is now excluded from method binding for bare calls on both the in-file and cross-file paths, so a bare call reaches only a free function while `$obj->foo()` and `Class::foo()` still bind to the method. #6374. Thanks @Gaurav-meena95.
> …

### [v0.9.137](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.137) — v0.9.137 — Blood AST extractor and constructor call edges
<sub>2026-12-28 · 2d ago</sub>

> Upgrades the Blood extractor to a real tree-sitter AST pass behind an optional dependency, and points construction call edges at the constructor in five more languages. Cached extractions for affected files re-run on the first build after upgrading (the AST cache is namespaced by version); no schema bump.
> **Blood**
> - `.blood` now parses with the [tree-sitter-blood](https://github.com/Graphify-Labs/tree-sitter-blood) grammar when the optional `graphifyy[blood]` dependency is installed, falling back to the regex extractor otherwise (default install unchanged, no C toolchain). The AST path emits the same schema but is materially more accurate: methods inside `impl`/`service`/`layer`/`bundle` bodies, calls inside string interpolation, enum variants, `implements` edges, and bodies attached to trailing `requires` clauses. Against the full ~6,500-file Blood tree it adds ~3,800 method edges, ~6,100 enum-variant edges, and ~1,700 resolved calls over the regex pass.
> - Dotted calls now resolve where unambiguous: function-on-type (`Cart.new()`) binds to the type's method, full-path (`std.num.by_key()`) binds to the free function in that namespace, and value-method calls (`cart.total()`) are left unresolved. Calls with explicit type arguments are seen and dispatched.
> **Call graph**
> - A construction call in Python, JavaScript, TypeScript, PHP, and Ruby now links to the class's constructor (`__init__`, `constructor`, `__construct`, `initialize`) when the class defines one, matching Java and C#, instead of stopping at the class node. Falls back to the class when none exists. Applies on incremental rebuilds as well as full builds.
> …

### [v0.9.136](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.136) — v0.9.136 — Bitemporal history layer
<sub>2026-12-27 · 2d ago</sub>

> **Bitemporal history layer**
> graphify can now keep an append-only **bitemporal history** beside `graph.json` so you can query the graph over time. Add `--history` and every rebuild folds into `graphify-out/history.json`, across three independent axes — **valid time**, **transaction time**, and **git commit** — and facts are never deleted (a symbol or edge that disappears has its interval closed; every prior version stays queryable).
> - `graphify history as-of <ISO>` / `at-commit <sha>` — reconstruct the graph as it was at any instant or commit. The commit-ordinal axis stays correct even when commit dates collide or arrive out of order.
> - `graphify history cite <selector> [--at-commit <sha>]` — the source lines backing a fact, read from the working tree or, with `--at-commit`, that commit's git blob. No source text is stored.
> - `graphify history neighbors <id>` / `timeline` / `stats` / `ingest` — subset and version queries with declared conflict policies.
> - `graphify history export-sqlite <db>` + `as-of`/`at-commit`/`neighbors --store` — an indexed store for histories too large to hold in memory; a subset neighbors query runs ~44x faster with far less peak memory, reconstructing identically to the JSON log.
> …

### [v0.9.135](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.135)
<sub>2026-12-27 · 2d ago</sub>

> **0.9.135**
> Adds **Blood** as a new extractable language.
> graphify now indexes [Blood](https://github.com/anomalyco/blood) source (`.blood`) — Anomaly's Rust-like systems language (compile-time memory safety, no GC, no lifetime syntax). The extractor emits nodes for functions, methods, structs, enums (with a `case_of` edge per variant), traits, type aliases, consts, `service`/`layer`/`bundle` declarations and `test`/`prop` blocks; `contains`/`method`/`case_of` structure edges; an `implements` edge for `impl Trait for Type`; and `calls` edges for same-file calls, with member and full-path calls (`obj.m()`, `std.sys.Fs.open()`) reported for cross-file resolution.
> It handles the forms that appear across the full Blood source tree:
> - **namespace-qualified declarations** — `fn std.Ordering.then` is a method on `Ordering`, `fn std.num.by_key` a free function, `pub enum std.Option` the type `Option`;
> - **raw identifiers** — `std.r#test.Asserts` is `std.test.Asserts`, and the escaped keyword is not read as an item;
> …

### [v0.9.134](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.134) — 0.9.134
<sub>2026-12-26 · 3d ago</sub>

> A new-language receiver-resolution wave plus a set of incremental/watch correctness fixes. The Scala, Ruby, Zig, Dart, OCaml, PowerShell and Rust extractor changes alter extraction output, so the AST cache schema bumps (71 to 72) and those inputs re-extract on the first build after upgrading; the bare JS/TS call fix also re-extracts cached Astro files. The remaining incremental/watch fixes need no rebuild.
> **New-language call resolution**
> - **scala** a member call binds by the receiver's declared type instead of by name alone, so `repo.save()` no longer records a self-call; an untyped or ambiguous receiver emits no edge (#6338, thanks @aryanbonigala).
> - **ruby** a member call binds by the receiver's class rather than by name, and `self.class.m()` resolves to a singleton method; an untyped or ambiguous receiver emits no edge (#6319, thanks @aryanbonigala).
> - **zig** a dotted method call binds to its receiver's type instead of the first same-named method, so `Lexer.init()` and `std.heap.ArenaAllocator.init()` no longer bind to `Parser.init`; an external or unknown receiver fabricates no local edge, and same-named nested types stay distinct (#6315, thanks @Ayushraj06-bit).
> - **rust** a method call on a chained field receiver (`Builder::new().build().run()`, `self.helper().ping()`) resolves through its return type and fails closed when the type is unresolved (#6311, thanks @Gaurav-meena95).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [Merge pull request #6415 from Graphify-Labs/fix/history-batch](https://github.com/Graphify-Labs/graphify/commit/5e47ba759087462481ac1903a94134d394b83c48) | TPAteeq |
| 2026-12-29 | [docs(changelog): say what older histories and stores need](https://github.com/Graphify-Labs/graphify/commit/e47bca84cace2dc7cb7a5889541eda1aeefbcefa) | TPAteeq |
| 2026-12-29 | [chore: bump version to 0.9.139 and sync plugin manifests](https://github.com/Graphify-Labs/graphify/commit/62986d70884135f0cfc15c6a4796a57bb9216fc5) | TPAteeq |
| 2026-12-29 | [docs(changelog): 0.9.139](https://github.com/Graphify-Labs/graphify/commit/68e279ea88560e593dde86acdc7fc6528fcb1512) | TPAteeq |
| 2026-12-29 | [Merge #6385](https://github.com/Graphify-Labs/graphify/commit/54dafca66707f46077bfc0a1cbfc7d517a5144e0) | TPAteeq |
| 2026-12-29 | [Merge #6406](https://github.com/Graphify-Labs/graphify/commit/66666ad49592f070044eaf9e9d9f09f499e0b24b) | TPAteeq |
| 2026-12-29 | [Merge #6405](https://github.com/Graphify-Labs/graphify/commit/a398db74d0e204833febe0b25f2d3c25085d4bca) | TPAteeq |
| 2026-12-29 | [Merge #6384](https://github.com/Graphify-Labs/graphify/commit/813a5396f279087a40f474215eab6a6d7862a794) | TPAteeq |
| 2026-12-29 | [chore: sync plugin manifests to 0.9.138](https://github.com/Graphify-Labs/graphify/commit/e235b99993c606bdf8af904784fb4562b80e2d79) | safishamsi |
| 2026-12-29 | [chore: bump version to 0.9.138](https://github.com/Graphify-Labs/graphify/commit/978cd21b80b090c1139b202c10f3373ff6ba7ffc) | safishamsi |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
