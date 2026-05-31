# Project 1 — Static Webpage Design
**The Grand Palate** | DecodeLabs Frontend Development Internship · Batch 2026

---

## Overview

This project is a fully static restaurant landing page built with pure HTML and CSS. It demonstrates semantic markup, external stylesheet architecture, and modern CSS layout systems — fulfilling all requirements of Project 1 from the DecodeLabs Industrial Training Kit.

---

## Project Structure

```
project-1/
├── index.html      → Main HTML file (structure & content)
├── style.css       → External stylesheet (all styling)
└── README.md       → Project documentation
```

---

## How to Run

1. Download or clone the project folder
2. Make sure `index.html` and `style.css` are in the **same folder**
3. Open `index.html` in any modern web browser (Chrome, Firefox, Edge)
4. No installations, frameworks, or servers required

---

## Features

- Fixed responsive navigation bar with smooth scroll links
- Full-screen hero section with background image and overlay
- About section with chef image and restaurant stats
- Menu grid showcasing 6 dishes across 6 world cuisines
- Asymmetric gallery section
- Contact section with reservation form
- Semantic footer with navigation links

---

## Technical Checklist

| Requirement | Status | Details |
|---|---|---|
| Proper HTML structure | ✅ | `<!DOCTYPE html>`, `<html lang>`, `<head>`, `<body>` |
| Semantic tags | ✅ | `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<footer>` |
| One `<h1>` per page | ✅ | Hero section heading |
| Heading hierarchy | ✅ | h1 → h2 → h3, no levels skipped |
| External CSS only | ✅ | All styles in `style.css`, zero inline styles |
| CSS Grid (macro layout) | ✅ | About, menu, gallery, contact sections |
| Flexbox (micro layout) | ✅ | Navbar, buttons, stats, footer, form groups |
| Images with alt text | ✅ | All `<img>` tags include descriptive `alt` attributes |
| Explicit image dimensions | ✅ | All `<img>` tags include `width` and `height` attributes |
| DRY CSS principle | ✅ | CSS variables used for colors, fonts, spacing |
| No IDs for styling | ✅ | Only classes used for CSS selectors |
| Readable, clean layout | ✅ | Consistent spacing, typography scale, color system |

---

## CSS Architecture

- **CSS Variables** — all colors, fonts, and spacing defined in `:root`
- **BEM-inspired naming** — e.g. `.menu-card`, `.menu-card-body`, `.menu-card-img-wrap`
- **No inline styles** — strict separation of HTML (structure) and CSS (appearance)
- **External file only** — `style.css` linked via `<link>` in `<head>`

---

## Layout Systems Used

**CSS Grid** (macro / page structure):
- `.about` — 2-column image + content layout
- `.menu-grid` — 3-column menu cards
- `.gallery-grid` — asymmetric 2-column gallery
- `.contact-grid` — 2-column info + form layout
- `.form-row` — 2-column form inputs

**Flexbox** (micro / component alignment):
- `.navbar` — logo, links, CTA in a row
- `.hero-actions` — button group
- `.about-stats` — horizontal stats row
- `.footer-inner` — stacked footer layout
- `.info-item` — icon + text pairs

---

## Fonts Used

- **Cormorant Garamond** (Google Fonts) — display/headings, elegant serif
- **Jost** (Google Fonts) — body text, clean sans-serif

---

## Accessibility (A11Y)

- All images include descriptive `alt` text
- Semantic landmarks used (`<nav>`, `<main>`, `<header>`, `<footer>`)
- Proper heading hierarchy maintained throughout
- Form inputs linked to `<label>` elements via `for` / `id`
- Footer nav includes `aria-label`

---

## Key Skills Demonstrated

- HTML5 semantic structure
- CSS custom properties (variables)
- CSS Grid for two-dimensional layouts
- Flexbox for one-dimensional component alignment
- Responsive image handling with explicit dimensions
- Clean, maintainable external CSS architecture
- Typography pairing and visual hierarchy

---

## Author

**Intern** · DecodeLabs Frontend Development Program  
Batch: 2026 | Project 1 of the Industrial Training Kit