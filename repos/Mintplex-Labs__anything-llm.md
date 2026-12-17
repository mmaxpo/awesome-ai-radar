# Mintplex-Labs/anything-llm

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/Mintplex-Labs/anything-llm)

> Stop renting your intelligence. Own it with AnythingLLM. Everything you need for a powerful local-first agent experience 

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | All-in-one desktop/Docker app to chat with docs, agents included |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 69.3k |
| 🍴 **Forks** | 7.9k |
| 🐞 **Open issues + PRs** | [306](https://github.com/Mintplex-Labs/anything-llm/issues) |
| 💻 **Languages** | JavaScript 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `rag` `localai` `vector-database` `llm` `ai-agents` `multimodal` `agent-harness` `agentic-ai` `hermes-agent` `local-ai` `self-hosted-ai` `agent-computer` `computer-use` `agent-orchestration` `agentic-workflow` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2023-06-04 |
| 📦 **Latest release** | [v1.21.0](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.21.0) — 2026-12-11 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 95.8 MB |
| 🌐 **Website** | https://anythingllm.com |

## 📦 Recent releases

### [v1.21.0](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.21.0) — AnythingLLM v1.21.0
<sub>2026-12-11 · 6d ago</sub>

> ![AnythingLLM v1.21.0](https://github.com/user-attachments/assets/f6225875-16c5-425e-a4b7-b378b8cdc46f)
> **Highlights**
> **Custom roles and permissions**
> Multi-user mode is no longer limited to Admin, Manager and Default. Admins can now create their own roles from a set of permissions, such as access to every workspace, managing workspace members or documents, viewing all chats, managing embeds or viewing event logs, and assign them to users. A custom role can always chat in the workspaces its users are added to, and gets only the extra permissions you pick. Risky permissions are flagged in the editor, and users who can manage other users can only hand out roles that hold no more than their own. Find it under **Settings → Admin → Roles**. ([#7561](https://github.com/Mintplex-Labs/anything-llm/pull/7561))
> | Roles | Editing a role |
> |---|---|
> …

### [v1.20.0](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.20.0) — AnythingLLM v1.20.0
<sub>2026-11-17 · 29d ago</sub>

> **Updated browser extension**
> The [browser extension](https://github.com/Mintplex-Labs/anythingllm-extension) has been improved beyond its original function of just collecting documents to now a full fledged UI chat bar with the ability to right click -> Add context (text and image) and chat directly  in Chrome. This sidebar should have mostly full parity for tooling and more with the traditional chat UI.
> While it is backward and forward compatible, only full functionality is expected when the server and extension are on version 1.20.0 or later. The [Chrome webstore](https://chromewebstore.google.com/detail/anythingllm-browser-compa/pncmdlebcopjodenlllcomedphdmeogm) has been updated to this version as well.
> https://github.com/user-attachments/assets/830069a6-34cb-4f37-80b0-6d52eb4622d0
> **PowerPoint tool overhaul**
> <img width="1990" height="1099" alt="pptx-generation" src="https://github.com/user-attachments/assets/05689972-1296-4869-b208-dd9301222dd3" />
> …

### [v1.19.0](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.19.0) — AnythingLLM v1.19.0
<sub>2026-10-26 · 1mo ago</sub>

> **Built-in LLM for Docker**
> <img width="3680" height="2212" alt="AnythingLLM Docker built-in LLM powered by Lemonade and llama.cpp" src="https://github.com/user-attachments/assets/410b5784-ca15-4027-a1c4-056d9d5c748e" />
> AnythingLLM Docker now has a default local LLM experience right out of the box. The same kind of built-in engine that ships with [AnythingLLM Desktop](https://docs.anythingllm.com/setup/llm-configuration/local/built-in) can now run **inside the container**: [Lemonade](https://lemonade-server.ai), the fully [open-source](https://github.com/lemonade-sdk/lemonade) local inference server from AMD, running your models with [llama.cpp](https://github.com/ggml-org/llama.cpp). You no longer need to run Ollama, LM Studio or any other inference server next to AnythingLLM.
> Pass your GPU into the container and the engine is accelerated on whatever hardware you have. It picks the fastest backend automatically: CUDA for NVIDIA GPUs, Vulkan for AMD and Intel GPUs, or the CPU. It runs on both `amd64` and `arm64` hosts.
> When it's turned on, **Built-in** becomes the default LLM provider during onboarding, with three models recommended for your hardware. You can download any model from the model table or pull any GGUF model from Hugging Face. It works everywhere a provider can be used: the system LLM, workspace and agent LLMs, the chat window model picker, and [Model Router](https://docs.anythingllm.com/model-router/setup).
> > [!TIP]
> …

### [v1.18.0](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.18.0) — AnythingLLM v1.18.0
<sub>2026-10-13 · 2mo ago</sub>

> **What's Changed**
> * fix: point k8s probes at the server's /api/ping by @u00dxk2 in https://github.com/Mintplex-Labs/anything-llm/pull/6592
> * fix: don't crash when removing a parsed file while an image is attached by @marmar9615-cloud in https://github.com/Mintplex-Labs/anything-llm/pull/6585
> * fix: open the clicked image when attachments share a file name by @marmar9615-cloud in https://github.com/Mintplex-Labs/anything-llm/pull/6586
> * fix: stop sending history attachments to providers that build prompts from raw chat history by @simonether in https://github.com/Mintplex-Labs/anything-llm/pull/6591
> * fix: compare embed allowlist entries as browser origins by @marmar9615-cloud in https://github.com/Mintplex-Labs/anything-llm/pull/6584
> …

### [v1.17.0](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.17.0) — AnythingLLM v1.17.0
<sub>2026-10-01 · 2mo ago</sub>

> **What's Changed**
> * fix(collector): read spreadsheet dates as dates, not serial numbers by @L4XB in https://github.com/Mintplex-Labs/anything-llm/pull/6478
> * Drop temp param for Anthropic models by @shatfield4 in https://github.com/Mintplex-Labs/anything-llm/pull/6472
> * Allow Generic OpenAI max tokens of 0 to omit max_tokens from request by @shatfield4 in https://github.com/Mintplex-Labs/anything-llm/pull/6470
> * fix: support SearchApi engines in agent web browsing by @evilive3000 in https://github.com/Mintplex-Labs/anything-llm/pull/6465
> * fix: ignore malformed agent WebSocket frames instead of crashing the server by @timothycarambat in https://github.com/Mintplex-Labs/anything-llm/pull/6493
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [fix: let a workspace-members-only role use the Members tab (#7703)](https://github.com/Mintplex-Labs/anything-llm/commit/fe7f7d8f3aecc3ed2313a1a4f04ba2cd8d58da54) | wangentong50-cmyk |
| 2026-12-16 | [fix: allow custom role names in non-Latin scripts (#7705)](https://github.com/Mintplex-Labs/anything-llm/commit/585cd7c492c0738f42fe6219d304215cff919677) | timothycarambat |
| 2026-12-16 | [fix: re-check user, workspace access and quota on agent socket turns …](https://github.com/Mintplex-Labs/anything-llm/commit/05659d3f834c203261140105de4d6a6ea21ff0e1) | yjhannis |
| 2026-12-16 | [fix: allow two decimal places in workspace LLM temperature (#7701)](https://github.com/Mintplex-Labs/anything-llm/commit/a7d3f5953d7c803c73271133c82cf65ef8591632) | timothycarambat |
| 2026-12-16 | [fix: validate workspace before accepting upload on /parse and /upload…](https://github.com/Mintplex-Labs/anything-llm/commit/0b347093de5b3008ec2ebb3a6f1f6e800b6c14c0) | yjhannis |
| 2026-12-16 | [fix: keep table cells apart in EPUB, mbox and Paperless-ngx HTML (#7697)](https://github.com/Mintplex-Labs/anything-llm/commit/b99ec21d5b768c68e02a503aeafbdcdbcee0edb2) | kstanghere |
| 2026-12-16 | [fix: leave developer API session chats out of memory extraction (#7695)](https://github.com/Mintplex-Labs/anything-llm/commit/220285750bcc46a0173e3ab898c2355b6c227524) | jankreimeier |
| 2026-12-16 | [fix: pass turnStart through to fitAgentChatHistory from the agent han…](https://github.com/Mintplex-Labs/anything-llm/commit/e3323b945afe7bbf136558de1de4609b9e4f12a9) | jankreimeier |
| 2026-12-16 | [fix: read a single SerpApi Google Maps place from place_results (#7690)](https://github.com/Mintplex-Labs/anything-llm/commit/ca4c02781c9ccbf97c2bfc3f030edbc044ac926b) | Israel-Kli |
| 2026-12-15 | [perf: skip loading a workspace's documents when opening it (#7685)](https://github.com/Mintplex-Labs/anything-llm/commit/6eea4e94c7fcb2489522f15972c31769dc873167) | jankreimeier |

[See all commits ↗](https://github.com/Mintplex-Labs/anything-llm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Mintplex-Labs/anything-llm.git
```
