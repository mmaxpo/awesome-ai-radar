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
| 🐞 **Open issues + PRs** | [173](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · TypeScript 2% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0) — 2026-12-05 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 296.0 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (2da807b) _(pre-release)_
<sub>2026-12-15 · today</sub>

> Commit: 2da807b2a137b714ca6a6e6f7dbce23d65472faa
> Date: 2026-12-15T17:55:20Z
> Subject: fix(ui): add the JSON Extractor and Decision step keys to every agents locale (#13908)
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 10d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 15d ago</sub>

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
| 2026-12-16 | [fix(cosign): accept any signature that meets the policy](https://github.com/mudler/LocalAI/commit/0201d76c955b02376f6ea77ee07091fbb73643b9) | mudler |
| 2026-12-15 | [feat(addons): allow agents that hold no role](https://github.com/mudler/LocalAI/commit/efb49abee612beb185a78df826d8431b034e25a1) | mudler |
| 2026-12-15 | [test(cli): refresh the launcher options for the P2P LAN flags](https://github.com/mudler/LocalAI/commit/b454aace6cf2cb2a50ee65e43fddc12c9b1c4202) | mudler |
| 2026-12-15 | [fix(p2p): cap pending LAN pairing comparisons](https://github.com/mudler/LocalAI/commit/5e0f9be22782a26f5f18936b487004838b84a1b8) | mudler |
| 2026-12-15 | [fix(p2p): bound unpaired inbound connections from LAN adverts](https://github.com/mudler/LocalAI/commit/c951c9384b07e2df49d8f1247fc5ca1b11c33156) | mudler |
| 2026-12-15 | [fix(p2p): make LAN pairing opt-in](https://github.com/mudler/LocalAI/commit/3b53d7cda510d150b800f29b5ab2fd89fe6f208e) | mudler |
| 2026-12-15 | [feat(p2p): discover and mutually approve LocalAI instances on the LAN](https://github.com/mudler/LocalAI/commit/fa2a2b1ff3c2b76b32dfdfdfb848de73c85601c8) | mudler |
| 2026-12-15 | [perf(studio): keep the tool list of a delegated agent for three seconds](https://github.com/mudler/LocalAI/commit/c698c98a1cd7cfebc35766a559b4739fbbc55832) | mudler |
| 2026-12-15 | [chore(model-gallery): :arrow_up: update checksum (#13912)](https://github.com/mudler/LocalAI/commit/9d554ae049025dc772a48fd8948c32623289cbf9) | localai-update-bot[bot] |
| 2026-12-15 | [perf(llama-cpp): skip read-ahead hints for a table that is in memory](https://github.com/mudler/LocalAI/commit/8ff2f4927cf5bf62d8ca4209d5233ed0b494f7f1) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
