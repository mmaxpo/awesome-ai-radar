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
| 🐞 **Open issues + PRs** | [32](https://github.com/assafelovic/gpt-researcher/issues) |
| 💻 **Languages** | Python 74% · TypeScript 18% · JavaScript 4% · CSS 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `python` `agent` `automation` `research` `search` `webscraping` `llms` `deepresearch` `mcp` `mcp-server` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2023-05-12 |
| 📦 **Latest release** | [v3.9.0](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.9.0) — 2026-12-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 59.0 MB |
| 🌐 **Website** | https://gptr.dev |

## 📦 Recent releases

### [v3.9.0](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.9.0) — v3.9.0 - Security fixes and more reliable multi-agent reports
<sub>2026-12-26 · yesterday</sub>

> **Security**
> **Please upgrade if you run the web UI.** This release fixes two security problems.
> - **Script injection through chat replies.** The web UI served by the FastAPI backend displayed chat replies as raw HTML, so a web page found by the chat's search could run script in the page and, by default, start commands on the host. Chat replies and history entries are now sanitised, and local MCP commands from the browser are blocked by default. See [GHSA-xf9m-f693-q3pw](https://github.com/assafelovic/gpt-researcher/security/advisories/GHSA-xf9m-f693-q3pw). Thanks to @amanverma-wsu, @swarnpriya, @gaopeng32 and @basavesh for the report.
> - **Template injection in PDF export.** md2pdf 2.0 to 4.0 ran report text as a template ([GHSA-frgf-vm55-4hj8](https://github.com/jmaupetit/md2pdf/security/advisories/GHSA-frgf-vm55-4hj8)). md2pdf is removed. PDFs are now rendered directly with WeasyPrint, with the same look. Thanks to @zuraiz-anjum for the report.
> You can now report vulnerabilities privately from the repository's Security tab.
> **Before you upgrade**
> …

### [v3.8.1](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.8.1) — v3.8.1 - Performance and bug fixes
<sub>2026-12-16 · 11d ago</sub>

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

### [v3.6.1](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.6.1) — Major fixes
<sub>2026-08-24 · 4mo ago</sub>

> **What's Changed**
> * fix: restore main, add CI, and land 97 queued PRs by @assafelovic in https://github.com/assafelovic/gpt-researcher/pull/2074
> * fix(readme): restore broken star history chart by @Dessalines39394 in https://github.com/assafelovic/gpt-researcher/pull/2066
> * docs: document scholarly retriever configuration by @pikaqiu2333 in https://github.com/assafelovic/gpt-researcher/pull/1863
> * chore(deps): update python-pptx requirement from >=1.0.0 to >=1.0.2 by @dependabot[bot] in https://github.com/assafelovic/gpt-researcher/pull/1927
> * chore: remove the dead poetry dependency block, test the declared Python floor by @assafelovic in https://github.com/assafelovic/gpt-researcher/pull/2075
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [Merge pull request #2623 from assafelovic/release/3.9.0](https://github.com/assafelovic/gpt-researcher/commit/5a97acc4c0b66c6f5036210a5dfb7ccb4771303a) | assafelovic |
| 2026-12-26 | [fix(vision): leave room for reasoning when describing charts](https://github.com/assafelovic/gpt-researcher/commit/77f9c94b6923efa1fca37c6b303ff78cb055b402) | assafelovic |
| 2026-12-26 | [Merge research cache, image understanding and PDF tables](https://github.com/assafelovic/gpt-researcher/commit/7a1046edd33806cb488966a033b26caa5db2c76c) | assafelovic |
| 2026-12-26 | [Merge stop button, startup key check and MiniMax-M4](https://github.com/assafelovic/gpt-researcher/commit/4382333f2b02b632d9c883ffe3e6072443f05f0f) | assafelovic |
| 2026-12-26 | [Merge cost budget, context observer event and citation verifier](https://github.com/assafelovic/gpt-researcher/commit/6d71cfb8eef6ba8ca3df63f26c973baee40771e0) | assafelovic |
| 2026-12-26 | [fix(multi-agents): say which findings stopped a requested layout](https://github.com/assafelovic/gpt-researcher/commit/f4c2dde5762381713105814cff954af846d9a15b) | assafelovic |
| 2026-12-26 | [Merge release head 8b1a8bbb into triage/F](https://github.com/assafelovic/gpt-researcher/commit/752e5537a3ea3e76f03c05b9531015644f5b0cd2) | assafelovic |
| 2026-12-26 | [fix(citations): make the citation verifier safe and linear on untrust…](https://github.com/assafelovic/gpt-researcher/commit/2c1621f79f9ea2d92873b857015e1f38cb5691e3) | assafelovic |
| 2026-12-26 | [feat(pdf): optional Markdown layout for numeric PDF tables](https://github.com/assafelovic/gpt-researcher/commit/6dac531c42cafd4dc2e085932e97f335b24444f9) | assafelovic |
| 2026-12-26 | [feat(minimax): add MiniMax-M4 and use documented output limits](https://github.com/assafelovic/gpt-researcher/commit/f50600244155f68ae79cbd8dd1feda663c566383) | assafelovic |

[See all commits ↗](https://github.com/assafelovic/gpt-researcher/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assafelovic/gpt-researcher.git
```
