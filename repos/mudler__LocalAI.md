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
| 🐞 **Open issues + PRs** | [121](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · TypeScript 3% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 278.1 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 3d ago</sub>

> **What's Changed**
> **Other Changes**
> * chore: :arrow_up: Update ggml-org/llama.cpp to `115deee8ecfbbacb1ab8a6137b62aac1f2f0724d` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13557
> * chore: :arrow_up: Update 0xShug0/audio.cpp to `4404062fdd5ba6adaac2a3c54d527c35dc974533` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13547
> * fix(ci): separate backend builds by full ref by @mudler-agent in https://github.com/mudler/LocalAI/pull/13564
> * feat(trl): add a ROCm 10.1 build of the fine-tuning backend by @walcz-de in https://github.com/mudler/LocalAI/pull/13566
> …

### [v5.1.0](https://github.com/mudler/LocalAI/releases/tag/v5.1.0)
<sub>2026-11-29 · 5d ago</sub>

> <img width="1920" height="1080" alt="localai-5 1-release-banner" src="https://github.com/user-attachments/assets/ef59a583-86cf-4bb4-a8c2-aca35141016c" />
> LocalAI 5.1.0 is out!
> Pair your phone with your LocalAI server and use its Web UI from Android. On the server, llama.cpp can keep short chats moving while another request reads a long prompt.
> **Highlights:**
> - 📱 Android client ( experimental ) : Connect the Android client by URL or scan a one-time pairing invite. Models stay on the server.
> - 🌐 p2p: Invite and revoke individual peers instead of sharing one network token across machines.
> …

### [v5.0.1](https://github.com/mudler/LocalAI/releases/tag/v5.0.1)
<sub>2026-11-20 · 13d ago</sub>

> **What's Changed**
> **Other Changes**
> * feat(rocm): build the hipblas images on ROCm 10.1 by default by @walcz-de in https://github.com/mudler/LocalAI/pull/13169
> * feat(ui): call the middle network choice Custom and show its domains by @mudler-agent in https://github.com/mudler/LocalAI/pull/13294
> * feat(launcher): show desktop notifications for the server inbox by @mudler-agent in https://github.com/mudler/LocalAI/pull/13298
> * feat(i18n): add Bangla (bn) translation for React UI and add-ons by @AnythingLinux in https://github.com/mudler/LocalAI/pull/13304
> …

### [v5.0.0](https://github.com/mudler/LocalAI/releases/tag/v5.0.0)
<sub>2026-11-18 · 15d ago</sub>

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
| 2026-12-04 | [feat(ui): show the prefill budget as a plain choice in the model editor](https://github.com/mudler/LocalAI/commit/74fa0ee7744bd6a2718881b7266f35fff339459f) | mudler |
| 2026-12-04 | [feat(llama-cpp): report the prefill budget of a load](https://github.com/mudler/LocalAI/commit/a2dea31d4aaf313fb5a2bfeff97aaa9587588027) | mudler |
| 2026-12-04 | [fix(llama-cpp): make one near-end checkpoint per split prompt](https://github.com/mudler/LocalAI/commit/a2ec2feee9435ce49b7620438ebef378bd2469dc) | mudler |
| 2026-12-04 | [fix(llama-cpp): protect only older streams with the adaptive budget](https://github.com/mudler/LocalAI/commit/56f448a0fe482603ec2c399b0ceb895f2df79c11) | mudler |
| 2026-12-04 | [test(ui): match the drafting tests to automatic drafting](https://github.com/mudler/LocalAI/commit/86236fbf22e07d10d15a4b5f8837776f390842f1) | mudler |
| 2026-12-04 | [feat(ui): let each user pick a theme palette](https://github.com/mudler/LocalAI/commit/6a0dd21c668aa982c931f1aa851ab8f5d9d9c439) | mudler |
| 2026-12-04 | [feat(ui): add ten theme palettes beside LocalAI](https://github.com/mudler/LocalAI/commit/be8b8bedec31d40b7c466276479914a4ea44e643) | mudler |
| 2026-12-04 | [fix(deps): bump cogito to keep reasoning in chat history](https://github.com/mudler/LocalAI/commit/93f7eba86615a0baddbfe12ef6c741a1a014eccf) | mudler |
| 2026-12-03 | [fix(settings): apply the start documents in order with the bus](https://github.com/mudler/LocalAI/commit/21fc88cbce9136c34cbd01c65af34abbaab7df52) | mudler |
| 2026-12-03 | [fix(settings): keep the env floor over the cached cluster settings](https://github.com/mudler/LocalAI/commit/619334b5ab41da096f980b730631f881b08a75ba) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
