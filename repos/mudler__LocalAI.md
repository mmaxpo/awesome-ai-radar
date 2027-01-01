# mudler/LocalAI

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/mudler/LocalAI)

> LocalAI is the open-source AI engine. Run any model - LLMs, vision, voice, image, video - on any hardware. No GPU required.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Self-hosted OpenAI-compatible engine for LLMs, voice, image |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 51.3k |
| 🍴 **Forks** | 4.8k |
| 🐞 **Open issues + PRs** | [325](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · C++ 3% · TypeScript 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 319.5 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (92144b6) _(pre-release)_
<sub>2026-12-15 · 16d ago</sub>

> Commit: 92144b6ae6007e3ed00271661440788b6d642d50
> Date: 2027-01-01T09:19:51Z
> Subject: feat(basalt): add a backend for the Basalt engine on a shared line-protocol driver (#14428)
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1)
<sub>2026-12-23 · 8d ago</sub>

> LocalAI 5.3.1 is out!
> A patch release for 5.3.0. It fixes high host memory use in the llama.cpp backend and collects fixes for the APIs, gallery installs and several backends.
> **Highlights:**
> - 🧠 llama.cpp leaves room for the prompt cache and checkpoints before it keeps a large table in RAM.
> - ⚡ **Use plain upstream llama.cpp** no longer reads prompts slower than stock llama.cpp on some NVIDIA GPUs.
> - 🪟 The Windows llama.cpp backend builds again.
> …

### [v5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)
<sub>2026-12-18 · 13d ago</sub>

> <p align="center">
>   <em><img width="1600" height="640" alt="header-banner" src="https://github.com/user-attachments/assets/e591078d-9e1c-4100-a206-77d189242242" /></em>
> </p>
> LocalAI 5.3.0 is out!
> llama.cpp reads prompts faster on supported hardware and now drafts in more situations without extra setup. Saved agents can take work from a chat, ask you a question, and wait for your answer, while the new Workers pages show what your machines are doing as they do it.
> **Highlights:**
> …

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 27d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 1mo ago</sub>

> **What's Changed**
> **Other Changes**
> * chore: :arrow_up: Update ggml-org/llama.cpp to `115deee8ecfbbacb1ab8a6137b62aac1f2f0724d` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13557
> * chore: :arrow_up: Update 0xShug0/audio.cpp to `4404062fdd5ba6adaac2a3c54d527c35dc974533` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13547
> * fix(ci): separate backend builds by full ref by @mudler-agent in https://github.com/mudler/LocalAI/pull/13564
> * feat(trl): add a ROCm 10.1 build of the fine-tuning backend by @walcz-de in https://github.com/mudler/LocalAI/pull/13566
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [chore(model-gallery): :arrow_up: update checksum (#14429)](https://github.com/mudler/LocalAI/commit/50fbb8ad43fc5552529bb54ff91edb53a26a7772) | localai-update-bot[bot] |
| 2027-01-01 | [feat(basalt): add a backend for the Basalt engine on a shared line-pr…](https://github.com/mudler/LocalAI/commit/92144b6ae6007e3ed00271661440788b6d642d50) | mudler-agent |
| 2027-01-01 | [docs(llama-cpp): record the block-scaled Q8_0 GEMM as measured and no…](https://github.com/mudler/LocalAI/commit/74328eac11533be19cdd984c2458fd0d8829ab16) | mudler |
| 2027-01-01 | [perf(llama-cpp): run the TMA int8 GEMM on Jetson Thor by default](https://github.com/mudler/LocalAI/commit/51b54017c748095def0d6c0a83628668feb62641) | mudler |
| 2027-01-01 | [test(ui): count the new prompt switches in the model editor spec](https://github.com/mudler/LocalAI/commit/fd843db69e6020f67db81f88200eb0a1563a4980) | mudler |
| 2027-01-01 | [perf(llama-cpp): load the int8 GEMM tiles with the TMA (0392)](https://github.com/mudler/LocalAI/commit/1465b55eb26059a75ba4806abecc304948622312) | mudler |
| 2027-01-01 | [perf(llama-cpp): read the GDN close gate as BF16 values (0391)](https://github.com/mudler/LocalAI/commit/ebac17c89c24a426692d0c4ad2defa4fbd65d6e0) | mudler |
| 2027-01-01 | [docs(llama-cpp): say that drafting can change a few tokens](https://github.com/mudler/LocalAI/commit/844dc33597c7cbe41920a4f149e48d9f950b8c1e) | mudler |
| 2027-01-01 | [test(ui): match the hardware label of the MXFP4 experts switch](https://github.com/mudler/LocalAI/commit/ace753a4f795ffbded6c0a41f675fd94abed1d1b) | mudler |
| 2027-01-01 | [test(ui): match the hardware label of the drafter copy switch](https://github.com/mudler/LocalAI/commit/98536b111e36ebf6ba21692b957810ce524cf90a) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
