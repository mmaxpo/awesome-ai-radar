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
| ⭐ **Stars** | 168.4k |
| 🍴 **Forks** | 16.2k |
| 🐞 **Open issues + PRs** | [2.2k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.140](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.140) — 2027-01-01 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 41.2 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.140](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.140) — graphify 0.9.140
<sub>2027-01-01 · today</sub>

> **0.9.140 (2026-12-31)**
> Call-binding fixes for Python, Swift and Java, a Lua extraction fix for functions written as assignments, `.zsh` files now extracted as shell source, and three CLI input-validation guards. The Lua, Swift and Java changes alter AST-cached extraction output, so the AST cache schema is bumped (74 to 75) and cached Lua, Swift and Java extractions re-run on the first build after upgrading. The Python capitalized-submodule fix runs in a post-cache resolution pass, and the `.zsh` change routes a new extension to the unchanged bash extractor, so neither needs a rebuild; the CLI guards are in the command layer and do not touch extraction.
> **Call graph**
> - **python** A capitalized, unaliased `from pkg import CapMod` submodule import did not resolve `CapMod.run()` to the module, and a capitalized module reference in a dispatch table (`{'c': CapMod.run}`, `import Config` then `Config.load`) emitted no indirect call, both because the capitalized-receiver path did not consult submodule imports. Unaliased submodule imports now bind their capitalized name so the call resolves, and dispatch-table values resolve capitalized module aliases, capitalized module names and capitalized submodules as inferred indirect calls. A local class, a package `__init__.py` re-export, or an aliased import still takes precedence, so a capitalized receiver that is not a bound module emits no edge. #6421. Thanks @ZoneDawn.
> - **swift** A call made directly on a freshly constructed instance (`Service().fetch()`) bound only to the type, not to the method, so the call edge to `Service.fetch` was missing. The constructed type is now derived from the construction expression and the call binds to that type's method as an inferred edge. It fails closed when the type is unknown, when the receiver is a method result (`make().fetch()`), or when two project types share the name, and a chained `A().b().c()` binds the inner call without fabricating an edge for the outer call on the method result. #6439, #6436. Thanks @aryanbonigala.
> - **java** A method that declared a local variable of some type and used it did not record a reference from the method to that type, so impact queries ("which methods use `Item`?") missed local-variable uses. Local-variable declarations now emit `references` edges to their types, including declarations without an initializer, for-each loop variables, try-with-resources and catch locals, and their generic arguments. `var` and in-scope type parameters are skipped, and unknown types are treated the same as in the existing parameter, field and return contexts. #6432, #6430. Thanks @marcatkin.
> …

### [v0.9.139](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.139) — graphify 0.9.139
<sub>2026-12-30 · 2d ago</sub>

