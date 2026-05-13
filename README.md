# Suntel Design System

A multi-product design system from **Suntel** — the parent brand behind a family of `b*`-prefixed sub-products (BHR, BEasy, bCoffee, bNow). The system is utility-first and strongly neutral: nearly every screen leans on a true-gray foundation with a single product color used as a warm, attention-grabbing accent. The flagship Suntel red and the bNow yellow do the heavy lifting; gradients are reserved for sub-brand identity, not chrome.

## What's in this folder

| File / folder | What it is |
| --- | --- |
| `README.md` | This document. Manifest, content fundamentals, visual foundations, iconography. |
| `SKILL.md` | Front matter for using this folder as an Agent Skill. |
| `colors_and_type.css` | All design tokens (CSS custom properties): fonts, colors, spacing, radii, shadows, motion, plus base typographic classes. **Import this in every file you build for Suntel.** |
| `fonts/` | Mona Sans `.ttf` files (Regular → Black + Italic). Inter is loaded from Google Fonts in HTML. |
| `assets/icons/` | ~85 line-style SVG icons curated from the Figma library. |
| `assets/avatar-sample.png` | Sample avatar photo from the Figma kit. |
| `assets/brand-mark.svg` | Recreated Suntel "Design System" hero composition (geometric primaries on dark). |
| `preview/` | Card files surfaced in the **Design System tab**: type specimens, color palettes, components, brand artifacts. |
| `ui_kits/admin/` | Hi-fi recreation of a Suntel admin dashboard surface — the canonical UI kit usage. |

## Sources

- **Figma:** "BDesign System.fig" — mounted as a virtual filesystem during build. The Figma file has 16 pages; we read `Colors`, `Typography`, `Icons`, `Avatar`, `Button`, `Badges`, `Tags`, `Input`, `Toggles`, `Check-Box`, `Dropdown`, `Thumbnail`. Brand thumbnail node: `1:8` ("DESIGN SYSTEM by Suntel").
- **Fonts:** Mona Sans family, full set of widths and weights uploaded by user (Condensed / SemiCondensed / Default / SemiExpanded / Expanded). Only the default-width family is used by the system; other widths are available in `uploads/` if needed for display work.
- **No codebase** was attached — the system is reconstructed from Figma + uploaded fonts only.

---

## Brands & products

The Figma file describes one master system serving **multiple sub-products**, each named with a lower-case `b` prefix. They share neutrals, type, components and shadow language; what changes is the **single accent color** (or gradient) per product.

| Brand | Accent | Where it shows up |
| --- | --- | --- |
| **Suntel** | `#E52B33` (signal red, 10-step ramp) | Master/parent identity. The default accent if nothing more specific is in play. |
| **bNow** | `#FDB514` (sunset yellow, 10-step ramp) | The most active product surface — buttons, focus rings, pill badges. |
| **BEasy** | `#102C90 → #1B4CFA` linear gradient | Used as a hero background or a feature card; never as a button color. |
| **bCoffee** | `#800020 → #CA1C48` linear gradient | Same posture as BEasy — backgrounds and feature surfaces only. |
| **BHR** | (uses the parent Suntel red) | Implied secondary HR/people sub-product. |

Status colors (success / warning / error / info) are shared across every brand and never doubled-up with a brand accent.

---

## CONTENT FUNDAMENTALS

Voice across the Figma is **direct, plain, and slightly under-stated**. There is no startup-bro voice, no exclamation points, no winking copy.

### Tone & vibe
- **Functional first.** Copy describes what the user is doing or seeing — "Enter your name," "Please select tags," "Used to indicate caution or potential issues that require user attention." Almost every string is a literal description of state or action.
- **Calm, reference-y, grown-up.** The Colors page reads "Colors help guide users through the experience with clarity and ease. Each shade has a purpose…" — measured, didactic. Carry that posture into product copy.
- **Confident but not flashy.** Product surfaces and decks use display copy that is short and assertive ("DESIGN SYSTEM. by Suntel."). Set big, then stop. Don't pile on adjectives.

### Casing
- **Sentence case** for every label, button, menu item, table header. Never Title Case for UI strings.
- **UPPERCASE** is reserved for two situations: (a) the brand wordmark itself ("DESIGN SYSTEM"), and (b) the eyebrow/kicker microtype above a section title. Use it sparingly — it is a punctuation, not a default.
- Product names keep their idiosyncratic casing as written: **bNow**, **bCoffee**, **BEasy**, **BHR**, **Suntel**. Don't normalise these.

### Person & voice
- Use **second person** ("Enter your password", "Your dashboard"). The Figma never speaks in first person, and avoids "we" except in marketing intros.
- Imperative mood for actions: "Save", "Continue", "Add member", "Send invite". Never "Click here."

### Length
- Button labels: **1–2 words** ("Save", "Add member", "Continue").
- Field labels: **1–3 words** ("Label name", "Phone number"). Required fields show a small `*` after the label name.
- Helper text: **one sentence**, no period needed.
- Empty states: one short sentence + one short call to action.

