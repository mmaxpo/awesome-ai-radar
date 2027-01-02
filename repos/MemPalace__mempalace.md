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
| ⭐ **Stars** | 61.3k |
| 🍴 **Forks** | 7.7k |
| 🐞 **Open issues + PRs** | [613](https://github.com/MemPalace/mempalace/issues) |
| 💻 **Languages** | Python 94% · JavaScript 2% · Rust 1% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `chromadb` `llm` `mcp` `memory` `python` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2026-04-05 |
| 📦 **Latest release** | [v3.12.1](https://github.com/MemPalace/mempalace/releases/tag/v3.12.1) — 2026-12-25 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 37.5 MB |
| 🌐 **Website** | http://mempalaceofficial.com/ |

## 📦 Recent releases

### [v3.12.1](https://github.com/MemPalace/mempalace/releases/tag/v3.12.1) — v3.12.1 — new installs work again
<sub>2026-12-25 · 8d ago</sub>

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
<sub>2026-08-31 · 4mo ago</sub>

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
| 2027-01-01 | [Merge pull request #3368 from MemPalace/fix/hook-checkpoint-safepath](https://github.com/MemPalace/mempalace/commit/81905958dbf3935997ac3b222acea9e1bd869d4b) | igorls |
| 2026-12-31 | [Merge pull request #3373 from MemPalace/fix/deterministic-scan-convos…](https://github.com/MemPalace/mempalace/commit/cf36247a3f2bf550ef6608313523a59bd334c454) | igorls |
| 2026-12-31 | [fix(convo_miner): sort os.walk traversal in scan_convos for determini…](https://github.com/MemPalace/mempalace/commit/d5edce7e291adebd056ff8ad5b57abb7f6faa048) | igorls |
| 2026-12-31 | [Merge pull request #3369 from MemPalace/fix/stdio-readonly-hub-guard](https://github.com/MemPalace/mempalace/commit/2e8697914cc994e564ab13032f10ce9b08a27785) | igorls |
| 2026-12-31 | [Merge pull request #3363 from MemPalace/codex/shared-vectors-sqlite-fts](https://github.com/MemPalace/mempalace/commit/56d81fd62d3f495818bad44ad296663e3e9eeed7) | igorls |
| 2026-12-31 | [fix(mcp): enforce read-only mode before forwarding stdio calls to hub](https://github.com/MemPalace/mempalace/commit/936a7476d99c5aa93ef4de56dcb7b41fef7ea3ce) | igorls |
| 2026-12-31 | [fix(hooks): isolate child Python sys.path from open project cwd](https://github.com/MemPalace/mempalace/commit/3cc7de305badcd9ed9b52b2c02f0029f9fce7703) | igorls |
| 2026-12-31 | [Merge pull request #3341 from therahul-yo/fix/3321-omit-mempalace-rea…](https://github.com/MemPalace/mempalace/commit/f1e8ab3e12fd42f83d966573a4349488e1606e23) | igorls |
| 2026-12-31 | [Merge pull request #3333 from ohhobo/fix/non-object-tool-input](https://github.com/MemPalace/mempalace/commit/88d108185418254cd5c63b7555a47d10af12e9c3) | igorls |
| 2026-12-31 | [Merge pull request #3343 from ramizwebti/fix/claude-export-leading-en…](https://github.com/MemPalace/mempalace/commit/d7e6556d0fa52452c8815a9403fbb0eaade2af7b) | igorls |

[See all commits ↗](https://github.com/MemPalace/mempalace/commits)

## ⬇️ Get it

```bash
git clone https://github.com/MemPalace/mempalace.git
```
