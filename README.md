<div align="center">

<h1>RECORD WALL</h1>
<p><strong>Interactive Living-Room Smart-Home Vinyl Wall · 44 Spines · Live Web Audio Turntable</strong></p>

<p>
  <a href="https://github.com/AHMEDALIGHORI"><img src="https://img.shields.io/badge/Follow-@AHMEDALIGHORI-17181c?style=for-the-badge&logo=github&logoColor=white" alt="Follow @AHMEDALIGHORI" /></a>
  <img src="https://img.shields.io/badge/Zero_Dependencies-HTML%20%2F%20CSS%20%2F%20JS-2c8c84?style=for-the-badge" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/Audio-Web_Audio_API-c5141d?style=for-the-badge" alt="Web Audio API" />
  <img src="https://img.shields.io/badge/License-MIT-f2d312?style=for-the-badge&logoColor=17181c" alt="MIT License" />
</p>

<br />

<img src="assets/record-wall-showcase.gif" alt="Record Wall — Interactive Living-Room Vinyl Wall Showcase" width="100%" />

<p><em>A single-file minimalist living-room wall interface where 44 vinyl record spines sit flush on a real white ledge, sleeves unfold straight off the shelf with a spinning grooved disc and pivoting tonearm, and every pressing plays live via a procedural Web Audio synthesizer — while the wall stays crisp white.</em></p>

</div>

---

## Highlights & Motion Architecture

- **Photolocked `1600 × 893` Cover Canvas** — Every wall widget, album cover, and leaning spine stays anchored to the living-room photography across desktop and mobile viewports (`scale = max(vw/1600, vh/893)`).
- **44 Interleaved Vinyl Spines** — 12 illustrated hero LPs spaced seamlessly through 32 plain archive pressings (`12 + 8×3 + 4×2 = 44`), each with deterministic height (`101–111 px`), micro-lean (`±0.85°`), luminance-matched cream/ink typography, hover lift (`-12 px`) with dark tooltip, and raised pulled state (`-34 px`).
- **Pull-Out Unfolding Sleeve Animation** — Clicking any spine or focused wall cover launches a 3-keyframe Web Animations API unfold straight from that spine's coordinates, slides a grooved black LP `128 px` right, swings the ink tonearm onto the groove (`-8° → +27°`), and spins the record (`33.3 RPM` or `45 RPM`).
- **Procedural Geometric SVG Archive Sleeves** — All 32 plain catalog pressings generate unique SVG covers across five graphic motifs (concentric rings, diagonal hatches, horizon sun, dot grid, equalizer bars).
- **Built-In Web Audio Hi-Fi Synthesizer** — Zero external MP3s: generates real-time warm triangle pad harmonies, seeded 6-note arpeggios per record, and adjustable vinyl crackle with live **Master Volume**, **Crackle**, **Warmth (low-pass cutoff)**, and **33.3 / 45 RPM** controls.
- **Full Storefront Experience** — Frosted glass drawers for the **44-LP Catalog** (live search + filter pills), **Side A / B Tracklist & Liner Notes**, **Persistent Crate** (`localStorage`, free mailer shipping bar at `€90`, promo codes `VINYL10` / `HIFI15`, demo dispatch slip `#RW-XXXX`), and **Michael's Collector Profile & Pressing Alerts**.

---

## Featured 12 Illustrated Albums

| # | Album | Artist | Year | Grade | Price | Lead Track | Spine |
|---:|---|---|---:|:---:|---:|---|:---:|
| 01 | **Cautionary Bloom** | Odessa Vale | 2017 | `VG+` | €30 | Moth Season | `#f2d312` |
| 02 | **Salt Arcade** | The Paper Moths | 2011 | `NM` | €26 | Low Tide Hymn | `#d8ccb0` |
| 03 | **Mesa Hours** | Lumen Kato | 2019 | `NM` | €28 | Dry Lightning | `#2c8c84` |
| 04 | **Slow Orbit** | Wren Halloway | 2021 | `M` | €34 | Apogee | `#e7c2c3` |
| 05 | **Third Summer** | Kid Meridian | 2016 | `VG+` | €24 | Blue Jacket | `#ee4f4d` |
| 06 | **Profile in Grey** | Imani Rhodes | 2014 | `NM` | €32 | Upturned | `#18181a` |
| 07 | **Kaleido** | Sable Arcade | 2009 | `VG` | €19 | Diamond Eyes | `#d65f2a` |
| 08 | **Night Swim** | Nova Tern | 2022 | `M` | €36 | Portal | `#222a6c` |
| 09 | **Soft Machines** | Halcyon Dept | 2018 | `NM` | €27 | Bloomfilter | `#d61f5b` |
| 10 | **Field Recordings** | Marlo Finch | 2013 | `VG+` | €22 | Bare Tree | `#b6995c` |
| 11 | **Red Room** | Ottoline | 2020 | `NM` | €29 | Eyes Closed | `#c5141d` |
| 12 | **Static Bloom** | Glass Canyon | 2015 | `VG+` | €25 | Carrier Wave | `#0d0d0f` |

---

## Controls & Shortcuts

| Action | Control |
|---|---|
| Browse featured cover row | Drag left/right, scroll wheel, click side cover |
| Pull record from wall or ledge | Click focused cover, click any of the 44 spines, or press **Shelf** |
| Play / pause turntable | Click the **Play / Pause** button or the exposed vinyl disc |
| Open Hi-Fi Room Audio Mixer | Click the **`18°C · Little bit cloudy`** weather control |
| Open Catalog / Crate / Alerts | Click **`Catalog`**, **`Crate`**, or the **Bell** icon |
| Return record to shelf | Click **`Wall`** toggle or the unfolded sleeve |

---

## Quick Start

No build step or package manager required. Serve locally with any static HTTP server:

```bash
git clone https://github.com/AHMEDALIGHORI/record-wall.git
cd record-wall
python -m http.server 8800
```

Then open **`http://localhost:8800/`** in your browser.

---

## Tech Stack

- **Layout & Motion:** Vanilla HTML5, CSS3, Web Animations API (`element.animate`)
- **Typography:** `Manrope` (UI & titles) · `JetBrains Mono` (labels & catalog metadata)
- **Audio:** Native **Web Audio API** (no external audio files)
- **State:** `localStorage` persistence for the vinyl crate (`rw_crate_v1`)
- **Accessibility:** Keyboard-focusable spines, ARIA labels, `prefers-reduced-motion` support

---

## License

Released under the [MIT License](LICENSE) © 2026 [Ahmed Ali Ghori](https://github.com/AHMEDALIGHORI).
