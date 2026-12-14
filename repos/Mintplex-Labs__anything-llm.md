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
| ⭐ **Stars** | 69.2k |
| 🍴 **Forks** | 7.9k |
| 🐞 **Open issues + PRs** | [299](https://github.com/Mintplex-Labs/anything-llm/issues) |
| 💻 **Languages** | JavaScript 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `rag` `localai` `vector-database` `llm` `ai-agents` `multimodal` `agent-harness` `agentic-ai` `hermes-agent` `local-ai` `self-hosted-ai` `agent-computer` `computer-use` `agent-orchestration` `agentic-workflow` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2023-06-04 |
| 📦 **Latest release** | [v1.21.0](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.21.0) — 2026-12-11 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 96.4 MB |
| 🌐 **Website** | https://anythingllm.com |

## 📦 Recent releases

### [v1.21.0](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.21.0) — AnythingLLM v1.21.0
<sub>2026-12-11 · 3d ago</sub>

> ![AnythingLLM v1.21.0](https://github.com/user-attachments/assets/f6225875-16c5-425e-a4b7-b378b8cdc46f)
> **Highlights**
> **Custom roles and permissions**
> Multi-user mode is no longer limited to Admin, Manager and Default. Admins can now create their own roles from a set of permissions, such as access to every workspace, managing workspace members or documents, viewing all chats, managing embeds or viewing event logs, and assign them to users. A custom role can always chat in the workspaces its users are added to, and gets only the extra permissions you pick. Risky permissions are flagged in the editor, and users who can manage other users can only hand out roles that hold no more than their own. Find it under **Settings → Admin → Roles**. ([#7561](https://github.com/Mintplex-Labs/anything-llm/pull/7561))
> | Roles | Editing a role |
> |---|---|
> …

### [v1.20.0](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.20.0) — AnythingLLM v1.20.0
<sub>2026-11-17 · 27d ago</sub>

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
| 2026-12-14 | [Reload visible chat history before each agent follow-up (#7596)](https://github.com/Mintplex-Labs/anything-llm/commit/a7ad033dacfda11c19ffbc3a276e325f1de6d9d5) | shatfield4 |
| 2026-12-14 | [feat(create-excel-file): optional dateFormat option (DMY, MDY, text) …](https://github.com/Mintplex-Labs/anything-llm/commit/6efd16a651a88ee30ff10ecadf5dbb1341bf051e) | timothycarambat |
| 2026-12-14 | [docs: ask contributors to get approval before adding a new language (…](https://github.com/Mintplex-Labs/anything-llm/commit/5ae34166f5be172faaaab976ffde747645f5e81b) | timothycarambat |
| 2026-12-14 | [fix: do not save a partial /compact summary when an Ollama stream fai…](https://github.com/Mintplex-Labs/anything-llm/commit/ded543f1cd370864b7524b745365267389c52ebd) | chaitanya0305 |
| 2026-12-14 | [fix(agents): show non-streaming agent replies by emitting fullTextRes…](https://github.com/Mintplex-Labs/anything-llm/commit/e9f7396ce7a7c7e8f021417fb2ae7d574797db80) | LeonEvo1103 |
| 2026-12-14 | [fix(agent-flows): stop launching subsequent HTTP steps after agent ab…](https://github.com/Mintplex-Labs/anything-llm/commit/6533859f044f891ff593f24b93383d813bb91d65) | LeonEvo1103 |
| 2026-12-14 | [fix(collector): handle unreadable and blank .docx uploads (#7644)](https://github.com/Mintplex-Labs/anything-llm/commit/e0f08f402bf50455369a052da5f0a749981108e5) | mcjabbor |
| 2026-12-14 | [fix: encode the branch name when importing a GitHub repository (#7639)](https://github.com/Mintplex-Labs/anything-llm/commit/92e27b22d092206bc74154c4f53f81f1c40a530a) | Israel-Kli |
| 2026-12-14 | [fix: keep API session chats when editing a message in the default thr…](https://github.com/Mintplex-Labs/anything-llm/commit/4c6c7b7f2e0a70e380787e381ae3f4d8d5aaae74) | KarmanyaIyer |
| 2026-12-14 | [fix: handle parentheses in TTS Markdown links (#7635)](https://github.com/Mintplex-Labs/anything-llm/commit/bc2da877eb4e3dc772e85fcb2f8b85e56eade8c9) | leninworld |

[See all commits ↗](https://github.com/Mintplex-Labs/anything-llm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Mintplex-Labs/anything-llm.git
```
