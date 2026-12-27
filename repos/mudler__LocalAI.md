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
| ⭐ **Stars** | 51.2k |
| 🍴 **Forks** | 4.8k |
| 🐞 **Open issues + PRs** | [332](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · C++ 3% · TypeScript 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 308.2 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (a8080a0) _(pre-release)_
<sub>2026-12-15 · 11d ago</sub>

> Commit: a8080a001f1531b88b03dd97945e2c6adee2d996
> Date: 2026-12-27T11:11:43Z
> Subject: fix(xsysinfo): report the Metal memory limit as VRAM
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1)
<sub>2026-12-23 · 3d ago</sub>

> LocalAI 5.3.1 is out!
> A patch release for 5.3.0. It fixes high host memory use in the llama.cpp backend and collects fixes for the APIs, gallery installs and several backends.
> **Highlights:**
> - 🧠 llama.cpp leaves room for the prompt cache and checkpoints before it keeps a large table in RAM.
> - ⚡ **Use plain upstream llama.cpp** no longer reads prompts slower than stock llama.cpp on some NVIDIA GPUs.
> - 🪟 The Windows llama.cpp backend builds again.
> …

### [v5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)
<sub>2026-12-18 · 8d ago</sub>

> <p align="center">
>   <em><img width="1600" height="640" alt="header-banner" src="https://github.com/user-attachments/assets/e591078d-9e1c-4100-a206-77d189242242" /></em>
> </p>
> LocalAI 5.3.0 is out!
> llama.cpp reads prompts faster on supported hardware and now drafts in more situations without extra setup. Saved agents can take work from a chat, ask you a question, and wait for your answer, while the new Workers pages show what your machines are doing as they do it.
> **Highlights:**
> …

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 22d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 26d ago</sub>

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
| 2026-12-27 | [test(ui): bring the engine tuning specs in line with two switch changes](https://github.com/mudler/LocalAI/commit/6af62cdec20d72979fbef7655691b60925b50d1e) | mudler |
| 2026-12-27 | [fix(xsysinfo): report the Metal memory limit as VRAM](https://github.com/mudler/LocalAI/commit/a8080a001f1531b88b03dd97945e2c6adee2d996) | mudler |
| 2026-12-27 | [test(chats): name the hold in the access check](https://github.com/mudler/LocalAI/commit/cfeb132045f1c33447097e1ca446cf78b91de1a0) | mudler |
| 2026-12-27 | [docs(gallery): give the DeepSeek V4.1 Flash speed with the prompt sweep](https://github.com/mudler/LocalAI/commit/445e7f4bdd185341334ddd6435a7b9d7e73089a7) | mudler |
| 2026-12-27 | [perf(llama-cpp): read long DeepSeek V4.1 prompts in longer calls](https://github.com/mudler/LocalAI/commit/5a088e3414d6d71617bcc84cd8e135ed3edd448a) | mudler |
| 2026-12-27 | [fix(xsysinfo): count the file cache as available on macOS](https://github.com/mudler/LocalAI/commit/2fe306c5de84c90d38af2c46789233e28cd6bb49) | mudler |
| 2026-12-27 | [feat(ui): show queued messages in the chat thread](https://github.com/mudler/LocalAI/commit/deb6d110cf2d75f2532de24e40bc98a290997d4d) | mudler |
| 2026-12-27 | [feat(chats): hold a queued message while it is edited](https://github.com/mudler/LocalAI/commit/f34e2142cff959888e0c0e93a1373ee863de5037) | mudler |
| 2026-12-27 | [fix(ui): say the host-owned words of an add-on tool step in the perso…](https://github.com/mudler/LocalAI/commit/ccef6c1c13e6193228e96138155d75cefa5a600d) | mudler |
| 2026-12-27 | [fix(ui): close the add-on approval dialog after a decision and give i…](https://github.com/mudler/LocalAI/commit/af362802d861fafea9553f351307502957b0fc4a) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
