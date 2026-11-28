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
| ⭐ **Stars** | 154.5k |
| 🍴 **Forks** | 14.9k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.122](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.122) — 2026-11-28 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 37.7 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.122](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.122)
<sub>2026-11-28 · today</sub>

> A new Shopify/Liquid theme extractor, TypeScript and C++ extractor accuracy, incremental-extraction correctness (two silent-corruption/data-loss fixes), and a batch of robustness and performance work across sixteen community pull requests. The TypeScript, C++, Markdown and Shopify-theme changes alter extraction output, so the AST cache schema bumps (57 to 58) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **shopify** a Shopify theme is turned into a graph: the Liquid extractor reads `.liquid` templates and their `render`/`include`/section references, `templates/*.json` wires sections to blocks, and CSS classes, settings, custom elements and metafields are linked. Pure-stdlib scanners (no new dependencies), gated to a theme root (`layout/theme.liquid`) so non-theme `.css`/`.json` files are unaffected (#5553, #5554, #5555, #5557, thanks @dalexhd).
> **Extractor fixes**
> - **typescript** a named object type alias extracts its direct function-typed properties (`type Port = { cb: () => void }`) as members alongside method signatures, kept out of bare-call/module lookup (#5525, thanks @rvitaliy).
> - **typescript** a call through a local `const` bound to an explicitly-typed parameter property (`const a = ports.authority; a.m()`) resolves to the property type's exact method, including through closures, fail-closed on unknown/ambiguous/reassigned receivers (#5529, thanks @rvitaliy).
> …

### [v0.9.121](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.121)
<sub>2026-11-26 · yesterday</sub>

> A large batch across community pull requests: extractor accuracy (C#, TypeScript, Rust, COBOL, Python), node-id and edge correctness on incremental rebuilds, a self-contained Canvas renderer for large graphs, and a wave of byte-identical performance work. The C#, TypeScript, Rust, COBOL and Python changes alter node/edge output, so the AST cache schema bumps (56 to 57) and those languages re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **serve/viz** `graph.html` gains a self-contained Canvas 2D renderer for large graphs: above the vis-network comfort threshold (and within `--node-limit`/`GRAPHIFY_VIZ_NODE_LIMIT`) it emits a deterministic, community-packed Canvas view with viewport culling and sparse labels at low zoom, embedded as a base64 payload with no external scripts. Small graphs keep the existing vis-network output (#5521, thanks @GwungTz).
> **Extractor fixes**
> - **csharp** a call through a namespace-qualified receiver (`Acme.Audio.Mixer.Instance.Play()`, `Acme.Audio.Mixer.Reset()`, or a `var m = Acme.Audio.Mixer.Instance; m.Play()` chain, plus null-conditional forms) resolves through the named type the same way the short name under `using` already did, binding the exact namespace and failing closed on an unknown or ambiguous path (#5473, thanks @aliyapici).
> - **typescript** a named object type alias (`type Port = { read(): number }`, including an unqualified `Readonly<{...}>`) retains its method signatures as method nodes so a typed-receiver call resolves to them, while the signatures stay out of bare-call, static-call and module-symbol lookup (#5455, thanks @rvitaliy).
> …

### [v0.9.120](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.120)
<sub>2026-11-25 · 3d ago</sub>

> A batch of resolution, serve, export, clustering and performance fixes across nine community pull requests. The Python function-local-import change alters node/edge output, so the AST cache schema bumps (55 to 56) and Python re-extracts on the first build after upgrading; the other fixes need no rebuild.
> - Feat: **serve** a new `affected` MCP tool reports the reverse-dependency blast radius of a symbol (what breaks if you change it), and `query_graph` gains an optional `seeds` argument to start a traversal from known nodes; both resolve a node by name, file path, or id the same way the CLI does (#5254, thanks @ArnabOPP; proposed by @ramarro123).
> - Perf: **query** per-node search fields, degrees and the hub threshold, an integer-indexed adjacency for BFS/DFS, and rendered NODE lines are each computed once per loaded graph and reused by every later query, and document frequency is taken through the trigram index; query output is byte-identical (#5476, thanks @nothariharan).
> - Fix: **python** a bare call inside a function whose name is bound by a function-local import (`from m import x`, `import x`) no longer binds to an unrelated same-named module-level definition in the same file; the import shadows the twin within that function only (#5427, thanks @ayushcodes10).
> - Fix: **python** a function-local import no longer leaks its binding into a sibling function at the same scope, so a same-named call elsewhere in the file resolves to its own target rather than the imported one (#5436, thanks @ayushcodes10).
> - Fix: **watch** the watcher test helper replaces the clock in `watch.py` only, instead of patching the process-wide `time.sleep`, which had broken the subprocess waits a rebuild performs and made the watch tests flaky under the parallel suite (#5444, thanks @Deepjyoti-Sarmah).
> …

### [v0.9.119](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.119)
<sub>2026-11-24 · 3d ago</sub>

> A fix for a core-install regression in 0.9.118, plus a batch of resolution, extractor, export and performance fixes across ten community pull requests. The Python, Go and COBOL changes alter node/edge output, so the AST cache schema bumps (53 to 55) and those languages re-extract on the first build after upgrading; the other fixes need no rebuild.
> - Fix: **serve** graph commands (`query`, `path`, `explain`, `affected`, `benchmark`) run again on a core install without the `[mcp]` extra. 0.9.118 imported `anyio` (an mcp-extra-only dependency) at the top of `graphify/serve.py`, so loading it raised `ModuleNotFoundError` for those commands; the import is moved back inside the MCP server path where `anyio` is always present (#5320, thanks @Deepjyoti-Sarmah).
> - Fix: **python** a call to a name that a lambda parameter shadows no longer binds to a module-level definition inside the lambda body; the shadow is scoped to the lambda body only, so a genuine outer call elsewhere still resolves (#5417, thanks @melhusl-hs).
> - Fix: **python** a call made through a function parameter (the enclosing function's own parameter, or one captured from an outer function) is likewise no longer bound to a module-level definition of that name; the parameter is a runtime callback whose target is unknown (#5418, thanks @Deepjyoti-Sarmah).
> - Fix: **go** a local variable that shadows an imported package name resolves as a local receiver, not the package, so its member calls bind to the local's type; the shadow is lexically scoped and an unknown local fails closed rather than falling back to a package call (#5409, thanks @sdivyanshu90).
> - Fix: **go** a type declared across sibling files in a package folds to one node per directory even when a same-named package exists elsewhere, so its member calls resolve instead of being dropped as ambiguous; the two same-named packages stay distinct (#5304 follow-up, thanks @PravalVerma).
> …

### [v0.9.118](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.118)
<sub>2026-11-23 · 5d ago</sub>

> A batch of extractor, resolution, serve, export, clustering and reporting fixes across fourteen community pull requests. The Objective-C, C and C# changes alter node/edge output, so the AST cache schema bumps (51 to 53) and the first build after upgrading re-extracts the affected languages; the other fixes need no rebuild.
> - Fix: **csharp** a local, parameter or field named `partial`, `required`, `async`, `nint`, `nuint` or `with` (contextual keywords) that tree-sitter-c-sharp mis-parses where a statement starts with it no longer derails the file; it is rewritten to its verbatim `@name` form before parsing (byte-length preserving), so the enclosing type and the members after it are kept instead of being silently dropped (#5043, thanks @ThatAblaze).
> - Fix: **c** a call through a struct function-pointer field (`ops->run()`, `ops.run()`) no longer fabricates a `calls` edge to a same-named free function; the field name is no evidence of the pointer's runtime target, so the guess is dropped. A plain direct call still resolves (#5410, thanks @sdivyanshu90).
> - Fix: **objc** an Objective-C method whose name folds onto a sibling's id within one `@interface`/`@implementation`/`@protocol` (a leading/trailing `_` as in `-setup`/`-_setup`, or a case-only difference) gets its own salted node id instead of overwriting it; the declaration and definition of one method still share a single node (#5390, thanks @ayushcodes10).
> - Fix: **go** a struct field's owner type is scoped to its own package, so a field of a type whose name is declared in two packages binds to the right one and its member calls resolve instead of being dropped as ambiguous (#5408, thanks @azizur100389).
> - Fix: **extract** a Svelte import that comes through an `export *` barrel now resolves to the real defining module, matching plain `.ts`. The cross-file resolver was masking `.vue` but not `.svelte`, so the Svelte `<script>` imports were lost to a template parse error; chained barrels resolve and ambiguous re-exports fail closed. Run `graphify extract . --force` once to repair an already-cached graph (#5403, thanks @Max17190).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-28 | [test(liquid): loosen the 2MB-file timing budget (flaked on CI 3.14)](https://github.com/Graphify-Labs/graphify/commit/a7295bcaafb6ba003629dc7103178263d571f306) | safishamsi |
| 2026-11-28 | [chore(release): 0.9.122 — schema 58, Shopify extractor + 16 community…](https://github.com/Graphify-Labs/graphify/commit/290cacaf82be5a35007fae5d06342a042fa89db7) | safishamsi |
| 2026-11-28 | [chore(schema): consolidate this release's extraction changes into sch…](https://github.com/Graphify-Labs/graphify/commit/bd0140b88631052d28f64d78b6c9b681c54cfbb0) | safishamsi |
| 2026-11-28 | [fix(cache): include frontmatter in Markdown AST keys](https://github.com/Graphify-Labs/graphify/commit/9c0e7f250830b2c391ad08f7abf7a322fdd1f78d) | sdivyanshu90 |
| 2026-11-28 | [fix(cpp): blank block comments inside #define directives before parsing](https://github.com/Graphify-Labs/graphify/commit/57100ed17107dc67fb1fb1691f420fe94861432e) | leninworld |
| 2026-11-28 | [test(5550): pin C++ export macros on function and variable declarations](https://github.com/Graphify-Labs/graphify/commit/a6baf26385b143c7fd33beb333895721ec3c8d92) | Deepjyoti-Sarmah |
| 2026-11-28 | [fix(5550): blank a C++ export macro leading a function or variable de…](https://github.com/Graphify-Labs/graphify/commit/a394308a2294821ad7ad08ca8ed07a167b55a7e9) | Deepjyoti-Sarmah |
| 2026-11-28 | [fix(typescript): extract function-typed alias properties](https://github.com/Graphify-Labs/graphify/commit/859f56ea227e2c2d547c31e836659d6952dc5737) | rvitaliy |
| 2026-11-28 | [fix(typescript): resolve calls through typed property aliases](https://github.com/Graphify-Labs/graphify/commit/a6f205d285ddc6a88d04717116142c151e1beb07) | rvitaliy |
| 2026-11-28 | [feat(extract): Shopify/Liquid theme extractor (#5553, #5554, #5555, #…](https://github.com/Graphify-Labs/graphify/commit/87ee523dfd861ee38f44aae4efb645722beec80e) | dalexhd |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
