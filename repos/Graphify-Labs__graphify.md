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
| ⭐ **Stars** | 155.9k |
| 🍴 **Forks** | 15.0k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-11-30 (yesterday) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.124](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.124) — 2026-11-30 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 38.1 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.124](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.124)
<sub>2026-11-30 · yesterday</sub>

> Extractor accuracy across Swift, Apex, Python, TypeScript and Bash, a new GitHub Actions surface, incremental-extraction correctness, and a batch of export/report hardening and performance work, landed from twenty-eight community pull requests. The Swift, Apex, Python, Bash and GitHub Actions changes alter extraction output, so the AST cache schema bumps (59 to 60) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **yaml** GitHub Actions workflow `run:` steps are parsed as bash, so a step that invokes a repo script or `source`s a file gets the same call and import edges a real script would, with `${{ }}` expressions neutralized and non-bash shells, windows runners and composite default steps skipped (#5603, thanks @m3lonxd).
> - **detect** Smarty `.tpl` templates are classified as documents (#5625, thanks @azizur100389).
> - **html** the community legend remembers its drag and arrow-key order, persisted per page (#5624, thanks @azizur100389).
> - **install** MiniMax Code is available as an install platform (#5642, thanks @SaladDay).
> …

### [v0.9.123](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.123)
<sub>2026-11-28 · 3d ago</sub>

> TypeScript, C++ and Bash extractor accuracy, incremental-extraction correctness, several new surfaces (an import-cycles tool, native plugin manifests, sharded semantic cache), and robustness/perf work across thirty community pull requests. The TypeScript, C++ and Bash changes alter extraction output, so the AST cache schema bumps (58 to 59) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **cli,mcp** import cycles are exposed via `graphify cycles` and an `import_cycles` MCP tool, reported shortest-first (#5513 thanks @Gaurav-meena95, ordering #5487 thanks @azizur100389).
> - **plugins** native Claude Code and Codex plugin manifests are shipped (additive; a `sync_plugin_manifests.py` keeps the version pin in step) (#5509, thanks @Gaurav-meena95).
> - **cache** semantic cache entries are sharded by hash prefix for faster lookup on large graphs; keys and values are unchanged (storage layout only, no rebuild) (#5503, thanks @azizur100389).
> - **claude-cli** `GRAPHIFY_CLAUDE_CLI_ARGS` passes extra arguments through to Claude (#5502, thanks @azizur100389).
> …

### [v0.9.122](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.122)
<sub>2026-11-28 · 3d ago</sub>

> A new Shopify/Liquid theme extractor, TypeScript and C++ extractor accuracy, incremental-extraction correctness (two silent-corruption/data-loss fixes), and a batch of robustness and performance work across sixteen community pull requests. The TypeScript, C++, Markdown and Shopify-theme changes alter extraction output, so the AST cache schema bumps (57 to 58) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **shopify** a Shopify theme is turned into a graph: the Liquid extractor reads `.liquid` templates and their `render`/`include`/section references, `templates/*.json` wires sections to blocks, and CSS classes, settings, custom elements and metafields are linked. Pure-stdlib scanners (no new dependencies), gated to a theme root (`layout/theme.liquid`) so non-theme `.css`/`.json` files are unaffected (#5553, #5554, #5555, #5557, thanks @dalexhd).
> **Extractor fixes**
> - **typescript** a named object type alias extracts its direct function-typed properties (`type Port = { cb: () => void }`) as members alongside method signatures, kept out of bare-call/module lookup (#5525, thanks @rvitaliy).
> - **typescript** a call through a local `const` bound to an explicitly-typed parameter property (`const a = ports.authority; a.m()`) resolves to the property type's exact method, including through closures, fail-closed on unknown/ambiguous/reassigned receivers (#5529, thanks @rvitaliy).
> …

### [v0.9.121](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.121)
<sub>2026-11-26 · 5d ago</sub>

> A large batch across community pull requests: extractor accuracy (C#, TypeScript, Rust, COBOL, Python), node-id and edge correctness on incremental rebuilds, a self-contained Canvas renderer for large graphs, and a wave of byte-identical performance work. The C#, TypeScript, Rust, COBOL and Python changes alter node/edge output, so the AST cache schema bumps (56 to 57) and those languages re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **serve/viz** `graph.html` gains a self-contained Canvas 2D renderer for large graphs: above the vis-network comfort threshold (and within `--node-limit`/`GRAPHIFY_VIZ_NODE_LIMIT`) it emits a deterministic, community-packed Canvas view with viewport culling and sparse labels at low zoom, embedded as a base64 payload with no external scripts. Small graphs keep the existing vis-network output (#5521, thanks @GwungTz).
> **Extractor fixes**
> - **csharp** a call through a namespace-qualified receiver (`Acme.Audio.Mixer.Instance.Play()`, `Acme.Audio.Mixer.Reset()`, or a `var m = Acme.Audio.Mixer.Instance; m.Play()` chain, plus null-conditional forms) resolves through the named type the same way the short name under `using` already did, binding the exact namespace and failing closed on an unknown or ambiguous path (#5473, thanks @aliyapici).
> - **typescript** a named object type alias (`type Port = { read(): number }`, including an unqualified `Readonly<{...}>`) retains its method signatures as method nodes so a typed-receiver call resolves to them, while the signatures stay out of bare-call, static-call and module-symbol lookup (#5455, thanks @rvitaliy).
> …

### [v0.9.120](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.120)
<sub>2026-11-25 · 6d ago</sub>

> A batch of resolution, serve, export, clustering and performance fixes across nine community pull requests. The Python function-local-import change alters node/edge output, so the AST cache schema bumps (55 to 56) and Python re-extracts on the first build after upgrading; the other fixes need no rebuild.
> - Feat: **serve** a new `affected` MCP tool reports the reverse-dependency blast radius of a symbol (what breaks if you change it), and `query_graph` gains an optional `seeds` argument to start a traversal from known nodes; both resolve a node by name, file path, or id the same way the CLI does (#5254, thanks @ArnabOPP; proposed by @ramarro123).
> - Perf: **query** per-node search fields, degrees and the hub threshold, an integer-indexed adjacency for BFS/DFS, and rendered NODE lines are each computed once per loaded graph and reused by every later query, and document frequency is taken through the trigram index; query output is byte-identical (#5476, thanks @nothariharan).
> - Fix: **python** a bare call inside a function whose name is bound by a function-local import (`from m import x`, `import x`) no longer binds to an unrelated same-named module-level definition in the same file; the import shadows the twin within that function only (#5427, thanks @ayushcodes10).
> - Fix: **python** a function-local import no longer leaks its binding into a sibling function at the same scope, so a same-named call elsewhere in the file resolves to its own target rather than the imported one (#5436, thanks @ayushcodes10).
> - Fix: **watch** the watcher test helper replaces the clock in `watch.py` only, instead of patching the process-wide `time.sleep`, which had broken the subprocess waits a rebuild performs and made the watch tests flaky under the parallel suite (#5444, thanks @Deepjyoti-Sarmah).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [chore(release): 0.9.124 — schema 60, 28 community PRs](https://github.com/Graphify-Labs/graphify/commit/d249de367088771edfe9acbc9613583899cafc89) | safishamsi |
| 2026-11-30 | [chore(schema): document bash/GHA/python/symlink extraction changes un…](https://github.com/Graphify-Labs/graphify/commit/810ee0380912ef2bb305d2d0f2ee0a18a9e89f03) | safishamsi |
| 2026-11-30 | [feat(yaml): extract bash script execution and imports from GitHub Act…](https://github.com/Graphify-Labs/graphify/commit/4af12777dcf96d6ba6a76c9fe93e9b1d566f7c64) | m3lonxd |
| 2026-11-30 | [fix(watch): re-extract the importers of a changed JS/TS barrel on inc…](https://github.com/Graphify-Labs/graphify/commit/937a7cf7dde6aecea93885fc7a24d581c47abe83) | 0xkaushik-ai |
| 2026-11-30 | [fix(incremental): re-extract importers of deleted files to keep unres…](https://github.com/Graphify-Labs/graphify/commit/8642931c7e575e16e7483a8d1e08005b4b69e8c8) | Aadithya-kl |
| 2026-11-30 | [fix(bash): resolve caller-defined variable bases in sourced scripts (…](https://github.com/Graphify-Labs/graphify/commit/69fe8e0ee7ae63a523d0d450e0fc2aa18c871fe4) | m3lonxd |
| 2026-11-30 | [fix(typescript): resolve calls through destructured methods (#5612)](https://github.com/Graphify-Labs/graphify/commit/0da66db251e5a8449a8765fead8c364b7456ef08) | rvitaliy |
| 2026-11-30 | [fix(typescript): resolve imported calls through scoped const aliases …](https://github.com/Graphify-Labs/graphify/commit/974d09ee91b253ec479ed5eac56d6ae1458e9bda) | rvitaliy |
| 2026-11-30 | [perf(export): avoid duplicate read and JSON parse of existing graph.j…](https://github.com/Graphify-Labs/graphify/commit/4ac904581ac8ec629c130738db7af29c09d6e1ac) | Gaurav-meena95 |
| 2026-11-30 | [perf(export): fast-path _strip_diacritics for ASCII strings and hoist…](https://github.com/Graphify-Labs/graphify/commit/c6e70f0c88db6717e154baf3023ac4da6a051ae2) | Gaurav-meena95 |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
