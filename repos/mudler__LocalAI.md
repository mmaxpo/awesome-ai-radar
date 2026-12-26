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
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [308](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · C++ 3% · TypeScript 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 312.6 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (88a76c1) _(pre-release)_
<sub>2026-12-15 · 10d ago</sub>

> Commit: 88a76c144ed74e7277d3d3b990f806209bc965d5
> Date: 2026-12-26T11:23:49Z
> Subject: fix(ui): keep the fallback for a settings group the server lacks
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1)
<sub>2026-12-23 · 2d ago</sub>

> LocalAI 5.3.1 is out!
> A patch release for 5.3.0. It fixes high host memory use in the llama.cpp backend and collects fixes for the APIs, gallery installs and several backends.
> **Highlights:**
> - 🧠 llama.cpp leaves room for the prompt cache and checkpoints before it keeps a large table in RAM.
> - ⚡ **Use plain upstream llama.cpp** no longer reads prompts slower than stock llama.cpp on some NVIDIA GPUs.
> - 🪟 The Windows llama.cpp backend builds again.
> …

### [v5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)
<sub>2026-12-18 · 7d ago</sub>

> <p align="center">
>   <em><img width="1600" height="640" alt="header-banner" src="https://github.com/user-attachments/assets/e591078d-9e1c-4100-a206-77d189242242" /></em>
> </p>
> LocalAI 5.3.0 is out!
> llama.cpp reads prompts faster on supported hardware and now drafts in more situations without extra setup. Saved agents can take work from a chat, ask you a question, and wait for your answer, while the new Workers pages show what your machines are doing as they do it.
> **Highlights:**
> …

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 21d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 25d ago</sub>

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
| 2026-12-26 | [fix(ui): keep the fallback for a settings group the server lacks](https://github.com/mudler/LocalAI/commit/88a76c144ed74e7277d3d3b990f806209bc965d5) | mudler |
| 2026-12-26 | [feat(swagger): update swagger](https://github.com/mudler/LocalAI/commit/7498ca2fa1a7f69ae97330c5cf6a8925ab8a26d0) | mudler |
| 2026-12-26 | [docs(distributed): note the low mark of one node](https://github.com/mudler/LocalAI/commit/94f8b397acd9e889ee3c52f5724c128203ee87f5) | mudler |
| 2026-12-26 | [feat(prompt-cache): say what to do when low disk pauses the cache](https://github.com/mudler/LocalAI/commit/12b5ea719b66694429b95e290f9ca51753d8c047) | mudler |
| 2026-12-26 | [fix(ui): open the Advanced section that a settings link targets](https://github.com/mudler/LocalAI/commit/5aadd8b3a84a46666b31a68a05cb2fa6a1b5e4ea) | mudler |
| 2026-12-26 | [chore: :arrow_up: Update antirez/ds4 to `d8d7f5e12b2577042f584db5a46c…](https://github.com/mudler/LocalAI/commit/a8770b798b31e04876c2892cc5bc23cb20f0cd4a) | localai-update-bot[bot] |
| 2026-12-26 | [feat(ui): show why a model did not start, in one log viewer (#14236)](https://github.com/mudler/LocalAI/commit/cc26ff262b801ff4a5212a944885cdfa592c8ea9) | mudler-agent |
| 2026-12-26 | [test(ui): the prompts row stays on a discrete card](https://github.com/mudler/LocalAI/commit/aabc7f4bf2ac1cac89b3076754d6dfbfcd16dbfd) | mudler |
| 2026-12-26 | [test(ui): restore the GB10 row for the Thor-only few-dense switch](https://github.com/mudler/LocalAI/commit/1268a8e385013c503602207cc2cf80095ca6cc4e) | mudler |
| 2026-12-26 | [feat(llama-cpp): add switches for one-stream MTP drafts and paired pr…](https://github.com/mudler/LocalAI/commit/3ac3ee99582118d2f8e41b6c48eed5315c3b91cb) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
