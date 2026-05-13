---
name: Suntel Design System
description: Design tokens, typography, color, components, iconography, and brand for Suntel — the parent brand spanning Suntel HQ, bNow, BEasy, bCoffee, and BHR. Use this skill whenever designing for any product in the Suntel family.
---

# Suntel Design System — quick start

This folder is a self-contained design system reconstructed from the Suntel "BDesign System.fig" file plus uploaded Mona Sans fonts. Every artifact a designer needs is here: tokens, type, swatches, components, icons, and a hi-fi UI kit example.

## How to use it

**Always link `colors_and_type.css` from your HTML's `<head>`.** It is the single source of truth for fonts, color tokens, spacing, radii, shadows, and base typography. Every other file in this folder assumes those CSS variables are loaded.

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<link rel="stylesheet" href="path/to/suntel-design-system/colors_and_type.css">
```

## Where to find things

- **`README.md`** — full design philosophy: brands, voice, visual foundations, iconography. Read this first.
- **`colors_and_type.css`** — every CSS variable. Search this file before inventing a token.
- **`assets/icons/`** — 250+ line-style SVGs, 24×24, currentColor. Reference as `<img>` or inline.
- **`assets/avatar-sample.png`** — sample avatar photo from the Figma kit.
- **`preview/`** — 19 single-card HTML files showing every foundation in isolation. These are the canonical visual reference for buttons, badges, inputs, etc.
- **`ui_kits/admin/index.html`** — a complete admin dashboard surface using only system parts. Mine this when laying out new product surfaces.
- **`fonts/`** — Mona Sans `.ttf` files (Regular → Black + Italic).

## Brand picker

The system serves multiple sub-products. Pick one accent per surface — never mix Suntel red and bNow yellow as primary actions on the same screen.

| Brand | Accent token | Use when… |
| --- | --- | --- |
| Suntel | `--suntel-500` (#E52B33) | Default. The parent surface, BHR, anything not branded otherwise. |
| bNow | `--bnow-500` (#FDB514) | bNow product surfaces. Yellow buttons take dark text. |
| BEasy | `--beasy-grad` indigo→royal-blue | Hero surfaces, feature cards. Never inside a button. |
| bCoffee | `--bcoffee-grad` bordeaux→crimson | Hero surfaces, feature cards. Never inside a button. |

## Non-negotiables

- **Sentence case** for every UI string. UPPERCASE only for the wordmark and `eyebrow` microtype.
- **Mona Sans** for display (H1–H4, big numbers). **Inter** for everything functional.
- **No emoji** in product UI — use the icon set.
- **One accent per screen.** Status colors are the only exception.
- **Cards use `--shadow-lg`.** Buttons have no resting shadow.
- **8px radii** for inputs/buttons, **12px** for cards, **9999px** for pills.
- Hover = step one shade up in the same hue family. No scale-down on press.

## Typical workflow

1. Read `README.md` § VISUAL FOUNDATIONS to commit to the brand surface.
2. Open the matching `preview/*.html` cards for the components you'll use.
3. Lift markup patterns from `ui_kits/admin/index.html` if you need a layout starting point.
4. Build your file. Link `colors_and_type.css`. Reference icons from `assets/icons/`.
