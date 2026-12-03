# cosmicstack-labs/mercury-agent

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/cosmicstack-labs/mercury-agent)

> Soul-driven AI agent with permission-hardened tools, token budgets, and multi-channel access. Runs 24/7 from CLI, Telegram or More.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Always-on AI agent you message via WhatsApp, Telegram or Slack |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 4.1k |
| 🍴 **Forks** | 427 |
| 🐞 **Open issues + PRs** | [27](https://github.com/cosmicstack-labs/mercury-agent/issues) |
| 💻 **Languages** | TypeScript 68% · Kotlin 11% · Swift 10% · Rust 4% · MDX 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `ai-assistant` `llm` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2026-04-20 |
| 📦 **Latest release** | [captcha-v0.1.0](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/captcha-v0.1.0) — 2026-11-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 71.1 MB |
| 🌐 **Website** | https://mercuryagent.sh/ |

## 📦 Recent releases

### [captcha-v0.1.0](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/captcha-v0.1.0) — CAPTCHA Solver 0.1.0
<sub>2026-11-22 · 10d ago</sub>

> New plugin. Install with `/plugins install captcha`, or **Plugins → CAPTCHA Solver → Install** in Mercury Desktop. Needs Mercury 1.5.5 or newer.
> - **Cheapest first.** Your own vision models read simple image CAPTCHAs for free; two must agree before an answer is used.
> - **A solving service with your key** handles reCAPTCHA v2/v3 (Enterprise too), Cloudflare Turnstile, GeeTest and FunCaptcha: 2Captcha by default, or CapSolver, Anti-Captcha or CapMonster. Solved tokens come with a script that puts them into the page. A daily limit caps paid solves.
> - **You, as the last resort.** If nothing else can, the CAPTCHA goes to your chats, Mercury Desktop and your phones, and the plugin waits for your answer (up to 4 minutes).
> - Also `captcha__detect` (finds CAPTCHAs on a page) and `captcha__balance`.

### [v1.5.5](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.5) — Mercury v1.5.5
<sub>2026-11-22 · 10d ago</sub>

> **☿ Mercury Agent v1.5.5**
> Devices sign in with a device token, Mercury asks you for what only you can do, and bots use fewer tokens.
> **Devices sign in with a device token**
> - **Password sign-in from other devices is now off by default.** To connect a phone, Mercury Desktop or a browser on another computer, make a token on the computer Mercury runs on: `/server token <name>` (or `mercury devices add <name>`), and paste it in. Devices already signed in keep working. Turn password sign-in back on with `/server password on`.
> - **`/server` is easier:** add allowed addresses by typing them, copying a token closes the token screen, and in Mercury Desktop `/server` opens its own Remote access window.
> **Mercury asks you for what only you can do**
> …

### [v1.5.4](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.4) — Mercury v1.5.4
<sub>2026-11-17 · 15d ago</sub>

> **☿ Mercury Agent v1.5.4**
> Set up voice from your phone, and fewer approval prompts.
> **Voice from any device**
> - **Set voice keys from your phone**, with or without Optimus: OpenAI, Gemini, ElevenLabs, Deepgram and more. Mercury checks each key before saving it. A key is never shown back to a device, only its last four characters.
> - **One place for keys.** A key saved from the phone, Mercury Desktop or Optimus is the same key everywhere.
> **Fewer prompts**
> …

### [v1.5.3](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.3) — Mercury v1.5.3
<sub>2026-11-17 · 15d ago</sub>

> **☿ Mercury Agent v1.5.3**
> Ready for Mercury on your phone, Google Workspace in one command, and bots that can't be steered by what they read.
> **Mercury on your phone**
> The native iPhone and Android apps connect to this release. They aren't in the app stores yet.
> - **Real-time voice calls.** The phone gets a short-lived token from your Mercury and runs Mercury's own voice engine, so a call answers in about two seconds. Your API keys never leave your computer.
> - **Calls hear you, not the room.** Background talk and noise don't count as you speaking.
> …

### [optimus-v0.5.2](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/optimus-v0.5.2) — Optimus 0.5.2
<sub>2026-11-14 · 19d ago</sub>

> Plugin-only update. Install or update with `/plugins update optimus`, or **Plugins → Optimus → Update** in Mercury Desktop. Works with Mercury 1.3.9 and newer; screenshot sizing per model needs Mercury 1.5.2.
> - **Screenshots sized for the model in use.** Optimus resizes each capture to what the model reads best: Claude and OpenAI 1024×640, Gemini 768×480, open vision models 896×560. Click coordinates stay exact.
> - **No screenshot for models that can't see images.** Optimus says which window is in front instead of sending a picture the model can't read.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [fix(doctor): judge each Node.js line against its own CVE-2026-111497 …](https://github.com/cosmicstack-labs/mercury-agent/commit/65b0d20104d4d0e225db094fd1713e5c40010434) | hotheadhacker |
| 2026-12-02 | [Merge PR #329: feat(providers): add Rapid-MLX local provider](https://github.com/cosmicstack-labs/mercury-agent/commit/042cc1bda45077c98511474194463f1a7184dcfc) | hotheadhacker |
| 2026-12-02 | [Merge PR #330: feat(doctor): warn when the runtime is missing the CVE…](https://github.com/cosmicstack-labs/mercury-agent/commit/b53f7dc103167657ee27d0ce0bcce9ebdad3a5a8) | hotheadhacker |
| 2026-12-02 | [Merge PR #326: fix(web): cap decoded response bodies and stop request…](https://github.com/cosmicstack-labs/mercury-agent/commit/e83ea51e710f7980efa92d443a1eb68eabfabb85) | hotheadhacker |
| 2026-12-02 | [Merge PR #332: ci: pin the Bun version instead of tracking latest](https://github.com/cosmicstack-labs/mercury-agent/commit/e915be9101ae0187d5d2c0571380c1f607e00f9a) | hotheadhacker |
| 2026-12-02 | [test(shell): regression tests for the normalized blocklist (#331); ch…](https://github.com/cosmicstack-labs/mercury-agent/commit/258de33cc72bef85e7c5c4afe53422a89939cf9f) | hotheadhacker |
| 2026-12-02 | [Merge PR #331 from parz1val-t: read shell commands as the shell does …](https://github.com/cosmicstack-labs/mercury-agent/commit/bc88e583119f1c0ee9a85fa14aa44742d78650c9) | hotheadhacker |
| 2026-12-02 | [Merge remote-tracking branch 'upstream/main' into feat/rapid-mlx-prov…](https://github.com/cosmicstack-labs/mercury-agent/commit/7f496f24191daa65ab212a0d3859088b881c8337) | raullenchai |
| 2026-12-02 | [Merge branch 'cosmicstack-labs:main' into fix/shell-blocklist-normalize](https://github.com/cosmicstack-labs/mercury-agent/commit/627ea837760ca2828b6132c292f5d8597baa7d42) | parz1val-t |
| 2026-12-02 | [docs(site): publish Mercury Weekly #2 and the renamed nine-agents post](https://github.com/cosmicstack-labs/mercury-agent/commit/0a767ea2eb227ea3a33aa45895432d1c0014d1d6) | hotheadhacker |

[See all commits ↗](https://github.com/cosmicstack-labs/mercury-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cosmicstack-labs/mercury-agent.git
```
