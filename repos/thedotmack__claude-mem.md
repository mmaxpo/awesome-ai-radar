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
| ⭐ **Stars** | 123.7k |
| 🍴 **Forks** | 10.9k |
| 🐞 **Open issues + PRs** | [117](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.18.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.18.0) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1206.8 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.18.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.18.0)
<sub>2026-12-21 · today</sub>

> **Follow a question back to the evidence**
> - **MemSearch can reuse what it learns from a follow-up.** Start with search, timeline and selected observations as usual. If a deployment note says a rollout succeeded but leaves out which service timed out, ask for a local re-observation. The focused TITANS observer checks existing notes and can revisit the relevant archived text, including turns that never produced a note. It searches the combined findings again and reports which saved notes it considered, which events it revisited and which findings it added. (#7625)
> - **Keep the new evidence when you choose.** Preview `reobserve_transcript` to see the scope and maximum model calls. Applying the request uses an installed local Ollama model. Save supported findings explicitly with `save_meta_observation` or the CLI’s `observer dream --dynamic --apply --save`. The local index keeps earlier notes alongside the additions. A later question can combine saved actions and quantities from the same source without sending the original event text to the model again.
> - **Check the citations before relying on a total.** The worker checks new quotes against archived text and computes sums from cited quantities. Partial or resumed pages yield no whole-series answer. Coverage is limited to the permitted archive, and deciding whether two accounts describe the same event still takes judgment. [How local re-observation works](https://github.com/thedotmack/claude-mem/blob/v17.18.0/docs/architecture/layer-3-replay.md#reusing-evidence-after-a-clarification)
> **More reliable history and knowledge exports**
> - Session batches and memory exports now put the newest sessions first even when older records use seconds and newer records use milliseconds. (#7604 by @dark13b)
> …

### [v17.17.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.17.0)
<sub>2026-12-20 · today</sub>

> **Your year in review, at your pace**
> - **Come back to Wrapped when you are ready.** The native invitation in supported Claude and Codex windows stays open without a countdown. Switch windows to hide it and return to the same window to bring it back. Press Esc or click × to dismiss reminders for this profile. The recap command remains available. If startup could not show a panel, a later startup or compaction can try again. Text-only hosts keep the scheduled message. (#7559, #7561, #7592)
> - **Open your private recap** with `/2026` in Claude Code, `$2026` in Codex with the shortcut installed, or `npx claude-mem@latest 2026` in a terminal. The finale illustrates how your tools could share context. Watching it transfers no memories. Eligible visitors can explore a card-free Cloud Sync trial. **Draft on X** opens a composer with the caption and public link. You choose whether to attach your card and post. (#7591)
> - Fixed repeat invitations after a restart, reduced window polling on macOS and kept open panels from holding the Windows plugin directory during updates. (#7598)
> - **Privacy and measurement.** A local profile gets one of two invitation layouts, with or without a second button for the community post. Anonymous telemetry can report layout, delivery, visibility and outcomes. With telemetry explicitly enabled, the automatically opened local preview can report actions such as seeing an offer or opening a draft for up to three minutes. This excludes memory contents and paths. Saved reports reopen offline. Set `DO_NOT_TRACK=1` to opt out. [How measurement works](https://github.com/thedotmack/claude-mem/blob/v17.17.0/docs/year-in-review.md#measuring-the-2026-invitation) (#7560, #7592)
> **Setup, recall and everyday fixes**
> …

### [v17.16.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.16.1)
<sub>2026-12-20 · yesterday</sub>

> **Starting a Cloud Sync trial connects this computer in the same step**
> - **Choosing the free Cloud Sync trial on the setup page now brings this computer along** (#7548 by @thedotmack). Since 17.3.1 the trial opened in a separate tab, and you had to come back to setup and press Connect your device afterwards; most people stopped in between. Now the installer opens the trial with this computer attached: start the trial, type the code the setup page shows when cmem.ai asks, and this computer syncs.
>   - The trial never depends on the connection. If the installer can't attach this computer, or no new tab opens within 15 seconds, the setup page offers the direct trial link as before.

### [v17.16.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.16.0)
<sub>2026-12-20 · yesterday</sub>

> **A Cloud Sync status line at the top of every session**
> - **Every session now opens with one line about Cloud Sync** (#7516 by @thedotmack), where the free-trial pitch used to be. It shows whether sync is on, how many memories and computers you have, and when this computer last synced.
>   - **On a Cloud Sync trial**, the line shows the days left. Without a saved card it links to https://cmem.ai/add-card, where you can add one for $0 today.
>   - **When sync is behind or stuck**, the line says how many records are waiting to upload, or how many need attention.
>   - **Without Cloud Sync**, the line offers a 30-day free trial at https://cmem.ai/try-sync. A stopped plan links to https://cmem.ai/restart-sync.
>   - The line costs your session no wait: claude-mem asks cmem.ai for your plan at most every 15 minutes, in the background, and never asks any other server.
> …

### [v17.15.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.15.2)
<sub>2026-12-20 · yesterday</sub>

> **Fixes search by meaning on many Intel and AMD computers**
> - **Search by meaning finds the right memories again on x86 processors without VNNI** (#7543 by @thedotmack, reported by @Sceletor in #7537). Since 17.5.0, these computers gave nearly every memory the same fingerprint, so the right one often did not come up. This affects AMD Ryzen up to the 5000 series and most Intel desktop processors before the 12th generation. Apple Silicon and other ARM computers were not affected.
>   - **Your search index is rebuilt for you** on every Intel and AMD computer, on your own machine and at low priority. It uses no model tokens, and your memories do not change. With a large history it can take a while; until it finishes, some older memories are found by keyword only.
> **Auto-update**
> - **A Mac that goes to sleep during an update no longer has that update cancelled when it wakes** (#7541 by @thedotmack).
> **Other fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [fix(grok-bot): run the inject script on Windows and from paths with s…](https://github.com/thedotmack/claude-mem/commit/242bfc03da1b3948c5e982e059399e35b160fec4) | Aashutosh-Mahajan |
| 2026-12-21 | [fix(search): use trigram candidates for observation substring fallbac…](https://github.com/thedotmack/claude-mem/commit/7807d07f8680993a4d9ec995b10427259e541f1d) | wzxsdf |
| 2026-12-21 | [feat(examples): add Composio save and recall workflow (#7634)](https://github.com/thedotmack/claude-mem/commit/0f1f9b1d01e76d2e9f09a6c4e1e1c688069cffc3) | wzxsdf |
| 2026-12-21 | [fix(context): list a summary's file stored as a JSON string in recent…](https://github.com/thedotmack/claude-mem/commit/5b4a2b839a9193b142daeb1ee0b15a20d93373ec) | HEOJUNFO |
| 2026-12-21 | [fix(sqlite): order the project catalog across seconds and millisecond…](https://github.com/thedotmack/claude-mem/commit/ce4fb23abd492ba9a8ac90b0ca38d74891d7a811) | mihirr-spec |
| 2026-12-21 | [docs: sync changelog for v17.18.0](https://github.com/thedotmack/claude-mem/commit/a52101a9ebc791310902c9b066b2e26248da4918) | thedotmack |
| 2026-12-21 | [chore: bump version to 17.18.0 (#7630)](https://github.com/thedotmack/claude-mem/commit/a658dd9b3478eb2fad3d4419d72309012d33d02e) | thedotmack |
| 2026-12-21 | [feat(search): reuse cited observations and revisit missing evidence (…](https://github.com/thedotmack/claude-mem/commit/62e67eea964729746712fa78ad49d7dc52d4c1c3) | thedotmack |
| 2026-12-21 | [fix(corpus): keep file paths stored as a plain string in knowledge co…](https://github.com/thedotmack/claude-mem/commit/72eed313d8d19e7e24400f41cd88c809cc83dd6d) | HEOJUNFO |
| 2026-12-21 | [fix(work-view): read request-ledger epochs across seconds and millise…](https://github.com/thedotmack/claude-mem/commit/89ac1b041a3390b8c85edbc794e85c312008f941) | LuckVd |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
