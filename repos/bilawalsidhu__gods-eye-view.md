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
| ⭐ **Stars** | 68.0k |
| 🍴 **Forks** | 13.5k |
| 🐞 **Open issues + PRs** | [456](https://github.com/bilawalsidhu/gods-eye-view/issues) |
| 💻 **Languages** | JavaScript 95% · Vue 2% · CSS 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `3d-globe` `cesium` `flight-tracking` `geospatial` `geospatial-intelligence` `gis` `osint` `photogrammetry` `satellite-tracking` `spatial-intelligence` `webgl` `worldview` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-06-22 |
| 📦 **Latest release** | [v0.4.0](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.4.0) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 304.4 MB |
| 🌐 **Website** | https://godseyeview.ai/ |

## 📦 Recent releases

### [v0.4.0](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.4.0) — v0.4.0 — Ask the Globe, Ride a Satellite, Tell a Story
<sub>2026-12-04 · today</sub>

> v0.4.0 puts one field in charge of the globe, rides along with satellites and space stations, and tells stories on the live map. Type a place, a layer, a coordinate or a whole plan into the Omnibar; open any item into a single Context card; ride a satellite through its sensor, a ship from its bridge or the ISS from the Cupola; watch 121 new 3D models come in at true size with their rotors, gear and solar arrays moving; and play GEV Stories on the live globe. A world clock and timeline, ten new languages, the Data Library, and new News, Rail, Wildlife, Shipwrecks and worldwide Air Quality layers come with it.
> **The Omnibar**
> <img width="1600" alt="omnibar" src="https://github.com/user-attachments/assets/9310b5a8-7850-4ea0-95da-fe5a29da0731" />
> One field at the bottom of the screen for everything: places, coordinates, things on the map, layers, commands and questions. Type "go to Dubai and show flights and ships" and it lays out the plan (fly there, turn on Live Flights and Live Vessels) with **Do all** or each step on its own.
> - **Guided walks.** Ask the way you would ask a person ("how do I measure a distance", "how do I change the map style") and the Omnibar walks you through the real controls, one highlighted step at a time.
> - **Places as they are written.** Suggestions while you type, a strip of nearby places and landmarks, the place you found outlined by its real boundary ("Kathmandu" draws the metropolitan city, not the district of the same name), and the last 20 places you went to.
> …

### [v0.3.0](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.3.0) — v0.3.0 — Street Level, On Your Phone, in Your Language
<sub>2026-10-28 · 1mo ago</sub>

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
| 2026-12-04 | [docs(changelog): an icon's look compared once, and quickly (#2145)](https://github.com/bilawalsidhu/gods-eye-view/commit/888b448b1c8e2e604b5a4bfc67b46c619689a7f2) | samehkhamis |
| 2026-12-04 | [perf(icons): a row's look checked unchanged is not compared again when written; vessel and flight lo…](https://github.com/bilawalsidhu/gods-eye-view/commit/6fc345c863c26b9d1f8ca5b97f36de26a6db0dc8) | samehkhamis |
| 2026-12-04 | [chore(release): prepare v0.4.0](https://github.com/bilawalsidhu/gods-eye-view/commit/1bfcd6603025ec744aefcaa75e7ef824ea7f084d) | samehkhamis |
| 2026-12-04 | [docs(changelog): seeking writes only where icons are and how they move (#2142)](https://github.com/bilawalsidhu/gods-eye-view/commit/874886dd89694325a250e34ddf18bf9a83760539) | samehkhamis |
| 2026-12-04 | [fix(icons): a refused batch loses only what was refused; typed-array looks by value](https://github.com/bilawalsidhu/gods-eye-view/commit/baf74f125c30f913def00d9f29cd33c1906b1db2) | samehkhamis |
| 2026-12-04 | [fix(icons): check offsetScalesByDistance with the look; a batch removes in order](https://github.com/bilawalsidhu/gods-eye-view/commit/2a5cf2821a5a8eb622daada2c430888112e3eb72) | samehkhamis |
| 2026-12-04 | [perf(icons): a seek rewrites only where each icon is and how it moves](https://github.com/bilawalsidhu/gods-eye-view/commit/e911b10617430167a4c81def4c86f114c75e97fc) | samehkhamis |
| 2026-12-04 | [docs(changelog): vessels ask about the pointer once (#2141)](https://github.com/bilawalsidhu/gods-eye-view/commit/fd919385d7d45696eeab98002e80c5dedafa8228) | samehkhamis |
| 2026-12-04 | [perf(vessels): ask the page about its pointer once, not once per vessel](https://github.com/bilawalsidhu/gods-eye-view/commit/5e44170968b0a3246292d9fde496ad7063db0116) | samehkhamis |
| 2026-12-04 | [Merge pull request #2122 from bilawalsidhu/perf/focus-pass-nearby](https://github.com/bilawalsidhu/gods-eye-view/commit/57c8b244a7b979131a5679b6216f11e670a34f23) | samehkhamis |

[See all commits ↗](https://github.com/bilawalsidhu/gods-eye-view/commits)

## 👥 Top contributors

[samehkhamis](https://github.com/samehkhamis) (3217) · [gekh](https://github.com/gekh) (1057) · [asturksever](https://github.com/asturksever) (633) · [manjunath22466](https://github.com/manjunath22466) (251) · [ZloyS](https://github.com/ZloyS) (166)

## ⬇️ Get it

```bash
git clone https://github.com/bilawalsidhu/gods-eye-view.git
```
