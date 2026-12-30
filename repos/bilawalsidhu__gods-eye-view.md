# bilawalsidhu/gods-eye-view

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/bilawalsidhu/gods-eye-view)

> God's Eye View: a spy satellite simulator in your browser, except the data is real. Live open source spatial intelligence on a photorealistic 3D globe. Official site: godseyeview.ai

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Live 3D globe of public data feeds |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 70.7k |
| 🍴 **Forks** | 14.1k |
| 🐞 **Open issues + PRs** | [415](https://github.com/bilawalsidhu/gods-eye-view/issues) |
| 💻 **Languages** | JavaScript 95% · Vue 3% · CSS 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `3d-globe` `cesium` `flight-tracking` `geospatial` `geospatial-intelligence` `gis` `osint` `photogrammetry` `satellite-tracking` `spatial-intelligence` `webgl` `worldview` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-06-22 |
| 📦 **Latest release** | [v0.4.0](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.4.0) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 366.4 MB |
| 🌐 **Website** | https://godseyeview.ai/ |

## 📦 Recent releases

### [v0.4.0](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.4.0) — v0.4.0 — Ask the Globe, Ride a Satellite, Tell a Story
<sub>2026-12-04 · 26d ago</sub>

> v0.4.0 puts one field in charge of the globe, rides along with satellites and space stations, and tells stories on the live map. Type a place, a layer, a coordinate or a whole plan into the Omnibar; open any item into a single Context card; ride a satellite through its sensor, a ship from its bridge or the ISS from the Cupola; watch 121 new 3D models come in at true size with their rotors, gear and solar arrays moving; and play GEV Stories on the live globe. A world clock and timeline, ten new languages, the Data Library, and new News, Rail, Wildlife, Shipwrecks and worldwide Air Quality layers come with it.
> **The Omnibar**
> <img width="1600" alt="omnibar" src="https://github.com/user-attachments/assets/9310b5a8-7850-4ea0-95da-fe5a29da0731" />
> One field at the bottom of the screen for everything: places, coordinates, things on the map, layers, commands and questions. Type "go to Dubai and show flights and ships" and it lays out the plan (fly there, turn on Live Flights and Live Vessels) with **Do all** or each step on its own.
> - **Guided walks.** Ask the way you would ask a person ("how do I measure a distance", "how do I change the map style") and the Omnibar walks you through the real controls, one highlighted step at a time.
> - **Places as they are written.** Suggestions while you type, a strip of nearby places and landmarks, the place you found outlined by its real boundary ("Kathmandu" draws the metropolitan city, not the district of the same name), and the last 20 places you went to.
> …

### [v0.3.0](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.3.0) — v0.3.0 — Street Level, On Your Phone, in Your Language
<sub>2026-10-28 · 2mo ago</sub>

> v0.3.0 brings God's Eye View down to the street, into your pocket and into three new languages. Open street-level photos from four providers without leaving the globe, use the app on a phone with a layout built for it, and read the interface in Spanish, Russian or Simplified Chinese. Short share links, a rebuilt voice assistant, your own map files, GNSS interference and aircraft emergencies, ten new camera packs and about thirty new bikeshare systems come with it.
> **Street Level**
> <img width="1600"  alt="street-level-panoramax-photo-paris" src="https://github.com/user-attachments/assets/af9d1bc3-ecba-4493-8a09-8d8c1b83a087" />
> See the street from the globe (Cameras ▸ Street Level). Coverage lines drape on the terrain and Google 3D tiles; click a street and the nearest photo opens in the panel, flat or 360°, with view cones along its sequence and ‹ › to step through it.
> - **Four providers, one at a time**: **Panoramax** and **KartaView**, which need no key at all, **Mapillary** with a free client token, and **Google Street View** on the Google 3D map with your Google Maps key.
> - Every caption names the photo's author and licence and links to the original.
> …

### [v0.2.1](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.2.1) — v0.2.1 — God's Eye View through Your Agent (with security fixes and other featur…
<sub>2026-10-03 · 2mo ago</sub>

> v0.2.1 hardens the local server and the MCP panel, shrinks the build, and refines the Cyber HUD. It also catches up on everything new since v0.1.1 that the first v0.2.0 notes left out.
> **Security**
> - **Cross-site requests refused** for the endpoints that cost money or write logs (OpenAI realtime and HUD summary, Google Places, the voice debug log), and the dev and preview servers send one full Content-Security-Policy.
> - **Cost-bearing proxies throttled by default**: 30 requests a minute for OpenAI and 120 for Google per client, the caps Pinokio already ships. `0` opts out, and an unreadable value falls back to the default instead of unlimited.
> - **Host checks everywhere**: the Host check now runs before the app's own routes (they used to answer any Host, including DNS-rebinding names), and binding to all interfaces keeps the check, accepting IP addresses, `localhost` and the LAN names you list.
> - **The MCP server and panel**: the panel's requests need a key from its own page and refuse settings, credential and model routes in any spelling; panels share six requests in flight; `/mcp` applies the same proxy and origin checks as Provider Settings and times out request bodies; embed mode can no longer be framed unless you allow the framing page. [SECURITY.md](https://github.com/bilawalsidhu/gods-eye-view/blob/main/SECURITY.md) describes the MCP surface.
> …

### [v0.2.0](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.2.0) — v0.2.0 — God's Eye View through Your Agent
<sub>2026-10-03 · 2mo ago</sub>

> v0.2.0 brings God's Eye View to your agent: ask Claude, Codex or ChatGPT to show a place, and the live globe opens right in the conversation. It also adds Recent Imagery, drawing and directions, transit, local radio receivers, live weather, thousands more cameras and much more.
> **God's Eye View through your agent**
> - **MCP server and shared tool catalog.** About 40 tools — aircraft, ships, satellites, earthquakes, fires and fire perimeters, launches, CCTV and ALPR cameras, radio, places, routing, transit, traffic, weather, wind, cyclones, recent imagery, infrastructure, military awareness and situation briefs — defined once and used by MCP clients and by voice.
> - **The live globe in the conversation.** In Claude Desktop and the Codex and ChatGPT desktop apps, answers open as an interactive God's Eye View panel at the right place, with the right layers and style, following an aircraft or riding in its cockpit. Every answer also carries a link that opens the full app there.
> - **Works locally, with no HTTPS or tunnel.** The panel loads through the MCP server itself. Setup takes a minute: [docs/MCP_SETUP.md](https://github.com/bilawalsidhu/gods-eye-view/blob/main/docs/MCP_SETUP.md).
> - **Embed mode.** `?embed=1` shows the globe alone for pages that frame the app.
> …

### [v0.1.1](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.1.1) — v0.1.1 — Installation and live-data fixes
<sub>2026-09-01 · 3mo ago</sub>

> v0.1.1 is a reliability patch for one-click setup and live-data ingestion.
> **Fixed**
> - **Pinokio setup:** Completed clean installs now expose **Start** instead of returning to **Install**.
> - **macOS keyless launch:** `./scripts/dev-fresh.sh` no longer crashes under the stock Bash 3.2 runtime when no provider keys are exported.
> - **Active Fires:** All three VIIRS source batches are retained when global record counts exceed the JavaScript engine's argument limit.
> - **GBFS safety:** Response-size limits are now measured in bytes, including multi-byte upstream payloads.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [Merge pull request #2763 from bilawalsidhu/fix/spotlight-in-view](https://github.com/bilawalsidhu/gods-eye-view/commit/864eac7d9f312ff1d8ab5630a3ba6fcc0f94a963) | samehkhamis |
| 2026-12-30 | [docs(changelog): a highlight of what the camera shows](https://github.com/bilawalsidhu/gods-eye-view/commit/a99f429c47259330ef7849190b2b46746d52a74a) | samehkhamis |
| 2026-12-30 | [fix(spotlight): a highlight can ask for what the camera shows](https://github.com/bilawalsidhu/gods-eye-view/commit/c714a56a4b1650f98360419d5ca9d82882afcf1a) | samehkhamis |
| 2026-12-30 | [Merge pull request #2762 from bilawalsidhu/feat/theme-picker](https://github.com/bilawalsidhu/gods-eye-view/commit/818e3937521f2805cdec95896de518d58d299ae6) | samehkhamis |
| 2026-12-30 | [fix(ui): the corner pickers close cleanly and follow a theme set else…](https://github.com/bilawalsidhu/gods-eye-view/commit/65f914152147a479c250e3190045b0082ba0c8d4) | samehkhamis |
| 2026-12-30 | [docs: changelog for #2762](https://github.com/bilawalsidhu/gods-eye-view/commit/f0ea477ddfb170d4f53596126fc1192b39e3a357) | samehkhamis |
| 2026-12-30 | [feat(ui): choose the color theme on the page, beside the language](https://github.com/bilawalsidhu/gods-eye-view/commit/d33f619cc46502bab4eec7bc31f2a00b418dceba) | samehkhamis |
| 2026-12-30 | [Merge pull request #2759 from bilawalsidhu/feat/theme-switch](https://github.com/bilawalsidhu/gods-eye-view/commit/448a4015312a4b9ed8ce6c26e92a75aa4020d6eb) | samehkhamis |
| 2026-12-30 | [Merge remote-tracking branch 'origin/main' into feat/theme-switch](https://github.com/bilawalsidhu/gods-eye-view/commit/d39fc4588acb07d9620c54eb1d71f09704e9e375) | samehkhamis |
| 2026-12-30 | [Merge pull request #2761 from bilawalsidhu/perf/follow-space-station](https://github.com/bilawalsidhu/gods-eye-view/commit/babef51c65f1897865b537b64eb709b80cc22f6d) | samehkhamis |

[See all commits ↗](https://github.com/bilawalsidhu/gods-eye-view/commits)

## ⬇️ Get it

```bash
git clone https://github.com/bilawalsidhu/gods-eye-view.git
```
