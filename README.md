<div align="center">

```
 ██████╗ ███╗   ███╗██╗    ██╗    ███╗   ███╗██╗  ██╗
 ██╔══██╗████╗ ████║██║    ██║    ████╗ ████║██║  ██║
 ██████╔╝██╔████╔██║██║ █╗ ██║    ██╔████╔██║███████║
 ██╔══██╗██║╚██╔╝██║██║███╗██║    ██║╚██╔╝██║╚════██║
 ██████╔╝██║ ╚═╝ ██║╚███╔███╔╝    ██║ ╚═╝ ██║     ██║
 ╚═════╝ ╚═╝     ╚═╝ ╚══╝╚══╝     ╚═╝     ╚═╝     ╚═╝
```

### A cinematic, scroll-driven BMW M4 website where scrolling *is* the video

![HTML5](https://img.shields.io/badge/HTML5-Single_File-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Grid_%26_Flexbox-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Canvas](https://img.shields.io/badge/Canvas-Frame_Scrubbing-c9a84c?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero-4EAA25?style=for-the-badge)
![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)

**[Overview](#-overview)** · **[Features](#-features)** · **[Architecture](#%EF%B8%8F-architecture)** · **[Quick Start](#-quick-start)** · **[Customising](#-customising)** · **[Roadmap](#%EF%B8%8F-roadmap)**

</div>

---

## 🏎️ Overview

**BMW M4** is an immersive, single-page automotive website built with nothing but HTML, CSS and vanilla JavaScript. Instead of a normal scrolling page, the car's story is told through **frame-by-frame animations that you control with your scroll wheel**.

It was built to feel like a premium product launch page, not a template:

> Scroll → the car moves. Stop scrolling → the car freezes mid-frame. Scroll back → it reverses.
> **Every animation is scrubbed by your input, smoothed with interpolation, and rendered to a canvas at screen refresh rate.**

One scroll gesture also carries you from one full-screen page to the next, so the whole site feels like a single continuous film.

<br>

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🎬 Scroll Animation
- **3 scrubbed sequences**: Hero, Engine, Interior
- 120 frames each, drawn to `<canvas>` with cover-fit scaling
- **Lerp smoothing** so playback glides, never jerks
- Reversible: scroll up to rewind
- Animation end automatically opens the next page

</td>
<td width="50%" valign="top">

### 🎨 Design & Polish
- Dark luxury palette with BMW M **blue / red** stripe accents
- Bebas Neue + Barlow typography
- Staggered text entrance on every page
- Custom **gold cursor** with trailing ring
- Film-grain overlay and animated scroll hint

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧭 Navigation
- Fixed navbar linking to every section
- Side **progress dots**, clickable
- Mouse wheel and **touch swipe** support
- Preloader with live percentage bar

</td>
<td width="50%" valign="top">

### 🚗 Interactive Gallery
- M2 / M3 / M4 / M8 lineup cards
- **"Add Your Car"** card: upload any image and it appears on the page instantly
- Hover lift, image zoom and badges
- Uploads handled client-side with `FileReader`

</td>
</tr>
</table>

### 📄 The 8 pages

| # | Page | Type | What's on it |
|---|------|------|--------------|
| 0 | **Hero** | 🎬 Scroll animation | Title, tagline, call to action |
| 1 | **Exterior** | 🖼️ Photo | Design copy and key stats (503 HP, 3.9s, 290 km/h) |
| 2 | **Engine** | 🎬 Scroll animation | S58 engine story: torque, redline, displacement |
| 3 | **Interior** | 🎬 Scroll animation | Cockpit, display, seats |
| 4 | **Specs** | 📋 Static | Full specification sheet |
| 5 | **Models** | 🚗 Gallery | M lineup and upload card |
| 6 | **Vision** | 🖼️ Photo | "Sheer Driving Pleasure" cinematic page |
| 7 | **Contact** | 📞 Static | Test-drive booking and showroom info |

<br>

## 🏗️ Architecture

Everything lives in a single self-contained HTML file. Three small systems cooperate: a **section manager**, a **scroll-to-frame engine**, and a **renderer**.

```mermaid
flowchart TB
    subgraph IN["🖱️ Input"]
        W[Mouse wheel] --> H
        T[Touch swipe] --> H
        N[Navbar / dots] --> G
    end

    H{{"Scroll handler"}}
    H -->|animated page| TG["target depth 0 → 1"]
    H -->|static page| ACC["accumulate delta"]

    subgraph ENG["⚙️ Scroll-to-frame engine"]
        TG --> LP["Lerp loop · requestAnimationFrame<br/>displayed += (target − displayed) × 0.10"]
        LP --> FI["frame index = depth × (frames − 1)"]
    end

    subgraph REN["🖥️ Renderer"]
        FI --> CV["Canvas 2D · cover-fit draw"]
    end

    ACC --> G["Section manager · go(i)"]
    LP -->|reaches 0 or 1| G
    G --> V["Show section · sync dots + nav"]
```

### The smoothing loop

```mermaid
sequenceDiagram
    actor User
    participant H as Wheel handler
    participant L as Lerp loop (rAF)
    participant C as Canvas
    User->>H: wheel delta
    H->>L: target += delta / ANIM_TOTAL
    loop every animation frame
        L->>L: displayed += (target − displayed) × 0.10
        L->>C: draw frame round(displayed × last)
    end
    Note over L: stops itself when displayed ≈ target
    alt target reaches 1
        L->>H: go to next page
    else target reaches 0
        L->>H: go to previous page
    end
```

<br>

## 🚀 Quick Start

**Requirements:** Any modern browser. No Node, no build step, no install.

```bash
git clone https://github.com/mr-imran-haq/animated-web.git
cd animated-web
```

| Platform | How to run |
|---|---|
| 🪟 / 🍎 / 🐧 Any OS | Double-click `bmw_website.html` |
| 💡 VS Code | Right-click → *Open with Live Server* |
| 🐍 Python | `python3 -m http.server 8000` → open `localhost:8000/bmw_website.html` |

The first load takes a few seconds while all frames preload behind the loading screen.

### Controls

| Action | Result |
|---|---|
| 🖱️ Scroll down | Plays the animation forward, then moves to the next page |
| 🖱️ Scroll up | Rewinds the animation, then returns to the previous page |
| 👆 Swipe (touch) | Same as scrolling |
| 🧭 Navbar / dots | Jump directly to any page |
| ➕ "Add Your Car" | Upload an image into the Models gallery |

<br>

## 🎛️ Customising

| I want to… | Change this |
|---|---|
| Need more scrolling to finish an animation | `ANIM_TOTAL` (currently `1200`, higher = slower) |
| Make motion smoother or snappier | `diff * 0.10` lerp factor (lower = smoother) |
| Edit text, specs, prices | The matching `<div class="sect" id="sN">` block |
| Change the accent colour | `--gold` in `:root` |
| Edit the default model cards | `defaultCars` array |
| Use your own animation frames | Replace the `hero`, `engine`, `inside` arrays in the `F` object |

<br>

## 📁 Project Structure

```
bmw-m4-website/
├── bmw_website.html     # Complete site: HTML + CSS + JS + embedded frames and photos
└── README.md
```

> Frames and photos are embedded as base64, so the file is ~10 MB but works fully offline.

<br>

## 🧩 Engineering Decisions

<details>
<summary><b>Why canvas frames instead of a &lt;video&gt; tag?</b></summary>
<br>
Seeking a video by setting <code>currentTime</code> is unreliable: browsers decode keyframes lazily, so scrubbing stutters, especially in reverse. Preloaded image frames drawn to a canvas give instant, frame-accurate scrubbing in both directions.
</details>

<details>
<summary><b>Why lerp instead of jumping straight to the scroll position?</b></summary>
<br>
Wheel events arrive in coarse, uneven steps. Moving the displayed progress a fraction of the way toward the target on every animation frame turns those steps into a smooth glide, and the loop stops itself once it catches up, so it costs nothing while idle.
</details>

<details>
<summary><b>Why a fixed-section system rather than native page scroll?</b></summary>
<br>
The page itself never scrolls. Each section is a full-screen layer, and the wheel drives either a frame sequence or a page change. This guarantees the animation plays at the exact speed the user scrolls and prevents the page from drifting past a half-played sequence.
</details>

<details>
<summary><b>Why embed everything in one file?</b></summary>
<br>
It makes the project trivially portable: send one file, double-click, and it runs with no server, paths or CORS problems. The trade-off is file size, which is acceptable for a showcase project.
</details>

<br>

## 🗺️ Roadmap

- [ ] Replace base64 embedding with a lazy-loaded image sequence for faster first paint
- [ ] Per-page scroll-linked parallax on text and stats
- [ ] Animation progress bar on scrubbed pages
- [ ] In-page call-to-action buttons linking between sections
- [ ] Working test-drive booking form
- [ ] Mobile-optimised layouts and lower-resolution frame set
- [ ] Persist uploaded gallery cars with `localStorage`

<br>

## ⚠️ Disclaimer

BMW, the BMW logo and related imagery are trademarks of BMW AG. This is an independent, non-commercial design and portfolio project and is not affiliated with or endorsed by BMW.

## 🤝 Contributing

Bug reports and suggestions are welcome through GitHub Issues. Contributions or code reuse require prior written permission from the copyright owner.

## 📄 License & Copyright

This project is proprietary software. All rights are reserved by **Md. Imranul Haque**.
Viewing this public repository does not grant permission to copy, modify,
redistribute, or commercially use the original project materials.

See [`LICENSE`](LICENSE) for the full terms. Third-party materials remain
subject to their respective owners' licenses and terms.

<div align="center">
<br>

**Built with 🔥 and care by [Md. Imranul Haque](https://github.com/mr-imran-haq)**

If this project helped you, consider giving it a ⭐

</div>

---

## 👤 Author

**Md. Imranul Haque**  
GitHub: [@mr-imran-haq](https://github.com/mr-imran-haq)  
Repository: [github.com/mr-imran-haq/animated-web-](https://github.com/mr-imran-haq/animated-web-)

## 📌 Project Information

A single-file, cinematic BMW M4 showcase website featuring scroll-controlled frame animations, canvas rendering, section navigation, and an interactive model gallery.

**Technology:** HTML5 · CSS3 · Vanilla JavaScript · Canvas API · No build tools or package dependencies

BMW, the BMW logo, vehicle names, and any BMW-owned imagery or media are the property of their respective owners. This is an independent, non-commercial portfolio/demo project and is not affiliated with, sponsored by, or endorsed by BMW AG. This repository's proprietary notice applies only to original project code and materials owned by the author; it does not grant rights to BMW or other third-party assets.
