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
| ⭐ **Stars** | 4.4k |
| 🍴 **Forks** | 460 |
| 🐞 **Open issues + PRs** | [43](https://github.com/cosmicstack-labs/mercury-agent/issues) |
| 💻 **Languages** | TypeScript 69% · Kotlin 10% · Swift 10% · Rust 4% · MDX 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `ai-assistant` `llm` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-04-20 |
| 📦 **Latest release** | [v1.5.8](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.8) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 112.8 MB |
| 🌐 **Website** | https://mercuryagent.sh/ |

## 📦 Recent releases

### [v1.5.8](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.8) — Mercury v1.5.8
<sub>2026-12-30 · today</sub>

> **☿ Mercury Agent v1.5.8**
> Run one task headless for scripts and benchmarks, use agents hosted on Mercury Cloud, open Mercury in a browser, and connect Mercury Desktop with a pairing code.
> **Headless runs**
> - **`mercury run "<task>"`** runs one task with the full agent and exits: answer on stdout, `--json` for scripts, exit codes for CI. `--permissions allow-all` (the default), `auto` or `ask-me`, for that run only. Reading your keys file and the hidden-instruction guard are still refused when nobody can answer.
> - **`MAX_OUTPUT_TOKENS` and `CONTEXT_WINDOW`** for every provider, and **`MERCURY_NO_UPDATE_CHECK=1`**. See [Headless runs and benchmarks](https://mercuryagent.sh/docs/reference/headless-run).
> **Mercury Cloud**
> …

### [v1.5.7](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.7) — Mercury v1.5.7
<sub>2026-12-24 · 6d ago</sub>

> **☿ Mercury Agent v1.5.7**
> Undo any task in one step, Auto mode that stops interrupting, memory that recalls by meaning, and Windows that works like macOS.
> **Before you update: no more passwords**
> - **Mercury has no password any more.** Connect phones and Mercury Desktop on another computer with a QR code (`/server pair`, or "Pair a phone" in Desktop's Settings) or a device token (`/server token <name>`). Open the dashboard on this computer with `mercury web`.
> - **Older phone and Desktop builds that only sign in with a password can't connect** until they're updated or given a device token. Browser sessions keep working until they expire (7 days).
> **Undo**
> …

### [captcha-v0.1.0](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/captcha-v0.1.0) — CAPTCHA Solver 0.1.0
<sub>2026-11-22 · 1mo ago</sub>

> New plugin. Install with `/plugins install captcha`, or **Plugins → CAPTCHA Solver → Install** in Mercury Desktop. Needs Mercury 1.5.5 or newer.
> - **Cheapest first.** Your own vision models read simple image CAPTCHAs for free; two must agree before an answer is used.
> - **A solving service with your key** handles reCAPTCHA v2/v3 (Enterprise too), Cloudflare Turnstile, GeeTest and FunCaptcha: 2Captcha by default, or CapSolver, Anti-Captcha or CapMonster. Solved tokens come with a script that puts them into the page. A daily limit caps paid solves.
> - **You, as the last resort.** If nothing else can, the CAPTCHA goes to your chats, Mercury Desktop and your phones, and the plugin waits for your answer (up to 4 minutes).
> - Also `captcha__detect` (finds CAPTCHAs on a page) and `captcha__balance`.

### [v1.5.5](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.5) — Mercury v1.5.5
<sub>2026-11-22 · 1mo ago</sub>

> **☿ Mercury Agent v1.5.5**
> Devices sign in with a device token, Mercury asks you for what only you can do, and bots use fewer tokens.
> **Devices sign in with a device token**
> - **Password sign-in from other devices is now off by default.** To connect a phone, Mercury Desktop or a browser on another computer, make a token on the computer Mercury runs on: `/server token <name>` (or `mercury devices add <name>`), and paste it in. Devices already signed in keep working. Turn password sign-in back on with `/server password on`.
> - **`/server` is easier:** add allowed addresses by typing them, copying a token closes the token screen, and in Mercury Desktop `/server` opens its own Remote access window.
> **Mercury asks you for what only you can do**
> …

### [v1.5.4](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.4) — Mercury v1.5.4
<sub>2026-11-17 · 1mo ago</sub>

> **☿ Mercury Agent v1.5.4**
> Set up voice from your phone, and fewer approval prompts.
> **Voice from any device**
> - **Set voice keys from your phone**, with or without Optimus: OpenAI, Gemini, ElevenLabs, Deepgram and more. Mercury checks each key before saving it. A key is never shown back to a device, only its last four characters.
> - **One place for keys.** A key saved from the phone, Mercury Desktop or Optimus is the same key everywhere.
> **Fewer prompts**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [feat(run): --trajectory writes the run as an ATIF trajectory (#412)](https://github.com/cosmicstack-labs/mercury-agent/commit/44a16a897abc5eb90cccad86d61710779e9d5593) | hotheadhacker |
| 2026-12-30 | [release: v1.5.8 on mercuryagent.sh (downloads, updates, docs)](https://github.com/cosmicstack-labs/mercury-agent/commit/200be8ebb4d58ed58b3b410f6cb4d54d258a2ec3) | mercuryagent |
| 2026-12-30 | [Mercury 1.5.8: headless runs for scripts and benchmarks, hosted agent…](https://github.com/cosmicstack-labs/mercury-agent/commit/d39f9ea0d720ebebe505216fb4a9bb421933b782) | hotheadhacker |
| 2026-12-30 | [fix(deps): security updates for bundled packages (hono, undici, ws, a…](https://github.com/cosmicstack-labs/mercury-agent/commit/937eb0b71b68ddc700857fe1497d0887a107b26b) | hotheadhacker |
| 2026-12-30 | [Merge pull request #408 from cosmicstack-labs/feat/cloud-merge](https://github.com/cosmicstack-labs/mercury-agent/commit/5eee09074123da5defa91dbf24348a415911d1e0) | hotheadhacker |
| 2026-12-30 | [fix(desktop): connect with a pairing code or a device token (#407)](https://github.com/cosmicstack-labs/mercury-agent/commit/96e0ffff52780b6c1a5548d36385f3ed2e6a5801) | hotheadhacker |
| 2026-12-30 | [Merge main (mercury run, bots API checks) into feat/cloud-merge](https://github.com/cosmicstack-labs/mercury-agent/commit/1a180d0ab9ba1f221c926e3791077a2b9ad23323) | hotheadhacker |
| 2026-12-30 | [mercury run: one task headless, for scripts and benchmarks (ADR-056) …](https://github.com/cosmicstack-labs/mercury-agent/commit/c98185bb1cf2f3f06219e2c17035c7e36ea772de) | hotheadhacker |
| 2026-12-30 | [MA-77: remove any from the bots web API and check request bodies (#399)](https://github.com/cosmicstack-labs/mercury-agent/commit/01985fb784c181b0b472aa27f7da35138b736b08) | asyfdzakycosmic |
| 2026-12-30 | [chore(lint): drop an unused import; the Cloud pairing wizard's three …](https://github.com/cosmicstack-labs/mercury-agent/commit/d997e7094217435f619d22e665784c40b4aff148) | hotheadhacker |

[See all commits ↗](https://github.com/cosmicstack-labs/mercury-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cosmicstack-labs/mercury-agent.git
```
