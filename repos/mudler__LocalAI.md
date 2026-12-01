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
| ⭐ **Stars** | 50.6k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [99](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · TypeScript 3% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 274.8 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · yesterday</sub>

> **What's Changed**
> **Other Changes**
> * chore: :arrow_up: Update ggml-org/llama.cpp to `115deee8ecfbbacb1ab8a6137b62aac1f2f0724d` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13557
> * chore: :arrow_up: Update 0xShug0/audio.cpp to `4404062fdd5ba6adaac2a3c54d527c35dc974533` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13547
> * fix(ci): separate backend builds by full ref by @mudler-agent in https://github.com/mudler/LocalAI/pull/13564
> * feat(trl): add a ROCm 10.1 build of the fine-tuning backend by @walcz-de in https://github.com/mudler/LocalAI/pull/13566
> …

### [v5.1.0](https://github.com/mudler/LocalAI/releases/tag/v5.1.0)
<sub>2026-11-29 · 2d ago</sub>

> <img width="1920" height="1080" alt="localai-5 1-release-banner" src="https://github.com/user-attachments/assets/ef59a583-86cf-4bb4-a8c2-aca35141016c" />
> LocalAI 5.1.0 is out!
> Pair your phone with your LocalAI server and use its Web UI from Android. On the server, llama.cpp can keep short chats moving while another request reads a long prompt.
> **Highlights:**
> - 📱 Android client ( experimental ) : Connect the Android client by URL or scan a one-time pairing invite. Models stay on the server.
> - 🌐 p2p: Invite and revoke individual peers instead of sharing one network token across machines.
> …

### [v5.0.1](https://github.com/mudler/LocalAI/releases/tag/v5.0.1)
<sub>2026-11-20 · 11d ago</sub>

> **What's Changed**
> **Other Changes**
> * feat(rocm): build the hipblas images on ROCm 10.1 by default by @walcz-de in https://github.com/mudler/LocalAI/pull/13169
> * feat(ui): call the middle network choice Custom and show its domains by @mudler-agent in https://github.com/mudler/LocalAI/pull/13294
> * feat(launcher): show desktop notifications for the server inbox by @mudler-agent in https://github.com/mudler/LocalAI/pull/13298
> * feat(i18n): add Bangla (bn) translation for React UI and add-ons by @AnythingLinux in https://github.com/mudler/LocalAI/pull/13304
> …

### [v5.0.0](https://github.com/mudler/LocalAI/releases/tag/v5.0.0)
<sub>2026-11-18 · 13d ago</sub>

> <p align="center">
>   <em>
> <img width="1920" height="1080" alt="site-release-1920x1080-v3" src="https://github.com/user-attachments/assets/92800193-8455-425c-9972-5955bb6483ae" />
> </em>
> </p>
> Run open models for chat, images, speech and video on your own machines. The API speaks the OpenAI and Anthropic formats. Your team gets chats, files and documents on top, and the assistant can write and run code. 5.0 adds a desktop app, Projects, a Files page, Office documents, a Python sandbox, team sharing and an add-on library, all built on chats that now run on the server.
> …

### [v4.12.1](https://github.com/mudler/LocalAI/releases/tag/v4.12.1)
<sub>2026-10-23 · 1mo ago</sub>

> Patch release v4.12.1. Security fix only.
> **Security**
> - Hardened the external URL policy for user-supplied URLs (chat vision image/audio/video URLs, image and audio endpoints). Redirect targets are now validated on every hop, 100.64.0.0/10 and 0.0.0.0/8 are treated as non-public, and the connection goes to the address that was validated. See #12853. Credits to @spicysharkco for the discovery.
> **Full Changelog**: https://github.com/mudler/LocalAI/compare/v4.12.0...v4.12.1

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [docs(llama-cpp): document the disk streaming setting and the memory f…](https://github.com/mudler/LocalAI/commit/382ac4c4971b4cf4cb0eea05f6e6200186e97b14) | mudler |
| 2026-12-01 | [feat(ui): translate the disk streaming setting and the memory fit lines](https://github.com/mudler/LocalAI/commit/dec18ba95a49a5d34a699b4ef8645be65ca7056a) | mudler |
| 2026-12-01 | [feat(ui): show the memory fit report and add a disk streaming setting](https://github.com/mudler/LocalAI/commit/dbc886bfc815b8944ca790387e13b76b7896d7fa) | mudler |
| 2026-12-01 | [feat(llama-cpp): fit the host memory too and stream experts that do n…](https://github.com/mudler/LocalAI/commit/d094ed28594b22db86d894de9af9a5bb7dcea8fb) | mudler |
| 2026-12-01 | [feat(llama-cpp): report what the memory fit decided](https://github.com/mudler/LocalAI/commit/d7083190da475ade792b95ff422ac82c378f50fc) | mudler |
| 2026-12-01 | [fix(llama-cpp): let the memory fit place layers when gpu_layers is unset](https://github.com/mudler/LocalAI/commit/2daffb6471203bbf54297c8039f018c46c933815) | mudler |
| 2026-12-01 | [docs(llama-cpp): put an author block at the top of every patch](https://github.com/mudler/LocalAI/commit/53b4411cae5acdd43ef751727d8f0d6763f730b4) | mudler |
| 2026-12-01 | [docs(llama-cpp): document the CUDA and ROCm switches and the profile](https://github.com/mudler/LocalAI/commit/8808c9a1ea6f20786e14dce676c57b5540bc1f9a) | mudler |
| 2026-12-01 | [feat(ui): translate the patch switches and the patches profile](https://github.com/mudler/LocalAI/commit/deff404fced04fc6f6d8a0960d1eff42d6a835d4) | mudler |
| 2026-12-01 | [feat(llama-cpp): switch the CUDA and ROCm patches per model](https://github.com/mudler/LocalAI/commit/bc97b85870570e1f7ebbe944ece5f906914156b9) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
