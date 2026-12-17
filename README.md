<!-- ======================= HEADER ======================= -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5a4fe0,25:ffc72c,50:d3141d,75:1d8a3c,100:e5421b&height=150&section=header&text=Developed%20by%20Syed%20Muhammad%20Tayyab&fontSize=26&fontColor=ffffff&fontAlignY=36&animation=fadeIn" width="100%" alt="Developed by Syed Muhammad Tayyab"/>

<img src="docs/assets/banner.svg" width="100%" alt="CRAVE. animated street-food website banner"/>

<a href="https://github.com/Syed-Muhammad-Tayyab/CRAVE-Street-Food-Website">
  <img src="https://readme-typing-svg.demolab.com?font=Anton&size=30&duration=2600&pause=700&color=FFC72C&center=true&vCenter=true&width=720&lines=Stack+up+the+happiness.;Loaded+with+flavour.;One+slice+is+never+enough.;Crunch+into+something+wild.;Crunch+beyond+expectations." alt="Typing SVG"/>
</a>

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/No_Build_Step-111111?style=for-the-badge&logo=lightning&logoColor=FFC72C" alt="No build step"/>
</p>
<p>
  <img src="https://img.shields.io/badge/Responsive-Mobile_First-1d8a3c?style=flat-square" alt="Responsive"/>
  <img src="https://img.shields.io/badge/Animations-CSS_+_rAF-5a4fe0?style=flat-square" alt="Animations"/>
  <img src="https://img.shields.io/badge/Cart-localStorage-e5421b?style=flat-square" alt="Cart"/>
  <img src="https://img.shields.io/badge/Images-Transparent_WebP-d3141d?style=flat-square" alt="Images"/>
  <img src="https://img.shields.io/badge/License-MIT-ffc72c?style=flat-square" alt="MIT"/>
  <img src="https://img.shields.io/github/last-commit/Syed-Muhammad-Tayyab/CRAVE-Street-Food-Website?style=flat-square&color=111111" alt="Last commit"/>
</p>

