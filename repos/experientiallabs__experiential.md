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
| ⭐ **Stars** | 27.5k |
| 🍴 **Forks** | 425 |
| 🐞 **Open issues + PRs** | [258](https://github.com/experientiallabs/experiential/issues) |
| 💻 **Languages** | Python 72% · Rust 16% · TypeScript 12% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-06-24 |
| 📦 **Latest release** | [exp-code-desktop-v0.2.1](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.2.1) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 143.2 MB |
| 🌐 **Website** | https://experientiallabs.ai |

## 📦 Recent releases

### [sdk-0.8.0rc1](https://github.com/experientiallabs/experiential/releases/tag/sdk-0.8.0rc1) — Experiential 0.8.0rc1 _(pre-release)_
<sub>2026-12-23 · 9d ago</sub>

> **Experiential 0.8.0rc1** is a release candidate for [#1638](https://github.com/experientiallabs/experiential/pull/1638). It packages commit `6730832007` with only the project and lockfile version changed.
> This breaking release focuses on serving, capture, trace preparation, environment builds and evaluation. It removes the legacy optimization workflow. Check the [release scope](https://github.com/experientiallabs/experiential/blob/sdk-0.8.0rc1/docs/release-scope.md) before upgrading. The native gateway requirement remains `exp-gateway-native==0.3.226`.
> To try it in an isolated Python environment, download the wheel and `SHA256SUMS` below, then run
> ```sh
> shasum -a 256 -c SHA256SUMS
> python -m pip install ./experiential-0.8.0rc1-py3-none-any.whl
> …

### [exp-code-desktop-v0.2.1](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.2.1) — Exp Desktop 0.2.1
<sub>2026-12-21 · 12d ago</sub>

> Exp Desktop 0.2.1
> **What's new**
> - **Exp Desktop on macOS.** The app is now Exp Desktop.app, so the menu bar and Dock read Exp Desktop. It installs beside the earlier exp-code app instead of replacing it; conversations, settings and sign-in carry over, and the app says once that the old one can be deleted.
> - **Steering.** A message sent while a turn is finishing is queued to start after it instead of being lost, and a queued message sent into a turn that ends first starts once. **Retry** runs the failed turn again with the messages you sent into it.
> - **Privacy.** A credential the model streams across two updates is still removed from the run's log.
> - **Connectors.** Testing a connector no longer undoes a sign-in a chat just refreshed. **Reconnect** signs in the account you chose, and signing one account out leaves the others connected. A server that takes a tenant or routing header can still use its own browser sign-in. Connector facts are no longer lost when several are saved at once.
> …

### [exp-code-desktop-v0.2.0](https://github.com/experientiallabs/experiential/releases/tag/exp-code-desktop-v0.2.0) — Exp Desktop 0.2.0
<sub>2026-12-20 · 12d ago</sub>

> Exp Desktop 0.2.0
> Choose an installer for your computer. Exp Desktop includes the exp-code agent and its runtime.
> | Platform | Download |
> | --- | --- |
> | macOS, Apple Silicon | [DMG](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.dmg) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.dmg.sha256)) or [ZIP](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.zip) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-macos-arm64.zip.sha256)) |
> | Linux, Debian/Ubuntu x64 | [Debian package](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-linux-x64.deb) ([SHA-256](https://github.com/experientiallabs/experiential/releases/download/exp-code-desktop-v0.2.0/exp-code-0.2.0-linux-x64.deb.sha256)) |
> …

### [exp-code-v0.1.17](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.17) — exp-code 0.1.17
<sub>2026-12-16 · 16d ago</sub>

> exp-code 0.1.17: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [exp-code-v0.1.16](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.16) — exp-code 0.1.16
<sub>2026-12-12 · 20d ago</sub>

> exp-code 0.1.16: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [Release batch holds when a job cannot be stored (#1719)](https://github.com/experientiallabs/experiential/commit/1344d7349f7a5626c30e6e985a9b44520563ccc9) | SilenNaihin |
| 2027-01-02 | [release: 0.8.7 (#1718)](https://github.com/experientiallabs/experiential/commit/db893ea1ad35c0f64ea71ac7bf78390b77e1e55b) | SilenNaihin |
| 2027-01-02 | [gateway: count provider-run OpenAI web searches per attempt and price…](https://github.com/experientiallabs/experiential/commit/d87da274d64f390eef697f36b08df1a1d0142129) | SilenNaihin |
| 2027-01-01 | [Gateway: repair a crossed Gemini conversation identically on every wo…](https://github.com/experientiallabs/experiential/commit/e28c3e57318f945fa629e03c9b3d6b59ed20c1a2) | SilenNaihin |
| 2027-01-01 | [release: 0.8.6 (+ fix a test key expiry that went stale at 2027-01-01…](https://github.com/experientiallabs/experiential/commit/5f67689d4e4e6e7ddceb8641daf94b15e5f84bce) | SilenNaihin |
| 2026-12-31 | [Translate Codex native history once per admission (#1715)](https://github.com/experientiallabs/experiential/commit/a399d40f6ec0943696cc2797ed1c510fe6d3d7ff) | SilenNaihin |
| 2026-12-31 | [release: 0.8.5 (#1713)](https://github.com/experientiallabs/experiential/commit/8fadae26018901d6fb08894495dfc3fdbd7bbfd5) | CameronTaylorFL |
| 2026-12-31 | [release: 0.8.5rc1 (#1712)](https://github.com/experientiallabs/experiential/commit/ebfa419266c033cc36d6c91eff030e4ea37490a4) | CameronTaylorFL |
| 2026-12-31 | [Build and evaluate Harbor tasks from recorded tool use (#1694)](https://github.com/experientiallabs/experiential/commit/834066a32459df69bae5ed05c8b56a59c1d2e29e) | CameronTaylorFL |
| 2026-12-31 | [release: 0.8.4 (#1711)](https://github.com/experientiallabs/experiential/commit/5c3400154f920d5ce308c70c67f6a9a7c2fa353c) | SilenNaihin |

[See all commits ↗](https://github.com/experientiallabs/experiential/commits)

## ⬇️ Get it

```bash
git clone https://github.com/experientiallabs/experiential.git
```