### Emoji & decoration
- **No emoji** in product UI. The icon library is line-style and substitutes for any expressive use of emoji.
- **No exclamation points** in chrome. They're reserved for marketing surfaces — and even there, used at most once per surface.

### Examples lifted from the source

> "Colors help guide users through the experience with clarity and ease. Each shade has a purpose — whether it's leading attention with primary colors, supporting content with subtle neutrals, or signaling actions through functional hues."

> "Used to indicate successful actions, confirmations, and positive system states."

> "Please select tags"

> "I love my dog!"  *(sample filled-state copy — playful but never goofy)*

---

## VISUAL FOUNDATIONS

The system is **achromatic-with-an-accent**. White or off-white backgrounds, a true-gray neutral ramp, generous whitespace, and a single warm accent color per product. The personality lives in (a) the accent color, (b) Mona Sans display weight, and (c) carefully tuned shadows on otherwise flat cards.

### Type
- **Mona Sans** is the display face — used for `H1–H4`, marquee numbers, eyebrows. It has the geometric, slightly-condensed feel that gives the brand its confident wordmark.
- **Inter** is the body face — every label, caption, body paragraph, button text. Settle for nothing else for UI text.
- **Weights in use:** Regular 400, Medium 500, SemiBold 600, Bold 700, Black 900. UI labels are almost always 500. Display headings are 700 or 900.
- **Casing:** sentence case everywhere except the wordmark and eyebrow class.

### Color
- **Backgrounds default to white** (`#FFFFFF`). The "alt" shade `#F5F5F5` is used for input fills, sidebar rails, and disabled states.
- **The hero/dark band is `#1A1A1A`**, *not* pure black — used for page headers in the Figma documentation pages and for the brand thumbnail. Use this as the dark surface anywhere a black band is wanted.
- **One accent at a time.** A single screen never shows both Suntel red and bNow yellow as primary actions. Pick the brand surface, commit.
- **Status colors** use the same 50/100/500/700/900 ramp shape as the brands. Never use red for "warning" — red is exclusively destructive/error in this system.

### Spacing
- Built on a **4px grid**. The recurring values are 4, 8, 12, 16, 24, 32, 48, 64, 96.
- Page-level headers in the Figma docs use **72px gutters** and **48–96px vertical pad**. Marketing surfaces echo that; product surfaces use 24–32px.
- Forms stack at **8px gap** between label and field, **24–32px gap** between fields.

### Backgrounds
- **No textures, no grain, no patterns.** The brand is clean and architectural.
- **No full-bleed photography** in chrome — photography appears inside cards, never as a page background.
- **Gradients are reserved for sub-brand identity** (BEasy indigo→royal-blue, bCoffee bordeaux→crimson). They cover an entire card or panel; they are never used inside a button or a small surface.
- The brand thumbnail/hero composition is the only "scene" in the kit: dark `#1A1A1A` background, oversized geometric primaries (red circle, yellow triangle, blue square) over to the right, large white display text on the left. Recreate that composition for splash/hero contexts.

### Animation
- **Subtle, fast, ease-out.** Default transition is `200ms cubic-bezier(0.16, 1, 0.3, 1)`. Hover state changes are `120ms`.
- **No bounces.** No spring. No looping idle animations on chrome.
- Page entrances fade + 4–8px upward translate, no more.

### Hover & press
- **Hover** = step up by one shade in the same hue family. e.g. a default button at `#E52B33` becomes `#CE272E` on hover; a default outline at `#BFBFBF` becomes `#A3A3A3`. The Figma encodes this explicitly with `Default/Hover` and `Light/Hover` keys in the swatch sheet.
- **Press** = step up *another* shade (`Default/Pressed` → e.g. `#B72229`). Shadows do not change on press.
- **No scale-down on press.** Color shift only.
- **Focus** = a 4px outer halo of the accent color at ~16% opacity (`--shadow-focus-suntel`, `--shadow-focus-bnow`). The element border itself stays the accent.

### Borders
- **1px** by default. 2px is reserved for focus on dark surfaces.
- Border colors come from the four-step **outline** ramp: `--outline-soft #DBDBDB`, `--outline-default #BFBFBF`, `--outline-bold #A3A3A3`, `--outline-boldest #8C8C8C`.
- Inputs use `--outline-bold` at rest, the accent at focus, the accent at hover (lighter shade).

### Shadows & elevation
- Cards use a layered cool-blue shadow: `0 4px 6px -2px rgba(16,24,40,0.05), 0 12px 16px -4px rgba(16,24,40,0.1)`. This is the canonical "swatch card" shadow used everywhere.
- Buttons are flat — **no shadow on resting buttons**.
- Modals lift to `--shadow-2xl` (24px blur, 12px y-offset).
- No inner shadows. No glow effects.

### Capsules vs protection gradients
- The system uses **solid pill capsules** (badge, tag, status badge) — no protection gradients overlaying images. Pills are 22–32px tall, 8–12px horizontal padding, fully rounded (`--r-pill`).
- Tags use a softer 8px corner radius and a `#F5F5F5` fill with a `#E5E5E5` border — they read as inputs, not status.