**[🌐 Live demo](https://syed-muhammad-tayyab.github.io/CRAVE-Street-Food-Website/)** ·
**[📸 Screenshots](#-gallery)** ·
**[✨ Features](#-features)** ·
**[🚀 Getting started](#-getting-started)** ·
**[🗺️ Roadmap](#%EF%B8%8F-roadmap)**

</div>

---

> **CRAVE.** is a premium, fully animated street-food storefront: five colour-changing hero slides, a menu with a working cart, combo deals, a scroll-driven slogan scene and a bold red footer. It's built with **pure HTML, CSS and vanilla JavaScript**, with no frameworks and no build step. Open `index.html` and it runs.

<div align="center">
  <img src="docs/screenshots/hero-slider.gif" width="92%" alt="Hero slider animation"/>
</div>

<details>
<summary><b>📑 Table of contents</b></summary>

- [✨ Features](#-features)
- [📸 Gallery](#-gallery)
- [🧰 Tech stack](#-tech-stack)
- [🏗️ Architecture](#%EF%B8%8F-architecture)
- [📂 Project structure](#-project-structure)
- [🎨 Colour palette](#-colour-palette)
- [⚙️ How it works](#%EF%B8%8F-how-it-works)
- [🚀 Getting started](#-getting-started)
- [☁️ Deployment](#%EF%B8%8F-deployment)
- [🗺️ Roadmap](#%EF%B8%8F-roadmap)
- [❓ FAQ](#-faq)
- [🤝 Contributing](#-contributing)
- [📜 License and credits](#-license-and-credits)
- [👨‍💻 Developer](#-developer)

</details>

---

## ✨ Features

| | Feature | Details |
|:--:|---|---|
| 🎠 | **5-slide hero slider** | The background colour morphs per item, split-letter display words rise in, food spins in, the price starburst pops and the thumbnails lift |
| ⏱️ | **Autoplay with progress ring** | 5.2-second slides with an SVG progress ring, a 01/05 counter and pause/play |
| ⌨️ | **Keyboard, swipe and mouse** | Arrow keys, touch-swipe on mobile and a parallax that moves the floating food with the cursor |
| 🌞 | **Sunburst and dot texture** | A slowly rotating `repeating-conic-gradient` sunburst with a radial glow and a dot grid |
| 🍽️ | **Pick your craving menu** | Five coloured product cards with quantity steppers and hover zoom/tilt |
| 🛍️ | **Working cart drawer** | Add/remove, quantities and a live total, saved in `localStorage`, with a toast message |
| 🎗️ | **Combo drops** | Two crossing marquee tapes, three combo cards and the Ultimate Cravings Box |
| 🌀 | **Scroll-driven scene** | "Life is too short" fills outline text word by word, changes the background colour and flies the food around |
| 🔢 | **No shortcuts** | Count-up stats and staggered feature rows revealed with IntersectionObserver |
| 📨 | **Newsletter** | Validated email form with inline status |
| 📱 | **Fully responsive** | Tuned layouts from 360 px phones to 4K screens |
| ♿ | **Accessible** | Focus rings, ARIA labels, and `prefers-reduced-motion` turns all motion off |

---

## 📸 Gallery

<div align="center">

### Hero slider: five flavours, five colourways

| Berry Bliss Pancakes | The Ultimate Loaded Dog |
|:--:|:--:|
| <img src="docs/screenshots/01-hero-pancakes.jpg" alt="Pancakes hero"/> | <img src="docs/screenshots/02-hero-hotdog.jpg" alt="Hot dog hero"/> |
| **Cheesy Pepperoni Slice** | **Mexican Crunch Taco** |
| <img src="docs/screenshots/03-hero-pizza.jpg" alt="Pizza hero"/> | <img src="docs/screenshots/04-hero-taco.jpg" alt="Taco hero"/> |

<img src="docs/screenshots/05-hero-burger.jpg" width="100%" alt="Crispy King hero"/>

### Menu, combos and cart

| Pick your craving | The Crispy King |
|:--:|:--:|
| <img src="docs/screenshots/06-menu.jpg" alt="Menu"/> | <img src="docs/screenshots/07-menu-crispy-king.jpg" alt="Crispy King card"/> |
| **Combo drops** | **Ultimate Cravings Box** |
| <img src="docs/screenshots/08-combo-drops.jpg" alt="Combos"/> | <img src="docs/screenshots/09-ultimate-box.jpg" alt="Ultimate box"/> |

<img src="docs/screenshots/14-cart.jpg" width="100%" alt="Cart drawer"/>

### Scroll story and footer

| Scroll: filling in | Scroll: complete |
|:--:|:--:|
| <img src="docs/screenshots/10-life-scroll-a.jpg" alt="Scroll scene A"/> | <img src="docs/screenshots/11-life-scroll-b.jpg" alt="Scroll scene B"/> |
| **No shortcuts** | **Footer** |
| <img src="docs/screenshots/12-no-shortcuts.jpg" alt="About"/> | <img src="docs/screenshots/13-footer.jpg" alt="Footer"/> |

### 📱 Mobile

<img src="docs/screenshots/15-mobile.jpg" width="80%" alt="Mobile views"/>

</div>

---

## 🧰 Tech stack

| Layer | Technology | Why |
|---|---|---|
| Markup | **HTML5** | Semantic sections, ARIA labels |
| Styling | **CSS3**: custom properties, conic and radial gradients, keyframes, `backdrop-filter` | Every effect without a library |
| Logic | **Vanilla JS (ES2020)** | Slider, cart, scroll scene and reveals in a single script |
| Motion | `requestAnimationFrame`, `IntersectionObserver`, CSS transitions | Smooth 60 fps |
| Fonts | **Anton** (display) and **Poppins** (body) via Google Fonts | The condensed street-food look |
| Images | Studio renders cut out to **transparent WebP** | Lightweight (~470 KB for all five) |
| CI/CD | **GitHub Actions**, then **GitHub Pages** | Deploys on every push |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[index.html] --> B[Header + Nav]
    A --> C[Hero Slider]
    A --> D[Menu Grid]
    A --> E[Combo Drops]
    A --> F[Scroll Scene]
    A --> G[About]
    A --> H[Footer]
    C -->|data array| I[(items[])]
    D -->|map| I
    E -->|map| J[(combos[])]
    D & E & C -->|data-add| K[Cart Store]
    K -->|persist| L[(localStorage)]
    K --> M[Drawer + Toast]
```

```mermaid
sequenceDiagram
    participant U as User
    participant S as Slider (rAF loop)
    participant DOM
    loop every 5.2 s
        S->>DOM: slide.out → old slide exits
        S->>DOM: slide.on → word rises, food spins in
        S->>DOM: --hb colour morph + ring reset
    end
    U->>S: click thumb / arrow / swipe
    S->>DOM: go(i)
    U->>S: pause
    S-->>S: freeze elapsed time
```

---

## 📂 Project structure

```text
📦 CRAVE-Street-Food-Website
 ┣ 📄 index.html              ← the whole site (HTML + CSS + JS)
 ┣ 📂 assets
 ┃ ┗ 📂 img
 ┃   ┣ 🥞 pancakes.webp
 ┃   ┣ 🌭 hotdog.webp
 ┃   ┣ 🍕 pizza.webp
 ┃   ┣ 🌮 taco.webp
 ┃   ┗ 🍔 burger.webp
 ┣ 📂 docs
 ┃ ┣ 📂 assets       ← banner.svg
 ┃ ┗ 📂 screenshots  ← README gallery + hero-slider.gif
 ┣ 📂 .github
 ┃ ┣ 📂 workflows    ← pages.yml (auto deploy)
 ┃ ┣ 📂 ISSUE_TEMPLATE
 ┃ ┗ 📄 PULL_REQUEST_TEMPLATE.md
 ┣ 📄 .gitattributes   ← LF line endings, binary assets
 ┣ 📄 .editorconfig
 ┣ 📄 .gitignore
 ┣ 📄 CONTRIBUTING.md
 ┣ 📄 CODE_OF_CONDUCT.md
 ┣ 📄 LICENSE
 ┗ 📄 README.md
```

---

## 🎨 Colour palette

| Swatch | Slide / Role | Hex |
|:--:|---|---|
| ![#5a4fe0](https://placehold.co/24x24/5a4fe0/5a4fe0.png) | Sweet Bliss: pancakes | `#5a4fe0` |
| ![#ffcf3a](https://placehold.co/24x24/ffcf3a/ffcf3a.png) | Hot Dog | `#ffcf3a` |
| ![#d3141d](https://placehold.co/24x24/d3141d/d3141d.png) | Slice It: pizza | `#d3141d` |
| ![#1d8a3c](https://placehold.co/24x24/1d8a3c/1d8a3c.png) | Taco Time | `#1d8a3c` |
| ![#e5421b](https://placehold.co/24x24/e5421b/e5421b.png) | Crispy: burger | `#e5421b` |
| ![#ffc72c](https://placehold.co/24x24/ffc72c/ffc72c.png) | Accent: buttons, badges | `#ffc72c` |
| ![#e3161f](https://placehold.co/24x24/e3161f/e3161f.png) | Footer red | `#e3161f` |
| ![#f4f2ee](https://placehold.co/24x24/f4f2ee/f4f2ee.png) | Light sections | `#f4f2ee` |
| ![#0b0b0b](https://placehold.co/24x24/0b0b0b/0b0b0b.png) | Dark sections | `#0b0b0b` |

---

## ⚙️ How it works

<details>
<summary><b>🎠 Hero slider</b></summary>

- Every slide is generated from the `items[]` array: name, colour, words, price and image.
- `go(i)` gives the old slide the `.out` class (exit animation) and the new one `.on`, then sets `--hb` on the hero so the background **cross-fades colour**.
- The display words are split into `<span>` letters, each with a staggered `transition-delay` that makes them rise.
- A single `requestAnimationFrame` loop drives the timer **and** the SVG ring (`stroke-dashoffset`). Pausing freezes the elapsed time instead of resetting it.
</details>

<details>
<summary><b>🛍️ Cart</b></summary>

- Any button with `data-add="Name|price|image"` adds to the cart, so the hero, menu and combos all share one handler.
- The cart is an array of `{n, p, img, q}` saved to `localStorage` (`crave-cart`), wrapped in `try/catch`.
- The drawer re-renders on every change, and all text is escaped before it's injected.
</details>

<details>
<summary><b>🌀 Scroll scene</b></summary>

- The section is `360vh` tall with a sticky inner `100vh` stage.
- Progress `p` (0 → 1) interpolates between five background colours.
- Each word's white fill is a `background-clip:text` gradient whose position slides with `p`, so the outline turns solid word by word.
- The floating food moves by `data-p="dx,dy,rotate"` multipliers.
</details>

---

## 🚀 Getting started

```bash
# 1. Clone
git clone https://github.com/Syed-Muhammad-Tayyab/CRAVE-Street-Food-Website.git
cd CRAVE-Street-Food-Website

# 2. Run: just open it…
start index.html          # Windows
open index.html           # macOS

# …or serve it locally
npx serve .               # → http://localhost:3000
```

> **Requirements:** any modern browser. Node is only needed for the optional local server.

---

## ☁️ Deployment

| Platform | How |
|---|---|
| **GitHub Pages** | Already wired up: go to **Settings → Pages → Source: GitHub Actions**. Every push to `main` deploys through `.github/workflows/pages.yml` |
| **Vercel** | `npx vercel` → framework: *Other*, output: `./` |
| **Netlify** | Drag and drop the folder onto app.netlify.com/drop |

---

## 🗺️ Roadmap

- [x] Five-slide animated hero with autoplay, pause, swipe and keys
- [x] Menu cards with quantity and cart drawer
- [x] Combo drops and Ultimate Cravings Box
- [x] Scroll-driven "Life is too short" scene
- [x] Fully responsive and reduced-motion support
- [ ] Real checkout (Stripe / cash on delivery)
- [ ] Admin panel to edit menu, prices and combos
- [ ] Order tracking page
- [ ] Multi-language (English / Urdu)

---

## ❓ FAQ

<details><summary><b>Does it need a backend?</b></summary>
No. It's a static frontend. The cart lives in the browser, and checkout is a demo placeholder.
</details>

<details><summary><b>How do I change the food, prices or colours?</b></summary>
Edit the <code>items</code> array near the bottom of <code>index.html</code>: name, price, colour, big words and image all come from there.
</details>

<details><summary><b>Can I use my own photos?</b></summary>
Yes. Drop a transparent PNG/WebP into <code>assets/img/</code> and point the item's <code>img</code> to it.
</details>

---

## 🤝 Contributing

Contributions are welcome. Please read **[CONTRIBUTING.md](CONTRIBUTING.md)** and our **[Code of Conduct](CODE_OF_CONDUCT.md)**, then open a PR. 🍔

---

## 📜 License and credits

- Code is released under the **[MIT License](LICENSE)**.
- Food images are AI-generated studio renders (Higgsfield), cut out to transparent WebP.
- Fonts: [Anton](https://fonts.google.com/specimen/Anton) and [Poppins](https://fonts.google.com/specimen/Poppins) (Google Fonts, OFL).
- *CRAVE.* is a demo brand. Prices, address and phone number are sample data.

---

## 👨‍💻 Developer

<div align="center">

<img src="https://github.com/Syed-Muhammad-Tayyab.png" width="110" style="border-radius:50%" alt="Syed Muhammad Tayyab"/>

### Syed Muhammad Tayyab
**BSCS · Information Security · Full-stack & Frontend Developer**

<a href="https://github.com/Syed-Muhammad-Tayyab"><img src="https://img.shields.io/badge/GitHub-Syed--Muhammad--Tayyab-181717?style=for-the-badge&logo=github" alt="GitHub"/></a>

⭐ **If this repo made you hungry, give it a star!** ⭐

</div>

<!-- ======================= FOOTER ======================= -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:e5421b,25:1d8a3c,50:d3141d,75:ffc72c,100:5a4fe0&height=120&section=footer&text=Developed%20by%20Syed%20Muhammad%20Tayyab&fontSize=20&fontColor=ffffff&fontAlignY=72" width="100%" alt="Footer"/>
