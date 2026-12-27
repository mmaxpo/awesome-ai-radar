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
| ⭐ **Stars** | 165.4k |
| 🍴 **Forks** | 16.0k |
| 🐞 **Open issues + PRs** | [2.1k](https://github.com/Graphify-Labs/graphify/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `claude-code` `graphrag` `knowledge-graph` `codex` `openclaw` `skills` `antigravity` `gemini` `leiden` `rag` `tree-sitter` `ai-agents` `ast` `code-analysis` `code-search` `cursor` `developer-tools` `llm` `mcp` `graphify` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2026-04-03 |
| 📦 **Latest release** | [v0.9.134](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.134) — 2026-12-26 |
| 🌿 **Default branch** | `v8` |
| 💾 **Size** | 40.5 MB |
| 🌐 **Website** | graphify.com |

## 📦 Recent releases

### [v0.9.134](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.134) — 0.9.134
<sub>2026-12-26 · today</sub>

> A new-language receiver-resolution wave plus a set of incremental/watch correctness fixes. The Scala, Ruby, Zig, Dart, OCaml, PowerShell and Rust extractor changes alter extraction output, so the AST cache schema bumps (71 to 72) and those inputs re-extract on the first build after upgrading; the bare JS/TS call fix also re-extracts cached Astro files. The remaining incremental/watch fixes need no rebuild.
> **New-language call resolution**
> - **scala** a member call binds by the receiver's declared type instead of by name alone, so `repo.save()` no longer records a self-call; an untyped or ambiguous receiver emits no edge (#6338, thanks @aryanbonigala).
> - **ruby** a member call binds by the receiver's class rather than by name, and `self.class.m()` resolves to a singleton method; an untyped or ambiguous receiver emits no edge (#6319, thanks @aryanbonigala).
> - **zig** a dotted method call binds to its receiver's type instead of the first same-named method, so `Lexer.init()` and `std.heap.ArenaAllocator.init()` no longer bind to `Parser.init`; an external or unknown receiver fabricates no local edge, and same-named nested types stay distinct (#6315, thanks @Ayushraj06-bit).
> - **rust** a method call on a chained field receiver (`Builder::new().build().run()`, `self.helper().ping()`) resolves through its return type and fails closed when the type is unresolved (#6311, thanks @Gaurav-meena95).
> …

### [v0.9.133](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.133) — 0.9.133
<sub>2026-12-23 · 3d ago</sub>

> A resolver-accuracy and incremental-correctness release across Rust, Kotlin, Java, C#, Objective-C, Pascal, Python, TypeScript/JavaScript and PHP, plus a set of watch/incremental fixes. The Rust, Kotlin, Java, C#, Objective-C, Pascal and Python extractor changes alter extraction output, so the AST cache schema bumps (70 to 71) and those inputs re-extract on the first build after upgrading; the TS/JS fixes and the watch/incremental fixes need no rebuild.
> **Rust**
> - Method calls resolve on struct-literal receivers (#6243) and chained factory receivers (#6245). Thanks @Gaurav-meena95.
> **Kotlin**
> - Same-file object calls resolve through their declared owner (#6234); chained calls no longer bind to unrelated anonymous objects (#6235); a parameter that shadows a member call is respected (#6237). Thanks @xiongjianxu. `super.method()` resolves along the base chain (#6238, thanks @Gaurav-meena95).
> **Java**
> …

### [v0.9.132](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.132)
<sub>2026-12-20 · 6d ago</sub>

> A large resolver-accuracy release across Go, Kotlin, PHP, Python, TypeScript/JavaScript, Rust and Markdown, plus terse/query/analyze refinements. The Go, Kotlin, PHP, Python and Markdown extractor changes alter extraction output, so the AST cache schema bumps (68 to 70) and those inputs re-extract on the first build after upgrading; the TS/JS fixes, the Rust and incremental fixes, and the query/analyze/HTML changes need no rebuild.
> **Go**
> - **go** method calls resolve on composite-literal receivers (`Greeter{}.Greet()`, `(&Greeter{}).M()`, cross-package) (#6194, thanks @Gaurav-meena95) and on factory-typed or chained receivers (`x := pkg.NewFoo(); x.M()`, `pkg.NewBase().Ping()`) via the factory's return type (#6058, thanks @Gaurav-meena95); a method value stored in a composite literal, map, struct or select receive is traced as an indirect call (#6121, thanks @githubber-me); `Service` and `service` stay distinct types in the package fold (#6165, thanks @ayushcodes10); cross-file associated function calls resolve in Rust too (#6195, thanks @Gaurav-meena95). A Go file's same-package referrers re-extract when a declaration they use appears or goes (#6123, thanks @0xkaushik-ai).
> **Kotlin**
> - **kotlin** each overload in a class gets its own node so delegating overloads and self-recursion no longer collapse (#6118, thanks @lumpen-mya); a file using an explicit backing field (`field =`) is recovered (#6181, thanks @kayb28); local-function calls are attributed to the enclosing function (#6186, thanks @kayb28); a typealias emits a reference edge to its target type (#6221, thanks @samonide); and method calls on enum constants resolve (#6188, thanks @Gaurav-meena95).
> **PHP**
> …

### [v0.9.131](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.131)
<sub>2026-12-18 · 9d ago</sub>

> A security-and-robustness pass plus compiled-language resolver accuracy. The Objective-C, Kotlin, Java and C++ extractor changes alter extraction output, so the AST cache schema bumps (67 to 68) and those inputs re-extract on the first build after upgrading; everything else (the security, validation, cluster, serve, wiki and build fixes, and the Java enum / C# / Arduino changes) needs no rebuild.
> **Security**
> - **security** document text is redacted of secrets before it reaches an extraction backend (#6087, thanks @ayushcodes10); `validate_url` redacts embedded credentials from its error messages (including the scheme-rejection branch) and closes SSRF gaps — trailing-dot metadata hosts, unparseable resolved IPs, and the CONNECT tunnel host (#6100, thanks @SUBHA22-CODER); and `_clone_repo` validates GitHub URLs with an anchored allowlist and blocks path traversal, closing an arbitrary-host clone and a git `ext::` remote-helper RCE (#6047, thanks @RealThanhNguyxn).
> **Robustness and validation**
> - **cache** `save_cached` closes its file descriptor exactly once (no double-close of a fd another thread may have reused) and guards against short writes (#6097, thanks @SUBHA22-CODER).
> - **cluster** the topology hash uses modular addition instead of a self-cancelling XOR (label bumped to v2), and the Leiden/cache guards reject non-list cached nodes, validate `GRAPHIFY_AMBIGUOUS_SCALE`, and clamp `exclude_hubs_percentile` (#6102, thanks @SUBHA22-CODER).
> …

### [v0.9.130](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.130)
<sub>2026-12-13 · 13d ago</sub>

> A batch of extractor-accuracy and graph-integrity fixes across Java, Go, Python, C/C++, SQL, JavaScript and Markdown, plus build/export correctness. The Java overload-arity, Python repeated-call-site, Go embedded-method, C/C++ macro-body, SQL DO-block and Markdown image-reference changes alter extraction output, so the AST cache schema bumps (66 to 67) and those inputs re-extract on the first build after upgrading; everything else needs no rebuild.
> **Extractor fixes**
> - **java** a call never binds an overload its arity rules out — the fallback picks the first-declared overload among those whose arity can take the call (#5968, thanks @ishyverma); a `java.lang` annotation (`@Override`, `@Deprecated`, ...) is dropped from references only once it is still a sourceless stub after resolution, so a project annotation of the same name keeps its edge (#5970, thanks @ishyverma); and a simple same-package type name resolves through enclosing type scopes then package level (JLS 6.4.1), removing the file-order nondeterminism (#5998, thanks @crubn).
> - **go** a method call through an embedded type resolves to the promoted method (shallowest-depth, exactly-one, field-hides-method, opaque outside the type) (#6031, thanks @FazeelUsmani).
> - **python** a function that calls the same callee more than once keeps every call site instead of collapsing them to one (#5969, thanks @rajeshkumarsecure); and `pkg.Name()` resolves through a name re-exported in the package's `__init__.py`, fail-closed on ambiguity (#6030, thanks @FazeelUsmani).
> - **c/c++** a function-like block macro the grammar misparses inside a body has its inner calls walked with the enclosing function instead of dropped (#6006, thanks @Yi-111-a).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [chore(release): 0.9.134](https://github.com/Graphify-Labs/graphify/commit/64c17f0f08cccbb0ac08a538d5879ddf136c4352) | safishamsi |
| 2026-12-26 | [fix(js): keep the calls edge when a file imports and calls the same s…](https://github.com/Graphify-Labs/graphify/commit/ffa17e5e1cdfd2933db85320a426c06789d413d0) | ibraheem-latif |
| 2026-12-26 | [fix(extract): do not bind bare JS/TS calls to class methods (#6298)](https://github.com/Graphify-Labs/graphify/commit/4c83209671e9a575a8ad6b3efba4663fb26a761d) | krishna-bairagi |
| 2026-12-26 | [chore(schema): bump AST cache 71->72 for the new-language + bare-call…](https://github.com/Graphify-Labs/graphify/commit/e6f192841ab038d95b2e608ebde60650a783ef1c) | safishamsi |
| 2026-12-26 | [fix(watch): honour a queued incremental request when an explicit-path…](https://github.com/Graphify-Labs/graphify/commit/0d00f6caef92cf241660f8f2e3ecd0308aa9f494) | bobthearsonist |
| 2026-12-26 | [fix(cluster): preserve isolated external import stubs when reclusteri…](https://github.com/Graphify-Labs/graphify/commit/47b2877014fb35d5061926baa673b4245aa79f13) | nostitos |
| 2026-12-26 | [fix(extract): keep JS/TS edges through inline export aliases on updat…](https://github.com/Graphify-Labs/graphify/commit/ac8c02c2c60db613156168f45f41955c28fdf3c5) | AndresDiagoM |
| 2026-12-26 | [fix(extract): preserve incremental JS/TS edges with duplicate file na…](https://github.com/Graphify-Labs/graphify/commit/8cbed6cccc603ce708ce962227db146d30cb379a) | Samearth17 |
| 2026-12-26 | [fix(build): give a file node its bare label back once its basename st…](https://github.com/Graphify-Labs/graphify/commit/de6b6aa7534b9eb98f34edc3392feaad0245a793) | 0xkaushik-ai |
| 2026-12-26 | [fix(ruby): bind a method call by its receiver's class, not by name al…](https://github.com/Graphify-Labs/graphify/commit/31cf8250a1dbabac1963e7f7bd384c4c045b6df3) | aryanbonigala |

[See all commits ↗](https://github.com/Graphify-Labs/graphify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Graphify-Labs/graphify.git
```
