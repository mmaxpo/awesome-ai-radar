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
| ⭐ **Stars** | 27.3k |
| 🍴 **Forks** | 422 |
| 🐞 **Open issues + PRs** | [259](https://github.com/experientiallabs/experiential/issues) |
| 💻 **Languages** | Python 72% · Rust 16% · TypeScript 12% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2026-06-24 |
| 📦 **Latest release** | [exp-code-desktop-v0.2.1](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.2.1) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 142.9 MB |
| 🌐 **Website** | https://experientiallabs.ai |

## 📦 Recent releases

### [sdk-0.8.0rc1](https://github.com/experientiallabs/experiential/releases/tag/sdk-0.8.0rc1) — Experiential 0.8.0rc1 _(pre-release)_
<sub>2026-12-23 · 8d ago</sub>

> **Experiential 0.8.0rc1** is a release candidate for [#1638](https://github.com/experientiallabs/experiential/pull/1638). It packages commit `6730832007` with only the project and lockfile version changed.
> This breaking release focuses on serving, capture, trace preparation, environment builds and evaluation. It removes the legacy optimization workflow. Check the [release scope](https://github.com/experientiallabs/experiential/blob/sdk-0.8.0rc1/docs/release-scope.md) before upgrading. The native gateway requirement remains `exp-gateway-native==0.3.226`.
> To try it in an isolated Python environment, download the wheel and `SHA256SUMS` below, then run
> ```sh
> shasum -a 256 -c SHA256SUMS
> python -m pip install ./experiential-0.8.0rc1-py3-none-any.whl
> …

### [exp-code-desktop-v0.2.1](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.2.1) — Exp Desktop 0.2.1
<sub>2026-12-21 · 11d ago</sub>

> Exp Desktop 0.2.1
> **What's new**
> - **Exp Desktop on macOS.** The app is now Exp Desktop.app, so the menu bar and Dock read Exp Desktop. It installs beside the earlier exp-code app instead of replacing it; conversations, settings and sign-in carry over, and the app says once that the old one can be deleted.
> - **Steering.** A message sent while a turn is finishing is queued to start after it instead of being lost, and a queued message sent into a turn that ends first starts once. **Retry** runs the failed turn again with the messages you sent into it.
> - **Privacy.** A credential the model streams across two updates is still removed from the run's log.
> - **Connectors.** Testing a connector no longer undoes a sign-in a chat just refreshed. **Reconnect** signs in the account you chose, and signing one account out leaves the others connected. A server that takes a tenant or routing header can still use its own browser sign-in. Connector facts are no longer lost when several are saved at once.
> …

### [exp-code-desktop-v0.2.0](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.2.0) — Exp Desktop 0.2.0
<sub>2026-12-20 · 11d ago</sub>

> Exp Desktop 0.2.0
> Choose an installer for your computer. Exp Desktop includes the exp-code agent and its runtime.
> | Platform | Download |
> | --- | --- |
> | macOS, Apple Silicon | [DMG](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.dmg) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.dmg.sha256)) or [ZIP](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.zip) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.zip.sha256)) |
> | Linux, Debian/Ubuntu x64 | [Debian package](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-linux-x64.deb) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-linux-x64.deb.sha256)) |
> …

### [exp-code-v0.1.17](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.17) — exp-code 0.1.17
<sub>2026-12-16 · 15d ago</sub>

> exp-code 0.1.17: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [exp-code-v0.1.16](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.16) — exp-code 0.1.16
<sub>2026-12-12 · 19d ago</sub>

> exp-code 0.1.16: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [release: 0.8.6 (+ fix a test key expiry that went stale at 2027-01-01…](https://github.com/experientiallabs/experiential/commit/5f67689d4e4e6e7ddceb8641daf94b15e5f84bce) | SilenNaihin |
| 2026-12-31 | [Translate Codex native history once per admission (#1715)](https://github.com/experientiallabs/experiential/commit/a399d40f6ec0943696cc2797ed1c510fe6d3d7ff) | SilenNaihin |
| 2026-12-31 | [release: 0.8.5 (#1713)](https://github.com/experientiallabs/experiential/commit/8fadae26018901d6fb08894495dfc3fdbd7bbfd5) | CameronTaylorFL |
| 2026-12-31 | [release: 0.8.5rc1 (#1712)](https://github.com/experientiallabs/experiential/commit/ebfa419266c033cc36d6c91eff030e4ea37490a4) | CameronTaylorFL |
| 2026-12-31 | [Build and evaluate Harbor tasks from recorded tool use (#1694)](https://github.com/experientiallabs/experiential/commit/834066a32459df69bae5ed05c8b56a59c1d2e29e) | CameronTaylorFL |
| 2026-12-31 | [release: 0.8.4 (#1711)](https://github.com/experientiallabs/experiential/commit/5c3400154f920d5ce308c70c67f6a9a7c2fa353c) | SilenNaihin |
| 2026-12-31 | [gateway: a stop that reports zero tokens and delivered nothing is an …](https://github.com/experientiallabs/experiential/commit/129985302a2c7faa364b60f747466e3da04423f3) | SilenNaihin |
| 2026-12-31 | [release: 0.8.3 (#1707)](https://github.com/experientiallabs/experiential/commit/7dd2c9ce406739f54ab42e96df0e6d500d4e4439) | SilenNaihin |
| 2026-12-31 | [Gateway: carry json_object as a permissive json_schema on lanes that …](https://github.com/experientiallabs/experiential/commit/4be8635e7443701f792784326a6cebfec7b47f00) | SilenNaihin |
| 2026-12-29 | [release: 0.8.2 (#1700)](https://github.com/experientiallabs/experiential/commit/dccd8caa641b2895cf07761c4cba275e799fe8f7) | SilenNaihin |

[See all commits ↗](https://github.com/experientiallabs/experiential/commits)

## ⬇️ Get it

```bash
git clone https://github.com/experientiallabs/experiential.git
```
