# charmbracelet/crush

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/charmbracelet/crush)

> Glamourous agentic coding for all 💘

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Terminal coding agent for any LLM — swap models mid-session, LSP + MCP |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 29.9k |
| 🍴 **Forks** | 2.5k |
| 🐞 **Open issues + PRs** | [557](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v1.2.1](https://github.com/charmbracelet/crush/releases/tag/v1.2.1) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 54.0 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2027-01-01 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v1.2.1](https://github.com/charmbracelet/crush/releases/tag/v1.2.1)
<sub>2026-12-24 · 7d ago</sub>

> **Holiday Bonus**
> Right after the last release, @cdancy piped up [and said](https://github.com/charmbracelet/crush/pull/4670) the world needs his Cyberpunk theme for Christmas. So, here it is.
> It's a pretty sweet theme. If Cyberpunk doesn't say "holidays" we don't know what does.
> Cheers!
> Charm 🎁
> P.S. We also released a _ton_ of other great things today, like a smaller system prompt and ACP support. See [the v1.2.0 release notes](https://github.com/charmbracelet/crush/releases/tag/v1.2.0).
> …

### [v1.2.0](https://github.com/charmbracelet/crush/releases/tag/v1.2.0)
<sub>2026-12-24 · 8d ago</sub>

> **Speed, much smaller system prompt, and ACP!**
> So much good stuff in this one. Crush now works right inside editors like Zed and JetBrains IDEs. It also sends about half as many tokens before you've typed a word, uses less memory, and comes with a very large pile of fixes. Onward!
> **Crush × ACP**
> <p><img width="600" alt="image" src="https://github.com/user-attachments/assets/71a9d73c-9ed9-44c7-985e-14a1b9b8b875" /></p>
> Crush now supports the [Agent Client Protocol](https://agentclientprotocol.com) (ACP), so editors that also support it can use Crush as their agent. Each thread is a regular Crush session, with the same tools, permissions and history you have in the terminal.
> In Zed, add this to your `settings.json`:
> …

### [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0)
<sub>2026-12-17 · 14d ago</sub>

> **Secret redaction, images, and more**
> This release redacts secrets from the model model, adds image support in chat, and adds a cute little attachment viewer for text and image. Let's go!
> **Actual images in chat**
> <p><img width="800" alt="image" src="https://github.com/user-attachments/assets/87bea223-b430-4b33-8fd2-5557a32ca3f7" /></p>
> When the agent views an image with the `view` tool, you now see it right in the chat, instead of taking the model's word for what was in it. Terminals without graphics support get a colored half-block rendering. Don't want it?
> ```bash
> …

### [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)
<sub>2026-12-10 · 21d ago</sub>

> [Crush](https://github.com/charmbracelet/crush), is terminal-based coding agent that works with pretty much any model. It's a small, statically-linked binary, with first class support for macOS, Linux, Windows, FreeBSD, OpenBSD, and more. In runs in a TUI by default but is very powerful headless.
> For more on Crush see, the [README](https://github.com/charmbracelet/crush), or read on for the v1.0.0 release notes.
> <img width="600" alt="header" src="https://github.com/user-attachments/assets/d423ba4c-22ab-4278-b77e-f4334f52e528" />
> **It’s v1 time**
> Crush is now v1.0.0! While this is somewhat of a symbolic release, we still worked really hard on making this happen!
> **But actually,** you made this happen, with your love, support, acute critique, and contributions across not only Crush, but the entire Charm ecosystem, which Crush is built on. Thank you for everything, and let’s keep moving!
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [test(ui): stop recovering from nil pointers in fake workspaces (#5008)](https://github.com/charmbracelet/crush/commit/7a9360a1fa2f97482c221c8bc194081b91b9d29d) | taciturnaxolotl |
| 2027-01-01 | [test(acp): wait for the call before its command ends (#5010)](https://github.com/charmbracelet/crush/commit/73118b14e787f3badf43bbbf9270bda3977d604c) | taciturnaxolotl |
| 2027-01-01 | [docs(config): explain backslashes in crush.json values (#5007)](https://github.com/charmbracelet/crush/commit/0ae262a0f35f7876d3c2c10043d3e820b41f87d5) | taciturnaxolotl |
| 2027-01-01 | [fix(config): re-resolve custom provider API key templates on 401 (#4875)](https://github.com/charmbracelet/crush/commit/2e9d6ead3eb166c084b343d324c79acfe443f084) | skatkov |
| 2027-01-01 | [fix(agent): fire Interrupt hook on shutdown when a run is still busy …](https://github.com/charmbracelet/crush/commit/57ba676e9729924d4ee2000787512c6f93632abb) | DesolateYH |
| 2027-01-01 | [fix(agent): bill subagent cost lost when Crush is killed mid-run (#4981)](https://github.com/charmbracelet/crush/commit/186f373d579b9cf5154b5f704f9ffa02be3ec983) | four1er |
| 2027-01-01 | [fix(edit): keep nested indentation in new_string on whitespace-normal…](https://github.com/charmbracelet/crush/commit/c5f61829c6a8342a27e95bb95962fb8448482def) | ducnt3 |
| 2027-01-01 | [feat(ui): allow new sessions while the agent is busy (#3783)](https://github.com/charmbracelet/crush/commit/54f02d0f591a81dd56cf059a2da1a830ba158460) | Cubixmeister |
| 2027-01-01 | [fix(agent): replace images in compaction for text-only models (#5004)](https://github.com/charmbracelet/crush/commit/34b45382a7134e271699262a91cd6c055ff11c23) | taciturnaxolotl |
| 2027-01-01 | [fix(agent): avoid sending empty tool results (#4783)](https://github.com/charmbracelet/crush/commit/d28dda77c5b6a46b82f995ac73eff0f5d645ce79) | four1er |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
