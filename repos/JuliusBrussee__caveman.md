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
| ⭐ **Stars** | 123.6k |
| 🍴 **Forks** | 7.2k |
| 🐞 **Open issues + PRs** | [121](https://github.com/JuliusBrussee/caveman/issues) |
| 💻 **Languages** | Go 50% · JavaScript 25% · TypeScript 14% · Python 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `anthropic` `caveman` `claude` `claude-code` `llm` `meme` `prompt-engineering` `skill` `tokens` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2026-04-04 |
| 📦 **Latest release** | [v5.0.0](https://github.com/JuliusBrussee/caveman/releases/tag/v5.0.0) — 2026-11-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 24.6 MB |
| 🌐 **Website** | https://docs.caveman.so/caveman |

## 📦 Recent releases

### [v5.0.0](https://github.com/JuliusBrussee/caveman/releases/tag/v5.0.0) — Caveman 5.0.0
<sub>2026-11-29 · today</sub>

> Caveman 5.0.0 ships the v5 max-savings compression runtime: embedded pure-Go `trim-2` hybrid compression with Edit-safe `smart_max` routing as the default `compress` preset, cross-turn shingle delta compression and provider-aware TTL-aware aged epoch compaction, full multi-provider parity across Anthropic, OpenAI/Codex, Gemini, AWS Bedrock, and GCP Vertex (including WebSocket `/v1/responses` & `/chatgpt/responses` compression and non-proxy `trim-2` in Code Mode and native hooks), and a typed `HarnessAdapter` architecture across all 10 supported coding agents.
> **New**
> **Pure-Go `trim-2` hybrid compression & `smart_max` default (`savings_profile: max`)** (#1616)
> - **Embedded pure-Go `trim-2`** adds a self-contained line scorer directly inside the Go runtime (`engine/trim2`) with Edit-span contiguity preservation and deterministic routing across levels (`off`, `safe`, `balanced`, `max`, `smart_max`, `auto`).
> - **`smart_max` is the default in `compress` mode:** code and diff payloads route through Edit-safe `balanced` trimming while non-code outputs (logs, search results, prose, tool output) route through `max` trimming, with every elided payload stored in CCR for exact recovery before emission.
> - **`savings_profile: max` default** enables the full cache-safe stack out of the box (`toolschema_strip: shrink`, canonical tool ordering, MCP tool deferral, Anthropic `clear_thinking` and split 1h/5m cache TTL, local turn-effort stepping, and Gemini per-turn thinking budgets) while scoping `PrefixCache` keys by effective trim level so prefix caches stay byte-stable.
> …

### [bin-v5.0.0](https://github.com/JuliusBrussee/caveman/releases/tag/bin-v5.0.0)
<sub>2026-11-29 · today</sub>

> Signed Caveman runtime companions for macOS, Linux, and Windows. The binaries are licensed under the Apache License 2.0 (LICENSE, NOTICE); see LICENSING.md and the attached third-party notices. The ghcr.io caveman-proxy image is still built without cgo, so its code compressor handles Go source only; the caveman-proxy and caveman-engine binaries here also compress TypeScript, JavaScript, Python, Rust, Java and C/C++.

### [v4.2.0](https://github.com/JuliusBrussee/caveman/releases/tag/v4.2.0) — Caveman 4.2.0
<sub>2026-11-22 · 7d ago</sub>

> Caveman 4.2.0 adds a QuickJS Code-Mode MCP gateway (`caveman codemode` / `caveman wrap --codemode`) with multi-agent overlays, multi-harness tool-envelope unwrapping in the compression engine, cache-safe proxy optimizations (local turn-effort gating, duplicate-read collapsing, canonical tool ordering, and `defer_loading`), `@caveman-ai/middleware/codemode`, opt-in Code-Mode support in `@caveman-ai/pi` 0.4.0, and a native Codex CLI provider for `caveman-compress`.
> **New**
> **QuickJS Code-Mode MCP gateway** (#1559)
> - **`caveman-mcp codemode` and `caveman codemode`** collapse large upstream stdio and HTTP MCP catalogs into a static, prefix-cache-safe set of Code-Mode tools (`codemode_search_tools`, `codemode_execute`, `codemode_mutate`) backed by an embedded pure-Go QuickJS sandbox (`modernc.org/quickjs`) plus built-in repo and PR helpers (`batch_read`, `symbol_outline`, `pr_read`, `ci_logs`).
> - **`caveman wrap --codemode`** installs temporary per-session Code-Mode overlays for Claude Code, Codex, OpenCode, Gemini CLI, Qwen Code, Kilo, OpenClaw, Pi, and Hermes (including `config.yaml` sync-back of in-session Hermes edits; Cursor MCP configs are discovered by `caveman codemode`).
> - **Workspace MCP discovery is explicit:** workspace-local MCP definitions are loaded only when `--trust-workspace-mcp` or `CAVEMAN_TRUST_WORKSPACE_MCP=1` is set.
> …

### [bin-v4.2.0](https://github.com/JuliusBrussee/caveman/releases/tag/bin-v4.2.0)
<sub>2026-11-22 · 7d ago</sub>

> Signed Caveman runtime companions for macOS, Linux, and Windows. The binaries are licensed under the Apache License 2.0 (LICENSE, NOTICE); see LICENSING.md and the attached third-party notices. The ghcr.io caveman-proxy image is still built without cgo, so its code compressor handles Go source only; the caveman-proxy and caveman-engine binaries here also compress TypeScript, JavaScript, Python, Rust, Java and C/C++.

### [middleware-ts-v1.2.0](https://github.com/JuliusBrussee/caveman/releases/tag/middleware-ts-v1.2.0) — @caveman-ai/middleware 1.2.0
<sub>2026-11-22 · 7d ago</sub>

> - Add the `@caveman-ai/middleware/codemode` subpath (`createCodeModeToolset`):
>   a provider-agnostic, zero-dependency in-process Code-Mode toolset that
>   collapses large framework or MCP tool catalogs into three static,
>   prefix-cache-safe meta-tools (`codemode_search_tools`, `codemode_execute`,
>   and `codemode_mutate`) with BM25 discovery, structured execution pipelines,
>   and read/write separation (#1559).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [chore(release): installer depends on @caveman-ai/cli ^5.0.0 (#1619)](https://github.com/JuliusBrussee/caveman/commit/4df9715b97f1e7bfb2d5ca8a25a3a4526a8f977e) | JuliusBrussee |
| 2026-11-29 | [chore(release): pin Caveman 5.0.0, bin-v5.0.0, and @caveman-ai/cli 5.…](https://github.com/JuliusBrussee/caveman/commit/dff9016e4fad7e65712d724a89ac1c674cbe8723) | JuliusBrussee |
| 2026-11-29 | [refactor(cli): complete HarnessAdapter extraction for all 10 supporte…](https://github.com/JuliusBrussee/caveman/commit/d03713b5a65d6ce1d51417827d460356c07630f1) | JuliusBrussee |
| 2026-11-29 | [feat(proxy): v5 max-savings runtime (trim-2 smart_max, delta/epoch, m…](https://github.com/JuliusBrussee/caveman/commit/35f88ea2138eba4b1b2dc453acade17a8c8a878e) | JuliusBrussee |
| 2026-11-29 | [refactor(cli): extract typed HarnessAdapter modules and shared contra…](https://github.com/JuliusBrussee/caveman/commit/ae14b32d580f9b995523ce118a489ccedaf87211) | JuliusBrussee |
| 2026-11-29 | [refactor(hygiene): bound SessionEnd stats parsing, enforce doc releas…](https://github.com/JuliusBrussee/caveman/commit/cf253c339a2347da701a88534bd2b5bef04a7fd1) | JuliusBrussee |
| 2026-11-29 | [fix(deps): bump github.com/gobwas/ws to v1.5.0 for GO-2026-6940 (#1614)](https://github.com/JuliusBrussee/caveman/commit/b499dc042633b8592d5764015a87f2ecd7497a9d) | JuliusBrussee |
| 2026-11-26 | [docs(workflow): document clean worktree and green-CI PR workflow in A…](https://github.com/JuliusBrussee/caveman/commit/e74a11ccdb38b98d15c9f9545787c907dd15f0ab) | JuliusBrussee |
| 2026-11-24 | [chore(hygiene): remove private path references and external competito…](https://github.com/JuliusBrussee/caveman/commit/47c61be2d10a354f0c5cbe2b90959d24c06b16c6) | JuliusBrussee |
| 2026-11-24 | [docs(agents): add public Caveman ecosystem repository pointers](https://github.com/JuliusBrussee/caveman/commit/27ead7169f563b21de8eb53c71b1cef0d495f963) | JuliusBrussee |

[See all commits ↗](https://github.com/JuliusBrussee/caveman/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuliusBrussee/caveman.git
```
