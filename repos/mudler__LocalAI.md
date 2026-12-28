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
| 🐞 **Open issues + PRs** | [337](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · C++ 3% · TypeScript 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 317.1 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (1c8c764) _(pre-release)_
<sub>2026-12-15 · 12d ago</sub>

> Commit: 1c8c7645a87986eae17b2441be1bdbad2c5e06e4
> Date: 2026-12-28T12:34:51Z
> Subject: chore(strata): bump Strata pins to v0.2.44 (#14301)
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1)
<sub>2026-12-23 · 4d ago</sub>

> LocalAI 5.3.1 is out!
> A patch release for 5.3.0. It fixes high host memory use in the llama.cpp backend and collects fixes for the APIs, gallery installs and several backends.
> **Highlights:**
> - 🧠 llama.cpp leaves room for the prompt cache and checkpoints before it keeps a large table in RAM.
> - ⚡ **Use plain upstream llama.cpp** no longer reads prompts slower than stock llama.cpp on some NVIDIA GPUs.
> - 🪟 The Windows llama.cpp backend builds again.
> …

### [v5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)
<sub>2026-12-18 · 9d ago</sub>

> <p align="center">
>   <em><img width="1600" height="640" alt="header-banner" src="https://github.com/user-attachments/assets/e591078d-9e1c-4100-a206-77d189242242" /></em>
> </p>
> LocalAI 5.3.0 is out!
> llama.cpp reads prompts faster on supported hardware and now drafts in more situations without extra setup. Saved agents can take work from a chat, ask you a question, and wait for your answer, while the new Workers pages show what your machines are doing as they do it.
> **Highlights:**
> …

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 23d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 28d ago</sub>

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
| 2026-12-28 | [feat(chat): add pin and delete actions to recent chats (#14300)](https://github.com/mudler/LocalAI/commit/73a04ed3d1f4066ffeda15c70ea5c8c904f86086) | tzboy08 |
| 2026-12-28 | [fix(cloud-proxy): do not assume a 4096 window for proxy models](https://github.com/mudler/LocalAI/commit/6e2006fd630c79c6650f19624e8e735bc1b7dfa1) | mudler |
| 2026-12-28 | [test(addons): resolve links in the temporary owner roots](https://github.com/mudler/LocalAI/commit/e1622f9add4a15030e841d9d3c26c1f64f6a998b) | mudler |
| 2026-12-28 | [fix(ui): show the first join attempt as connecting](https://github.com/mudler/LocalAI/commit/2eb9452d28ae64877f5a124575791ef42c3c6cac) | mudler |
| 2026-12-28 | [fix(ui): keep the Copy button off the command text](https://github.com/mudler/LocalAI/commit/12d9806eb84a3dffd68f1731e1db1d8d3d5016a5) | mudler |
| 2026-12-28 | [fix(ui): default inference placement to auto when not distributed](https://github.com/mudler/LocalAI/commit/49907b9c96cf6dacf71505485df3357383090161) | mudler |
| 2026-12-28 | [docs(workers): join another instance with a share link](https://github.com/mudler/LocalAI/commit/26185c9b8b785af79537b4df8e0837a8d0919eec) | mudler |
| 2026-12-28 | [feat(ui): share link on Add worker and a Join another instance page](https://github.com/mudler/LocalAI/commit/9a65099c9b8bab18de3ed4842da6ad38142df1ad) | mudler |
| 2026-12-28 | [test(e2e): two instances join with a share link](https://github.com/mudler/LocalAI/commit/0ce22f76d71f3ac4a3b285ab186b05f63db60abf) | mudler |
| 2026-12-28 | [feat(workers): join another LocalAI instance from the API](https://github.com/mudler/LocalAI/commit/c16dfef4782f855b35a28d28aac81e0e5de43428) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
