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
| 🐞 **Open issues + PRs** | [286](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · C++ 3% · TypeScript 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 317.8 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (822d47c) _(pre-release)_
<sub>2026-12-15 · 14d ago</sub>

> Commit: 822d47cf00c68959ff70a78472ba345b1c1c9f38
> Date: 2026-12-30T07:09:00Z
> Subject: docs(llama-cpp): record the GB10 check of the expert tiles kernel
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1)
<sub>2026-12-23 · 6d ago</sub>

> LocalAI 5.3.1 is out!
> A patch release for 5.3.0. It fixes high host memory use in the llama.cpp backend and collects fixes for the APIs, gallery installs and several backends.
> **Highlights:**
> - 🧠 llama.cpp leaves room for the prompt cache and checkpoints before it keeps a large table in RAM.
> - ⚡ **Use plain upstream llama.cpp** no longer reads prompts slower than stock llama.cpp on some NVIDIA GPUs.
> - 🪟 The Windows llama.cpp backend builds again.
> …

### [v5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)
<sub>2026-12-18 · 11d ago</sub>

> <p align="center">
>   <em><img width="1600" height="640" alt="header-banner" src="https://github.com/user-attachments/assets/e591078d-9e1c-4100-a206-77d189242242" /></em>
> </p>
> LocalAI 5.3.0 is out!
> llama.cpp reads prompts faster on supported hardware and now drafts in more situations without extra setup. Saved agents can take work from a chat, ask you a question, and wait for your answer, while the new Workers pages show what your machines are doing as they do it.
> **Highlights:**
> …

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 25d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 29d ago</sub>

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
| 2026-12-30 | [fix(distributed): probe a replica again after a call that found no co…](https://github.com/mudler/LocalAI/commit/ed1e008b489f83523a423af004730d9cbe9e12f4) | mudler |
| 2026-12-30 | [fix(distributed): promote a node only when a route works](https://github.com/mudler/LocalAI/commit/4019e1ef235b4c49c020c34e26b883536fbbc55e) | mudler |
| 2026-12-30 | [test(e2e): cover the cluster copy with two workers](https://github.com/mudler/LocalAI/commit/1e9f0cc100b1d4e6b87c78931314fb25a672880f) | mudler |
| 2026-12-30 | [feat(ui): add the cluster copy settings and status](https://github.com/mudler/LocalAI/commit/bd640465ad6947f8d430a873df0d7860aa2fe2c5) | mudler |
| 2026-12-30 | [feat(prompt-cache): keep a cluster copy of the disk prompt cache](https://github.com/mudler/LocalAI/commit/9c7f8deb360accdf87ad986d87f55e59452f0307) | mudler |
| 2026-12-30 | [feat(llama-cpp): prepare the disk prompt cache for use by several nodes](https://github.com/mudler/LocalAI/commit/48d79525cc3dfdfa042e954f3f984414b506e9d0) | mudler |
| 2026-12-30 | [fix(worker): let the ordered shutdown end before the process exits](https://github.com/mudler/LocalAI/commit/eb83b4739fb4c87d695202ba445f2fbec7d998e7) | mudler |
| 2026-12-30 | [fix(distributed): write the sha256 sidecar of a file staged from S3](https://github.com/mudler/LocalAI/commit/f18e8c90b7f9de2ae0d96337c57e128deb018df3) | mudler |
| 2026-12-30 | [fix(llama-cpp): copy two missing tests into the grpc-server tree](https://github.com/mudler/LocalAI/commit/789ef8a33593b784ead5c26611406531ac352ccb) | mudler |
| 2026-12-30 | [feat(addons): add `local-ai addons lint` (LAI-56 F1) (#14375)](https://github.com/mudler/LocalAI/commit/ccce85dfc65bf77a335392ac8c2518fb808e59a4) | rapidfix |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