### Layout rules
- Sidebar navs are **fixed-position** at the left edge, 240–264px wide on desktop, with a 1px right border in `--outline-soft`.
- Top bars are 64px tall, white with a 1px bottom border.
- Page content sits in a max-width container of **1200–1280px**, centered, with 24–48px gutters.

### Transparency & blur
- **Translucency is sparingly used.** Two known patterns:
  1. Translucent dark overlay `rgba(0,0,0,0.40)` for image overlays.
  2. Translucent inverse `rgba(0,0,0,0.60)` for sticky scrim.
- **No backdrop blur.** The system is post-glassmorphism.

### Imagery
- **Warm-neutral photography.** When photos appear, they're well-lit, mid-saturation, no heavy color grading, no grain. Editorial / catalog feel.
- Product imagery sits inside cards with the same `--shadow-lg` and 12px corner radius as everything else.

### Corner radii
- Inputs, buttons, dropdowns: **8px** (`--r-md`).
- Cards, modals, sheet surfaces: **12px** (`--r-lg`) or **16px** (`--r-xl`).
- Pills, badges, status dots: **9999px** (`--r-pill`).
- Tags / chips: **8px** (`--r-md`) — same as inputs, by design.

### Cards
A canonical card is:
- White background `#FFFFFF`
- 1px border in `rgba(0,0,0,0.10)` (slightly cooler than `--outline-soft` for the lifted look)
- 12px rounded corners
- `--shadow-lg` applied
- 12–24px internal padding
- A "swatch card" variant has a colored top half (the swatch itself) and a white bottom half with label + hex — this is the documentation pattern.

---

## ICONOGRAPHY

The Figma library ships **a very large icon set** — 21 categories, hundreds of glyphs. They follow Untitled-UI / Lucide-family conventions.

### Style
- **Outline / line-style.** 1.5–2px stroke, round caps and joins, drawn on a 24×24 grid (rendered at 16/20/24px most often).
- **Monochromatic.** Icons inherit `currentColor`; never multi-stroke or duotone.
- **No filled glyphs in chrome.** A handful of "Solid" variants exist (e.g. `Heart` solid for active states) but the default is always the outline.

### How icons are used in this kit
- All ~85 curated SVGs live in `assets/icons/`. Each is named in PascalCase matching the Figma source (`Home01.svg`, `Bell01.svg`, `ChevronDown.svg`, etc).
- **Reference them as `<img src="assets/icons/Home01.svg">`** for one-off use, OR inline the SVG and add `class="icon"` to inherit `currentColor`.
- **The CSS rule for an inline icon** is:
  ```css
  .icon { width: 20px; height: 20px; stroke: currentColor; stroke-width: 1.6667; flex-shrink: 0; }
  ```
- Variants are numbered (`Bell01`, `Bell02`, `Home01`, `Home02`). Pick `01` unless you have a specific reason — they are the canonical filled-vs-stem split.

### Substitutions / caveats
- A handful of icons referenced in Figma components (`Plus`, `Minus`, `Pause`, `Logout01`, `MapPin`, `Filter`) didn't have a discoverable `Icon.svg` file in the virtual filesystem at the expected path. For these, **substitute the closest match in the same family** (`PlusCircle.svg`, `MinusCircle.svg`, `PlayCircle.svg` → flip, `LogIn01.svg` → mirror, `MapPin01` → use `Compass.svg` or `MapPin` in `Maps-travel/`). If you need exact parity, fall back to the same-family CDN: **Lucide** (`https://unpkg.com/lucide@latest`) is the closest stylistic match.

### Emoji & unicode
- **Emoji are not used in product UI**, ever.
- **Unicode pictograms** (★, ✓, ×) are not used either — every glyph that *could* be unicode is drawn as a proper SVG so it inherits stroke weight from the system.

### Logos & marks
- The brand thumbnail in Figma is **typographic**: "DESIGN SYSTEM" in Mona Sans Black at ~128px white on `#1F1F20` dark background, with a flying composition of one yellow triangle, one blue square and one red circle to the right. We've recreated this as `assets/brand-mark.svg`. Use it for hero/splash contexts.
- There is **no separate Suntel logotype** in the source file beyond the wordmark. Treat "Suntel" set in Mona Sans Bold/Black as the wordmark.

---

## Index

When you're working with this system, start here:

1. **`colors_and_type.css`** — link this in your HTML's `<head>`. Every token below is a CSS variable.
2. **`SKILL.md`** — front matter for using this folder as an Agent Skill in Claude Code or elsewhere.
3. **`preview/`** — open any `.html` here to see a single foundation card (color palette, type spec, component cluster). They populate the Design System tab.
4. **`ui_kits/admin/index.html`** — a hi-fi rendition of an admin product surface using only system components. Mine this for layout patterns.

When designing new surfaces:
- Pick a brand (Suntel, bNow, BEasy, bCoffee). Use that as your accent.
- Default everything else to neutrals.
- Use Mona Sans for big numbers and section headings; Inter for everything functional.
- Lean on `--shadow-lg` for cards, no shadow for buttons.
- Sentence case, second person, no emoji.
