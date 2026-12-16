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
| ⭐ **Stars** | 50.9k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [186](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · TypeScript 2% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0) — 2026-12-05 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 296.8 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (df22bde) _(pre-release)_
<sub>2026-12-15 · today</sub>

> Commit: df22bdedeb704e69d942c4d2a44ad14e38b2475b
> Date: 2026-12-16T12:53:36Z
> Subject: fix(launcher): retry and resume the server download
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 11d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 16d ago</sub>

> **What's Changed**
> **Other Changes**
> * chore: :arrow_up: Update ggml-org/llama.cpp to `115deee8ecfbbacb1ab8a6137b62aac1f2f0724d` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13557
> * chore: :arrow_up: Update 0xShug0/audio.cpp to `4404062fdd5ba6adaac2a3c54d527c35dc974533` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13547
> * fix(ci): separate backend builds by full ref by @mudler-agent in https://github.com/mudler/LocalAI/pull/13564
> * feat(trl): add a ROCm 10.1 build of the fine-tuning backend by @walcz-de in https://github.com/mudler/LocalAI/pull/13566
> …

### [v5.1.0](https://github.com/mudler/LocalAI/releases/tag/v5.1.0)
<sub>2026-11-29 · 17d ago</sub>

> <img width="1920" height="1080" alt="localai-5 1-release-banner" src="https://github.com/user-attachments/assets/ef59a583-86cf-4bb4-a8c2-aca35141016c" />
> LocalAI 5.1.0 is out!
> Pair your phone with your LocalAI server and use its Web UI from Android. On the server, llama.cpp can keep short chats moving while another request reads a long prompt.
> **Highlights:**
> - 📱 Android client ( experimental ) : Connect the Android client by URL or scan a one-time pairing invite. Models stay on the server.
> - 🌐 p2p: Invite and revoke individual peers instead of sharing one network token across machines.
> …

### [v5.0.1](https://github.com/mudler/LocalAI/releases/tag/v5.0.1)
<sub>2026-11-20 · 25d ago</sub>

> **What's Changed**
> **Other Changes**
> * feat(rocm): build the hipblas images on ROCm 10.1 by default by @walcz-de in https://github.com/mudler/LocalAI/pull/13169
> * feat(ui): call the middle network choice Custom and show its domains by @mudler-agent in https://github.com/mudler/LocalAI/pull/13294
> * feat(launcher): show desktop notifications for the server inbox by @mudler-agent in https://github.com/mudler/LocalAI/pull/13298
> * feat(i18n): add Bangla (bn) translation for React UI and add-ons by @AnythingLinux in https://github.com/mudler/LocalAI/pull/13304
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [fix(launcher): retry and resume the server download](https://github.com/mudler/LocalAI/commit/df22bdedeb704e69d942c4d2a44ad14e38b2475b) | mudler |
| 2026-12-16 | [test(addons): list the apps-memo specs in the tables-tools inventory](https://github.com/mudler/LocalAI/commit/24137abffd7c62d2f8ab95627fbac3c435e13538) | mudler |
| 2026-12-16 | [perf(chats): ask the MCP servers side by side, with a time limit](https://github.com/mudler/LocalAI/commit/093ee9dcd85e9034c87d8e66a11d819712ed6d90) | mudler |
| 2026-12-16 | [perf(addons): list the add-ons once per build of a chat's tools](https://github.com/mudler/LocalAI/commit/e2ad4db2699b8fa5de7e468d5deafeaf532a894e) | mudler |
| 2026-12-16 | [feat(llama-cpp): add the localai_moe_groups model option](https://github.com/mudler/LocalAI/commit/9e9f22440eaf8a2979a119a5bbd539eb6b32e8cc) | mudler |
| 2026-12-16 | [chore: :arrow_up: Update antirez/ds4 to `e8f808e6b85d137d55b285f99051…](https://github.com/mudler/LocalAI/commit/14011a322772ba0cd15ba8d73e31211a5a9845d5) | localai-update-bot[bot] |
| 2026-12-16 | [test(e2e): expect 403 on sub-agent approval without a browser session](https://github.com/mudler/LocalAI/commit/8ae2fe5f69f0319c92daa31b0b65b857b031e8ba) | mudler |
| 2026-12-16 | [test(ui): update the expectations for the expert prefetch switch and …](https://github.com/mudler/LocalAI/commit/d21052bde1283442e47288df2ed93b0720d07666) | mudler |
| 2026-12-16 | [test(auth): expect the absolute data path on Windows](https://github.com/mudler/LocalAI/commit/607b54577141950944335c3772c53a80792de8b9) | mudler |
| 2026-12-16 | [chore: :arrow_up: Update NVIDIA/NeMo-Speech.cpp to `745f1fc2bcee76df5…](https://github.com/mudler/LocalAI/commit/83ac17bd7f47800ee8a7e6deb197baf6ebc375d5) | localai-update-bot[bot] |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
