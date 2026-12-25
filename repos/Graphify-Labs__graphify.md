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
| ⭐ **Stars** | 164.8k |
| 🍴 **Forks** | 15.9k |
| 🐞 **Open issues + PRs** | [2.1k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-12-23 (yesterday) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.133](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.133) — 2026-12-23 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 40.0 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.133](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.133) — 0.9.133
<sub>2026-12-23 · yesterday</sub>

> A resolver-accuracy and incremental-correctness release across Rust, Kotlin, Java, C#, Objective-C, Pascal, Python, TypeScript/JavaScript and PHP, plus a set of watch/incremental fixes. The Rust, Kotlin, Java, C#, Objective-C, Pascal and Python extractor changes alter extraction output, so the AST cache schema bumps (70 to 71) and those inputs re-extract on the first build after upgrading; the TS/JS fixes and the watch/incremental fixes need no rebuild.
> **Rust**
> - Method calls resolve on struct-literal receivers (#6243) and chained factory receivers (#6245). Thanks @Gaurav-meena95.
> **Kotlin**
> - Same-file object calls resolve through their declared owner (#6234); chained calls no longer bind to unrelated anonymous objects (#6235); a parameter that shadows a member call is respected (#6237). Thanks @xiongjianxu. `super.method()` resolves along the base chain (#6238, thanks @Gaurav-meena95).
> **Java**
> …

### [v0.9.132](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.132)
<sub>2026-12-20 · 4d ago</sub>

> A large resolver-accuracy release across Go, Kotlin, PHP, Python, TypeScript/JavaScript, Rust and Markdown, plus terse/query/analyze refinements. The Go, Kotlin, PHP, Python and Markdown extractor changes alter extraction output, so the AST cache schema bumps (68 to 70) and those inputs re-extract on the first build after upgrading; the TS/JS fixes, the Rust and incremental fixes, and the query/analyze/HTML changes need no rebuild.
> **Go**
> - **go** method calls resolve on composite-literal receivers (`Greeter{}.Greet()`, `(&Greeter{}).M()`, cross-package) (#6194, thanks @Gaurav-meena95) and on factory-typed or chained receivers (`x := pkg.NewFoo(); x.M()`, `pkg.NewBase().Ping()`) via the factory's return type (#6058, thanks @Gaurav-meena95); a method value stored in a composite literal, map, struct or select receive is traced as an indirect call (#6121, thanks @githubber-me); `Service` and `service` stay distinct types in the package fold (#6165, thanks @ayushcodes10); cross-file associated function calls resolve in Rust too (#6195, thanks @Gaurav-meena95). A Go file's same-package referrers re-extract when a declaration they use appears or goes (#6123, thanks @0xkaushik-ai).
> **Kotlin**
> - **kotlin** each overload in a class gets its own node so delegating overloads and self-recursion no longer collapse (#6118, thanks @lumpen-mya); a file using an explicit backing field (`field =`) is recovered (#6181, thanks @kayb28); local-function calls are attributed to the enclosing function (#6186, thanks @kayb28); a typealias emits a reference edge to its target type (#6221, thanks @samonide); and method calls on enum constants resolve (#6188, thanks @Gaurav-meena95).
> **PHP**
> …

### [v0.9.131](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.131)
<sub>2026-12-18 · 7d ago</sub>

> A security-and-robustness pass plus compiled-language resolver accuracy. The Objective-C, Kotlin, Java and C++ extractor changes alter extraction output, so the AST cache schema bumps (67 to 68) and those inputs re-extract on the first build after upgrading; everything else (the security, validation, cluster, serve, wiki and build fixes, and the Java enum / C# / Arduino changes) needs no rebuild.
> **Security**
> - **security** document text is redacted of secrets before it reaches an extraction backend (#6087, thanks @ayushcodes10); `validate_url` redacts embedded credentials from its error messages (including the scheme-rejection branch) and closes SSRF gaps — trailing-dot metadata hosts, unparseable resolved IPs, and the CONNECT tunnel host (#6100, thanks @SUBHA22-CODER); and `_clone_repo` validates GitHub URLs with an anchored allowlist and blocks path traversal, closing an arbitrary-host clone and a git `ext::` remote-helper RCE (#6047, thanks @RealThanhNguyxn).
> **Robustness and validation**
> - **cache** `save_cached` closes its file descriptor exactly once (no double-close of a fd another thread may have reused) and guards against short writes (#6097, thanks @SUBHA22-CODER).
> - **cluster** the topology hash uses modular addition instead of a self-cancelling XOR (label bumped to v2), and the Leiden/cache guards reject non-list cached nodes, validate `GRAPHIFY_AMBIGUOUS_SCALE`, and clamp `exclude_hubs_percentile` (#6102, thanks @SUBHA22-CODER).
> …

### [v0.9.130](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.130)
<sub>2026-12-13 · 11d ago</sub>

> A batch of extractor-accuracy and graph-integrity fixes across Java, Go, Python, C/C++, SQL, JavaScript and Markdown, plus build/export correctness. The Java overload-arity, Python repeated-call-site, Go embedded-method, C/C++ macro-body, SQL DO-block and Markdown image-reference changes alter extraction output, so the AST cache schema bumps (66 to 67) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Extractor fixes**
> - **java** a call never binds an overload its arity rules out — the fallback picks the first-declared overload among those whose arity can take the call (#5968, thanks @ishyverma); a `java.lang` annotation (`@Override`, `@Deprecated`, ...) is dropped from references only once it is still a sourceless stub after resolution, so a project annotation of the same name keeps its edge (#5970, thanks @ishyverma); and a simple same-package type name resolves through enclosing type scopes then package level (JLS 6.4.1), removing the file-order nondeterminism (#5998, thanks @crubn).
> - **go** a method call through an embedded type resolves to the promoted method (shallowest-depth, exactly-one, field-hides-method, opaque outside the type) (#6031, thanks @FazeelUsmani).
> - **python** a function that calls the same callee more than once keeps every call site instead of collapsing them to one (#5969, thanks @rajeshkumarsecure); and `pkg.Name()` resolves through a name re-exported in the package's `__init__.py`, fail-closed on ambiguity (#6030, thanks @FazeelUsmani).
> - **c/c++** a function-like block macro the grammar misparses inside a body has its inner calls walked with the enclosing function instead of dropped (#6006, thanks @Yi-111-a).
> …

### [v0.9.129](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.129)
<sub>2026-12-09 · 16d ago</sub>

> More terse-command hardening and a batch of extractor accuracy fixes across Python, Java, Kotlin, TypeScript and JavaScript. The Python (`@overload`-nested, `Cls().m()`), Java (method references, parameter shadowing) and Kotlin (function references) resolver changes alter extraction output, so the AST cache schema bumps (65 to 66) and those inputs re-extract on the first build after upgrading; the JS/TS fixes and the Python package-import fix need no rebuild.
> **Terse command fixes**
> - **terse** `importers` and `outline` match a file target by its `source_file` rather than symbol labels, preferring an exact file name over stem matches and handling dotted stems and dotted module names (#5952, #5946, #5950, thanks @imsoumya18). `callers --depth` groups each row's descendants under that row's own caller and guards against cycles (#5921, thanks @samyyy2311). `chain` finds a path that returns to a recursive FROM (#5948, thanks @imsoumya18). `tests` now fails closed on an ambiguous name, matching `callers` (#5943, thanks @imsoumya18). Null or empty `_src`/`_tgt` edge markers are ignored (#5905, thanks @Gaurav-meena95), and extra real-rg path cases were added (#5919, thanks @Deepjyoti-Sarmah).
> - **cli** `--graph=PATH` (the equals form) is honored in `section`, `diagnose`, `cluster-only`, `tree` and `export` (#5940, thanks @StuartMVG).
> **Extractor fixes**
> - **python** an `@overload`-ed nested function is located at its implementation rather than the first stub (#5955, thanks @Fatal777); a method call on a fresh instance (`Cls().m()`) resolves to the class's method, fail-closed when the name is rebound or shadowed (#5927, thanks @ishyverma); and `import pkg` + `pkg.func()` resolves into `pkg/__init__.py` (#5894, thanks @FazeelUsmani).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [chore(release): 0.9.133](https://github.com/Graphify-Labs/graphify/commit/93060102f482ff4c757344187fe51b0192bdc3ad) | safishamsi |
| 2026-12-23 | [fix(watch): refresh importers after Java provider edits (#6271)](https://github.com/Graphify-Labs/graphify/commit/4d9b634b715936a1b144889ec1c1967b42086d75) | Samearth17 |
| 2026-12-23 | [fix(extract): keep a TS/JS static-factory receiver typed on an increm…](https://github.com/Graphify-Labs/graphify/commit/313620627742c20cf49d7f7abd5c8218a94acb3d) | 0xkaushik-ai |
| 2026-12-23 | [test: cover Python alias and wrapper transitions during graph updates…](https://github.com/Graphify-Labs/graphify/commit/4eb6f8d31aefb98c48ef8ae57960d236c2daf9c7) | zzaratustraa |
| 2026-12-23 | [fix(extract): resolve a re-extracted Python importer's uses edge agai…](https://github.com/Graphify-Labs/graphify/commit/07125b85e4f38a7ce2e098d4f55a1d269c77091a) | 0xkaushik-ai |
| 2026-12-23 | [fix(watch): re-extract an unchanged SQL referrer when the file defini…](https://github.com/Graphify-Labs/graphify/commit/94613e92be28d6489a0547ef90202ae4e0751945) | 0xkaushik-ai |
| 2026-12-23 | [perf(watch): reuse serialized records for exact graph comparisons (#6…](https://github.com/Graphify-Labs/graphify/commit/1af0664d44b94dab7011f6d94c5889ea15044018) | Rishi94523 |
| 2026-12-23 | [fix(extract): stop sources that never parse from blocking the manifes…](https://github.com/Graphify-Labs/graphify/commit/ec8d95f905b67e186da825205be0bad9dbedc0b5) | FazeelUsmani |
| 2026-12-23 | [fix(watch): scope JS/TS resolution-input invalidation to the enclosin…](https://github.com/Graphify-Labs/graphify/commit/b160ba4d5b35a1545ad528ef727604a2e80d41fe) | sawgatio |
| 2026-12-23 | [fix(watch): revisit Java imports when a same-named file is added (#6236)](https://github.com/Graphify-Labs/graphify/commit/7c062b85b9b474b7a6573ad68b6e3db1e3e7bec0) | xiongjianxu |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
