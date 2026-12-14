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
| ⭐ **Stars** | 160.9k |
| 🍴 **Forks** | 15.5k |
| 🐞 **Open issues + PRs** | [2.0k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-12-13 (yesterday) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.130](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.130) — 2026-12-13 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 38.4 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.130](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.130)
<sub>2026-12-13 · yesterday</sub>

> A batch of extractor-accuracy and graph-integrity fixes across Java, Go, Python, C/C++, SQL, JavaScript and Markdown, plus build/export correctness. The Java overload-arity, Python repeated-call-site, Go embedded-method, C/C++ macro-body, SQL DO-block and Markdown image-reference changes alter extraction output, so the AST cache schema bumps (66 to 67) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Extractor fixes**
> - **java** a call never binds an overload its arity rules out — the fallback picks the first-declared overload among those whose arity can take the call (#5968, thanks @ishyverma); a `java.lang` annotation (`@Override`, `@Deprecated`, ...) is dropped from references only once it is still a sourceless stub after resolution, so a project annotation of the same name keeps its edge (#5970, thanks @ishyverma); and a simple same-package type name resolves through enclosing type scopes then package level (JLS 6.4.1), removing the file-order nondeterminism (#5998, thanks @crubn).
> - **go** a method call through an embedded type resolves to the promoted method (shallowest-depth, exactly-one, field-hides-method, opaque outside the type) (#6031, thanks @FazeelUsmani).
> - **python** a function that calls the same callee more than once keeps every call site instead of collapsing them to one (#5969, thanks @rajeshkumarsecure); and `pkg.Name()` resolves through a name re-exported in the package's `__init__.py`, fail-closed on ambiguity (#6030, thanks @FazeelUsmani).
> - **c/c++** a function-like block macro the grammar misparses inside a body has its inner calls walked with the enclosing function instead of dropped (#6006, thanks @Yi-111-a).
> …

### [v0.9.129](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.129)
<sub>2026-12-09 · 5d ago</sub>

> More terse-command hardening and a batch of extractor accuracy fixes across Python, Java, Kotlin, TypeScript and JavaScript. The Python (`@overload`-nested, `Cls().m()`), Java (method references, parameter shadowing) and Kotlin (function references) resolver changes alter extraction output, so the AST cache schema bumps (65 to 66) and those inputs re-extract on the first build after upgrading; the JS/TS fixes and the Python package-import fix need no rebuild.
> **Terse command fixes**
> - **terse** `importers` and `outline` match a file target by its `source_file` rather than symbol labels, preferring an exact file name over stem matches and handling dotted stems and dotted module names (#5952, #5946, #5950, thanks @imsoumya18). `callers --depth` groups each row's descendants under that row's own caller and guards against cycles (#5921, thanks @samyyy2311). `chain` finds a path that returns to a recursive FROM (#5948, thanks @imsoumya18). `tests` now fails closed on an ambiguous name, matching `callers` (#5943, thanks @imsoumya18). Null or empty `_src`/`_tgt` edge markers are ignored (#5905, thanks @Gaurav-meena95), and extra real-rg path cases were added (#5919, thanks @Deepjyoti-Sarmah).
> - **cli** `--graph=PATH` (the equals form) is honored in `section`, `diagnose`, `cluster-only`, `tree` and `export` (#5940, thanks @StuartMVG).
> **Extractor fixes**
> - **python** an `@overload`-ed nested function is located at its implementation rather than the first stub (#5955, thanks @Fatal777); a method call on a fresh instance (`Cls().m()`) resolves to the class's method, fail-closed when the name is rebound or shadowed (#5927, thanks @ishyverma); and `import pkg` + `pkg.func()` resolves into `pkg/__init__.py` (#5894, thanks @FazeelUsmani).
> …

### [v0.9.128](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.128)
<sub>2026-12-07 · 6d ago</sub>

> Follow-ups to the new terse lookup commands (a Windows-path fix for the `callers` rg cross-check), Go and Python extractor accuracy, incremental-extraction correctness, and same-output performance work. The Python `@overload` and Go vendored-package/blank-function changes alter extraction output, so the AST cache schema bumps (63 to 65) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Terse command fixes**
> - **terse** the `callers` rg cross-check now handles Windows drive paths and colons in file paths, normalizing both the rg hits and the graph's own call sites so a known caller is never mis-reported as a graph-miss (#5863, thanks @samyyy2311), and runs over the target's whole language family so a cross-extension caller is no longer hidden (#5848, thanks @imsoumya18). The commands are documented in the README (#5885, thanks @Gaurav-meena95).
> - **cli** `--graph=PATH` (the equals form) is honored in `query`, `path` and `explain` (#5898, thanks @StuartMVG).
> **Extractor fixes**
> - **python** an `@overload`-ed function or method is located at its implementation rather than the first `@overload` stub (#5892, thanks @hementhu).
> …

### [v0.9.127](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.127)
<sub>2026-12-05 · 9d ago</sub>

> A new set of terse `file:line` lookup commands (with agent instructions that route precise lookups to them), plus twenty-five community pull requests across extractor accuracy, incremental correctness, same-output performance, and robustness. The C++, bash, JavaScript, Python, Dart and Rust extractor changes alter extraction output, so the AST cache schema bumps (62 to 63) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **cli** new terse lookup subcommands that return `file:line` answers in tens of tokens, a cheaper alternative to `graphify query` for precise structural lookups: `graphify def/callers/callees/chain/importers/tests/outline`. `callers` runs an rg cross-check and reports the call sites the graph has no edge for, so a lookup never silently under-reports. The install templates and skill now route precise lookups to these commands and keep `query` for broad "how does this feature span files" questions.
> **Extractor fixes**
> - **cpp** a project-qualified type reference (`ns::Clock::duration`) binds only to a matching definition instead of over-binding onto an unrelated same-named symbol (#5776, thanks @ishyverma).
> - **bash** a `source` resolves through a variable a loaded file itself sets, last-load-wins and fail-closed on unknown bases (#5775, thanks @ishyverma).
> …

### [v0.9.126](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.126)
<sub>2026-12-03 · 11d ago</sub>

> Legacy-language resolution (Java interface dispatch, VB.NET cross-file calls), generic-type-parameter accuracy for Dart and Rust, more TypeScript and incremental-extraction correctness, and a batch of same-output performance work, from twenty community pull requests. The Dart, Rust, Java, VB.NET and TypeScript extractor changes alter extraction output, so the AST cache schema bumps (61 to 62) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Extractor fixes**
> - **java** an interface method call additively dispatches to its implementers, arity-matched and constructor-excluded, matching the C#/Kotlin/Go/Swift dispatch passes (#5323, thanks @livingforelvis).
> - **vbnet** a call resolves cross-file to a Module member, a typed local's member, or a C# static, fail-closed on ambiguity, with a cross-language guard so a bare C# name never falsely reaches a VB Module member (#4573, thanks @Deepjyoti-Sarmah).
> - **dart** a generic type parameter (`class Box<T extends Base>`) is no longer emitted as a spurious type reference (#5683, thanks @m3lonxd).
> - **rust** a generic type parameter (`struct Box<T: Trait>`, including associated items under an `impl`/`trait`) is skipped when collecting type references, leaving lifetimes and const generics alone (#5680, thanks @Max17190).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [test(terse): gate rg-cross-check assertions on ripgrep availability (…](https://github.com/Graphify-Labs/graphify/commit/27692ddcecec0e183315329e8f418a7c1ff62244) | safishamsi |
| 2026-12-13 | [chore(release): 0.9.130 — schema 67, extractor accuracy + graph integ…](https://github.com/Graphify-Labs/graphify/commit/8eb5e25e13da200fd8bef51aa07a45626f690acc) | safishamsi |
| 2026-12-13 | [chore(schema): bump 66->67 for Java/C# overload-arity, Python repeate…](https://github.com/Graphify-Labs/graphify/commit/c0aaa70186703935fa919ec20a2cfb27298d1987) | safishamsi |
| 2026-12-13 | [fix(sql): locate a routine after a DO block at its own create line (#…](https://github.com/Graphify-Labs/graphify/commit/b92cc20cdf60456d083a7da2f1a6ef220c2f416f) | ayushcodes10 |
| 2026-12-13 | [fix(extract): keep calls inside C/C++ block macro bodies (#6006)](https://github.com/Graphify-Labs/graphify/commit/9fc3ded7490a85cd2a2aa6745788cfcd3583addb) | Yi-111-a |
| 2026-12-13 | [fix(go): resolve calls to methods promoted from embedded types (#6031)](https://github.com/Graphify-Labs/graphify/commit/80c860ea02d8e7486f9f08d21cb60df3ff55ba2f) | FazeelUsmani |
| 2026-12-13 | [fix(extract): preserve repeated Python call-site evidence (#5969)](https://github.com/Graphify-Labs/graphify/commit/e4816ed7d318475bf5cd1a0a8ad07b6aa8b4752a) | rajeshkumarsecure |
| 2026-12-13 | [fix(extract): resolve `pkg.Name()` through a re-export in pkg/__init_…](https://github.com/Graphify-Labs/graphify/commit/36aad393cdc0aaf5bc5815d4b38879fbcb209196) | FazeelUsmani |
| 2026-12-13 | [fix(java): drop java.lang annotations from references, like stdlib de…](https://github.com/Graphify-Labs/graphify/commit/9ed9d9452f03cb26957e1a632d6928d3a83778e8) | ishyverma |
| 2026-12-13 | [fix(java): never bind a call to an overload its arity rules out (#5968)](https://github.com/Graphify-Labs/graphify/commit/9a851bfd495ed25764dfadab0922a96d20e53d47) | ishyverma |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