> Fixes for the bitemporal history layer and a stable order for graph diffs, call-binding and name-matching accuracy fixes across several languages, and a fix for an orphaned backup file after a concurrent atomic write. The Python import-rebinding change, a C++ parsing fix for Qt QML macros, and a node-id fix for a nested type colliding with a same-cased method all alter AST-cached extraction output, so the AST cache schema is bumped (73 to 74) and cached extractions re-run on the first build after upgrading; the constructor-resolution and non-ASCII name-matching fixes run in post-cache resolution passes and need no rebuild. History files and SQLite stores written by earlier versions still load; run `graphify history export-sqlite` again on a store exported by 0.9.137 or earlier, so its times are in UTC like the queries (#6404).
> **Call graph**
> - **python** After the 0.9.138 fix that resolves a capitalized module alias (`import m as M; M.f()`), a later module-level `class` or `def` that rebinds the same name was ignored, so `import mathlib as M` followed by `class M:` still resolved `M.f()` to the module instead of the local class. Each import edge now records whether a later top-level class, def or assignment rebinds the name, and the resolver drops rebound bindings, failing closed across `if`/`else` branches where the binding is conditional. A capitalized alias with no shadowing local still resolves to the module. #6428, #6427. Thanks @Aman-kumar-git12.
> - **extract** A `new X()` whose class declared a static method named like the constructor (a JS/TS `static constructor()`) retargeted the construction edge onto that static method instead of the class. Static methods are now excluded when building the class-to-constructor map, so the edge stays on the class and a direct `X.constructor()` call still binds. #6425, #6419. Thanks @azizur100389.
> - **php** PHP method names are case-insensitive, so a constructor written `__Construct` or `__CONSTRUCT` was not matched as the constructor and a `new X()` edge was not retargeted to it. The constructor lookup now case-folds the method name for PHP (ASCII only, original label preserved), while exact matches keep the existing path. #6426, #6420. Thanks @azizur100389.
> - **extract** Non-ASCII letters (Cyrillic, Greek, accented Latin, CJK) were stripped from the keys used to match a call to its definition, so a call to a non-ASCII-named function or type lost its edge, and two different non-ASCII names could collapse to the same empty key and fabricate a wrong edge. The shared match key now keeps non-ASCII letters across scripts, with NFC normalization so differently composed spellings match, case folded like node ids (`Straße` and `Strasse` stay distinct), and the Greek final sigma folded to a regular sigma. ASCII behavior is unchanged. #6372. Thanks @Elifanny.
> …

### [v0.9.138](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.138) — graphify 0.9.138
<sub>2026-12-29 · 3d ago</sub>

> Call-binding accuracy fixes across several languages, a path-traversal fix in the terse CLI commands, and a bitemporal history correctness fix. The C#, PHP, Swift, Ruby, Kotlin, Java, Scala, C++, and Python changes alter AST-cached extraction output, so the AST cache schema is bumped (72 to 73) and cached extractions for those languages re-run on the first build after upgrading.
> **Security**
> - **terse** `graphify def` and `graphify chain` read a node's source line by joining the node's `source_file` field to the graph root with no confinement check, so a crafted or shared `graph.json` pointing at `../`, an absolute path, or an in-root symlink could make the command print the contents of files outside the graph root. The read now goes through the same `_resolve_inside` confinement helper the section reader uses, which resolves the path (normalizing `..` and following symlinks) and refuses anything that lands outside the root, while legitimate in-root reads are unaffected. #6379. Thanks @Ayushdevo.
> **Call graph**
> - **csharp** A same-file `new Type()` or `new Ns.Type()` bound to whichever same-named type was declared last in the file, ignoring namespaces, because the lookup used a file-wide bare-name map. It now binds to the type in scope for the caller's namespace (walking outward and failing closed when ambiguous), and qualified `new Ns.Type()` matches the full path. #6373. Thanks @Gaurav-meena95.
> - **php** A bare `foo()` call could bind to a same-named class method, and a later-defined method could shadow a real free function. PHP is now excluded from method binding for bare calls on both the in-file and cross-file paths, so a bare call reaches only a free function while `$obj->foo()` and `Class::foo()` still bind to the method. #6374. Thanks @Gaurav-meena95.
> …

### [v0.9.137](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.137) — v0.9.137 — Blood AST extractor and constructor call edges
<sub>2026-12-28 · 5d ago</sub>

> Upgrades the Blood extractor to a real tree-sitter AST pass behind an optional dependency, and points construction call edges at the constructor in five more languages. Cached extractions for affected files re-run on the first build after upgrading (the AST cache is namespaced by version); no schema bump.
> **Blood**
> - `.blood` now parses with the [tree-sitter-blood](https://github.com/Graphify-Labs/tree-sitter-blood) grammar when the optional `graphifyy[blood]` dependency is installed, falling back to the regex extractor otherwise (default install unchanged, no C toolchain). The AST path emits the same schema but is materially more accurate: methods inside `impl`/`service`/`layer`/`bundle` bodies, calls inside string interpolation, enum variants, `implements` edges, and bodies attached to trailing `requires` clauses. Against the full ~6,500-file Blood tree it adds ~3,800 method edges, ~6,100 enum-variant edges, and ~1,700 resolved calls over the regex pass.
> - Dotted calls now resolve where unambiguous: function-on-type (`Cart.new()`) binds to the type's method, full-path (`std.num.by_key()`) binds to the free function in that namespace, and value-method calls (`cart.total()`) are left unresolved. Calls with explicit type arguments are seen and dispatched.
> **Call graph**
> - A construction call in Python, JavaScript, TypeScript, PHP, and Ruby now links to the class's constructor (`__init__`, `constructor`, `__construct`, `initialize`) when the class defines one, matching Java and C#, instead of stopping at the class node. Falls back to the class when none exists. Applies on incremental rebuilds as well as full builds.
> …

### [v0.9.136](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.136) — v0.9.136 — Bitemporal history layer
<sub>2026-12-27 · 5d ago</sub>

> **Bitemporal history layer**
> graphify can now keep an append-only **bitemporal history** beside `graph.json` so you can query the graph over time. Add `--history` and every rebuild folds into `graphify-out/history.json`, across three independent axes — **valid time**, **transaction time**, and **git commit** — and facts are never deleted (a symbol or edge that disappears has its interval closed; every prior version stays queryable).
> - `graphify history as-of <ISO>` / `at-commit <sha>` — reconstruct the graph as it was at any instant or commit. The commit-ordinal axis stays correct even when commit dates collide or arrive out of order.
> - `graphify history cite <selector> [--at-commit <sha>]` — the source lines backing a fact, read from the working tree or, with `--at-commit`, that commit's git blob. No source text is stored.
> - `graphify history neighbors <id>` / `timeline` / `stats` / `ingest` — subset and version queries with declared conflict policies.
> - `graphify history export-sqlite <db>` + `as-of`/`at-commit`/`neighbors --store` — an indexed store for histories too large to hold in memory; a subset neighbors query runs ~44x faster with far less peak memory, reconstructing identically to the JSON log.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [chore(release): 0.9.140](https://github.com/Graphify-Labs/graphify/commit/6f8b2d1da28a9b53b7282ea2bfdaa90f1032f770) | safishamsi |
| 2027-01-01 | [docs(changelog): add the #6421 capitalized-submodule fix to 0.9.140](https://github.com/Graphify-Labs/graphify/commit/199bf2e63f627cb857753d91635e99cfa6bede98) | safishamsi |
| 2027-01-01 | [fix(extract): record submodule imports in plain_bound for capitalized…](https://github.com/Graphify-Labs/graphify/commit/7f3dffb5d107b6c609488ba3f9619b698ade4744) | safishamsi |
| 2027-01-01 | [fix(extract): preserve local and package class precedence over submod…](https://github.com/Graphify-Labs/graphify/commit/7c63717a7bc0fdc2fce48bfd9de0e47980414c26) | ZoneDawn |
| 2027-01-01 | [fix(extract): resolve capitalized Python submodules and dispatch-tabl…](https://github.com/Graphify-Labs/graphify/commit/95d1b3c259edeb4aa147f024b5a32284fbcd6160) | ZoneDawn |
| 2026-12-31 | [docs(changelog): add the Swift, Java, Lua, .zsh and CLI-guard fixes t…](https://github.com/Graphify-Labs/graphify/commit/c46fd259fc9f32b7095eb630acb624a588ba9dc1) | safishamsi |
| 2026-12-31 | [chore(cache): bump AST schema 74->75 for the Lua, Swift and Java extr…](https://github.com/Graphify-Labs/graphify/commit/13fe40161c9a5b1743a704dcaf665a4355791b08) | safishamsi |
| 2026-12-31 | [fix(java): reference for-each, resource, and catch local types (#6430)](https://github.com/Graphify-Labs/graphify/commit/1219b06c4b2f9f35bc0a5f5d3617b97853432016) | marcatkin |
| 2026-12-31 | [fix(java): reference local variable types from methods (#6430)](https://github.com/Graphify-Labs/graphify/commit/d632e1025bc24676948d7b1d64d97fcff34cff84) | marcatkin |
| 2026-12-31 | [fix(swift): bind a call on a new instance to the type's method](https://github.com/Graphify-Labs/graphify/commit/85767d334407a1b96b820f98e876ef693742552a) | aryanbonigala |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
