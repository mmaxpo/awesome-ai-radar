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
| ⭐ **Stars** | 162.6k |
| 🍴 **Forks** | 15.7k |
| 🐞 **Open issues + PRs** | [2.0k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-12-18 (yesterday) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.131](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.131) — 2026-12-18 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 38.4 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.131](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.131)
<sub>2026-12-18 · yesterday</sub>

> A security-and-robustness pass plus compiled-language resolver accuracy. The Objective-C, Kotlin, Java and C++ extractor changes alter extraction output, so the AST cache schema bumps (67 to 68) and those inputs re-extract on the first build after upgrading; everything else (the security, validation, cluster, serve, wiki and build fixes, and the Java enum / C# / Arduino changes) needs no rebuild.
> **Security**
> - **security** document text is redacted of secrets before it reaches an extraction backend (#6087, thanks @ayushcodes10); `validate_url` redacts embedded credentials from its error messages (including the scheme-rejection branch) and closes SSRF gaps — trailing-dot metadata hosts, unparseable resolved IPs, and the CONNECT tunnel host (#6100, thanks @SUBHA22-CODER); and `_clone_repo` validates GitHub URLs with an anchored allowlist and blocks path traversal, closing an arbitrary-host clone and a git `ext::` remote-helper RCE (#6047, thanks @RealThanhNguyxn).
> **Robustness and validation**
> - **cache** `save_cached` closes its file descriptor exactly once (no double-close of a fd another thread may have reused) and guards against short writes (#6097, thanks @SUBHA22-CODER).
> - **cluster** the topology hash uses modular addition instead of a self-cancelling XOR (label bumped to v2), and the Leiden/cache guards reject non-list cached nodes, validate `GRAPHIFY_AMBIGUOUS_SCALE`, and clamp `exclude_hubs_percentile` (#6102, thanks @SUBHA22-CODER).
> …

### [v0.9.130](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.130)
<sub>2026-12-13 · 5d ago</sub>

> A batch of extractor-accuracy and graph-integrity fixes across Java, Go, Python, C/C++, SQL, JavaScript and Markdown, plus build/export correctness. The Java overload-arity, Python repeated-call-site, Go embedded-method, C/C++ macro-body, SQL DO-block and Markdown image-reference changes alter extraction output, so the AST cache schema bumps (66 to 67) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Extractor fixes**
> - **java** a call never binds an overload its arity rules out — the fallback picks the first-declared overload among those whose arity can take the call (#5968, thanks @ishyverma); a `java.lang` annotation (`@Override`, `@Deprecated`, ...) is dropped from references only once it is still a sourceless stub after resolution, so a project annotation of the same name keeps its edge (#5970, thanks @ishyverma); and a simple same-package type name resolves through enclosing type scopes then package level (JLS 6.4.1), removing the file-order nondeterminism (#5998, thanks @crubn).
> - **go** a method call through an embedded type resolves to the promoted method (shallowest-depth, exactly-one, field-hides-method, opaque outside the type) (#6031, thanks @FazeelUsmani).
> - **python** a function that calls the same callee more than once keeps every call site instead of collapsing them to one (#5969, thanks @rajeshkumarsecure); and `pkg.Name()` resolves through a name re-exported in the package's `__init__.py`, fail-closed on ambiguity (#6030, thanks @FazeelUsmani).
> - **c/c++** a function-like block macro the grammar misparses inside a body has its inner calls walked with the enclosing function instead of dropped (#6006, thanks @Yi-111-a).
> …

### [v0.9.129](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.129)
<sub>2026-12-09 · 10d ago</sub>

> More terse-command hardening and a batch of extractor accuracy fixes across Python, Java, Kotlin, TypeScript and JavaScript. The Python (`@overload`-nested, `Cls().m()`), Java (method references, parameter shadowing) and Kotlin (function references) resolver changes alter extraction output, so the AST cache schema bumps (65 to 66) and those inputs re-extract on the first build after upgrading; the JS/TS fixes and the Python package-import fix need no rebuild.
> **Terse command fixes**
> - **terse** `importers` and `outline` match a file target by its `source_file` rather than symbol labels, preferring an exact file name over stem matches and handling dotted stems and dotted module names (#5952, #5946, #5950, thanks @imsoumya18). `callers --depth` groups each row's descendants under that row's own caller and guards against cycles (#5921, thanks @samyyy2311). `chain` finds a path that returns to a recursive FROM (#5948, thanks @imsoumya18). `tests` now fails closed on an ambiguous name, matching `callers` (#5943, thanks @imsoumya18). Null or empty `_src`/`_tgt` edge markers are ignored (#5905, thanks @Gaurav-meena95), and extra real-rg path cases were added (#5919, thanks @Deepjyoti-Sarmah).
> - **cli** `--graph=PATH` (the equals form) is honored in `section`, `diagnose`, `cluster-only`, `tree` and `export` (#5940, thanks @StuartMVG).
> **Extractor fixes**
> - **python** an `@overload`-ed nested function is located at its implementation rather than the first stub (#5955, thanks @Fatal777); a method call on a fresh instance (`Cls().m()`) resolves to the class's method, fail-closed when the name is rebound or shadowed (#5927, thanks @ishyverma); and `import pkg` + `pkg.func()` resolves into `pkg/__init__.py` (#5894, thanks @FazeelUsmani).
> …

### [v0.9.128](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.128)
<sub>2026-12-07 · 11d ago</sub>

> Follow-ups to the new terse lookup commands (a Windows-path fix for the `callers` rg cross-check), Go and Python extractor accuracy, incremental-extraction correctness, and same-output performance work. The Python `@overload` and Go vendored-package/blank-function changes alter extraction output, so the AST cache schema bumps (63 to 65) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Terse command fixes**
> - **terse** the `callers` rg cross-check now handles Windows drive paths and colons in file paths, normalizing both the rg hits and the graph's own call sites so a known caller is never mis-reported as a graph-miss (#5863, thanks @samyyy2311), and runs over the target's whole language family so a cross-extension caller is no longer hidden (#5848, thanks @imsoumya18). The commands are documented in the README (#5885, thanks @Gaurav-meena95).
> - **cli** `--graph=PATH` (the equals form) is honored in `query`, `path` and `explain` (#5898, thanks @StuartMVG).
> **Extractor fixes**
> - **python** an `@overload`-ed function or method is located at its implementation rather than the first `@overload` stub (#5892, thanks @hementhu).
> …

### [v0.9.127](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.127)
<sub>2026-12-05 · 13d ago</sub>

> A new set of terse `file:line` lookup commands (with agent instructions that route precise lookups to them), plus twenty-five community pull requests across extractor accuracy, incremental correctness, same-output performance, and robustness. The C++, bash, JavaScript, Python, Dart and Rust extractor changes alter extraction output, so the AST cache schema bumps (62 to 63) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Features**
> - **cli** new terse lookup subcommands that return `file:line` answers in tens of tokens, a cheaper alternative to `graphify query` for precise structural lookups: `graphify def/callers/callees/chain/importers/tests/outline`. `callers` runs an rg cross-check and reports the call sites the graph has no edge for, so a lookup never silently under-reports. The install templates and skill now route precise lookups to these commands and keep `query` for broad "how does this feature span files" questions.
> **Extractor fixes**
> - **cpp** a project-qualified type reference (`ns::Clock::duration`) binds only to a matching definition instead of over-binding onto an unrelated same-named symbol (#5776, thanks @ishyverma).
> - **bash** a `source` resolves through a variable a loaded file itself sets, last-load-wins and fail-closed on unknown bases (#5775, thanks @ishyverma).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [chore(release): 0.9.131 — schema 68, security + robustness + compiled…](https://github.com/Graphify-Labs/graphify/commit/05849b4d4fca94a4cba8b70501346720246106ed) | safishamsi |
| 2026-12-18 | [chore(schema): bump 67->68 for Objective-C/Kotlin/Java/C++ resolver c…](https://github.com/Graphify-Labs/graphify/commit/db23b4da628b43b63b077a7eab0cbdac49e40a76) | safishamsi |
| 2026-12-18 | [fix(cpp): credit calls in a constructor's initializer list to the con…](https://github.com/Graphify-Labs/graphify/commit/eed8c4d2deba8ba154d398ace525f05bdad33df2) | FazeelUsmani |
| 2026-12-18 | [fix(cpp): resolve cross-file namespace-qualified function calls (#6098)](https://github.com/Graphify-Labs/graphify/commit/1173376d196713aeb26535a30db8dc365a554df9) | Gaurav-meena95 |
| 2026-12-18 | [fix(java): credit calls in field initializers and initializer blocks …](https://github.com/Graphify-Labs/graphify/commit/c5c0be66dba1b7aa671eebe2ca024bd993f8819d) | FazeelUsmani |
| 2026-12-18 | [fix(java): resolve package-qualified static method calls (#6099)](https://github.com/Graphify-Labs/graphify/commit/56cbc49ede1dc1a2672c5336cbc551dfcef71c74) | Gaurav-meena95 |
| 2026-12-18 | [fix(java): exclude anonymous classes from named type resolution (#6108)](https://github.com/Graphify-Labs/graphify/commit/c5087be877716fbe7c2ec602292783f1e2072eb2) | xiongjianxu |
| 2026-12-18 | [fix(kotlin): guard recursive edges through call receivers (#6106)](https://github.com/Graphify-Labs/graphify/commit/d7491b00656186af098fa240c66e5bbbffb8fec8) | xiongjianxu |
| 2026-12-18 | [fix(kotlin): resolve bare class supertypes as inheritance (#6110)](https://github.com/Graphify-Labs/graphify/commit/19b51eb4b64ae29dd56f8c6bf3611d110a433e08) | xiongjianxu |
| 2026-12-18 | [fix(kotlin): preserve receivers under prefix negation (#6112)](https://github.com/Graphify-Labs/graphify/commit/8547768c54ae88ba3a2a2a7302584492863bb823) | xiongjianxu |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
