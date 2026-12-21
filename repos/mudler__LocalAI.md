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
| ⭐ **Stars** | 51.0k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [285](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 73% · JavaScript 17% · TypeScript 2% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0) — 2026-12-18 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 300.7 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (e49d174) _(pre-release)_
<sub>2026-12-15 · 5d ago</sub>

> Commit: e49d174b9bd23b442717cec9be197ac8e6b74c71
> Date: 2026-12-20T09:09:51Z
> Subject: refactor(colibri): move the child server and OpenAI translation to pkg (#14023)
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)
<sub>2026-12-18 · 2d ago</sub>

> <p align="center">
>   <em><img width="1600" height="640" alt="header-banner" src="https://github.com/user-attachments/assets/e591078d-9e1c-4100-a206-77d189242242" /></em>
> </p>
> LocalAI 5.3.0 is out!
> llama.cpp reads prompts faster on supported hardware and now drafts in more situations without extra setup. Saved agents can take work from a chat, ask you a question, and wait for your answer, while the new Workers pages show what your machines are doing as they do it.
> **Highlights:**
> …

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 16d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 20d ago</sub>

> **What's Changed**
> **Other Changes**
> * chore: :arrow_up: Update ggml-org/llama.cpp to `115deee8ecfbbacb1ab8a6137b62aac1f2f0724d` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13557
> * chore: :arrow_up: Update 0xShug0/audio.cpp to `4404062fdd5ba6adaac2a3c54d527c35dc974533` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13547
> * fix(ci): separate backend builds by full ref by @mudler-agent in https://github.com/mudler/LocalAI/pull/13564
> * feat(trl): add a ROCm 10.1 build of the fine-tuning backend by @walcz-de in https://github.com/mudler/LocalAI/pull/13566
> …

### [v5.1.0](https://github.com/mudler/LocalAI/releases/tag/v5.1.0)
<sub>2026-11-29 · 22d ago</sub>

> <img width="1920" height="1080" alt="localai-5 1-release-banner" src="https://github.com/user-attachments/assets/ef59a583-86cf-4bb4-a8c2-aca35141016c" />
> LocalAI 5.1.0 is out!
> Pair your phone with your LocalAI server and use its Web UI from Android. On the server, llama.cpp can keep short chats moving while another request reads a long prompt.
> **Highlights:**
> - 📱 Android client ( experimental ) : Connect the Android client by URL or scan a one-time pairing invite. Models stay on the server.
> - 🌐 p2p: Invite and revoke individual peers instead of sharing one network token across machines.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [chore(model-gallery): :arrow_up: update checksum (#14037)](https://github.com/mudler/LocalAI/commit/bcbcfa388097325f4c133792c8c4b04a0997fc83) | localai-update-bot[bot] |
| 2026-12-20 | [docs: :arrow_up: update docs version mudler/LocalAI (#14034)](https://github.com/mudler/LocalAI/commit/96c6b7c31bfd0bca76301a68d14857f4571e5d62) | localai-update-bot[bot] |
| 2026-12-20 | [refactor(colibri): move the child server and OpenAI translation to pk…](https://github.com/mudler/LocalAI/commit/e49d174b9bd23b442717cec9be197ac8e6b74c71) | FiloSpaTeam |
| 2026-12-20 | [test(ui): count 14 prompt steps in the speed row lines](https://github.com/mudler/LocalAI/commit/b69a23e34391b1b1c80571c20b6318086133a1f6) | mudler |
| 2026-12-20 | [perf(llama-cpp): read the NVFP4 experts of one token with one warp pe…](https://github.com/mudler/LocalAI/commit/dbf7ef08fe4a71cd296bc87c557906aa36065e62) | mudler |
| 2026-12-20 | [chore(backends): list the arm64 avatarforcing Vulkan image](https://github.com/mudler/LocalAI/commit/a3629a54f23aa10f45edc94c34c110c8b99767b6) | mudler |
| 2026-12-20 | [perf(llama-cpp): run more dense prompt projections as int8, behind a …](https://github.com/mudler/LocalAI/commit/3f4e7c418851e889f3ae6f412e6b96e7b34b8815) | mudler |
| 2026-12-19 | [feat(avatarforcing-cpp): add the Vulkan build](https://github.com/mudler/LocalAI/commit/8c05d6fa0f1f2c86c0c79ac8c63182fed4c646e9) | mudler |
| 2026-12-19 | [fix(llama-cpp): make gdn_mma off run the upstream kernel choice](https://github.com/mudler/LocalAI/commit/f2b19bb5ead01ec9307229cb837d7766d67f1039) | mudler |
| 2026-12-19 | [feat(llama-cpp): ask for huge pages on the buffer of a state save](https://github.com/mudler/LocalAI/commit/6c3a3231b0c8817550cfe8f24b552fef1d87ceec) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
