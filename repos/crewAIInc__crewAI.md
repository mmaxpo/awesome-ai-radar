# crewAIInc/crewAI

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/crewAIInc/crewAI)

> Framework for orchestrating role-playing, autonomous AI agents. By fostering collaborative intelligence, CrewAI empowers agents to work together seamlessly, tackling complex tasks.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Role-based agent teams (crews) working on tasks |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 61.4k |
| 🍴 **Forks** | 9.3k |
| 🐞 **Open issues + PRs** | [1.4k](https://github.com/crewAIInc/crewAI/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `llms` `aiagentframework` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.45](https://github.com/crewAIInc/crewAI/releases/tag/1.15.45) — 2026-11-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 302.9 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.45](https://github.com/crewAIInc/crewAI/releases/tag/1.15.45)
<sub>2026-11-24 · 5d ago</sub>

> **What's Changed**
> **Features**
> - Add ability to save HTML or markdown output as a PDF artifact.
> **Bug Fixes**
> - Fix dependency issue by bumping e2b for Python >=3.11 to pull patched wcmatch.
> - Wrap file-like inputs in `normalize_input_files`.
> …

### [1.15.44](https://github.com/crewAIInc/crewAI/releases/tag/1.15.44)
<sub>2026-11-19 · 9d ago</sub>

> **What's Changed**
> **Features**
> - Add capability to save files as versioned, shareable artifacts.
> **Bug Fixes**
> - Fix inline agent and crew action references relative to the flow file.
> - Stop duplicating kept separators when merging chunks.
> …

### [1.15.43](https://github.com/crewAIInc/crewAI/releases/tag/1.15.43)
<sub>2026-11-19 · 10d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix detection of multimodal support for Claude 5.
> **Documentation**
> - Update snapshot and changelog for v1.15.42.
> **Contributors**
> …

### [1.15.42](https://github.com/crewAIInc/crewAI/releases/tag/1.15.42)
<sub>2026-11-18 · 10d ago</sub>

> **What's Changed**
> **Features**
> - Make ChromaDB an optional extra
> - Default Knowledge to local Qdrant and decouple storage from ChromaDB
> - Pick tools for standalone agents and add them later
> **Bug Fixes**
> …

### [1.15.41](https://github.com/crewAIInc/crewAI/releases/tag/1.15.41)
<sub>2026-11-12 · 16d ago</sub>

> **What's Changed**
> **Features**
> - Allow approved private URL hosts.
> **Bug Fixes**
> - Fix projects to depend on PyMuPDF 2.x.
> - Drop a real storage URL from the URL read tests.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [feat(cli): record how the saved login renews or ends (#9942)](https://github.com/crewAIInc/crewAI/commit/a66cefdb004dac2fa8443ab78ff2aaad7efb1f3f) | joaomdmoura |
| 2026-11-29 | [feat(cli): evaluate without the sharing question when logged in (#9805)](https://github.com/crewAIInc/crewAI/commit/1bd32bff41332e369b910723a5a322dfedd3ff16) | joaomdmoura |
| 2026-11-29 | [feat(cli): say why the login opens a browser and record how it ends (…](https://github.com/crewAIInc/crewAI/commit/8502fe6de08ecd9bc3de8f66d17da1a9a9cc97c1) | joaomdmoura |
| 2026-11-29 | [feat(cli): keep the crewai login signed in with a refresh token (#9808)](https://github.com/crewAIInc/crewAI/commit/2826e2400d741a9a5927bd8e9d2b4fd9612544a7) | joaomdmoura |
| 2026-11-25 | [feat: add Flow.install_persistence for late-bound backends (#9798)](https://github.com/crewAIInc/crewAI/commit/77237aecacb204684a80e334dcd8eefa90d7ee60) | lucasgomide |
| 2026-11-25 | [fix: read Bedrock Converse usage keys in UsageMetrics.from_provider_d…](https://github.com/crewAIInc/crewAI/commit/89a63c531ec544e077bccb36f06b9a39bb4bede9) | Vidit-Ostwal |
| 2026-11-25 | [fix(cli): report deploy list API errors instead of no crews (#9756)](https://github.com/crewAIInc/crewAI/commit/97f2424963d829c4eb40b38e3e4bd5f57495df02) | Kiko0301 |
| 2026-11-25 | [fix(cli): exit non-zero when an API response is rejected (#9754)](https://github.com/crewAIInc/crewAI/commit/7e663547cd247f5ce76567ec7b4a0322676e65a4) | Kiko0301 |
| 2026-11-25 | [fix(gemini): send seed and penalty settings in the request config (#9…](https://github.com/crewAIInc/crewAI/commit/72a2028728c5002356ccb488fbe31b9f73dde1fa) | abhishekacharya200 |
| 2026-11-25 | [fix(bedrock): honor timeout and max_retries in the native provider (#…](https://github.com/crewAIInc/crewAI/commit/8a775f0a9cd0849f68f6816282c98b2f2123df22) | yihongkun |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
