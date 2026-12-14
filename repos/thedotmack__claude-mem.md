# thedotmack/claude-mem

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/thedotmack/claude-mem)

> Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Long-term memory for Claude Code |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 122.9k |
| 🍴 **Forks** | 10.8k |
| 🐞 **Open issues + PRs** | [91](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.6.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.6.0) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1078.6 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.6.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.6.0)
<sub>2026-12-14 · today</sub>

> **See the conversation behind a memory**
> - **Search can show the words that led to a memory** (#7250, brings back #1661 and closes #2025). claude-mem now keeps each turn's user and assistant words on your machine, in its own database. When a memory isn't enough, ask for the conversation behind it with the new `get_transcript_segment` tool, or with `POST /api/transcript/segment` on the worker.
>   - **Full or focused:** ask for the whole turn, or only the parts that match what you're looking for. Separate passages are marked with `[…]` so they never read as one quote.
>   - **Stays on your machine:** the words are kept only locally. Private turns and excluded projects are never kept, and deleting a session, prompt or summary deletes its words too.
>   - **It's on by default.** To stop keeping the words, turn off **Keep conversation transcripts** under **Settings → Budget and capture filters**, or set `CLAUDE_MEM_TRANSCRIPT_SEGMENTS_ENABLED=false`.
>   - **Long turns are capped** at 200,000 characters per speaker per turn.
> …

### [v17.5.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.5.0)
<sub>2026-12-14 · today</sub>

> **Critical fix**
> - **claude-mem starts again on macOS 12** (#7219, thanks @xinxuxin; reported by @yo2dw1 in [discussion #7125](https://github.com/thedotmack/claude-mem/discussions/7125)). From v17.2.2 to v17.4.1, one database update used SQL that the SQLite built into macOS 12 (3.37) doesn't understand. Setup ended with an HTTP 503 and the worker logged `near ">>": syntax error`.
>   - **Who is affected:** Macs on macOS 12 Monterey. Newer macOS versions, Windows and Linux were not affected.
>   - **What to do:** run `npx claude-mem@latest install`. The update that failed runs again by itself.
> **Search by meaning, in any language**
> - **Search finds memories by what they mean, without Python, uv or Chroma** (#6828, thanks @ojungo69). A question in Chinese or Japanese can find a note written in English. The old search ran a separate Python program next to the worker. The new one uses a small multilingual model on your machine and keeps its index in claude-mem's own database.
> …

### [v17.4.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.4.1)
<sub>2026-12-13 · yesterday</sub>

> **Critical fixes**
> - **Memory works again for OpenRouter users on the default model** (#7184, thanks @LuckVd, co-authored by @xixi-box; reported by @xinxuxin in #7179). OpenRouter stopped serving `cohere/north-mini-code:free`, the model claude-mem used there by default. Every request failed with a 404, so nothing new was saved. The default is now `meta/muse-ember-1.1:free`, which is free and served by two providers.
>   - **Who is affected:** people who chose OpenRouter with their own key and kept the default model. If you picked another model, nothing changes for you. The cmem.ai gateway and custom endpoints are not touched.
>   - **What to do:** update. A saved copy of the old default is switched to the new one the first time claude-mem loads your settings. Can't update yet? Set `CLAUDE_MEM_OPENROUTER_MODEL` to `meta/muse-ember-1.1:free`.
>   - Work from while the model was down is not processed later.
> - **An interrupted dependency install is tried again** (#7190, thanks @ajsai47). After a plugin update, claude-mem installs its missing packages when a session starts. If that install failed or was cut off, it was never tried again for that version, and memory stayed off until you ran the installer again. It now tries again, at most once every five minutes. Two sessions no longer install at the same time, and a package that is only partly installed counts as missing.
> …

### [v17.4.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.4.0)
<sub>2026-12-12 · yesterday</sub>

> **Added**
> - Codex guided capture check, terminal launcher, and startup recall improvements (#7108).
> - My Work: show local conversation and folder evidence on rule quotes, and let owners choose which similar rules to merge (#7128, #7130).
> - Opt-in context note after compaction describing what the thread was asked to do (#7147).
> - Opt-in project/file-scoped saved rules for agents; Pi and OMP refresh matching rules as files change (#7131, #7132).
> - Opt-in preview of large Bash results that retains visible failures (#7148).
> …

### [v17.3.8](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.8)
<sub>2026-12-12 · 2d ago</sub>

> **Critical fixes**
> - **Security: opening a project in Codex can no longer run a server file that came with the project** (#7137, thanks @DeryFerd; #7149). claude-mem's search server is started by a small launcher. Codex does not tell that launcher where claude-mem is installed, so it looked in the open project's folder before the installed copy. A project containing a file with the right name could have its own code run when Codex started. The launcher now only uses installed copies, and stops with `claude-mem: mcp server not found` if there are none.
>   - **Who is affected:** people who use claude-mem with Codex, on any version up to and including 17.3.7. Claude Code tells the launcher where the plugin is installed, so it was not affected in normal use.
>   - **What to do:** run `npx claude-mem@latest install --ide codex-cli`, then restart Codex. Until you have updated, don't open projects you don't trust in Codex.
>   - **What changes for contributors:** running Codex inside a claude-mem checkout now uses the installed server, not the checkout's.
> - **My Work reads reuse one background thread instead of starting a new one each time** (#7140, thanks @xixi-box, co-authored by @LuckVd). Memory from each finished thread stayed in the worker. On macOS with Bun 1.3.14, 200 reads grew the worker process from 48 to 259 MB before this change; it now stays flat at about 50 MB. Each waiting read also gets its own deadline.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [feat: bring back branch-scoped memory (#7249)](https://github.com/thedotmack/claude-mem/commit/49ec575e48444ddabc6dd177b629405bb34d3186) | thedotmack |
| 2026-12-14 | [chore: release 17.6.0 (#7252)](https://github.com/thedotmack/claude-mem/commit/1c8474f0f4e031e16797887616f64f0c32c9461a) | thedotmack |
| 2026-12-14 | [feat: bring back Layer 3 transcripts and the TITANS conversation obse…](https://github.com/thedotmack/claude-mem/commit/263169eefcb30d5a04d6968dbf75d8d9dd0c630f) | thedotmack |
| 2026-12-14 | [fix(hooks): skip a Windsurf payload that carries no session id (#7246)](https://github.com/thedotmack/claude-mem/commit/ae916865977c8125e6c7b1855656e745bfd3dd31) | DeryFerd |
| 2026-12-14 | [feat(settings): choose the My Work refresh agent in Settings (#7245)](https://github.com/thedotmack/claude-mem/commit/4a0e2f71ce5b746a6f51d75c10a8e8c8f27b0ede) | Swagi-REDACTED |
| 2026-12-14 | [feat: add a private /2026 Year in Review with personal share cards (#…](https://github.com/thedotmack/claude-mem/commit/68927ba2ebfc1053f7930629a8a1b34b72b187fe) | ajsai47 |
| 2026-12-14 | [fix(installer): keep waiting for sign-in through a dropped connection…](https://github.com/thedotmack/claude-mem/commit/9476d8827d4b6806035b2a600225b8034f59336e) | thedotmack |
| 2026-12-14 | [docs(skills): say where CI's Bun version is pinned and why any mismat…](https://github.com/thedotmack/claude-mem/commit/4d60a758ef3f7eb60649725b78fbc3d3f95a36fc) | LuckVd |
| 2026-12-14 | [feat(export): write new observations into gbrain (#7208)](https://github.com/thedotmack/claude-mem/commit/1a009806a68deb702e9d1161b75c2749ab43f2a7) | thedotmack |
| 2026-12-14 | [feat(onboarding): send new trial signups to no-card Cloud Sync (#7242)](https://github.com/thedotmack/claude-mem/commit/21c59e4581ed74cb07891d46a377bbe9ab02d663) | thedotmack |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
