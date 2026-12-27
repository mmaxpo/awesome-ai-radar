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
| ⭐ **Stars** | 61.2k |
| 🍴 **Forks** | 7.7k |
| 🐞 **Open issues + PRs** | [577](https://github.com/MemPalace/mempalace/issues) |
| 💻 **Languages** | Python 95% · JavaScript 2% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `chromadb` `llm` `mcp` `memory` `python` |
| 🕒 **Last activity** | 2026-12-25 (yesterday) |
| 📅 **Created** | 2026-04-05 |
| 📦 **Latest release** | [v3.12.1](https://github.com/MemPalace/mempalace/releases/tag/v3.12.1) — 2026-12-25 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 38.4 MB |
| 🌐 **Website** | http://mempalaceofficial.com/ |

## 📦 Recent releases

### [v3.12.1](https://github.com/MemPalace/mempalace/releases/tag/v3.12.1) — v3.12.1 — new installs work again
<sub>2026-12-25 · 2d ago</sub>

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
| 2026-12-25 | [Merge pull request #3288 from MemPalace/docs/changelog-3.13.0-missing](https://github.com/MemPalace/mempalace/commit/8815db887bd3c6a078cc9bcdffacecf5f898b408) | domiscd |
| 2026-12-25 | [Merge pull request #3291 from MemPalace/fix/exchange-timestamps](https://github.com/MemPalace/mempalace/commit/ee9c165b11df30471d1b9e5a1b717bd122168214) | domiscd |
| 2026-12-25 | [Merge pull request #3275 from MemPalace/fix/short-session-verbatim](https://github.com/MemPalace/mempalace/commit/ae485c0c6cf12726e8fd266fd9d2ea48550f7614) | domiscd |
| 2026-12-25 | [Merge pull request #3226 from whoashish115/fix/aider-history-markers](https://github.com/MemPalace/mempalace/commit/b0249adf6928935226ec8090b0812c94a475a56e) | domiscd |
| 2026-12-25 | [Merge pull request #3249 from Wrestle7/fix/replay-closed-fact-alongsi…](https://github.com/MemPalace/mempalace/commit/ce33524b0269ff6e3351f229a596f5bcc1148499) | domiscd |
| 2026-12-25 | [docs(changelog): cover the fixes merged for 3.13.0](https://github.com/MemPalace/mempalace/commit/30f736003f01edb25e9688f33e22d3716f466a2a) | domiscd |
| 2026-12-25 | [Merge develop into fix/exchange-timestamps](https://github.com/MemPalace/mempalace/commit/cb61d6c54547226afee8b9ee52f48553fa4b2ae4) | domiscd |
| 2026-12-25 | [Merge pull request #3262 from MemPalace/fix/moved-drawer-mine-collision](https://github.com/MemPalace/mempalace/commit/a375a5f40525823420749530d09deb10b3b993f9) | domiscd |
| 2026-12-25 | [Merge pull request #3311 from MemPalace/fix/tunnel-write-bad-record](https://github.com/MemPalace/mempalace/commit/8cf788f5de361b0aebe8244086936aa7bd1eb512) | domiscd |
| 2026-12-25 | [Merge pull request #3261 from MemPalace/fix/cursor-mine-parser-python](https://github.com/MemPalace/mempalace/commit/f8046f1927c9ec7a5e2baa7877303265d8987464) | domiscd |

[See all commits ↗](https://github.com/MemPalace/mempalace/commits)

## ⬇️ Get it

```bash
git clone https://github.com/MemPalace/mempalace.git
```
