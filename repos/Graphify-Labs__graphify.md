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
| ⭐ **Stars** | 154.8k |
| 🍴 **Forks** | 14.9k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.123](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.123) — 2026-11-28 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 38.4 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.123](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.123)
<sub>2026-11-28 · today</sub>

> TypeScript, C++ and Bash extractor accuracy, incremental-extraction correctness, several new surfaces (an import-cycles tool, native plugin manifests, sharded semantic cache), and robustness/perf work across thirty community pull requests. The TypeScript, C++ and Bash changes alter extraction output, so the AST cache schema bumps (58 to 59) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **cli,mcp** import cycles are exposed via `graphify cycles` and an `import_cycles` MCP tool, reported shortest-first (#5513 thanks @Gaurav-meena95, ordering #5487 thanks @azizur100389).
> - **plugins** native Claude Code and Codex plugin manifests are shipped (additive; a `sync_plugin_manifests.py` keeps the version pin in step) (#5509, thanks @Gaurav-meena95).
> - **cache** semantic cache entries are sharded by hash prefix for faster lookup on large graphs; keys and values are unchanged (storage layout only, no rebuild) (#5503, thanks @azizur100389).
> - **claude-cli** `GRAPHIFY_CLAUDE_CLI_ARGS` passes extra arguments through to Claude (#5502, thanks @azizur100389).
> …

### [v0.9.122](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.122)
<sub>2026-11-28 · yesterday</sub>

> A new Shopify/Liquid theme extractor, TypeScript and C++ extractor accuracy, incremental-extraction correctness (two silent-corruption/data-loss fixes), and a batch of robustness and performance work across sixteen community pull requests. The TypeScript, C++, Markdown and Shopify-theme changes alter extraction output, so the AST cache schema bumps (57 to 58) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **shopify** a Shopify theme is turned into a graph: the Liquid extractor reads `.liquid` templates and their `render`/`include`/section references, `templates/*.json` wires sections to blocks, and CSS classes, settings, custom elements and metafields are linked. Pure-stdlib scanners (no new dependencies), gated to a theme root (`layout/theme.liquid`) so non-theme `.css`/`.json` files are unaffected (#5553, #5554, #5555, #5557, thanks @dalexhd).
> **Extractor fixes**
> - **typescript** a named object type alias extracts its direct function-typed properties (`type Port = { cb: () => void }`) as members alongside method signatures, kept out of bare-call/module lookup (#5525, thanks @rvitaliy).
> - **typescript** a call through a local `const` bound to an explicitly-typed parameter property (`const a = ports.authority; a.m()`) resolves to the property type's exact method, including through closures, fail-closed on unknown/ambiguous/reassigned receivers (#5529, thanks @rvitaliy).
> …

### [v0.9.121](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.121)
<sub>2026-11-26 · 2d ago</sub>

> A large batch across community pull requests: extractor accuracy (C#, TypeScript, Rust, COBOL, Python), node-id and edge correctness on incremental rebuilds, a self-contained Canvas renderer for large graphs, and a wave of byte-identical performance work. The C#, TypeScript, Rust, COBOL and Python changes alter node/edge output, so the AST cache schema bumps (56 to 57) and those languages re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **serve/viz** `graph.html` gains a self-contained Canvas 2D renderer for large graphs: above the vis-network comfort threshold (and within `--node-limit`/`GRAPHIFY_VIZ_NODE_LIMIT`) it emits a deterministic, community-packed Canvas view with viewport culling and sparse labels at low zoom, embedded as a base64 payload with no external scripts. Small graphs keep the existing vis-network output (#5521, thanks @GwungTz).
> **Extractor fixes**
> - **csharp** a call through a namespace-qualified receiver (`Acme.Audio.Mixer.Instance.Play()`, `Acme.Audio.Mixer.Reset()`, or a `var m = Acme.Audio.Mixer.Instance; m.Play()` chain, plus null-conditional forms) resolves through the named type the same way the short name under `using` already did, binding the exact namespace and failing closed on an unknown or ambiguous path (#5473, thanks @aliyapici).
> - **typescript** a named object type alias (`type Port = { read(): number }`, including an unqualified `Readonly<{...}>`) retains its method signatures as method nodes so a typed-receiver call resolves to them, while the signatures stay out of bare-call, static-call and module-symbol lookup (#5455, thanks @rvitaliy).
> …

### [v0.9.120](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.120)
<sub>2026-11-25 · 4d ago</sub>

> A batch of resolution, serve, export, clustering and performance fixes across nine community pull requests. The Python function-local-import change alters node/edge output, so the AST cache schema bumps (55 to 56) and Python re-extracts on the first build after upgrading; the other fixes need no rebuild.
> - Feat: **serve** a new `affected` MCP tool reports the reverse-dependency blast radius of a symbol (what breaks if you change it), and `query_graph` gains an optional `seeds` argument to start a traversal from known nodes; both resolve a node by name, file path, or id the same way the CLI does (#5254, thanks @ArnabOPP; proposed by @ramarro123).
> - Perf: **query** per-node search fields, degrees and the hub threshold, an integer-indexed adjacency for BFS/DFS, and rendered NODE lines are each computed once per loaded graph and reused by every later query, and document frequency is taken through the trigram index; query output is byte-identical (#5476, thanks @nothariharan).
> - Fix: **python** a bare call inside a function whose name is bound by a function-local import (`from m import x`, `import x`) no longer binds to an unrelated same-named module-level definition in the same file; the import shadows the twin within that function only (#5427, thanks @ayushcodes10).
> - Fix: **python** a function-local import no longer leaks its binding into a sibling function at the same scope, so a same-named call elsewhere in the file resolves to its own target rather than the imported one (#5436, thanks @ayushcodes10).
> - Fix: **watch** the watcher test helper replaces the clock in `watch.py` only, instead of patching the process-wide `time.sleep`, which had broken the subprocess waits a rebuild performs and made the watch tests flaky under the parallel suite (#5444, thanks @Deepjyoti-Sarmah).
> …

### [v0.9.119](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.119)
<sub>2026-11-24 · 4d ago</sub>

> A fix for a core-install regression in 0.9.118, plus a batch of resolution, extractor, export and performance fixes across ten community pull requests. The Python, Go and COBOL changes alter node/edge output, so the AST cache schema bumps (53 to 55) and those languages re-extract on the first build after upgrading; the other fixes need no rebuild.
> - Fix: **serve** graph commands (`query`, `path`, `explain`, `affected`, `benchmark`) run again on a core install without the `[mcp]` extra. 0.9.118 imported `anyio` (an mcp-extra-only dependency) at the top of `graphify/serve.py`, so loading it raised `ModuleNotFoundError` for those commands; the import is moved back inside the MCP server path where `anyio` is always present (#5320, thanks @Deepjyoti-Sarmah).
> - Fix: **python** a call to a name that a lambda parameter shadows no longer binds to a module-level definition inside the lambda body; the shadow is scoped to the lambda body only, so a genuine outer call elsewhere still resolves (#5417, thanks @melhusl-hs).
> - Fix: **python** a call made through a function parameter (the enclosing function's own parameter, or one captured from an outer function) is likewise no longer bound to a module-level definition of that name; the parameter is a runtime callback whose target is unknown (#5418, thanks @Deepjyoti-Sarmah).
> - Fix: **go** a local variable that shadows an imported package name resolves as a local receiver, not the package, so its member calls bind to the local's type; the shadow is lexically scoped and an unknown local fails closed rather than falling back to a package call (#5409, thanks @sdivyanshu90).
> - Fix: **go** a type declared across sibling files in a package folds to one node per directory even when a same-named package exists elsewhere, so its member calls resolve instead of being dropped as ambiguous; the two same-named packages stay distinct (#5304 follow-up, thanks @PravalVerma).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-28 | [chore(release): 0.9.123 — schema 59, 30 community PRs](https://github.com/Graphify-Labs/graphify/commit/5d962d2da8a9d8f50d632aaa8686d63dcf2450ff) | safishamsi |
| 2026-11-28 | [fix(bash): a run of "$(dirname "$0")/x.sh" is x.sh in the script's ow…](https://github.com/Graphify-Labs/graphify/commit/8b196afacd04cb5f3fe06c92bfd3813f021c0ac1) | yashsaxena |
| 2026-11-28 | [fix(bash): require a path for extensionless runner operands](https://github.com/Graphify-Labs/graphify/commit/4c8f0c768785caa08fddc10fa937ffbaa71cda5d) | azizur100389 |
| 2026-11-28 | [fix(bash): resolve script calls through tracked directory variables](https://github.com/Graphify-Labs/graphify/commit/ffc38121725a43d80571152e593430c3c008ce7e) | azizur100389 |
| 2026-11-28 | [fix(bash): resolve the script-dir idiom written inline in source (#5562)](https://github.com/Graphify-Labs/graphify/commit/996b92c4b35365f5cbaae8a12870d11af54f5bba) | yashsaxena |
| 2026-11-28 | [fix(bash): keep the literal suffix after the script-dir idiom's pwd) …](https://github.com/Graphify-Labs/graphify/commit/78ccb162dfd4f87ee1385f5753d652d0abf7a071) | yashsaxena |
| 2026-11-28 | [fix(bash): read the call after a keyword parsed as a command name (#5…](https://github.com/Graphify-Labs/graphify/commit/a2cb60884938fae8a67d68b80161b56508d64e8e) | yashsaxena |
| 2026-11-28 | [fix(bash): a $(fn) in an argument or a test is a call (#5561)](https://github.com/Graphify-Labs/graphify/commit/e9c1219f5daba448c5e2ece6720d1e54e7d9ee71) | yashsaxena |
| 2026-11-28 | [fix(bash): a nested function's defines edge comes from its file (#5573)](https://github.com/Graphify-Labs/graphify/commit/27ed710411ff1a00d6c603aa4ada3eed4e7d1562) | yashsaxena |
| 2026-11-28 | [fix(extract): preserve incremental calls through JS/TS barrels](https://github.com/Graphify-Labs/graphify/commit/2ee82fff52d3fd3bf1b867eb028ec57aa38af677) | rvitaliy |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
