# heygen-com/hyperframes

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/heygen-com/hyperframes)

> Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖼 Image & video generation |
| **Project** | — |
| **Why it's worth a look** | HeyGen's framework: write HTML, render video — built for AI agents |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 118.6k |
| 🍴 **Forks** | 11.7k |
| 🐞 **Open issues + PRs** | [211](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.87](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.87) — 2027-01-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 603.2 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.87](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.87)
<sub>2027-01-02 · today</sub>

> **HyperFrames v0.10.87**
> Released on 2027-01-02.
> Chrome no longer crashes after `check` and `snapshot` on Intel Macs, `check` no longer gets stuck beside a video, and short accent colors keep their color in shader transitions.
> **Export**
> - A short accent color such as `#f60` keeps its color in shader transitions. It used to turn gray, so films that use one look different. ([d0e16d3ef8](https://github.com/heygen-com/hyperframes/commit/d0e16d3ef862dca56e37858b49fbcf27b84062a8), [#11404](https://github.com/heygen-com/hyperframes/pull/11404))
> - A film keeps its length when its timeline holds a very large number of child timelines. ([bf3e8ec460](https://github.com/heygen-com/hyperframes/commit/bf3e8ec4600997248d1cf3585d307203784efc0b), [#11221](https://github.com/heygen-com/hyperframes/pull/11221))
> …

### [v0.10.86](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.86)
<sub>2027-01-01 · today</sub>

> **HyperFrames v0.10.86**
> Released on 2027-01-01.
> Exported videos match the preview in more cases, grouping and gradients in Studio keep what you made, and imported Figma designs keep more of their look.
> **Export**
> - A video in a card that crops its content stays cropped in the export. ([6c2f817f15](https://github.com/heygen-com/hyperframes/commit/6c2f817f154645f69601c82782fcf8e87e2bfb21), [#11352](https://github.com/heygen-com/hyperframes/pull/11352))
> - A flipped video card hides its back in the export. ([c2631460c0](https://github.com/heygen-com/hyperframes/commit/c2631460c02d76ba41756b9d29fd6f7796faf5fc), [#11350](https://github.com/heygen-com/hyperframes/pull/11350))
> …

### [v0.10.85](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.85)
<sub>2026-12-31 · yesterday</sub>

> **HyperFrames v0.10.85**
> Released on 2026-12-31.
> On Windows, preview no longer misses saves when many files change at once. Installing every skill no longer copies the docs folder.
> **Preview**
> - On Windows, preview no longer misses saves when many files change at once. Before, an open tab could keep showing the old version. ([55c9292a83](https://github.com/heygen-com/hyperframes/commit/55c9292a833dfe36bfc8c906b252c5450185b479), [#11329](https://github.com/heygen-com/hyperframes/pull/11329))
> - On Windows, preview also notices files saved, deleted or renamed while it is starting up. This gap was found by reading the code and simulating it, and was not measured on Windows. ([e988adeedc](https://github.com/heygen-com/hyperframes/commit/e988adeedce2405a4b464cc926f246ccdea631b6), [#11332](https://github.com/heygen-com/hyperframes/pull/11332))
> …

### [v0.10.84](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.84)
<sub>2026-12-31 · 2d ago</sub>

> **HyperFrames v0.10.84**
> Released on 2026-12-31.
> More commands leave your source files intact. In Studio, undoing an edit leaves another writer's change in place.
> **Files**
> - Capturing a local page, transcription, background removal and media generation no longer replace the page, recording or media you give them. ([b850db437e](https://github.com/heygen-com/hyperframes/commit/b850db437ef90292cf2a84c7e74907497e09881d), [#11288](https://github.com/heygen-com/hyperframes/pull/11288))
> - Cloud render downloads, `measure frames` and `measure events` no longer replace your page, clips or source video. ([9f653559d0](https://github.com/heygen-com/hyperframes/commit/9f653559d0bc327d5f33e9bdb93ea06bb1ac2d4a), [#11289](https://github.com/heygen-com/hyperframes/pull/11289))
> …

### [v0.10.83](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.83)
<sub>2026-12-30 · 2d ago</sub>

> **HyperFrames v0.10.83**
> Released on 2026-12-30.
> Renders and snapshots leave your source files intact. In Studio, clips land where you drop them on long timelines, and preview audio plays through a split without a gap.
> **Files and sharing**
> - Renders, batches and comparisons preserve source files, frames and playlists. ([43b724697a](https://github.com/heygen-com/hyperframes/commit/43b724697ae11ba6959942b23bfd9c26a68c6a22), [#11286](https://github.com/heygen-com/hyperframes/pull/11286))
> - Snapshots preserve input pages and existing contact sheets. ([a25b04ae40](https://github.com/heygen-com/hyperframes/commit/a25b04ae40d2cc28b3e47722f4d36af6390b8458), [#11265](https://github.com/heygen-com/hyperframes/pull/11265))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [fix(studio): keep the new end of a clip after a move or trim (#11464)](https://github.com/heygen-com/hyperframes/commit/d219774f50f87d1edb070c34d253e7d7557bdd88) | miguel-heygen |
| 2027-01-02 | [fix(producer): a chunk with a shader transition joins chunks captured…](https://github.com/heygen-com/hyperframes/commit/c93d50bbcba0b21bb9a6cb312cf6744b014996e3) | miguel-heygen |
| 2027-01-02 | [fix(core): variables named in Korean or Japanese no longer share one …](https://github.com/heygen-com/hyperframes/commit/e5818d3ff50205a00d48da9951022c62928746dc) | wonjangcloud9 |
| 2027-01-02 | [fix(skills): ask before deleting a cloned voice and treat source text…](https://github.com/heygen-com/hyperframes/commit/c44bce3eab75072b8253516497e72f041fe2a51e) | jrusso1020 |
| 2027-01-02 | [fix(core): a scene's GSAP calls stay in that scene when it uses windo…](https://github.com/heygen-com/hyperframes/commit/c77d35f15bc58ce56e1df8ad79296710dae635c3) | AksharP5 |
| 2027-01-02 | [chore: raise the size budgets of packages at their limit (#11459)](https://github.com/heygen-com/hyperframes/commit/bf3b46b66a02351f1484dc0d2b41cda2f36b1929) | miguel-heygen |
| 2027-01-02 | [perf(producer): interleave frames and parallelize worker launch in hy…](https://github.com/heygen-com/hyperframes/commit/2364a4942828a5943c1b417eff83d48fac15db77) | AksharP5 |
| 2027-01-02 | [fix(engine): an hdr video centred with translate: -50% -50% lands whe…](https://github.com/heygen-com/hyperframes/commit/1b08288f94c00fe0ad1624100c46d7cb9bed542d) | MiirzaBaig |
| 2027-01-02 | [fix(studio-server): remove stale data-end when trimming a clip (#11449)](https://github.com/heygen-com/hyperframes/commit/fb49285a0192488c345da4bd0d75816a719fe8df) | AksharP5 |
| 2027-01-02 | [fix(studio-server): opening a project no longer freezes the app while…](https://github.com/heygen-com/hyperframes/commit/321796cb89fc857ba816533056e2ce2a5995c444) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
