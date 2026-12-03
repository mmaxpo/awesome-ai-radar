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
| ⭐ **Stars** | 50.7k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [108](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 71% · JavaScript 17% · TypeScript 3% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 272.8 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 2d ago</sub>

> **What's Changed**
> **Other Changes**
> * chore: :arrow_up: Update ggml-org/llama.cpp to `115deee8ecfbbacb1ab8a6137b62aac1f2f0724d` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13557
> * chore: :arrow_up: Update 0xShug0/audio.cpp to `4404062fdd5ba6adaac2a3c54d527c35dc974533` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13547
> * fix(ci): separate backend builds by full ref by @mudler-agent in https://github.com/mudler/LocalAI/pull/13564
> * feat(trl): add a ROCm 10.1 build of the fine-tuning backend by @walcz-de in https://github.com/mudler/LocalAI/pull/13566
> …

### [v5.1.0](https://github.com/mudler/LocalAI/releases/tag/v5.1.0)
<sub>2026-11-29 · 4d ago</sub>

> <img width="1920" height="1080" alt="localai-5 1-release-banner" src="https://github.com/user-attachments/assets/ef59a583-86cf-4bb4-a8c2-aca35141016c" />
> LocalAI 5.1.0 is out!
> Pair your phone with your LocalAI server and use its Web UI from Android. On the server, llama.cpp can keep short chats moving while another request reads a long prompt.
> **Highlights:**
> - 📱 Android client ( experimental ) : Connect the Android client by URL or scan a one-time pairing invite. Models stay on the server.
> - 🌐 p2p: Invite and revoke individual peers instead of sharing one network token across machines.
> …

### [v5.0.1](https://github.com/mudler/LocalAI/releases/tag/v5.0.1)
<sub>2026-11-20 · 12d ago</sub>

> **What's Changed**
> **Other Changes**
> * feat(rocm): build the hipblas images on ROCm 10.1 by default by @walcz-de in https://github.com/mudler/LocalAI/pull/13169
> * feat(ui): call the middle network choice Custom and show its domains by @mudler-agent in https://github.com/mudler/LocalAI/pull/13294
> * feat(launcher): show desktop notifications for the server inbox by @mudler-agent in https://github.com/mudler/LocalAI/pull/13298
> * feat(i18n): add Bangla (bn) translation for React UI and add-ons by @AnythingLinux in https://github.com/mudler/LocalAI/pull/13304
> …

### [v5.0.0](https://github.com/mudler/LocalAI/releases/tag/v5.0.0)
<sub>2026-11-18 · 14d ago</sub>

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
| 2026-12-03 | [test(addons): list the refusal punctuation specs in the suite inventory](https://github.com/mudler/LocalAI/commit/59af06046bd7af44d032c887dab73e3a4a843de1) | mudler |
| 2026-12-03 | [fix(addons): keep the punctuation of a refusal reason](https://github.com/mudler/LocalAI/commit/1b58cac9e385ff9405adda038a76a6b0bc1174ba) | mudler |
| 2026-12-02 | [fix(ui): style the add-on preparation progress in chats](https://github.com/mudler/LocalAI/commit/75b1bfb390ae318ad68019d8e74da783f0e3ea05) | mudler |
| 2026-12-02 | [feat(launcher): typed settings for the server options (#13645)](https://github.com/mudler/LocalAI/commit/80e63c0aabfbc2e593d88008450d00a87987895e) | mudler-agent |
| 2026-12-02 | [fix(llama-cpp): bound the rows of the single-token CUDA MMVQ kernel](https://github.com/mudler/LocalAI/commit/f87d1f628da6b767d942f6ac0eeca445c1b32d50) | mudler |
| 2026-12-02 | [fix(llama-cpp): limit two CUDA prompt backports to GB10 by default](https://github.com/mudler/LocalAI/commit/28f4e457346be5f41aac0666993c480584c85e18) | mudler |
| 2026-12-02 | [docs(llama-cpp): record a later GB10 MoE few-row start as not carried](https://github.com/mudler/LocalAI/commit/1c1497b1cc08ff9cdcdee6c30ab60482bdfcda5c) | mudler |
| 2026-12-02 | [fix(llama-cpp): keep the host weights mapped for MoE streaming on uni…](https://github.com/mudler/LocalAI/commit/4189ee49cf6b310c86b5206acaeb748351774d98) | mudler |
| 2026-12-02 | [test(ui): sort the expected llama.cpp switches of the profile spec](https://github.com/mudler/LocalAI/commit/a41828fd63511b31a87089f13e29ef5bd54edc35) | mudler |
| 2026-12-02 | [feat(llama-cpp): backport graph arenas per batch shape](https://github.com/mudler/LocalAI/commit/3f02fa9f6c2175b5bd74ec648a90f341e7a4a325) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
