# assafelovic/gpt-researcher

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/assafelovic/gpt-researcher)

> An autonomous agent that conducts deep research on any data using any LLM providers

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Autonomous agent that researches and writes reports |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 31.4k |
| 🍴 **Forks** | 4.4k |
| 🐞 **Open issues + PRs** | [51](https://github.com/assafelovic/gpt-researcher/issues) |
| 💻 **Languages** | Python 74% · TypeScript 18% · JavaScript 4% · CSS 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `python` `agent` `automation` `research` `search` `webscraping` `llms` `deepresearch` `mcp` `mcp-server` |
| 🕒 **Last activity** | 2026-12-27 (yesterday) |
| 📅 **Created** | 2023-05-12 |
| 📦 **Latest release** | [v3.9.1](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.9.1) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 59.0 MB |
| 🌐 **Website** | https://gptr.dev |

## 📦 Recent releases

### [v3.9.1](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.9.1) — v3.9.1 - Fixes for multi-agent reports, MCP and deep research
<sub>2026-12-27 · yesterday</sub>

> A small follow-up to [3.9.0](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.9.0). There are no new settings and nothing to change when you upgrade. If you are still on 3.8.1 or earlier, read the 3.9.0 notes first: that release has the security fixes.
> **Fixes**
> - **Multi-agent reports:** when a review fails and the report stops, the other sections now stop too. In 3.9.0 they could keep running and making paid model calls. Thanks to @JennyMa11 (#2630).
> - **MCP in the Python package:** `pip install gpt-researcher` now installs the MCP adapter. Before, it was missing, and MCP searches were silently replaced by Tavily. Thanks to @Dineshsoni02 (#2632).
> - **Deep research:** a finding could be credited to the wrong source when the model repeated it. Thanks to @hyofeng (#2624).
> - **Image understanding:** descriptions of charts on long pages now reach the report writer, and each one is labelled as unverified. Thanks to @praffulomg (#2628).
> …

### [v3.9.0](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.9.0) — v3.9.0 - Security fixes and more reliable multi-agent reports
<sub>2026-12-26 · 2d ago</sub>

> **Security**
> **Please upgrade if you run the web UI.** This release fixes two security problems.
> - **Script injection through chat replies.** The web UI served by the FastAPI backend displayed chat replies as raw HTML, so a web page found by the chat's search could run script in the page and, by default, start commands on the host. Chat replies and history entries are now sanitised, and local MCP commands from the browser are blocked by default. See [GHSA-xf9m-f693-q3pw](https://github.com/assafelovic/gpt-researcher/security/advisories/GHSA-xf9m-f693-q3pw). Thanks to @amanverma-wsu, @swarnpriya, @gaopeng32 and @basavesh for the report.
> - **Template injection in PDF export.** md2pdf 2.0 to 4.0 ran report text as a template ([GHSA-frgf-vm55-4hj8](https://github.com/jmaupetit/md2pdf/security/advisories/GHSA-frgf-vm55-4hj8)). md2pdf is removed. PDFs are now rendered directly with WeasyPrint, with the same look. Thanks to @zuraiz-anjum for the report.
> You can now report vulnerabilities privately from the repository's Security tab.
> **Before you upgrade**
> …

### [v3.8.1](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.8.1) — v3.8.1 - Performance and bug fixes
<sub>2026-12-16 · 12d ago</sub>

> **What's Changed**
> * ci: remove the dead AWS ECR build and Terraform deploy workflows by @assafelovic in https://github.com/assafelovic/gpt-researcher/pull/2276
> * Triage Nov 22: integrate 51 reviewed PRs and follow-up fixes by @assafelovic in https://github.com/assafelovic/gpt-researcher/pull/2352
> * fix(agent): apply the documented max_subtopics argument to the subtopic prompt by @DZH166 in https://github.com/assafelovic/gpt-researcher/pull/2307
> * fix(retrievers): honour max_results in the custom retriever by @DZH166 in https://github.com/assafelovic/gpt-researcher/pull/2309
> * fix(docker): let the Next.js API routes reach the backend container by @MJLiiii in https://github.com/assafelovic/gpt-researcher/pull/2310
> …

### [v3.8.0](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.8.0) — New paper UI, detailed reports in 3:27, and 53 community fixes
<sub>2026-11-09 · 1mo ago</sub>

> **A new UI, and detailed reports in under 4 minutes**
> <a href="https://github.com/user-attachments/assets/4d3f26cf-8ccc-413a-b17c-80aa9e1b52d1">
>   <img src="https://github.com/user-attachments/assets/3a56a008-fcbd-4373-9e40-8d6027120cfb" alt="GPT Researcher turning a question into a cited report" width="800">
> </a>
> The Next.js app has a new paper design that matches [gptr.dev](https://gptr.dev). Settings live in one modal with tabs for Research, MCP, Documents and Backend; a run shows a plain-language feed, and the sources margin slides in once writing starts. The previous UI is still available at `/classic`.
> Detailed reports now finish in **3:27 instead of 9:11**. Sections are researched in parallel, and the default writer is now `gpt-6-sol`, which starts writing within seconds instead of reasoning for close to a minute per section first. Measurements and the model comparison are in #2272.
> …

### [v3.7.0](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.7.0) — Jev update and many bug fixes and improvements
<sub>2026-09-26 · 3mo ago</sub>

> **Smarter context, no embeddings required**
> GPT Researcher now picks the context it sends to the LLM by **usefulness, not similarity**.
> Every passage scraped for a research question is scored by [Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)
> on how useful it is for answering that question, and only the passages that help are kept.
> On a benchmark of 28 research tasks replayed on identical sources:
> <img width="3200" height="1800" alt="image-1790437831580" src="https://github.com/user-attachments/assets/c2a7b305-2e60-4709-ad9c-8af09e297f9f" />
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [Merge pull request #2651 from assafelovic/release/3.9.1](https://github.com/assafelovic/gpt-researcher/commit/4ba90d3d7280a5696f562b0bb24da476171c432f) | assafelovic |
| 2026-12-27 | [fix(vision): label every image description as unverified](https://github.com/assafelovic/gpt-researcher/commit/879ad46c6f1caa6911fa1aeeebc058740d626698) | assafelovic |
| 2026-12-27 | [chore: bump the Python package to 0.18.1](https://github.com/assafelovic/gpt-researcher/commit/008878214052663b6115d46440431425bb46a0eb) | assafelovic |
| 2026-12-27 | [Merge PR #2632 into release/3.9.1](https://github.com/assafelovic/gpt-researcher/commit/d2dabade2d02d48ec1b273a6416ce2a716e4661a) | assafelovic |
| 2026-12-27 | [Merge PR #2624 into release/3.9.1](https://github.com/assafelovic/gpt-researcher/commit/d1508b8286fa6d7fef6cb112f7330ace18a976d1) | assafelovic |
| 2026-12-27 | [Merge PR #2642 into release/3.9.1](https://github.com/assafelovic/gpt-researcher/commit/8331f0e78b854cbc3bd62e844392d8c587d5606f) | assafelovic |
| 2026-12-27 | [Merge PR #2626 into release/3.9.1](https://github.com/assafelovic/gpt-researcher/commit/ec8883b7ec6cb254475719011b0d97a181d6a887) | assafelovic |
| 2026-12-27 | [Merge PR #2627 into release/3.9.1](https://github.com/assafelovic/gpt-researcher/commit/601a5064f9d9d4797c082ef10c230c8b1a30ab12) | assafelovic |
| 2026-12-27 | [Merge PR #2628 into release/3.9.1](https://github.com/assafelovic/gpt-researcher/commit/6ff04afbed75f408269cd12d67772a811faf1a85) | assafelovic |
| 2026-12-27 | [Merge PR #2630 into release/3.9.1](https://github.com/assafelovic/gpt-researcher/commit/c92f40a3dcc87d50cb11418b0b854314a16d393a) | assafelovic |

[See all commits ↗](https://github.com/assafelovic/gpt-researcher/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assafelovic/gpt-researcher.git
```
