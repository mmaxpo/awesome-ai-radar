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
| ⭐ **Stars** | 51.1k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [264](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · TypeScript 2% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 306.4 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (12890ce) _(pre-release)_
<sub>2026-12-15 · 9d ago</sub>

> Commit: 12890ce91c30ac01b6f6fb892921ee24e077a979
> Date: 2026-12-25T10:13:48Z
> Subject: fix(ui): default Inference placement to auto on a worker pool
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1)
<sub>2026-12-23 · yesterday</sub>

> LocalAI 5.3.1 is out!
> A patch release for 5.3.0. It fixes high host memory use in the llama.cpp backend and collects fixes for the APIs, gallery installs and several backends.
> **Highlights:**
> - 🧠 llama.cpp leaves room for the prompt cache and checkpoints before it keeps a large table in RAM.
> - ⚡ **Use plain upstream llama.cpp** no longer reads prompts slower than stock llama.cpp on some NVIDIA GPUs.
> - 🪟 The Windows llama.cpp backend builds again.
> …

### [v5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)
<sub>2026-12-18 · 6d ago</sub>

> <p align="center">
>   <em><img width="1600" height="640" alt="header-banner" src="https://github.com/user-attachments/assets/e591078d-9e1c-4100-a206-77d189242242" /></em>
> </p>
> LocalAI 5.3.0 is out!
> llama.cpp reads prompts faster on supported hardware and now drafts in more situations without extra setup. Saved agents can take work from a chat, ask you a question, and wait for your answer, while the new Workers pages show what your machines are doing as they do it.
> **Highlights:**
> …

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 20d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 24d ago</sub>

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
| 2026-12-25 | [fix(ui): default Inference placement to auto on a worker pool](https://github.com/mudler/LocalAI/commit/12890ce91c30ac01b6f6fb892921ee24e077a979) | mudler |
| 2026-12-25 | [feat(ui): add a worker from the UI on an instance with a worker pool](https://github.com/mudler/LocalAI/commit/4d34d5549993df4f6132f50ec974ded4f3090383) | mudler |
| 2026-12-25 | [feat(workers): report worker_pool in /api/features](https://github.com/mudler/LocalAI/commit/0d02fa04becf62ad614d69d21d0425b4611ac176) | mudler |
| 2026-12-25 | [fix(ui): show a thread placeholder while an existing chat is read](https://github.com/mudler/LocalAI/commit/0a7ba0418a7d5a9f5bb8ff30705b39a569bfd68e) | mudler |
| 2026-12-25 | [fix(ui): keep the place of the setup tabs and the late composer chips](https://github.com/mudler/LocalAI/commit/28b53223c039bb1dba681731c1efcf6117fdcf4e) | mudler |
| 2026-12-25 | [fix(ui): draw the last known brand and headline on the first frame](https://github.com/mudler/LocalAI/commit/37c3661c8d4b285b6ef8a706e90b1be486ca4808) | mudler |
| 2026-12-25 | [fix(ui): keep the page where it is on every route and on Customise](https://github.com/mudler/LocalAI/commit/c2f00d867e1f6308daab804ef394cf7606da6cf2) | mudler |
| 2026-12-25 | [perf(chats): stop per-chat and per-binding round trips in two list en…](https://github.com/mudler/LocalAI/commit/ce89a230db3c803a28876a4426fa0ede3fc56e99) | mudler |
| 2026-12-25 | [feat(strata): Muse-Glimmer 1.5 30B support (engine, gallery, docs) (#…](https://github.com/mudler/LocalAI/commit/52d61c3be02e7357c5108b8ed09936f4ae147afc) | rapidfix |
| 2026-12-25 | [feat(workers): accept workers on a single machine without PostgreSQL …](https://github.com/mudler/LocalAI/commit/aaeae6ae70be6179e6310f6c9eddfeeea3358b62) | mudler-agent |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
