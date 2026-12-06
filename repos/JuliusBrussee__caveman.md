# JuliusBrussee/caveman

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/JuliusBrussee/caveman)

> why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Skill + proxy that makes coding agents talk in far fewer tokens |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 125.2k |
| 🍴 **Forks** | 7.3k |
| 🐞 **Open issues + PRs** | [142](https://github.com/JuliusBrussee/caveman/issues) |
| 💻 **Languages** | Go 51% · JavaScript 25% · TypeScript 14% · Python 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `anthropic` `caveman` `claude` `claude-code` `llm` `meme` `prompt-engineering` `skill` `tokens` |
| 🕒 **Last activity** | 2026-12-05 (yesterday) |
| 📅 **Created** | 2026-04-04 |
| 📦 **Latest release** | [v5.1.0](https://github.com/JuliusBrussee/caveman/releases/tag/v5.1.0) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.1 MB |
| 🌐 **Website** | https://docs.caveman.so/caveman |

## 📦 Recent releases

### [v5.1.0](https://github.com/JuliusBrussee/caveman/releases/tag/v5.1.0) — Caveman 5.1.0
<sub>2026-11-30 · 6d ago</sub>

> Caveman 5.1.0 hardens `trim-2`, proxy prefix caching, and `caveman_retrieve` recovery across real multi-turn coding and knowledge-work sessions — cutting unnecessary recovery loops with deterministic verified omission summaries, multi-language/UI/SQL/HCL/diff/prose unit pooling, and fail-open verbatim code fallback. Across a new reproducible 32-task wrapped Claude Code benchmark (`claude-sonnet-5-5`, Direct vs Caveman, fail-closed full-file review and all recovery calls included), Caveman cuts total session cost by **42.9%** (`$1.6615 → $0.9482`), session input tokens by **16.3%** (`2,447,108 → 2,047,020`, 95% CI `5.1%–26.6%`), and provider cache-write tokens by **57.2%** (`497,432 → 212,966`) while passing **32/32** tasks with **0** cache busts and **0** recoveries across all 27 SWE tasks.
> **New**
> **Verified omission summaries & multi-domain `trim-2` unit pooling** (#1623)
> - **Deterministic verified annotations (`engine/trim2/annotate.go`):** active `trim-2` runs summarize folded spans with verified facts (`0 errors/warnings`, folded symbol ranges, diff file lists, Markdown headings, YAML keys) plus a 1-line contract note so agents answer directly without unneeded `caveman_retrieve` round trips.
> - **Broad language and document coverage (`engine/trim2/units.go`, `semantic.go`):** adds declaration/unit pooling, rare-symbol pinning, and boilerplate template folding across Go, Python, Rust, React/TSX, CSS, SQL, Terraform HCL, git diffs, and Markdown prose.
> - **Reproducible 32-task Direct vs Caveman benchmark (`benchmarks/trim2-bench/`):** exercises real `caveman-proxy`, `caveman-mcp`, and `codemode` binaries across 26 coding & infrastructure tasks, 5 non-SWE tasks (legal, finance, SecOps, support, data science), and 1 fail-closed full-file review control (32 total), with committed live (`claude-sonnet-5-5`, `benchmark_counterfactual`) and offline wire (`o200k_base`, `inferred`, **85.7%** wire cut) reports.
> …

### [bin-v5.1.0](https://github.com/JuliusBrussee/caveman/releases/tag/bin-v5.1.0)
<sub>2026-11-30 · 6d ago</sub>

> Signed Caveman runtime companions for macOS, Linux, and Windows. The binaries are licensed under the Apache License 2.0 (LICENSE, NOTICE); see LICENSING.md and the attached third-party notices. The ghcr.io caveman-proxy image is still built without cgo, so its code compressor handles Go source only; the caveman-proxy and caveman-engine binaries here also compress TypeScript, JavaScript, Python, Rust, Java and C/C++.

### [v5.0.0](https://github.com/JuliusBrussee/caveman/releases/tag/v5.0.0) — Caveman 5.0.0
<sub>2026-11-29 · 7d ago</sub>

> Caveman 5.0.0 ships the v5 max-savings compression runtime: embedded pure-Go `trim-2` hybrid compression with Edit-safe `smart_max` routing as the default `compress` preset, cross-turn shingle delta compression and provider-aware TTL-aware aged epoch compaction, full multi-provider parity across Anthropic, OpenAI/Codex, Gemini, AWS Bedrock, and GCP Vertex (including WebSocket `/v1/responses` & `/chatgpt/responses` compression and non-proxy `trim-2` in Code Mode and native hooks), and a typed `HarnessAdapter` architecture across all 10 supported coding agents.
> **New**
> **Pure-Go `trim-2` hybrid compression & `smart_max` default (`savings_profile: max`)** (#1616)
> - **Embedded pure-Go `trim-2`** adds a self-contained line scorer directly inside the Go runtime (`engine/trim2`) with Edit-span contiguity preservation and deterministic routing across levels (`off`, `safe`, `balanced`, `max`, `smart_max`, `auto`).
> - **`smart_max` is the default in `compress` mode:** code and diff payloads route through Edit-safe `balanced` trimming while non-code outputs (logs, search results, prose, tool output) route through `max` trimming, with every elided payload stored in CCR for exact recovery before emission.
> - **`savings_profile: max` default** enables the full cache-safe stack out of the box (`toolschema_strip: shrink`, canonical tool ordering, MCP tool deferral, Anthropic `clear_thinking` and split 1h/5m cache TTL, local turn-effort stepping, and Gemini per-turn thinking budgets) while scoping `PrefixCache` keys by effective trim level so prefix caches stay byte-stable.
> …

### [bin-v5.0.0](https://github.com/JuliusBrussee/caveman/releases/tag/bin-v5.0.0)
<sub>2026-11-29 · 7d ago</sub>

> Signed Caveman runtime companions for macOS, Linux, and Windows. The binaries are licensed under the Apache License 2.0 (LICENSE, NOTICE); see LICENSING.md and the attached third-party notices. The ghcr.io caveman-proxy image is still built without cgo, so its code compressor handles Go source only; the caveman-proxy and caveman-engine binaries here also compress TypeScript, JavaScript, Python, Rust, Java and C/C++.

### [v4.2.0](https://github.com/JuliusBrussee/caveman/releases/tag/v4.2.0) — Caveman 4.2.0
<sub>2026-11-22 · 14d ago</sub>

> Caveman 4.2.0 adds a QuickJS Code-Mode MCP gateway (`caveman codemode` / `caveman wrap --codemode`) with multi-agent overlays, multi-harness tool-envelope unwrapping in the compression engine, cache-safe proxy optimizations (local turn-effort gating, duplicate-read collapsing, canonical tool ordering, and `defer_loading`), `@caveman-ai/middleware/codemode`, opt-in Code-Mode support in `@caveman-ai/pi` 0.4.0, and a native Codex CLI provider for `caveman-compress`.
> **New**
> **QuickJS Code-Mode MCP gateway** (#1559)
> - **`caveman-mcp codemode` and `caveman codemode`** collapse large upstream stdio and HTTP MCP catalogs into a static, prefix-cache-safe set of Code-Mode tools (`codemode_search_tools`, `codemode_execute`, `codemode_mutate`) backed by an embedded pure-Go QuickJS sandbox (`modernc.org/quickjs`) plus built-in repo and PR helpers (`batch_read`, `symbol_outline`, `pr_read`, `ci_logs`).
> - **`caveman wrap --codemode`** installs temporary per-session Code-Mode overlays for Claude Code, Codex, OpenCode, Gemini CLI, Qwen Code, Kilo, OpenClaw, Pi, and Hermes (including `config.yaml` sync-back of in-session Hermes edits; Cursor MCP configs are discovered by `caveman codemode`).
> - **Workspace MCP discovery is explicit:** workspace-local MCP definitions are loaded only when `--trust-workspace-mcp` or `CAVEMAN_TRUST_WORKSPACE_MCP=1` is set.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [docs(branding): call the engine Harness without a version label (#1659)](https://github.com/JuliusBrussee/caveman/commit/c1b12c1771c2314a7f2ea0ec7d503f50e323f6c4) | JuliusBrussee |
| 2026-11-30 | [docs(readme): add warm Acknowledgments section crediting upstream ope…](https://github.com/JuliusBrussee/caveman/commit/41d4d9afb04a62a4ced3285326998b44895493b1) | JuliusBrussee |
| 2026-11-30 | [chore(release): pin Caveman 5.1.0, bin-v5.1.0, and @caveman-ai/cli 5.…](https://github.com/JuliusBrussee/caveman/commit/35c0b3066f039a5e49f07faec2585270da15e37f) | JuliusBrussee |
| 2026-11-30 | [fix(trim2): harden trim-2, cut recoveries with verified summaries, ad…](https://github.com/JuliusBrussee/caveman/commit/926d5a934e6356ae12a39db161f6005e1be5e0d6) | JuliusBrussee |
| 2026-11-29 | [docs: explain the trim-2 model and the 5.0 compress-mode defaults (#1…](https://github.com/JuliusBrussee/caveman/commit/a8c62ab1661162dab985d7a0473a1d0ee122624c) | JuliusBrussee |
| 2026-11-29 | [chore(release): installer depends on @caveman-ai/cli ^5.0.0 (#1619)](https://github.com/JuliusBrussee/caveman/commit/4df9715b97f1e7bfb2d5ca8a25a3a4526a8f977e) | JuliusBrussee |
| 2026-11-29 | [chore(release): pin Caveman 5.0.0, bin-v5.0.0, and @caveman-ai/cli 5.…](https://github.com/JuliusBrussee/caveman/commit/dff9016e4fad7e65712d724a89ac1c674cbe8723) | JuliusBrussee |
| 2026-11-29 | [refactor(cli): complete HarnessAdapter extraction for all 10 supporte…](https://github.com/JuliusBrussee/caveman/commit/d03713b5a65d6ce1d51417827d460356c07630f1) | JuliusBrussee |
| 2026-11-29 | [feat(proxy): v5 max-savings runtime (trim-2 smart_max, delta/epoch, m…](https://github.com/JuliusBrussee/caveman/commit/35f88ea2138eba4b1b2dc453acade17a8c8a878e) | JuliusBrussee |
| 2026-11-29 | [refactor(cli): extract typed HarnessAdapter modules and shared contra…](https://github.com/JuliusBrussee/caveman/commit/ae14b32d580f9b995523ce118a489ccedaf87211) | JuliusBrussee |

[See all commits ↗](https://github.com/JuliusBrussee/caveman/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuliusBrussee/caveman.git
```
