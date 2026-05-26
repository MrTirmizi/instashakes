# 🥤 InstaShakes — instashakes.com

> Premium protein shakes crafted for fuel, flavour, and fast results.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![Swiper](https://img.shields.io/badge/Swiper.js-0080FF?style=flat&logo=swiper&logoColor=white)](https://swiperjs.com)

---

## 📋 Project Overview

**InstaShakes** is a fully deployable, multi-page product website for a premium protein shake brand at **instashakes.com**. Built with HTML5, CSS3, vanilla JavaScript, and Bootstrap 5.

The UI is based on **Skiper UI** (skiper-ui.com) component patterns — specifically:
- **skiper48** — Card Swipe Carousel (Swiper.js `cards` effect with touch/drag)
- **skiper19** — SVG Follow Scroll (scroll-driven `stroke-dashoffset` path animation)

---

## 🗂️ Project Structure

```
instashakes/
├── index.html        # Home — hero, skiper48 card carousel, features, testimonials
├── menu.html         # Our Shakes — skiper48 staff picks + product grid + bundles
├── about.html        # About — skiper19 SVG scroll path + mission, values, timeline
├── contact.html      # Contact — 3-tab form, FAQ accordion, newsletter
├── css/
│   ├── style.css     # Global styles — nav, footer, marquee, reveal, toast
│   └── home.css      # Home-specific — hero, bottle visual, sk48 card styles
├── js/
│   └── main.js       # Shared JS — scroll bar, nav, reveal observer, counters, tilt
└── README.md
```

---

## 📄 Pages

### 1. `index.html` — Home
- Animated hero with floating CSS bottle, orbit rings, and floating ingredient chips
- Scrolling marquee ticker
- **Skiper48 Card Swipe Carousel** — 6 product cards with Swiper.js `cards` effect, autoplay, touch drag, prev/next nav, dynamic pagination
- Stats counter section (50k+ customers, 12 flavours, 30g protein, 4.9★)
- 4-column feature grid with 3D tilt cards
- 4-step "How It Works" process
- 3-column testimonials with featured card highlight
- Full-width lime CTA strip with promo code

### 2. `menu.html` — Our Shakes
- Page hero with faded background text
- **Skiper48 Card Swipe Carousel** — staff picks carousel at page top
- Live filter bar (All / Protein / Vegan / Keto / New Arrivals)
- 3-column product grid with macro tables, ingredient tags, add-to-cart
- 3-tier Bundle Deals section (Starter / Power Week / Monthly Fuel)

### 3. `about.html` — About Us
- **Skiper19 SVG Follow Scroll** — a curved SVG path that draws itself (stroke-dashoffset) as you scroll through the entire about section, with a glowing dot following the tip
- Mission section with oversized ghost text and animated stat card
- 6-value grid
- Interactive timeline (2022 → 2025) with alternating left/right cards
- 8-ingredient spotlight grid
- 3-person team grid with tilt cards

### 4. `contact.html` — Contact
- Contact info panel (email, phone, address, social) — sticky on desktop
- Business hours table
- **3-tab contact form** — General, Wholesale/B2B, Leave a Review
- Interactive 5-star rating widget (review form)
- FAQ accordion (6 questions, smooth max-height animation)
- Email newsletter signup with perk badges

---

## ✨ Skiper UI Templates Used

### skiper48 — Card Swipe Carousel
**Source:** https://skiper-ui.com/v1/skiper48

Ported from React/framer-motion to **Swiper.js** (vanilla JS):
- `effect: 'cards'` — stacked card perspective with rotation
- `grabCursor: true` — drag-to-swipe UX
- `loop: true` + `autoplay` with mouse-pause
- Dynamic bullet pagination
- Custom prev/next navigation buttons
- Used on: **index.html** (featured products) and **menu.html** (staff picks)

### skiper19 — SVG Follow Scroll
**Source:** https://skiper-ui.com/v1/skiper19

Ported from React/framer-motion to **vanilla JS + SVG**:
- Cubic Bezier SVG path spanning the full about section height
- `stroke-dashoffset` driven by `window.scrollY` (mirrors framer-motion `useTransform`)
- Glowing lime dot (`getPointAtLength`) follows the drawn tip in real-time
- Faint track path always visible; bright animated fill draws over it on scroll
- Used on: **about.html** (full-page scroll journey)

---

## 🎨 Design System

Inspired by Skiper UI's dark-mode, high-contrast aesthetic:

| Token | Value | Use |
|---|---|---|
| `--brand` | `#C2F84F` | Primary — lime green (exact from skiper19 SVG stroke) |
| `--bg` | `#0A0A0A` | Page background |
| `--bg-2` | `#111111` | Alternate sections |
| `--bg-card` | `#161616` | Card backgrounds |
| `--border` | `rgba(255,255,255,0.07)` | Default borders |
| `--border-hover` | `rgba(194,248,79,0.35)` | Hover state borders |
| `--muted` | `#6B7280` | Secondary text |

**Font:** Inter (Google Fonts) — weights 300–900

---

## 🚀 Deployment to instashakes.com

### Option A — Netlify Drop (fastest)
1. Download and unzip the project
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
3. Drag the `instashakes/` folder onto the drop zone
4. Settings → Domain management → Add custom domain → `instashakes.com`

### Option B — GitHub Pages
```bash
git init
git add .
git commit -m "feat: initial InstaShakes website"
git remote add origin https://github.com/YOUR_USERNAME/instashakes.git
git push -u origin main
# GitHub repo → Settings → Pages → Source: main branch
```

### Option C — Netlify CLI
```bash
npm install -g netlify-cli
cd instashakes/
netlify deploy --prod --dir .
```

### DNS Setup for instashakes.com
Add at your domain registrar:
```
Type    Name    Value
A       @       75.2.60.5
CNAME   www     YOUR_SITE.netlify.app
```

---

## 🔧 Git — Commit History Guide

```bash
# Initial
git init && git add . && git commit -m "feat: initial project structure"

# Features
git commit -m "feat(home): implement skiper48 card swipe carousel"
git commit -m "feat(about): implement skiper19 SVG follow scroll animation"
git commit -m "feat(menu): add live filter system for product categories"
git commit -m "feat(contact): add 3-tab form with star rating widget"
git commit -m "feat(global): add scroll progress bar and reveal animations"

# Styles
git commit -m "style: apply Skiper UI dark design language globally"
git commit -m "style(home): animate hero bottle with CSS keyframes"

# Fixes
git commit -m "fix: correct swiper loop on mobile viewport"
git commit -m "fix: SVG path dot position on narrow screens"

# Content
git commit -m "content: add bundle deals section with pricing"
git commit -m "content: complete about page with team and timeline"
```

---

## 📦 External Dependencies (CDN — no install needed)

| Library | Version | Purpose |
|---|---|---|
| Bootstrap | 5.3.3 | Grid, utilities |
| Swiper.js | 11 | skiper48 card carousel |
| Font Awesome | 6.5.0 | Icons |
| Google Fonts (Inter) | — | Typography |

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout changes |
|---|---|
| > 1200px | Full two-column hero, 4-col grids |
| 992px–1200px | Single-col hero, 2-col grids |
| 768px–992px | Stacked layout, hamburger nav |
| < 560px | Single column everywhere |

---

## ✅ Assignment Requirements Checklist

- [x] HTML, CSS, JavaScript, Bootstrap
- [x] Multiple pages (4 pages: Home, Menu, About, Contact)
- [x] Responsive design (4 breakpoints)
- [x] Interactive JavaScript features (carousel, filters, forms, accordion, counters, tilt, cursor)
- [x] Skiper UI templates implemented (skiper48 + skiper19)
- [x] Git-ready with meaningful commit message guide
- [x] README with full project overview
- [x] Domain: instashakes.com

---

© 2025 InstaShakes · instashakes.com
