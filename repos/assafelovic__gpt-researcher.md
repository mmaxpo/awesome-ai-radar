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
| ⭐ **Stars** | 31.3k |
| 🍴 **Forks** | 4.3k |
| 🐞 **Open issues + PRs** | [89](https://github.com/assafelovic/gpt-researcher/issues) |
| 💻 **Languages** | Python 70% · TypeScript 21% · JavaScript 4% · CSS 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `python` `agent` `automation` `research` `search` `webscraping` `llms` `deepresearch` `mcp` `mcp-server` |
| 🕒 **Last activity** | 2026-12-19 (yesterday) |
| 📅 **Created** | 2023-05-12 |
| 📦 **Latest release** | [v3.8.1](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.8.1) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 58.4 MB |
| 🌐 **Website** | https://gptr.dev |

## 📦 Recent releases

### [v3.8.1](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.8.1) — v3.8.1 - Performance and bug fixes
<sub>2026-12-16 · 4d ago</sub>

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
<sub>2026-09-26 · 2mo ago</sub>

> **Smarter context, no embeddings required**
> GPT Researcher now picks the context it sends to the LLM by **usefulness, not similarity**.
> Every passage scraped for a research question is scored by [Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)
> on how useful it is for answering that question, and only the passages that help are kept.
> On a benchmark of 28 research tasks replayed on identical sources:
> <img width="3200" height="1800" alt="image-1790437831580" src="https://github.com/user-attachments/assets/c2a7b305-2e60-4709-ad9c-8af09e297f9f" />
> …

### [v3.6.1](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.6.1) — Major fixes
<sub>2026-08-24 · 3mo ago</sub>

> **What's Changed**
> * fix: restore main, add CI, and land 97 queued PRs by @assafelovic in https://github.com/assafelovic/gpt-researcher/pull/2074
> * fix(readme): restore broken star history chart by @Dessalines39394 in https://github.com/assafelovic/gpt-researcher/pull/2066
> * docs: document scholarly retriever configuration by @pikaqiu2333 in https://github.com/assafelovic/gpt-researcher/pull/1863
> * chore(deps): update python-pptx requirement from >=1.0.0 to >=1.0.2 by @dependabot[bot] in https://github.com/assafelovic/gpt-researcher/pull/1927
> * chore: remove the dead poetry dependency block, test the declared Python floor by @assafelovic in https://github.com/assafelovic/gpt-researcher/pull/2075
> …

### [v3.6.0](https://github.com/assafelovic/gpt-researcher/releases/tag/v3.6.0)
<sub>2026-07-18 · 5mo ago</sub>

> Introducing a super stable version with enhanced improvements across security, stability and performance. We're also introducing a collaboration with Langchain with the latest deep agents framework here - https://github.com/assafelovic/gpt-researcher/tree/main/deep_agents
> Thank you and welcome to all the new contributors!
> **What's Changed**
> * security: sanitize untrusted content, add SECURITY.md, pin brotli by @assafelovic in https://github.com/assafelovic/gpt-researcher/pull/1820
> * Fix silently dropped token limits, real usage-based cost tracking, and research pipeline robustness by @assafelovic in https://github.com/assafelovic/gpt-researcher/pull/1861
> * Add Deep Agents example: GPT Researcher as the research engine in a LangChain deep agent by @assafelovic in https://github.com/assafelovic/gpt-researcher/pull/1857
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [Merge pull request #2511 from wangentong50-cmyk/fix/editor-plan-date-…](https://github.com/assafelovic/gpt-researcher/commit/972de01cdb27dd5008f165d54cf813189b2a2d2e) | assafelovic |
| 2026-12-19 | [Merge pull request #2513 from wangentong50-cmyk/fix/resource-report-l…](https://github.com/assafelovic/gpt-researcher/commit/a6c4dda6ee62ea8ba37f555400552da22c292c80) | assafelovic |
| 2026-12-19 | [Merge pull request #2512 from wangentong50-cmyk/fix/report-format-lan…](https://github.com/assafelovic/gpt-researcher/commit/ffbd2880f167d7f370ffadb217570f69983c8590) | assafelovic |
| 2026-12-19 | [Merge pull request #2520 from wangentong50-cmyk/fix-subtopic-custom-p…](https://github.com/assafelovic/gpt-researcher/commit/825ebdb312e05e0e5e3c3e25c22375700dbbb9b7) | assafelovic |
| 2026-12-19 | [Merge pull request #2509 from wangentong50-cmyk/fix-research-id-colli…](https://github.com/assafelovic/gpt-researcher/commit/9dd5b71117ad1da70f71c273ee27848c2725a196) | assafelovic |
| 2026-12-19 | [Merge pull request #2500 from wangentong50-cmyk/fix/retriever-plugin-…](https://github.com/assafelovic/gpt-researcher/commit/bb8dec9f5822ef89cba3a8b06c1326b1efe593cd) | assafelovic |
| 2026-12-19 | [Merge pull request #2503 from wangentong50-cmyk/fix-empty-vector-stor…](https://github.com/assafelovic/gpt-researcher/commit/ce34601976b53b87b18d1f486f9595358112283d) | assafelovic |
| 2026-12-19 | [fix(report): honor custom_prompt for subtopic reports](https://github.com/assafelovic/gpt-researcher/commit/a6a60ba393df82c3808a38157943d4c230ff345c) | wangentong50-cmyk |
| 2026-12-18 | [fix(prompts): only ask for source URLs in web resource reports](https://github.com/assafelovic/gpt-researcher/commit/779ec5cf8912458770c946996c04233b899a732c) | wangentong50-cmyk |
| 2026-12-18 | [test(report): regression tests for report_format/language prompts (#2…](https://github.com/assafelovic/gpt-researcher/commit/dbc8df936640fc16ee92196c8119800a27d6a7b1) | wangentong50-cmyk |

[See all commits ↗](https://github.com/assafelovic/gpt-researcher/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assafelovic/gpt-researcher.git
```
