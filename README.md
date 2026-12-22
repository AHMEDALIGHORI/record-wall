<div align="center">

<h1>RECORD WALL</h1>
<p><strong>Full 7-Section Architectural Vinyl Website · Living-Room Wall Hero · Live Web Audio Lab</strong></p>

<p>
  <a href="https://github.com/AHMEDALIGHORI"><img src="https://img.shields.io/badge/Follow-@AHMEDALIGHORI-17181c?style=for-the-badge&logo=github&logoColor=white" alt="Follow @AHMEDALIGHORI" /></a>
  <img src="https://img.shields.io/badge/Zero_Dependencies-HTML%20%2F%20CSS%20%2F%20JS-2c8c84?style=for-the-badge" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/Audio-Web_Audio_%2B_FFT_Analyser-c5141d?style=for-the-badge" alt="Web Audio API" />
  <img src="https://img.shields.io/badge/License-MIT-f2d312?style=for-the-badge&logoColor=17181c" alt="MIT License" />
</p>

<br />

<img src="assets/record-wall-showcase.gif" alt="Record Wall — Full 7-Section Interactive Vinyl Website Showcase" width="100%" />

<p><em>A single-file minimalist living-room vinyl storefront combining a photolocked 44-spine white wall hero with a complete 7-section animated website — complete with live FFT spectrum visualization, hover-peeking vinyl cards, curated 3-LP bundles, Goldmine grading inspector, listening-room session booking, and crate checkout.</em></p>

</div>

---

## Full 7-Section Architecture

| # | Section | Highlights |
|---:|---|---|
| **00** | **Photolocked Living-Room Hero (`#heroStage`)** | `1600×893` cover-scaled white plaster wall, 12-cover horizontal carousel, 44 leaning spines flush on the ledge, WAAPI unfolding sleeves, grooved spinning LP, pivoting tonearm, and floating scroll cue |
| **01** | **Marquee & Philosophy (`#manifesto`)** | Infinite monochrome ticker, architectural editorial intro, and scroll-triggered KPI counters (`44` Spines · `12` Illustrated · `180g` Vinyl · `33⅓` RPM) |
| **02** | **Interactive 44-LP Shop Grid (`#pressings`)** | Live search, filter pills (`ALL 44`, `ILLUSTRATED 12`, `ARCHIVE 32`, `M`, `NM`, `VG+`, `VG`, `UNDER €25`), sort dropdown, **hover-peeking grooved vinyl disc**, and `Spin ↑` / `Tracks` / `+ Crate` actions |
| **03** | **Dark Hi-Fi Acoustic Lab (`#hifi-lab`)** | Deep charcoal `#131418` studio section with 4 interactive signal-chain nodes, animated dashed SVG path, live HTML5 Canvas FFT spectrum analyser (`AnalyserNode`), synchronized Volume / Crackle / Warmth sliders, and `33⅓` / `45 RPM` switcher |
| **04** | **Curated 3-LP Crates (`#crates`)** | Three collector bundle sets (*Morning Daylight Trio*, *After-Midnight Pressings*, *Color Field & Desert*) with fanned 3-sleeve stacks that spread on hover and **`−12%` bundle savings** |
| **05** | **Craft & Goldmine Grade Inspector (`#craft`)** | 4-step pressing process timeline plus interactive `M` / `NM` / `VG+` / `VG` grading tabs with live archive counts and one-click catalog filtering |
| **06** | **Listening Rooms & Booking (`#visit`)** | Copenhagen, Tokyo, and Antwerp showroom cards plus inline booking form generating a **`#RW-VISIT-XXXX` Listening Pass** |
| **07** | **Pressing Club & Footer (`#footer`)** | Newsletter signup unlocking promo code **`HIFI15`**, 4-column navigation, live Web Audio status badge, and smooth return-to-wall button |

Plus a frosted **Sticky Top Navigation Bar** (`#siteNav`) with scroll progress bar, section anchors, **Live Mini Now-Playing pill** (Play/Pause synced across hero and lab), `Audio` drawer trigger, and persistent `Crate (N)` button (`localStorage`).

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

## Controls & Quick Start

| Action | Control |
|---|---|
| Browse featured cover row | Drag left/right, horizontal wheel / Shift+wheel, or click side cover |
| Pull & spin any LP on the wall | Click focused cover, any of 44 spines, or **`Spin ↑`** from any shop card |
| Play / pause turntable | Click **Play / Pause** on the wall, sticky nav mini-player, Acoustic Lab, or vinyl disc |
| Adjust audio & room mixer | Use the **Acoustic Lab** sliders or click **`18°C · Little bit cloudy`** |
| Promo codes (Crate checkout) | **`VINYL10`** (10% off) · **`HIFI15`** (15% off) |

```bash
git clone https://github.com/AHMEDALIGHORI/record-wall.git
cd record-wall
python -m http.server 8800
```

Open **`http://localhost:8800/`** in your browser. Zero build step, zero npm dependencies.

---

## License

Released under the [MIT License](LICENSE) © 2026 [Ahmed Ali Ghori](https://github.com/AHMEDALIGHORI).
