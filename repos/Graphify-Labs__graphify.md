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
| ⭐ **Stars** | 166.3k |
| 🍴 **Forks** | 16.1k |
| 🐞 **Open issues + PRs** | [2.1k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.137](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.137) — 2026-12-28 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 40.7 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.137](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.137) — v0.9.137 — Blood AST extractor and constructor call edges
<sub>2026-12-28 · yesterday</sub>

> Upgrades the Blood extractor to a real tree-sitter AST pass behind an optional dependency, and points construction call edges at the constructor in five more languages. Cached extractions for affected files re-run on the first build after upgrading (the AST cache is namespaced by version); no schema bump.
> **Blood**
> - `.blood` now parses with the [tree-sitter-blood](https://github.com/Graphify-Labs/tree-sitter-blood) grammar when the optional `graphifyy[blood]` dependency is installed, falling back to the regex extractor otherwise (default install unchanged, no C toolchain). The AST path emits the same schema but is materially more accurate: methods inside `impl`/`service`/`layer`/`bundle` bodies, calls inside string interpolation, enum variants, `implements` edges, and bodies attached to trailing `requires` clauses. Against the full ~6,500-file Blood tree it adds ~3,800 method edges, ~6,100 enum-variant edges, and ~1,700 resolved calls over the regex pass.
> - Dotted calls now resolve where unambiguous: function-on-type (`Cart.new()`) binds to the type's method, full-path (`std.num.by_key()`) binds to the free function in that namespace, and value-method calls (`cart.total()`) are left unresolved. Calls with explicit type arguments are seen and dispatched.
> **Call graph**
> - A construction call in Python, JavaScript, TypeScript, PHP, and Ruby now links to the class's constructor (`__init__`, `constructor`, `__construct`, `initialize`) when the class defines one, matching Java and C#, instead of stopping at the class node. Falls back to the class when none exists. Applies on incremental rebuilds as well as full builds.
> …

### [v0.9.136](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.136) — v0.9.136 — Bitemporal history layer
<sub>2026-12-27 · yesterday</sub>

> **Bitemporal history layer**
> graphify can now keep an append-only **bitemporal history** beside `graph.json` so you can query the graph over time. Add `--history` and every rebuild folds into `graphify-out/history.json`, across three independent axes — **valid time**, **transaction time**, and **git commit** — and facts are never deleted (a symbol or edge that disappears has its interval closed; every prior version stays queryable).
> - `graphify history as-of <ISO>` / `at-commit <sha>` — reconstruct the graph as it was at any instant or commit. The commit-ordinal axis stays correct even when commit dates collide or arrive out of order.
> - `graphify history cite <selector> [--at-commit <sha>]` — the source lines backing a fact, read from the working tree or, with `--at-commit`, that commit's git blob. No source text is stored.
> - `graphify history neighbors <id>` / `timeline` / `stats` / `ingest` — subset and version queries with declared conflict policies.
> - `graphify history export-sqlite <db>` + `as-of`/`at-commit`/`neighbors --store` — an indexed store for histories too large to hold in memory; a subset neighbors query runs ~44x faster with far less peak memory, reconstructing identically to the JSON log.
> …

### [v0.9.135](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.135)
<sub>2026-12-27 · yesterday</sub>

> **0.9.135**
> Adds **Blood** as a new extractable language.
> graphify now indexes [Blood](https://github.com/anomalyco/blood) source (`.blood`) — Anomaly's Rust-like systems language (compile-time memory safety, no GC, no lifetime syntax). The extractor emits nodes for functions, methods, structs, enums (with a `case_of` edge per variant), traits, type aliases, consts, `service`/`layer`/`bundle` declarations and `test`/`prop` blocks; `contains`/`method`/`case_of` structure edges; an `implements` edge for `impl Trait for Type`; and `calls` edges for same-file calls, with member and full-path calls (`obj.m()`, `std.sys.Fs.open()`) reported for cross-file resolution.
> It handles the forms that appear across the full Blood source tree:
> - **namespace-qualified declarations** — `fn std.Ordering.then` is a method on `Ordering`, `fn std.num.by_key` a free function, `pub enum std.Option` the type `Option`;
> - **raw identifiers** — `std.r#test.Asserts` is `std.test.Asserts`, and the escaped keyword is not read as an item;
> …

### [v0.9.134](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.134) — 0.9.134
<sub>2026-12-26 · 2d ago</sub>

> A new-language receiver-resolution wave plus a set of incremental/watch correctness fixes. The Scala, Ruby, Zig, Dart, OCaml, PowerShell and Rust extractor changes alter extraction output, so the AST cache schema bumps (71 to 72) and those inputs re-extract on the first build after upgrading; the bare JS/TS call fix also re-extracts cached Astro files. The remaining incremental/watch fixes need no rebuild.
> **New-language call resolution**
> - **scala** a member call binds by the receiver's declared type instead of by name alone, so `repo.save()` no longer records a self-call; an untyped or ambiguous receiver emits no edge (#6338, thanks @aryanbonigala).
> - **ruby** a member call binds by the receiver's class rather than by name, and `self.class.m()` resolves to a singleton method; an untyped or ambiguous receiver emits no edge (#6319, thanks @aryanbonigala).
> - **zig** a dotted method call binds to its receiver's type instead of the first same-named method, so `Lexer.init()` and `std.heap.ArenaAllocator.init()` no longer bind to `Parser.init`; an external or unknown receiver fabricates no local edge, and same-named nested types stay distinct (#6315, thanks @Ayushraj06-bit).
> - **rust** a method call on a chained field receiver (`Builder::new().build().run()`, `self.helper().ping()`) resolves through its return type and fails closed when the type is unresolved (#6311, thanks @Gaurav-meena95).
> …

### [v0.9.133](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.133) — 0.9.133
<sub>2026-12-23 · 5d ago</sub>

> A resolver-accuracy and incremental-correctness release across Rust, Kotlin, Java, C#, Objective-C, Pascal, Python, TypeScript/JavaScript and PHP, plus a set of watch/incremental fixes. The Rust, Kotlin, Java, C#, Objective-C, Pascal and Python extractor changes alter extraction output, so the AST cache schema bumps (70 to 71) and those inputs re-extract on the first build after upgrading; the TS/JS fixes and the watch/incremental fixes need no rebuild.
> **Rust**
> - Method calls resolve on struct-literal receivers (#6243) and chained factory receivers (#6245). Thanks @Gaurav-meena95.
> **Kotlin**
> - Same-file object calls resolve through their declared owner (#6234); chained calls no longer bind to unrelated anonymous objects (#6235); a parameter that shadows a member call is respected (#6237). Thanks @xiongjianxu. `super.method()` resolves along the base chain (#6238, thanks @Gaurav-meena95).
> **Java**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [feat: Blood AST extractor, dotted-call dispatch, and constructor call…](https://github.com/Graphify-Labs/graphify/commit/1ecd1cd3829bd02332ef0f11e3ea66ded9602560) | safishamsi |
| 2026-12-27 | [docs(readme): convert dense env-var and labeling sections to tables (…](https://github.com/Graphify-Labs/graphify/commit/422a14e288d63f53c623c2fa937d54a068842e7a) | safishamsi |
| 2026-12-27 | [Bump pypdf floor to 7.2.0 (fixes CMap memory-exhaustion DoS) (#6370)](https://github.com/Graphify-Labs/graphify/commit/0f4dcb5987de5cebb388b9666c6a11c07a6c74a0) | safishamsi |
| 2026-12-27 | [Release 0.9.136: bitemporal history layer and Blood extractor refinem…](https://github.com/Graphify-Labs/graphify/commit/3bd47f0a484eb7639b5ad72045c7544460b64461) | safishamsi |
| 2026-12-27 | [chore(release): 0.9.135](https://github.com/Graphify-Labs/graphify/commit/7944ad69ac8293b9c39ed345de0f5b47b6b06ab7) | safishamsi |
| 2026-12-27 | [feat(blood): add Blood language extractor](https://github.com/Graphify-Labs/graphify/commit/844e7afee599fb898468d3368018553da1cbbd44) | safishamsi |
| 2026-12-26 | [chore(release): 0.9.134](https://github.com/Graphify-Labs/graphify/commit/64c17f0f08cccbb0ac08a538d5879ddf136c4352) | safishamsi |
| 2026-12-26 | [fix(js): keep the calls edge when a file imports and calls the same s…](https://github.com/Graphify-Labs/graphify/commit/ffa17e5e1cdfd2933db85320a426c06789d413d0) | ibraheem-latif |
| 2026-12-26 | [fix(extract): do not bind bare JS/TS calls to class methods (#6298)](https://github.com/Graphify-Labs/graphify/commit/4c83209671e9a575a8ad6b3efba4663fb26a761d) | krishna-bairagi |
| 2026-12-26 | [chore(schema): bump AST cache 71->72 for the new-language + bare-call…](https://github.com/Graphify-Labs/graphify/commit/e6f192841ab038d95b2e608ebde60650a783ef1c) | safishamsi |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
