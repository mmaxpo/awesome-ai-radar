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
| 🐞 **Open issues + PRs** | [214](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 73% · JavaScript 17% · TypeScript 2% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 303.1 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (9c619d0) _(pre-release)_
<sub>2026-12-15 · 8d ago</sub>

> Commit: 9c619d099ca7e665ea942c1aae99c8e721e3354f
> Date: 2026-12-24T10:24:56Z
> Subject: test(addons): list the new path specs in the inventory
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1)
<sub>2026-12-23 · today</sub>

> LocalAI 5.3.1 is out!
> A patch release for 5.3.0. It fixes high host memory use in the llama.cpp backend and collects fixes for the APIs, gallery installs and several backends.
> **Highlights:**
> - 🧠 llama.cpp leaves room for the prompt cache and checkpoints before it keeps a large table in RAM.
> - ⚡ **Use plain upstream llama.cpp** no longer reads prompts slower than stock llama.cpp on some NVIDIA GPUs.
> - 🪟 The Windows llama.cpp backend builds again.
> …

### [v5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)
<sub>2026-12-18 · 5d ago</sub>

> <p align="center">
>   <em><img width="1600" height="640" alt="header-banner" src="https://github.com/user-attachments/assets/e591078d-9e1c-4100-a206-77d189242242" /></em>
> </p>
> LocalAI 5.3.0 is out!
> llama.cpp reads prompts faster on supported hardware and now drafts in more situations without extra setup. Saved agents can take work from a chat, ask you a question, and wait for your answer, while the new Workers pages show what your machines are doing as they do it.
> **Highlights:**
> …

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 19d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 23d ago</sub>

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
| 2026-12-24 | [test(addons): list the new path specs in the inventory](https://github.com/mudler/LocalAI/commit/9c619d099ca7e665ea942c1aae99c8e721e3354f) | mudler |
| 2026-12-24 | [chore: :arrow_up: Update mudler/vllm.cpp to `4a1ad711e8088533151ccb19…](https://github.com/mudler/LocalAI/commit/56c1513a386c0f122decd560bc7a42f560f1653d) | localai-update-bot[bot] |
| 2026-12-24 | [fix(addons): accept the file tools' paths in every chat](https://github.com/mudler/LocalAI/commit/30716a39a7755970e5d2b5474510cb73e2948929) | mudler |
| 2026-12-24 | [chore: :arrow_up: Update 0xShug0/audio.cpp to `bde268ec051c597053e79d…](https://github.com/mudler/LocalAI/commit/ebd351e61fbb4276ce76ea8e926f95a1c08df6dc) | localai-update-bot[bot] |
| 2026-12-24 | [fix(ui): scope GPU placement to supported models and remove duplicate…](https://github.com/mudler/LocalAI/commit/bd02ac5c64fd031b99b00afeeb1b3ee57b219177) | richiejp |
| 2026-12-24 | [feat(ui): Placement view rework, phase 2 (shared state, rules view, s…](https://github.com/mudler/LocalAI/commit/b71687f151364858136c9fad0baffc9996acf121) | rapidfix |
| 2026-12-24 | [sandbox: add Node.js and npm to the guest image (#14127)](https://github.com/mudler/LocalAI/commit/328da01788f96c475049c77b10fae224fcb5d5ad) | rapidfix |
| 2026-12-24 | [chore(strata): bump engine packages to 0.1.93 and ship new serve modu…](https://github.com/mudler/LocalAI/commit/0039dea29e503c0a5c38c8e03ab37e65d137f182) | rapidfix |
| 2026-12-24 | [fix(ui): ready the pictures of a chat answer after every commit](https://github.com/mudler/LocalAI/commit/97ecb585e59b93b72f350f3e338457192e3585c3) | mudler |
| 2026-12-24 | [fix(ui): import the viewer calls that chat pictures use](https://github.com/mudler/LocalAI/commit/b04047a2249819cdee9f56050519b0ab2d4f2579) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
