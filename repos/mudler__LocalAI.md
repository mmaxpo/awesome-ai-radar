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
| ⭐ **Stars** | 51.3k |
| 🍴 **Forks** | 4.8k |
| 🐞 **Open issues + PRs** | [257](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · C++ 3% · TypeScript 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 323.1 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (f1b097b) _(pre-release)_
<sub>2026-12-15 · 17d ago</sub>

> Commit: f1b097bd74dee93433e618c0e494d5ef65d2f309
> Date: 2027-01-02T09:56:30Z
> Subject: chore: :arrow_up: Update leejet/stable-diffusion.cpp to `400a53052b71177602590abfb33f8a39829d7d0a` (#14122)
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1)
<sub>2026-12-23 · 9d ago</sub>

> LocalAI 5.3.1 is out!
> A patch release for 5.3.0. It fixes high host memory use in the llama.cpp backend and collects fixes for the APIs, gallery installs and several backends.
> **Highlights:**
> - 🧠 llama.cpp leaves room for the prompt cache and checkpoints before it keeps a large table in RAM.
> - ⚡ **Use plain upstream llama.cpp** no longer reads prompts slower than stock llama.cpp on some NVIDIA GPUs.
> - 🪟 The Windows llama.cpp backend builds again.
> …

### [v5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)
<sub>2026-12-18 · 14d ago</sub>

> <p align="center">
>   <em><img width="1600" height="640" alt="header-banner" src="https://github.com/user-attachments/assets/e591078d-9e1c-4100-a206-77d189242242" /></em>
> </p>
> LocalAI 5.3.0 is out!
> llama.cpp reads prompts faster on supported hardware and now drafts in more situations without extra setup. Saved agents can take work from a chat, ask you a question, and wait for your answer, while the new Workers pages show what your machines are doing as they do it.
> **Highlights:**
> …

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 28d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 1mo ago</sub>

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
| 2027-01-02 | [fix(studio): allow the sandbox wording of the host command strings](https://github.com/mudler/LocalAI/commit/e502919f413f3dd214945336ec4f5350994b44dc) | mudler |
| 2027-01-02 | [fix(ui): give the model editor the width it needs](https://github.com/mudler/LocalAI/commit/6c544e2b395c5f34508930bf8d4476358c1b0f6b) | mudler |
| 2027-01-02 | [docs: describe mcp_stdio and add it to the Settings page](https://github.com/mudler/LocalAI/commit/2d512b7e2b04c51fffc04fc3ae8a5e57ef848b8d) | mudler |
| 2027-01-02 | [feat(mcp): refuse stdio MCP servers when mcp_stdio forbids them](https://github.com/mudler/LocalAI/commit/99a6220e270a172439388df1f79773d44191e536) | mudler |
| 2027-01-02 | [feat(config): add the mcp_stdio setting](https://github.com/mudler/LocalAI/commit/e519e307ab5fcd464c9ff2dfe0d53c9e97a8eedc) | mudler |
| 2027-01-02 | [chore: :arrow_up: Update leejet/stable-diffusion.cpp to `400a53052b71…](https://github.com/mudler/LocalAI/commit/f1b097bd74dee93433e618c0e494d5ef65d2f309) | localai-update-bot[bot] |
| 2027-01-02 | [feat(studio): run the commands of one chat on this machine (#14456)](https://github.com/mudler/LocalAI/commit/e3084b6c53ffdacc3e2847cc73902e3624856b70) | mudler-agent |
| 2027-01-02 | [fix(ui): get the UI E2E and add-on page jobs green again](https://github.com/mudler/LocalAI/commit/a28847832e09fd572ffd269b2aaac69977addd6c) | mudler |
| 2027-01-02 | [fix(swagger): regenerate the merged spec files](https://github.com/mudler/LocalAI/commit/de8414f3a89ed1b857437a2af73ace38bd223f57) | mudler |
| 2027-01-02 | [fix(addons): lint a zip with the file modes its entries record](https://github.com/mudler/LocalAI/commit/969d6fbbb02e947cda2b2d6191eb15d80efc1c9b) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
