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
| ⭐ **Stars** | 159.5k |
| 🍴 **Forks** | 15.4k |
| 🐞 **Open issues + PRs** | [1.9k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-12-09 (yesterday) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.129](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.129) — 2026-12-09 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 38.7 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.129](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.129)
<sub>2026-12-09 · yesterday</sub>

> More terse-command hardening and a batch of extractor accuracy fixes across Python, Java, Kotlin, TypeScript and JavaScript. The Python (`@overload`-nested, `Cls().m()`), Java (method references, parameter shadowing) and Kotlin (function references) resolver changes alter extraction output, so the AST cache schema bumps (65 to 66) and those inputs re-extract on the first build after upgrading; the JS/TS fixes and the Python package-import fix need no rebuild.
> **Terse command fixes**
> - **terse** `importers` and `outline` match a file target by its `source_file` rather than symbol labels, preferring an exact file name over stem matches and handling dotted stems and dotted module names (#5952, #5946, #5950, thanks @imsoumya18). `callers --depth` groups each row's descendants under that row's own caller and guards against cycles (#5921, thanks @samyyy2311). `chain` finds a path that returns to a recursive FROM (#5948, thanks @imsoumya18). `tests` now fails closed on an ambiguous name, matching `callers` (#5943, thanks @imsoumya18). Null or empty `_src`/`_tgt` edge markers are ignored (#5905, thanks @Gaurav-meena95), and extra real-rg path cases were added (#5919, thanks @Deepjyoti-Sarmah).
> - **cli** `--graph=PATH` (the equals form) is honored in `section`, `diagnose`, `cluster-only`, `tree` and `export` (#5940, thanks @StuartMVG).
> **Extractor fixes**
> - **python** an `@overload`-ed nested function is located at its implementation rather than the first stub (#5955, thanks @Fatal777); a method call on a fresh instance (`Cls().m()`) resolves to the class's method, fail-closed when the name is rebound or shadowed (#5927, thanks @ishyverma); and `import pkg` + `pkg.func()` resolves into `pkg/__init__.py` (#5894, thanks @FazeelUsmani).
> …

### [v0.9.128](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.128)
<sub>2026-12-07 · 2d ago</sub>

> Follow-ups to the new terse lookup commands (a Windows-path fix for the `callers` rg cross-check), Go and Python extractor accuracy, incremental-extraction correctness, and same-output performance work. The Python `@overload` and Go vendored-package/blank-function changes alter extraction output, so the AST cache schema bumps (63 to 65) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Terse command fixes**
> - **terse** the `callers` rg cross-check now handles Windows drive paths and colons in file paths, normalizing both the rg hits and the graph's own call sites so a known caller is never mis-reported as a graph-miss (#5863, thanks @samyyy2311), and runs over the target's whole language family so a cross-extension caller is no longer hidden (#5848, thanks @imsoumya18). The commands are documented in the README (#5885, thanks @Gaurav-meena95).
> - **cli** `--graph=PATH` (the equals form) is honored in `query`, `path` and `explain` (#5898, thanks @StuartMVG).
> **Extractor fixes**
> - **python** an `@overload`-ed function or method is located at its implementation rather than the first `@overload` stub (#5892, thanks @hementhu).
> …

### [v0.9.127](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.127)
<sub>2026-12-05 · 5d ago</sub>

> A new set of terse `file:line` lookup commands (with agent instructions that route precise lookups to them), plus twenty-five community pull requests across extractor accuracy, incremental correctness, same-output performance, and robustness. The C++, bash, JavaScript, Python, Dart and Rust extractor changes alter extraction output, so the AST cache schema bumps (62 to 63) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **cli** new terse lookup subcommands that return `file:line` answers in tens of tokens, a cheaper alternative to `graphify query` for precise structural lookups: `graphify def/callers/callees/chain/importers/tests/outline`. `callers` runs an rg cross-check and reports the call sites the graph has no edge for, so a lookup never silently under-reports. The install templates and skill now route precise lookups to these commands and keep `query` for broad "how does this feature span files" questions.
> **Extractor fixes**
> - **cpp** a project-qualified type reference (`ns::Clock::duration`) binds only to a matching definition instead of over-binding onto an unrelated same-named symbol (#5776, thanks @ishyverma).
> - **bash** a `source` resolves through a variable a loaded file itself sets, last-load-wins and fail-closed on unknown bases (#5775, thanks @ishyverma).
> …

### [v0.9.126](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.126)
<sub>2026-12-03 · 6d ago</sub>

> Legacy-language resolution (Java interface dispatch, VB.NET cross-file calls), generic-type-parameter accuracy for Dart and Rust, more TypeScript and incremental-extraction correctness, and a batch of same-output performance work, from twenty community pull requests. The Dart, Rust, Java, VB.NET and TypeScript extractor changes alter extraction output, so the AST cache schema bumps (61 to 62) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Extractor fixes**
> - **java** an interface method call additively dispatches to its implementers, arity-matched and constructor-excluded, matching the C#/Kotlin/Go/Swift dispatch passes (#5323, thanks @livingforelvis).
> - **vbnet** a call resolves cross-file to a Module member, a typed local's member, or a C# static, fail-closed on ambiguity, with a cross-language guard so a bare C# name never falsely reaches a VB Module member (#4573, thanks @Deepjyoti-Sarmah).
> - **dart** a generic type parameter (`class Box<T extends Base>`) is no longer emitted as a spurious type reference (#5683, thanks @m3lonxd).
> - **rust** a generic type parameter (`struct Box<T: Trait>`, including associated items under an `impl`/`trait`) is skipped when collecting type references, leaving lifetimes and const generics alone (#5680, thanks @Max17190).
> …

### [v0.9.125](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.125)
<sub>2026-12-02 · 8d ago</sub>

> A faster cold build with byte-identical output, two TypeScript/incremental resolution reworks, generic-type-parameter accuracy, and a wide robustness pass that hardens the export, report, serve and post-processing paths against malformed graph data. The TypeScript and Python generic-parameter changes alter extraction output, so the AST cache schema bumps (60 to 61) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Performance**
> - **build** cold `graphify update` is faster (about 1.4x on the repos measured) with byte-identical `graph.json`: each source file is read once per build, each Python file is parsed once, Python symbol-resolution facts fan out to a worker pool on large corpora, the networkx-Louvain fallback uses an exact integer port, and the garbage collector is frozen during the graph phases (#5698, thanks @nothariharan). A networkx < 3.7 guard keeps the Louvain port's output identical to stock networkx on every supported interpreter.
> - **export** the `to_json` sort key reuses a prebuilt JSON encoder (#5702) and `_obsidian_safe_stem` precompiles its regexes (#5664). Thanks @Gaurav-meena95.
> **Extractor fixes**
> - **typescript** a call resolves through a purely-local function alias (`const log = debug; log()`), failing closed on reassignment, shadowing and redeclaration (#5659, thanks @Komorebi-GZM); a generic type parameter (`class Box<T>`) is no longer emitted as a spurious type reference (#5689, thanks @m3lonxd).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [chore(release): 0.9.129 — schema 66, terse hardening + extractor fixe…](https://github.com/Graphify-Labs/graphify/commit/10e7522ede1b4ddd1421bdc6c710988dfe9bc35a) | safishamsi |
| 2026-12-09 | [chore(schema): bump 65->66 for Python @overload-nested, Cls().m(), Ja…](https://github.com/Graphify-Labs/graphify/commit/93033a906cec25aeff9aa5ec9686408a21b9ef2a) | safishamsi |
| 2026-12-09 | [fix(extract): resolve `import pkg` + `pkg.func()` into pkg/__init__.p…](https://github.com/Graphify-Labs/graphify/commit/d980b173c519fcb45d9722eb2c45c770edfc3c9d) | FazeelUsmani |
| 2026-12-09 | [fix(python): resolve a method called on a fresh instance, `Cls().m()`…](https://github.com/Graphify-Labs/graphify/commit/1263657ef73e227915239f7f40e6a34bb625f855) | ishyverma |
| 2026-12-09 | [fix(kotlin): link a function reference to the function it names (#5926)](https://github.com/Graphify-Labs/graphify/commit/86e46cd50909eeaeffbb60868b8cf87e933213ce) | ishyverma |
| 2026-12-09 | [fix(java): let a parameter hide a same-named field whatever its type …](https://github.com/Graphify-Labs/graphify/commit/46395b42275d87a011b639d4da3b572b5e1a5647) | ishyverma |
| 2026-12-09 | [fix(java): link a method reference to the method it names (#5924)](https://github.com/Graphify-Labs/graphify/commit/0352434dc36cdb3b80c95745adae3cbc5fa23c59) | ishyverma |
| 2026-12-09 | [fix(js): give named nested functions their enclosing bindings (#5935)](https://github.com/Graphify-Labs/graphify/commit/d9b10c8e57fd39446d4cbfa10149bec5b5947f8a) | Deepjyoti-Sarmah |
| 2026-12-09 | [fix(ts): type a receiver assigned from a static factory call (#5889)](https://github.com/Graphify-Labs/graphify/commit/1cfc946764cebfd4efb3a348b307877b825f6359) | ayushcodes10 |
| 2026-12-09 | [fix(typescript): resolve `Type.method()` when the corpus has no type …](https://github.com/Graphify-Labs/graphify/commit/c1ee0ec7d6108ccd6f62ad3eab00c49882721244) | ishyverma |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
