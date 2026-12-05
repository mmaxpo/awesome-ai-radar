# heygen-com/hyperframes

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/heygen-com/hyperframes)

> Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.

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
| ⭐ **Stars** | 96.1k |
| 🍴 **Forks** | 9.1k |
| 🐞 **Open issues + PRs** | [335](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.15](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.15) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 556.0 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.15](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.15)
<sub>2026-12-04 · yesterday</sub>

> **HyperFrames v0.10.15**
> Released on 2026-12-04.
> Films with no video clips now render faster on macOS. Auto now checks a clip the same way `check` and `snapshot` do.
> **Fixes**
> - **CLI:** Auto checks a clip the way check and snapshot do ([7ed0f702a](https://github.com/heygen-com/hyperframes/commit/7ed0f702a7f5f319029c73972ab54a167dfa705d), [#9386](https://github.com/heygen-com/hyperframes/pull/9386)).
> - **Studio Server:** A cut of a read-only file answers 403 permission, not 500 ([962efc1da](https://github.com/heygen-com/hyperframes/commit/962efc1da164f35e9f49f797b1c07602caaf7358), [#9374](https://github.com/heygen-com/hyperframes/pull/9374)).
> …

### [v0.10.14](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.14)
<sub>2026-12-04 · yesterday</sub>

> **HyperFrames v0.10.14**
> Released on 2026-12-04.
> The inspector no longer freezes on a file with many adjacent snippets, because it reads each merged range once. Studio's failed cut and delete toasts now tell the host why.
> **Features**
> - **Studio:** Cut and delete failure toasts tell the host why, as closed codes ([748d1251b](https://github.com/heygen-com/hyperframes/commit/748d1251be1655de174b655a0508ebba77a26461), [#9372](https://github.com/heygen-com/hyperframes/pull/9372)).
> **Performance**
> …

### [v0.10.13](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.13)
<sub>2026-12-04 · yesterday</sub>

> **HyperFrames v0.10.13**
> Released on 2026-12-04.
> The installed CLI now runs `hyperframes auto next`, one Auto round at a time. Renders with colour-graded images no longer slow down once a graded shot ends.
> **Features**
> - **CLI:** The installed CLI runs `hyperframes auto next`, one Auto round at a time ([b0e785d0a](https://github.com/heygen-com/hyperframes/commit/b0e785d0afdb7abf9c52ab3938f063410a7fe804), [#9355](https://github.com/heygen-com/hyperframes/pull/9355)).
> **Fixes**
> …

### [v0.10.12](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.12)
<sub>2026-12-04 · yesterday</sub>

> **HyperFrames v0.10.12**
> Released on 2026-12-04.
> `hyperframes auto next` runs Auto a round at a time for a server, and WebM and MOV exports carry MP4's colour tags. Hosted 4K renders of 1.5x compositions need the hosted renderer on this release.
> **Features**
> - **Engine:** An env flag opts Windows into BeginFrame capture, behind the probe ([306c1823a](https://github.com/heygen-com/hyperframes/commit/306c1823a15781daf363b7b62467dffa1e5213cb), [#9354](https://github.com/heygen-com/hyperframes/pull/9354)).
> - **CLI:** Auto next runs Desktop's Auto run a round at a time for a server ([c98153320](https://github.com/heygen-com/hyperframes/commit/c981533202a273350ae23189d7abe397b5789b83), [#9337](https://github.com/heygen-com/hyperframes/pull/9337)).
> …

### [v0.10.11](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.11)
<sub>2026-12-03 · yesterday</sub>

> **HyperFrames v0.10.11**
> Released on 2026-12-03.
> Films with many compositions open faster, and an MP4 render whose capture stops answering now fails within minutes instead of hanging. Mono voice clips read at their real loudness, and the new `hyperframes auto` adds effects and captions across a talking-head clip.
> **Features**
> - **Share:** A host can hold a copied review folder until Share connects it ([b1c25366e](https://github.com/heygen-com/hyperframes/commit/b1c25366eb04beb6293ed05d9daaba6e91a69ca0), [#9345](https://github.com/heygen-com/hyperframes/pull/9345)).
> - **CLI:** Auto transcribes a clip on HeyGen's speech model ([fe8714d29](https://github.com/heygen-com/hyperframes/commit/fe8714d291b134846eeba9fb48b25395e8de1ba1), [#9316](https://github.com/heygen-com/hyperframes/pull/9316)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [fix(producer): stop retrying a render blocked by warnings that fail t…](https://github.com/heygen-com/hyperframes/commit/e40861cbb219ba6c93e7a190a871566a41be5913) | miguel-heygen |
| 2026-12-05 | [fix(producer): remember a passed setup across screenshot pools and th…](https://github.com/heygen-com/hyperframes/commit/cc5ade67de06153520b431df23515c8dd350198a) | jrusso1020 |
| 2026-12-05 | [fix(studio): a preview page's editing handoff goes only to the page S…](https://github.com/heygen-com/hyperframes/commit/f5262f6e41c3902c1f8b0ce2473507cfbfd0fdbd) | miguel-heygen |
| 2026-12-05 | [test(core): each geometry watch test starts its mocked clock at zero,…](https://github.com/heygen-com/hyperframes/commit/49b1df378a268fd2187d4c5513a8406db31e1cf1) | miguel-heygen |
| 2026-12-05 | [fix(registry): extruded-logo draws L, F, H, <, > and ^ with their rea…](https://github.com/heygen-com/hyperframes/commit/690be8cf552bfb97daf9a89bc736023ef79bb928) | miguel-heygen |
| 2026-12-05 | [feat(engine): a rejected setup promise fails the render with the code…](https://github.com/heygen-com/hyperframes/commit/4c3e43137c66826647601e057e772455cbc94473) | jrusso1020 |
| 2026-12-05 | [fix(studio): a ProRes clip's timeline pictures fill from the preview'…](https://github.com/heygen-com/hyperframes/commit/de9ad3a03b794f9226d965e46c946aedb6063479) | miguel-heygen |
| 2026-12-05 | [fix(player): a sealed preview whose page breaks at start-up fails at …](https://github.com/heygen-com/hyperframes/commit/ace5d29b6e224a15f1ccf2cd8742ac26fbdc6788) | miguel-heygen |
| 2026-12-05 | [fix(release): release:prepare stops when the version's release branch…](https://github.com/heygen-com/hyperframes/commit/71abb42d4240b9c1339f7b58269155abb6ed0d30) | miguel-heygen |
| 2026-12-05 | [test(studio): reset the whole player store between toolbar tests so t…](https://github.com/heygen-com/hyperframes/commit/15d0dc63877b8193eec6593fa30fa0a176c89559) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
