# experientiallabs/experiential

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/experientiallabs/experiential)

> Experiential is the open source, zero markup gateway for BYOK, self-hosted and 1000+ marketplace models. It learns from your traffic to cut costs, recommend better models, and train a specialized model you own.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Gateway and router for agent workflows |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 25.8k |
| 🍴 **Forks** | 402 |
| 🐞 **Open issues + PRs** | [241](https://github.com/experientiallabs/experiential/issues) |
| 💻 **Languages** | Python 71% · Rust 16% · TypeScript 12% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2026-06-24 |
| 📦 **Latest release** | [exp-code-desktop-v0.2.1](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.2.1) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 140.0 MB |
| 🌐 **Website** | https://experientiallabs.ai |

## 📦 Recent releases

### [sdk-0.8.0rc1](https://github.com/experientiallabs/experiential/releases/tag/sdk-0.8.0rc1) — Experiential 0.8.0rc1 _(pre-release)_
<sub>2026-12-23 · today</sub>

> **Experiential 0.8.0rc1** is a release candidate for [#1638](https://github.com/experientiallabs/experiential/pull/1638). It packages commit `6730832007` with only the project and lockfile version changed.
> This breaking release focuses on serving, capture, trace preparation, environment builds and evaluation. It removes the legacy optimization workflow. Check the [release scope](https://github.com/experientiallabs/experiential/blob/sdk-0.8.0rc1/docs/release-scope.md) before upgrading. The native gateway requirement remains `exp-gateway-native==0.3.226`.
> To try it in an isolated Python environment, download the wheel and `SHA256SUMS` below, then run
> ```sh
> shasum -a 256 -c SHA256SUMS
> python -m pip install ./experiential-0.8.0rc1-py3-none-any.whl
> …

### [exp-code-desktop-v0.2.1](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.2.1) — Exp Desktop 0.2.1
<sub>2026-12-21 · 3d ago</sub>

> Exp Desktop 0.2.1
> **What's new**
> - **Exp Desktop on macOS.** The app is now Exp Desktop.app, so the menu bar and Dock read Exp Desktop. It installs beside the earlier exp-code app instead of replacing it; conversations, settings and sign-in carry over, and the app says once that the old one can be deleted.
> - **Steering.** A message sent while a turn is finishing is queued to start after it instead of being lost, and a queued message sent into a turn that ends first starts once. **Retry** runs the failed turn again with the messages you sent into it.
> - **Privacy.** A credential the model streams across two updates is still removed from the run's log.
> - **Connectors.** Testing a connector no longer undoes a sign-in a chat just refreshed. **Reconnect** signs in the account you chose, and signing one account out leaves the others connected. A server that takes a tenant or routing header can still use its own browser sign-in. Connector facts are no longer lost when several are saved at once.
> …

### [exp-code-desktop-v0.2.0](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.2.0) — Exp Desktop 0.2.0
<sub>2026-12-20 · 3d ago</sub>

> Exp Desktop 0.2.0
> Choose an installer for your computer. Exp Desktop includes the exp-code agent and its runtime.
> | Platform | Download |
> | --- | --- |
> | macOS, Apple Silicon | [DMG](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.dmg) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.dmg.sha256)) or [ZIP](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.zip) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.zip.sha256)) |
> | Linux, Debian/Ubuntu x64 | [Debian package](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-linux-x64.deb) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-linux-x64.deb.sha256)) |
> …

### [exp-code-v0.1.17](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.17) — exp-code 0.1.17
<sub>2026-12-16 · 7d ago</sub>

> exp-code 0.1.17: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [exp-code-v0.1.16](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.16) — exp-code 0.1.16
<sub>2026-12-12 · 11d ago</sub>

> exp-code 0.1.16: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [Prepare Experiential 0.8.0 with trace-based builds and evaluation (#1…](https://github.com/experientiallabs/experiential/commit/a90b3d881aaf51136fec3d41a905d816fbeb4aa5) | CameronTaylorFL |
| 2026-12-21 | [release: 0.7.292 (#1665)](https://github.com/experientiallabs/experiential/commit/427402b3aac8886fbd02aeabc0960ec2e5f646f5) | kfallah |
| 2026-12-21 | [Support a host-provided identifier on direct Anthropic Messages attem…](https://github.com/experientiallabs/experiential/commit/c27dad8c6c9443aba993c68df35b41d09c93151f) | kfallah |
| 2026-12-21 | [Gateway: name the limit behind a lane_saturated refusal on the failur…](https://github.com/experientiallabs/experiential/commit/0c14d508d4c9ccd882acb6368fdff2e51bba2b4c) | SilenNaihin |
| 2026-12-21 | [Exp Desktop 0.2.1: follow-ups from 0.2.0 review and release prep (#1658)](https://github.com/experientiallabs/experiential/commit/158cdd178b54f2c95d95ba705210d1c9d07b878b) | SilenNaihin |
| 2026-12-21 | [Exp Desktop: macOS bundle is Exp Desktop.app, so the menu bar and Doc…](https://github.com/experientiallabs/experiential/commit/19ebf9a0b3126bb18b403ab1ad7e3f4dcd661606) | SilenNaihin |
| 2026-12-20 | [Exp Desktop 0.2.0: new name, 19 languages, home screen, steering, cle…](https://github.com/experientiallabs/experiential/commit/8f61f9d58f15182bbc3da4c84fc296ff937eaba8) | SilenNaihin |
| 2026-12-20 | [Batches and files: a host's typed key refusal answers as written, nev…](https://github.com/experientiallabs/experiential/commit/19de2b867d717b09342dfae116f746dde9e51319) | SilenNaihin |
| 2026-12-19 | [release: 0.7.291 (#1652)](https://github.com/experientiallabs/experiential/commit/dc9cfdeb3b79869cb68f930528d9e4317e755a85) | SilenNaihin |
| 2026-12-19 | [Videos: answer a refused reservation like chat (402/429), never the u…](https://github.com/experientiallabs/experiential/commit/d933254bb2d0f5601e9b13ecdfc7bfcbf839d020) | SilenNaihin |

[See all commits ↗](https://github.com/experientiallabs/experiential/commits)

## ⬇️ Get it

```bash
git clone https://github.com/experientiallabs/experiential.git
```
