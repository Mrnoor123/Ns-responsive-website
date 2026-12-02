# Ns — Responsive Web Design Implementation

**Week 2 Task · Frontend Web Developer Intern**

A premium, fully responsive single-page website for a fictional digital studio called **Ns**. It adapts gracefully from 320px smartphones to 1920px+ desktops using CSS media queries, flexible grids, and fluid images.

---

## 1. Project Structure

```
Ns-responsive-website/
├── index.html    # Semantic HTML structure
├── styles.css    # Responsive CSS (mobile-first, media queries)
├── script.js     # Nav toggle, scroll reveal, form validation
└── README.md     # This documentation
```

Open `index.html` in any browser — no build step or dependencies (only Google Fonts, with system-font fallbacks).

---

## 2. Planning & Layout Design

**Approach: Mobile-first.** Base styles target the smallest screen (single column). Complexity is layered on using `min-width` media queries as space becomes available.

Sections: Header/Nav → Hero → Stats → Services → Work → Process → Testimonial → Pricing → Contact → Footer.

### Wireframes

```
MOBILE (<768px)         TABLET (768–1023px)        DESKTOP (≥1024px)
┌───────────┐           ┌──────────────────┐       ┌───────────────────────────┐
│ Ns   [☰]  │           │ Ns  nav nav nav  │       │ Ns        nav nav nav btn │
├───────────┤           ├──────────────────┤       ├───────────────────────────┤
│  Hero     │           │ Hero text │ Visual│       │ Hero text      │  Visual  │
│  text     │           ├──────────────────┤       ├───────────────────────────┤
│  Visual   │           │ Stats (4 cols)   │       │ Stats (4 cols)            │
├───────────┤           │ Cards 2 cols     │       │ Cards 4 cols              │
│ Stats 2×2 │           │ Work 2 cols      │       │ Work 3-col grid           │
│ Cards ×1  │           │ Steps 2 cols     │       │ Steps 4 cols              │
│ Work ×1   │           │ Pricing 3 cols   │       │ Pricing 3 cols (raised)   │
│ Pricing×1 │           │ Contact 2 cols   │       │ Contact 2 cols            │
└───────────┘           └──────────────────┘       └───────────────────────────┘
```

---

## 3. Responsive Techniques Used

| Technique | Where / How |
|-----------|-------------|
| **Viewport meta tag** | `width=device-width, initial-scale=1` ensures correct scaling on phones. |
| **Mobile-first media queries** | `min-width` breakpoints at 600, 768, 1024, 1280, 1920px. |
| **CSS Grid** | Page sections, work gallery, pricing, steps, stats. |
| **Flexbox** | Header, hero buttons, pricing cards. |
| **`auto-fit` + `minmax()`** | Service cards reflow automatically with *no* media query. |
| **Fluid typography** | `clamp()` scale for every heading and body size. |
| **Fluid spacing** | `clamp()` for gutters, section padding and border-radius. |
| **Fluid images/media** | `max-width: 100%; height: auto;` plus `aspect-ratio` on work images (prevents layout shift). |
| **`min()` container** | `width: min(100% - 2*gutter, var(--max))` — no horizontal overflow. |
| **CSS custom properties** | Design tokens redefined inside media queries (`--max`, `--header-h`). |
| **Responsive navigation** | Hamburger menu on mobile → inline links from 768px. |
| **Orientation query** | Short landscape phones get tighter hero spacing. |
| **`hover: none`** | Disables hover-lift effects on touch screens. |
| **`prefers-reduced-motion`** | Disables animation for users who need it. |
| **Print stylesheet** | Clean, ink-friendly output. |

---

## 4. Breakpoint Summary

| Breakpoint | Device | Layout changes |
|-----------|--------|----------------|
| Base (<600px) | Smartphone | Single column, hamburger menu, stats 2×2, full-width buttons |
| ≥ 600px | Large phone / small tablet | Stats 4 cols, work grid 2 cols, steps 2 cols, buttons inline |
| ≥ 768px | Tablet | Desktop nav replaces hamburger, hero 2 cols, pricing 3 cols, contact 2 cols, footer in a row |
| ≥ 1024px | Laptop | Work grid 3 cols with wide tiles, steps 4 cols, featured pricing card raised, taller header |
| ≥ 1280px | Desktop | Wider container (1280px), larger hero gap |
| ≥ 1920px | Ultra-wide | Container 1480px, root font-size scales to 112.5% |

---

## 5. Semantic HTML Highlights

- `<header>`, `<nav aria-label>`, `<main>`, `<section aria-labelledby>`, `<article>`, `<figure>/<figcaption>`, `<blockquote>`, `<address>`, `<footer>`.
- One `<h1>`, logical `<h2>`/`<h3>` hierarchy.
- Skip-link, ARIA attributes on the menu button (`aria-expanded`, `aria-controls`), labelled form fields, `role="img"` with labels for decorative artwork, `aria-live` form status.

---

## 6. Challenges & Strategies

| Challenge | Strategy |
|-----------|----------|
| Text too large/small across devices | Used `clamp()` fluid type instead of many font-size overrides. |
| Images causing layout shift & overflow | Applied `aspect-ratio`, `max-width:100%`, and CSS-generated artwork. |
| Complex nav on small screens | Accessible hamburger toggle (closes on link click, Esc, or when resized to tablet). |
| Too many breakpoints = bloated CSS | Used `auto-fit/minmax` grids and `clamp()` so components adapt intrinsically. |
| Hover effects feel broken on touch | `@media (hover: none)` removes hover transforms. |
| Horizontal scroll on narrow screens | `min()`-based container, `box-sizing: border-box`, `overflow-x: hidden`. |
| Desktop device mockup on small screens | Built from percentages + `aspect-ratio`, so it scales proportionally. |

---

## 7. Testing

Tested using Chrome/Edge/Firefox DevTools device toolbar at:

| Viewport | Example device | Result |
|----------|---------------|--------|
| 320×568 | iPhone SE (1st gen) | ✅ No overflow, readable |
| 375×667 | iPhone SE / 8 | ✅ |
| 390×844 | iPhone 14 | ✅ |
| 414×896 | iPhone 11 / Pro Max | ✅ |
| 768×1024 | iPad portrait | ✅ Desktop nav shown |
| 1024×768 | iPad landscape | ✅ |
| 1366×768 | Laptop | ✅ |
| 1920×1080 | Desktop | ✅ |
| 667×375 | Phone landscape | ✅ |

**How to test:** Open `index.html` → press `F12` → toggle Device Toolbar (`Ctrl+Shift+M`) → choose a device or drag the viewport edge.

**Other checks:** keyboard navigation, focus outlines, reduced-motion setting, print preview (`Ctrl+P`).

---

## 8. Design Decisions

- **Dark + gold palette** with serif display headings (Playfair Display) and clean sans body (Inter) for a premium feel.
- **Subtle motion** (scroll reveal, floating phone, hover lift) kept small and respects user preferences.
- **Touch-friendly** targets: all buttons/inputs are at least 48px tall.
- **Performance:** no images, frameworks or libraries — only CSS gradients/inline SVG and ~60 lines of JS.

---

## 9. Possible Improvements

- Add real `<picture>`/`srcset` images with WebP/AVIF.
- Light/dark theme toggle using `prefers-color-scheme`.
- Container queries for card components.

---

*Built by a Frontend Web Developer Intern — Week 2 Task.*
