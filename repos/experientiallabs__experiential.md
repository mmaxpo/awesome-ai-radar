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
| ⭐ **Stars** | 25.1k |
| 🍴 **Forks** | 395 |
| 🐞 **Open issues + PRs** | [239](https://github.com/experientiallabs/experiential/issues) |
| 💻 **Languages** | Python 79% · Rust 12% · TypeScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-06-24 |
| 📦 **Latest release** | [exp-code-desktop-v0.2.1](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.2.1) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 130.6 MB |
| 🌐 **Website** | https://experientiallabs.ai |

## 📦 Recent releases

### [exp-code-desktop-v0.2.1](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.2.1) — Exp Desktop 0.2.1
<sub>2026-12-21 · today</sub>

> Exp Desktop 0.2.1
> **What's new**
> - **Exp Desktop on macOS.** The app is now Exp Desktop.app, so the menu bar and Dock read Exp Desktop. It installs beside the earlier exp-code app instead of replacing it; conversations, settings and sign-in carry over, and the app says once that the old one can be deleted.
> - **Steering.** A message sent while a turn is finishing is queued to start after it instead of being lost, and a queued message sent into a turn that ends first starts once. **Retry** runs the failed turn again with the messages you sent into it.
> - **Privacy.** A credential the model streams across two updates is still removed from the run's log.
> - **Connectors.** Testing a connector no longer undoes a sign-in a chat just refreshed. **Reconnect** signs in the account you chose, and signing one account out leaves the others connected. A server that takes a tenant or routing header can still use its own browser sign-in. Connector facts are no longer lost when several are saved at once.
> …

### [exp-code-desktop-v0.2.0](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.2.0) — Exp Desktop 0.2.0
<sub>2026-12-20 · today</sub>

> Exp Desktop 0.2.0
> Choose an installer for your computer. Exp Desktop includes the exp-code agent and its runtime.
> | Platform | Download |
> | --- | --- |
> | macOS, Apple Silicon | [DMG](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.dmg) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.dmg.sha256)) or [ZIP](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.zip) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.zip.sha256)) |
> | Linux, Debian/Ubuntu x64 | [Debian package](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-linux-x64.deb) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-linux-x64.deb.sha256)) |
> …

### [exp-code-v0.1.17](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.17) — exp-code 0.1.17
<sub>2026-12-16 · 4d ago</sub>

> exp-code 0.1.17: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [exp-code-v0.1.16](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.16) — exp-code 0.1.16
<sub>2026-12-12 · 8d ago</sub>

> exp-code 0.1.16: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [exp-code-desktop-v0.1.9](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.1.9) — exp-code desktop 0.1.9
<sub>2026-12-10 · 10d ago</sub>

> exp-code desktop 0.1.9
> Local desktop sessions can now run beyond 30 minutes and 60 model turns. Long-running shell commands can finish and the agent can continue in the same conversation. You can stop a run at any time.
> Choose an installer for your computer. The app includes the exp-code agent and its runtime.
> | Platform | Download |
> | --- | --- |
> | macOS, Apple Silicon | [DMG](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.1.9/exp-code-0.1.9-macos-arm64.dmg) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.1.9/exp-code-0.1.9-macos-arm64.dmg.sha256)) or [ZIP](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.1.9/exp-code-0.1.9-macos-arm64.zip) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.1.9/exp-code-0.1.9-macos-arm64.zip.sha256)) |
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [Gateway: name the limit behind a lane_saturated refusal on the failur…](https://github.com/experientiallabs/experiential/commit/0c14d508d4c9ccd882acb6368fdff2e51bba2b4c) | SilenNaihin |
| 2026-12-21 | [Exp Desktop 0.2.1: follow-ups from 0.2.0 review and release prep (#1658)](https://github.com/experientiallabs/experiential/commit/158cdd178b54f2c95d95ba705210d1c9d07b878b) | SilenNaihin |
| 2026-12-21 | [Exp Desktop: macOS bundle is Exp Desktop.app, so the menu bar and Doc…](https://github.com/experientiallabs/experiential/commit/19ebf9a0b3126bb18b403ab1ad7e3f4dcd661606) | SilenNaihin |
| 2026-12-20 | [Exp Desktop 0.2.0: new name, 19 languages, home screen, steering, cle…](https://github.com/experientiallabs/experiential/commit/8f61f9d58f15182bbc3da4c84fc296ff937eaba8) | SilenNaihin |
| 2026-12-20 | [Batches and files: a host's typed key refusal answers as written, nev…](https://github.com/experientiallabs/experiential/commit/19de2b867d717b09342dfae116f746dde9e51319) | SilenNaihin |
| 2026-12-19 | [release: 0.7.291 (#1652)](https://github.com/experientiallabs/experiential/commit/dc9cfdeb3b79869cb68f930528d9e4317e755a85) | SilenNaihin |
| 2026-12-19 | [Videos: answer a refused reservation like chat (402/429), never the u…](https://github.com/experientiallabs/experiential/commit/d933254bb2d0f5601e9b13ecdfc7bfcbf839d020) | SilenNaihin |
| 2026-12-18 | [release: 0.7.290 (native 0.3.226) (#1649)](https://github.com/experientiallabs/experiential/commit/c795b8e6032490d2aab36c2196294d53860fe89a) | SilenNaihin |
| 2026-12-18 | [Lead Claude Code auto-mode safeguards requests with Anthropic-direct …](https://github.com/experientiallabs/experiential/commit/5b23b4bbbb99f0ee2c315f2ffdba656ba5238e4c) | SilenNaihin |
| 2026-12-18 | [Gemini Helium accepts minimal through xhigh reasoning efforts, defaul…](https://github.com/experientiallabs/experiential/commit/82e44eae836439ac0f96274e7ea7075e03296ea8) | SilenNaihin |

[See all commits ↗](https://github.com/experientiallabs/experiential/commits)

## ⬇️ Get it

```bash
git clone https://github.com/experientiallabs/experiential.git
```
