# Quality Auto Parts — Premium Automobile Website

A luxury-grade automotive parts showcase website inspired by Tesla/Porsche aesthetics.
Dark UI, gold accents, smooth animations, fully responsive.

## 📁 Folder Structure

```
auto-parts-website/
├── public/
│   ├── index.html          ← Home page (hero, featured parts, reviews, benefits)
│   ├── parts.html          ← Parts catalog with filters & live search
│   ├── part-details.html   ← Individual part detail with gallery + quote modal
│   ├── about.html          ← Company story, values, stats, process
│   └── contact.html        ← Contact form with validation + business hours
│
├── assets/
│   ├── images/parts/       ← Part images (uses Unsplash URLs in demo)
│   ├── images/icons/       ← UI icons (emoji-based in demo)
│   └── images/backgrounds/ ← Hero backgrounds (Unsplash URLs in demo)
│
├── styles/
│   ├── main.css            ← Global variables, typography, buttons, cards, utils
│   ├── navbar.css          ← Fixed navbar + mobile hamburger menu
│   ├── parts.css           ← Parts grid, filters sidebar, search bar
│   ├── animations.css      ← Keyframes, reveal classes, stagger, shimmer
│   └── responsive.css      ← Mobile-first breakpoints (sm/md/lg/xl)
│
├── scripts/
│   ├── main.js             ← Navbar scroll, page transitions, scroll reveal,
│   │                          stat counters, cursor glow, toast, lazy load
│   ├── slider.js           ← Swiper.js: featured parts, reviews, gallery, related
│   ├── filters.js          ← Live search, type/brand/price filters, sort, render
│   └── part-detail.js      ← Load part from JSON, render detail, gallery, modal
│
├── data/
│   └── parts.json          ← 10 sample parts (engine, transmission, brakes, etc.)
│
└── README.md
```

## 🎨 Design System

| Token        | Value                |
|-------------|----------------------|
| Background  | `#080808`            |
| Card BG     | `#131313`            |
| Gold Accent | `#C9A84C`            |
| Text        | `#F0EDE8`            |
| Font Display| Bebas Neue           |
| Font Body   | Barlow (300/400/600) |
| Font UI     | Barlow Condensed     |

## 🚀 Getting Started

Open any `.html` file from the `/public/` folder in a browser.

For local development with fetch() to load `parts.json`, run a local server:

```bash
# Python
python3 -m http.server 8000

# Node.js
npx serve .

# VS Code
# Use the "Live Server" extension
```

Then navigate to: `http://localhost:8000/public/index.html`

## 📦 Dependencies (CDN)

- **Swiper.js 11** — Part carousels and image galleries
- **Google Fonts** — Bebas Neue + Barlow + Barlow Condensed

No build step required. Pure HTML, CSS, and Vanilla JS.

## ✨ Features

- **Dark luxury UI** — Black/gold palette, premium typography
- **Animated hero** — Full-screen background with staggered text reveals
- **Brand marquee** — Infinite scrolling compatible brand names
- **Featured slider** — Swiper.js carousel populated from JSON
- **Reviews carousel** — Customer testimonials with auto-play
- **Live search** — Real-time parts filtering with highlight
- **Filter sidebar** — Type, brand, and price range filters
- **Sort controls** — Price, name, featured sorting
- **Part detail page** — Gallery with zoom, specs table, quote modal
- **Scroll reveal** — IntersectionObserver staggered animations
- **Stat counters** — Animated number counting on scroll
- **Page transitions** — Fade overlay between pages
- **Mobile menu** — Full-height slide-in with hamburger
- **Cursor glow** — Subtle gold radial gradient following mouse
- **Toast notifications** — Smooth slide-in confirmations
- **Form validation** — Real-time field validation with error states
- **Lazy loading** — Images load only when in viewport
- **Accessibility** — ARIA labels, keyboard nav, high contrast

## 🌐 Browser Support

Chrome 90+, Firefox 88+, Safari 14+, Edge 90+

## 📄 License

© 2025 Quality Auto Parts. All rights reserved.
Content adapted from qualityauto.org for demonstration purposes.
