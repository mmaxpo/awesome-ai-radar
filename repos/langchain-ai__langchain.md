# langchain-ai/langchain

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/langchain-ai/langchain)

> The agent engineering platform.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | The agent engineering platform — still the reference ecosystem |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 151.0k |
| 🍴 **Forks** | 25.3k |
| 🐞 **Open issues + PRs** | [854](https://github.com/langchain-ai/langchain/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `anthropic` `gemini` `langchain` `llm` `openai` `python` `agents` `ai-agents` `chatgpt` `enterprise` `framework` `generative-ai` `multiagent` `open-source` `pydantic` `rag` `deepagents` `langgraph` `typescript` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2022-10-17 |
| 📦 **Latest release** | [langchain-fireworks==1.8.2](https://github.com/langchain-ai/langchain/releases/tag/langchain-fireworks%3D%3D1.8.2) — 2026-12-18 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 635.5 MB |
| 🌐 **Website** | https://docs.langchain.com/langchain/ |

## 📦 Recent releases

### [langchain-fireworks==1.8.2](https://github.com/langchain-ai/langchain/releases/tag/langchain-fireworks%3D%3D1.8.2)
<sub>2026-12-18 · yesterday</sub>

> Changes since langchain-fireworks==1.8.1
> release(fireworks): 1.8.2 (#42533)
> chore(model-profiles): refresh model profile data (#42484)
> chore(model-profiles): refresh model profile data (#42479)
> fix(model-profiles,openai,anthropic,fireworks): drop profiles for models removed from models.dev (#42467)
> fix(fireworks): send langsmith gateway identity headers (#42468)

### [langchain-openai==1.8.11](https://github.com/langchain-ai/langchain/releases/tag/langchain-openai%3D%3D1.8.11)
<sub>2026-12-17 · 2d ago</sub>

> Changes since langchain-openai==1.8.10
> release(openai): 1.8.11 (#42522)
> feat(openai): stream Responses API custom tool call input deltas (#42388)
> feat(openai): support persistent reasoning output items (#42490)
> chore(model-profiles): refresh model profile data (#42479)
> fix(model-profiles,openai,anthropic,fireworks): drop profiles for models removed from models.dev (#42467)
> …

### [langchain-core==1.9.5](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.5)
<sub>2026-12-14 · 5d ago</sub>

> Changes since langchain-core==1.9.4
> release(core): 1.9.5 (#42478)
> revert(core): undo the v3 `stream_events` deprecation on chat models (#42475)
> feat(core): deprecate v3 `stream_events` on chat models (#42404)
> fix(core): end failed runs with an error event in `astream_events` v2 (#41820)

### [langchain==1.7.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.0)
<sub>2026-12-15 · 5d ago</sub>

> Changes since langchain==1.6.0
> release(langchain): 1.7.0 (#42480)
> perf(langchain): skip scrubbing omitted middleware inputs (#42462)
> feat(langchain): deprecate the agent's v3 event streaming hooks (#42405)
> fix(langchain): redact `PIIMiddleware` output before it streams or persists (#41580)

### [langchain-openai==1.8.10](https://github.com/langchain-ai/langchain/releases/tag/langchain-openai%3D%3D1.8.10)
<sub>2026-12-14 · 5d ago</sub>

> Changes since langchain-openai==1.8.9
> release(openai): 1.8.10 (#42470)
> feat(openai): add `OpenAIPromptCachingMiddleware` (#42415)
> chore(model-profiles): refresh model profile data (#42440)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [chore(model-profiles): refresh model profile data (#42559)](https://github.com/langchain-ai/langchain/commit/e05f625e5719bd82eb82e92790ee0fc2005caef4) | langchain-oss-model-profiles[bot] |
| 2026-12-20 | [feat: support Python 3.15 in partner packages (#42531)](https://github.com/langchain-ai/langchain/commit/19b34308f745a2f2960bedf6ea915537e95707bb) | cbornet |
| 2026-12-20 | [chore(langchain-classic): bump pandas to 3.1.2 (#42534)](https://github.com/langchain-ai/langchain/commit/5959761adb885d52b62e43deefb708b0046135b2) | cbornet |
| 2026-12-20 | [chore(model-profiles): refresh model profile data (#42529)](https://github.com/langchain-ai/langchain/commit/082b0557eddf943479e7e7f02776fe3d32f482b7) | langchain-oss-model-profiles[bot] |
| 2026-12-18 | [release(fireworks): 1.8.2 (#42533)](https://github.com/langchain-ai/langchain/commit/849d7189db394b0287395d54f295448929a2f0b3) | saiannam-dev |
| 2026-12-18 | [feat(langchain-classic): support Python 3.15 (#42518)](https://github.com/langchain-ai/langchain/commit/b2b14f505549c08bef5f5ea5bf08cdf15acbec5b) | cbornet |
| 2026-12-18 | [chore(ollama): remove the `ty` upper bound (#42515)](https://github.com/langchain-ai/langchain/commit/92abb77cc1a8d9fb8537d45fe648497fde9d8d41) | mdrxy |
| 2026-12-17 | [release(openai): 1.8.11 (#42522)](https://github.com/langchain-ai/langchain/commit/b445d57f8171af0d5206035bc8ed8033009c39ae) | byhow |
| 2026-12-17 | [fix(langchain): detect IPv6 in `PIIMiddleware` (#42521)](https://github.com/langchain-ai/langchain/commit/faf6a99f8c328418f6c75b42a8e3f7c61fe779a7) | ccurme |
| 2026-12-17 | [fix(langchain): check new and edited user messages in `PIIMiddleware`…](https://github.com/langchain-ai/langchain/commit/f0bb6682065a7239ee86ccbf7920ef2772d5fead) | ccurme |

[See all commits ↗](https://github.com/langchain-ai/langchain/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langchain-ai/langchain.git
```
