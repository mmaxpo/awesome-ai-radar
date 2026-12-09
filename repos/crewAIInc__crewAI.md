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
| ⭐ **Stars** | 61.7k |
| 🍴 **Forks** | 9.4k |
| 🐞 **Open issues + PRs** | [1.5k](https://github.com/crewAIInc/crewAI/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `llms` `aiagentframework` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.51](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 305.5 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.51](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51)
<sub>2026-12-08 · today</sub>

> **What's Changed**
> **Features**
> - Add paginated read-only sqlite state history.
> **Bug Fixes**
> - Fix usage of provider-qualified catalog windows for OpenAI-compatible providers.
> - Fix separation of arxiv results with the rule.
> …

### [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50)
<sub>2026-12-04 · 4d ago</sub>

> **What's Changed**
> **Features**
> - Add approval stand-in to specify reason for resumed call
> **Bug Fixes**
> - Fix preservation of any-value schemas in strict anyof/oneof
> - Fix preservation of legacy arxiv ID prefixes in downloads
> …

### [1.15.49](https://github.com/crewAIInc/crewAI/releases/tag/1.15.49)
<sub>2026-12-03 · 5d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix agent to offer state tools only when the agent may change a field.
> - Fix RAG to parse BOM-prefixed XML bodies instead of reopening the source.
> - Fix tools to preserve empty Exa content option dictionaries.
> **Documentation**
> …

### [1.15.48](https://github.com/crewAIInc/crewAI/releases/tag/1.15.48)
<sub>2026-12-02 · 7d ago</sub>

> **What's Changed**
> **Features**
> - Keep tool calls and results across conversational turns (#10026)
> - Pause a conversation turn for approval before listed tools run (#10030)
> - Let load_skill read a skill's reference files (#10029)
> - Sign each MCP HTTP request with an httpx.Auth (#10028)
> …

### [1.15.47](https://github.com/crewAIInc/crewAI/releases/tag/1.15.47)
<sub>2026-11-30 · 9d ago</sub>

> **What's Changed**
> **Documentation**
> - Update snapshot and changelog for v1.15.46
> **Other Changes**
> - Update litellm model catalog for v1.15.47
> **Contributors**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [fix(openai): harden streamed Responses function calls (#9280)](https://github.com/crewAIInc/crewAI/commit/7edd909b0a4807f266e47b96363a218fdb3ab163) | Jiaming07 |
| 2026-12-09 | [feat(cli): ask for a traced crewai run before eval, then point to dep…](https://github.com/crewAIInc/crewAI/commit/381200b484c500cc137324cbbe9af362340570fc) | alexmarchenko-crewai |
| 2026-12-09 | [docs: fix Python examples that fail to parse (#10281)](https://github.com/crewAIInc/crewAI/commit/2083eeecbcfbf7ce92bb3568640e9d00e2e8e979) | keyiyu0331 |
| 2026-12-09 | [feat(cli): add read-only inspection of a persisted flow state (#9482)](https://github.com/crewAIInc/crewAI/commit/111ef3d9abbf7c200ce61ee2234919169a1f5b0d) | keyiyu0331 |
| 2026-12-09 | [fix(rag): preserve loader metadata during ingestion (#9480)](https://github.com/crewAIInc/crewAI/commit/cdf35f1fc25e7aa9c7f76ebd8bb5a7c0e714e6ef) | alanhuang05 |
| 2026-12-08 | [[docs-freeze] docs: snapshot and changelog for v1.15.51 (#10365)](https://github.com/crewAIInc/crewAI/commit/e8016d7dddf196f75c04de785dd6807a7cc123e3) | lorenzejay |
| 2026-12-08 | [feat: bump versions to 1.15.51 (#10364)](https://github.com/crewAIInc/crewAI/commit/3d3d911f4e1ec0436e55cf3f1ca8856c9fd312cd) | lorenzejay |
| 2026-12-08 | [chore: update litellm model catalog for v1.15.51 (#10363)](https://github.com/crewAIInc/crewAI/commit/28c9e8aa7c1819ad11115325441c784c1fa23d6f) | lorenzejay |
| 2026-12-08 | [fix(llm): use provider-qualified catalog windows for OpenAI-compatibl…](https://github.com/crewAIInc/crewAI/commit/f754383446c4e07b7703e7172db220f9be26dc22) | Raghucharan16 |
| 2026-12-08 | [fix(tools): separate arxiv results with the rule (#10286) (#10287)](https://github.com/crewAIInc/crewAI/commit/0abe67d9df6283558f98f9385daaa6414bbd43e7) | AustinCLieu |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
