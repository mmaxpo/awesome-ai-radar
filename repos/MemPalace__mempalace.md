# MemPalace/mempalace

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/MemPalace/mempalace)

> The best-benchmarked open-source AI memory system. And it's free.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | TCOS |
| **Why it's worth a look** | Top-benchmarked open-source AI memory system |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 61.1k |
| 🍴 **Forks** | 7.7k |
| 🐞 **Open issues + PRs** | [565](https://github.com/MemPalace/mempalace/issues) |
| 💻 **Languages** | Python 95% · JavaScript 2% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `chromadb` `llm` `mcp` `memory` `python` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-04-05 |
| 📦 **Latest release** | [v3.12.1](https://github.com/MemPalace/mempalace/releases/tag/v3.12.1) — 2026-12-25 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 37.9 MB |
| 🌐 **Website** | http://mempalaceofficial.com/ |

## 📦 Recent releases

### [v3.12.1](https://github.com/MemPalace/mempalace/releases/tag/v3.12.1) — v3.12.1 — new installs work again
<sub>2026-12-25 · today</sub>

> MemPalace 3.12.1 fixes new installs. 3.12.0 set no upper limit on `tokenizers`, so on Python 3.11 and newer a fresh install picks tokenizers 1.0, and every command that embeds text fails, including mining and search. Nothing else changes from 3.12.0.
> **Bug fixes**
> - **New installs can mine and search again.** tokenizers 1.0 removed `Tokenizer.enable_truncation` and `Tokenizer.enable_padding`, which both chromadb's MiniLM embedder and the EmbeddingGemma path call. The dependency is now `tokenizers>=0.15,<1`. ([#3236](https://github.com/MemPalace/mempalace/issues/3236), [#3177](https://github.com/MemPalace/mempalace/pull/3177))
> **Do I need this?**
> If mining or search fails with `'tokenizers.Tokenizer' object has no attribute 'enable_truncation'`, upgrading to 3.12.1 repairs the install:
> ```bash
> …

### [v3.12.0](https://github.com/MemPalace/mempalace/releases/tag/v3.12.0) — v3.12.0 — verbatim mining, recoverable writes
<sub>2026-11-12 · 1mo ago</sub>

> MemPalace 3.12 keeps source text and bytes intact, makes interrupted re-mines recoverable, and cuts the work needed to maintain large palaces. Timestamps and project wings now follow the same rules across tools and hooks. Antigravity gains a visual Palace explorer, and the final release review fixes graph identity collisions, concurrent checkpoint duplicates, document filtering, and newest-first pagination.
> **Upgrade notes**
> - **Python 3.10 or newer is required.** Python 3.9 is no longer supported; native wheels use the Python 3.10+ ABI.
> - **The next mine re-reads each source it covers once.** Normalization version 3 picks up the parsing and byte-preservation fixes. Drawers whose text is unchanged reuse their stored vectors; unchanged files keep their closets and AAAK summaries. Sources no longer on disk keep their existing drawers. Back up a large palace before upgrading and allow time for this first pass. ([#2813](https://github.com/MemPalace/mempalace/pull/2813))
> - **Hallways migrate to SQLite on the first hallway write.** `hallways.json` is imported transactionally into `hallways.sqlite3` and retained under an `.imported-*` name. Upgrade every installation sharing the palace, since older versions keep writing the old JSON file. After a downgrade, rebuild derived hallways with `mempalace hallways --rebuild`. ([#2895](https://github.com/MemPalace/mempalace/pull/2895))
> - **New timestamps carry an explicit UTC offset.** Legacy naive timestamps are read as local time, as they were written; existing metadata is not rewritten. Date-only filters still mean local calendar dates. Project wings also use one slug rule across CLI, MCP, mining and hooks; filters continue finding stored legacy spellings. ([#2851](https://github.com/MemPalace/mempalace/pull/2851), [upgrade details](https://github.com/MemPalace/mempalace/blob/main/CHANGELOG.md#upgrade-notes))
> …

### [v3.11.0](https://github.com/MemPalace/mempalace/releases/tag/v3.11.0) — v3.11.0 — audit, repair and opt-in EmbeddingGemma 2
<sub>2026-10-14 · 2mo ago</sub>

> A palace can now be audited and repaired in guided steps, and EmbeddingGemma 2 arrives as an opt-in embedder with native image, audio and video search. Every palace records the embedding model that built it and refuses to open with a different one. Conversation mining stops discarding text, status, search, wake-up and hub mines stay responsive on large palaces, and a round of correctness fixes from the 3.11 review hardens metadata updates, recovery and HTTP validation.
> **Upgrade notes**
> - **The first conversation mine after upgrading re-mines each conversation file it covers, once.** The exchange chunker no longer discards text (#2591), so conversation drawers filed before 3.11 count as stale and are re-chunked and re-embedded from transcripts still on disk; transcripts no longer on disk keep their drawers. Project files are not re-mined. Expect roughly 40 minutes to 3 hours per million drawers, depending on hardware. On a large palace, back up first and run it in batches at a quiet time, for example `mempalace mine <dir> --mode convos --limit 200`; an interrupted run resumes where it stopped.
> - **A palace refuses to open with a different embedding model than the one that built it.** Search, mining and MCP writes stop with a message that names the fix: set `embedding_model` (`config.json` or `MEMPALACE_EMBEDDING_MODEL`) back to the model the palace was built with, or re-embed with `mempalace repair rebuild-index`. A palace with no recorded model opens with the configured one and a warning that names `mempalace palace set-embedder`. (#2694, #2717)
> - **`EntityRegistry.research()` and `confirm_research()` are removed.** They were an opt-in, off-by-default Wikipedia lookup that nothing in the CLI, MCP server, miners or hooks called. Existing `wiki_cache` entries in `entities.json` are still read by `lookup()`. (GHSA-mrj5)
> **EmbeddingGemma 2 and embedder identity**
> …

### [v3.10.0](https://github.com/MemPalace/mempalace/releases/tag/v3.10.0) — v3.10.0 — lighter ways in for agents
<sub>2026-09-16 · 3mo ago</sub>

> Agents get lighter ways in: a 3-tool MCP server with Palace Query Language, shared-brain rules for `host:harness:project` identities, and optional native exact-vector search. New installs follow XDG, and storage fixes close a silent write-loss path, a macOS integrity refusal and several hangs.
> **Upgrade notes**
> - **`mempalace rules` no longer accepts `--agent`.** Pass `--host`, `--harness` and `--project`, then re-render any installed shared-brain block. (#2508)
> - **`get_collection()` refuses names MemPalace never reads.** Any name other than the configured drawers collection or `mempalace_closets` raises `CollectionNameMismatchError`; maintenance scripts can pass `_skip_name_check=True`. (#2446)
> - **The MCP event listing returns the newest events first when no cursor is given.** `mempalace_event_list` and `palace_coordinate` now default to newest-first unless `since_event_id` or `order` is passed; `mempalace logstream list` and `Logstream.list_events()` still default to oldest-first. (#2497)
> - **New installs keep config and palace under `~/.config/mempalace`** (or `$XDG_CONFIG_HOME/mempalace`). Existing `~/.mempalace` installs are unchanged. (#148)
> …

### [v3.9.0](https://github.com/MemPalace/mempalace/releases/tag/v3.9.0) — v3.9.0 — one hub for every agent
<sub>2026-08-31 · 3mo ago</sub>

> **v3.9.0 — one hub for every agent**
> One hub now serves every agent. CLI search reuses the live palace index instead of loading another multi-gigabyte HNSW copy, concurrent searches stop blocking each other, and skill-first coordination plus opt-in release awareness make shared-brain fleets easier to operate safely.
> **Shared hub and search**
> - **`mempalace search` reuses a healthy live Hub.** On the reported 4.99-million-vector palace, two direct CLI searches held about 18.6 GB of private RSS. Forwardable searches now reuse the Hub collection while preserving filters, ranking, output, authentication, configuration negotiation, and safe fallback behavior. (#2379)
> - **Hub reads run concurrently.** Searches no longer serialize behind one exclusive HTTP dispatch lock; reads share a writer-preferring lock while mutations remain exclusive. (#2398)
> - **Search results are clearer and faster to enrich.** Public similarity is the raw vector score, closet boost remains in effective ranking, source lookups are indexed, and duplicate enriched passages are removed. (#2399, #2143)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [fix(hooks): enforce editor routing and bounded daemon submission (#2636)](https://github.com/MemPalace/mempalace/commit/8246b2eaad376a312a203ff258a6e0c8bbf8b94d) | milla-jovovich |
| 2026-12-25 | [Merge develop into PR #2636 for exact-base validation](https://github.com/MemPalace/mempalace/commit/9704bd146c0bed2a1695624497393c9699ff2f7b) | milla-jovovich |
| 2026-12-25 | [fix(hooks): require proven completion and wing-scoped transcript dedu…](https://github.com/MemPalace/mempalace/commit/9ee9097387e8b830a10cf136702b6a9f339e92c0) | milla-jovovich |
| 2026-12-25 | [Merge develop into PR #3248 for exact-base validation](https://github.com/MemPalace/mempalace/commit/c24400775b06ff6f01c067090fb3925a4c761eca) | milla-jovovich |
| 2026-12-25 | [docs: explain SQLite exact search costs before large imports (#3247)](https://github.com/MemPalace/mempalace/commit/11fd4601813644d27bb4dee07e2113990ccaf14f) | milla-jovovich |
| 2026-12-25 | [Merge develop into PR #3247 for exact-base validation](https://github.com/MemPalace/mempalace/commit/576b60a93ceec15ce342aca06f20af8e127117e7) | milla-jovovich |
| 2026-12-25 | [test(locking): verify exclusive succession after writer death (#3246)](https://github.com/MemPalace/mempalace/commit/cd28dc52a40fb318a86522d79c6395482277c1ef) | milla-jovovich |
| 2026-12-25 | [Merge develop into PR #3246 for exact-base validation](https://github.com/MemPalace/mempalace/commit/72e09c1bb262cba7fa3c20265faba5c62a0c1c68) | milla-jovovich |
| 2026-12-25 | [fix(hallways): preserve legacy records and count compatibility (#2271)](https://github.com/MemPalace/mempalace/commit/f02bf49997ce7590679020f653d1001baae8f126) | milla-jovovich |
| 2026-12-25 | [Merge develop into PR #2271 for exact-base validation](https://github.com/MemPalace/mempalace/commit/aeed0e8b932ce37c8b2e0dc60e8f1666ff705862) | milla-jovovich |

[See all commits ↗](https://github.com/MemPalace/mempalace/commits)

## ⬇️ Get it

```bash
git clone https://github.com/MemPalace/mempalace.git
```
