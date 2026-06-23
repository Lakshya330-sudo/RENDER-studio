# Design System

> Premium AI content services. One accent. Zero compromise.

---

## Contents

1. [Philosophy](#philosophy)
2. [Color](#color)
3. [Typography](#typography)
4. [Spacing & Layout](#spacing--layout)
5. [Cards & Surfaces](#cards--surfaces)
6. [Texture & Background](#texture--background)
7. [Light Mode / Dark Mode](#light-mode--dark-mode)
8. [Components](#components)
9. [Do / Don't](#do--dont)

---

## Philosophy

This system is built around one idea: **premium restraint**. Everything unnecessary is removed. What remains is given space, weight, and intention.

- One accent colour. One. Not two, not "orange + a soft orange for hover." Orange.
- Black and off-white carry the layout. Orange earns its appearances.
- Cards feel like physical objects — they have shadow you can almost feel.
- The dotted background is a material texture, not a decoration. It grounds the page.

---

## Color

### Light Mode

| Token | Hex | Usage |
|---|---|---|
| `--paper` | `#F5F2ED` | Page background |
| `--surface` | `#FFFFFF` | Card background |
| `--ink` | `#111111` | Primary text, borders, shadows |
| `--ink-muted` | `#555555` | Secondary text, captions |
| `--orange` | `#E85D00` | Accent — CTAs, highlights, hover states, tags |
| `--orange-dim` | `#C44E00` | Orange pressed / dark mode only |

### Dark Mode

| Token | Hex | Usage |
|---|---|---|
| `--paper` | `#141210` | Page background |
| `--surface` | `#1E1B18` | Card background |
| `--ink` | `#F0EDE8` | Primary text |
| `--ink-muted` | `#999693` | Secondary text |
| `--orange` | `#F07030` | Accent (slightly lightened for dark) |

### Rules

- **Never** use orange for body text.
- **Never** pair orange background with orange text.
- Use `--ink` for all borders and shadows — no grey borders, no `rgba` softness. Hard edges.
- Orange appears on: primary buttons, active tags, hover underlines, highlight marks, the mode toggle icon.

---

## Typography

### Typefaces

| Role | Family | Notes |
|---|---|---|
| Display / Heading | **Playfair Display** | Bold (700, 900). Serif with high contrast. Used for H1–H3 only. |
| Body / UI | **Inter** | Regular (400), Medium (500), SemiBold (600). All captions, labels, body copy. |

```css
/* Google Fonts import */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Inter:wght@400;500;600&display=swap');
```

### Type Scale

| Name | Size | Font | Weight | Line Height |
|---|---|---|---|---|
| `display` | 56px | Playfair Display | 900 | 1.1 |
| `h1` | 40px | Playfair Display | 700 | 1.15 |
| `h2` | 28px | Playfair Display | 700 | 1.25 |
| `h3` | 20px | Inter | 600 | 1.3 |
| `body` | 16px | Inter | 400 | 1.65 |
| `small` | 13px | Inter | 500 | 1.5 |
| `label` | 11px | Inter | 600 | 1.4 (uppercase, 0.08em tracking) |

### Rules

- **Headings** (Playfair Display) are for titles and section labels only — never for UI controls or body text.
- **Never** use font-weight below 400 in Inter.
- `label` text is always uppercase with letter-spacing.
- Avoid italic anywhere in the UI. Playfair italic is reserved for editorial pull-quotes only.

---

## Spacing & Layout

### Grid

- Max content width: **1120px**
- Outer horizontal padding: **48px** desktop / **24px** mobile
- Column gap: **24px**
- Section vertical gap: **80px**

### Spacing Scale

| Token | Value |
|---|---|
| `--space-xs` | 8px |
| `--space-sm` | 16px |
| `--space-md` | 24px |
| `--space-lg` | 40px |
| `--space-xl` | 64px |
| `--space-2xl` | 96px |

### Rules

- Cards have **32px internal padding minimum**. Never go below this.
- Section headings have **16px** space below them before the body text, **40px** above.
- "Breathing room" is not optional — when in doubt, add more space.

---

## Cards & Surfaces

The card is the signature element of this system. It should feel like it has **physical mass**.

### Card Style

```css
.card {
  background: var(--surface);
  border: 2px solid var(--ink);
  box-shadow: 6px 6px 0px var(--ink);
  padding: 32px;
  border-radius: 0;
}
```

### Hover State

```css
.card:hover {
  transform: translate(-2px, -2px);
  box-shadow: 8px 8px 0px var(--ink);
}
```

> The shadow offset increases on hover. The card "lifts." No blur, no opacity — the shadow stays hard.

### Variants

| Variant | Modifier |
|---|---|
| Default | `6px 6px 0px var(--ink)` |
| Elevated | `8px 8px 0px var(--ink)` |
| Subtle | `4px 4px 0px var(--ink)` (used for inner/nested surfaces) |
| Orange accent | `6px 6px 0px var(--orange)` (used for featured or CTA cards) |

### Rules

- Border radius is **always 0**. No rounding. This system is architectural, not bubbly.
- Shadow is always **solid, offset, no blur, no spread**. Never `box-shadow: 0 4px 12px rgba(...)`.
- Never use elevation via opacity or colour lightening — use shadow offset.

---

## Texture & Background

The page background is off-white paper with a faint, regular dot grid. This is applied as an SVG `background-image`.

```css
body {
  background-color: var(--paper);
  background-image: radial-gradient(circle, var(--ink) 1px, transparent 1px);
  background-size: 24px 24px;
  background-attachment: fixed;
}
```

Dot opacity: the dots use `var(--ink)` but are barely visible — adjust with opacity on the pseudo-element if needed (typically `0.06` opacity in light mode, `0.10` in dark mode).

### Rules

- Dots are ambient — if they compete with content, they're too loud. Reduce opacity.
- Cards sit on top of the texture and block it (they have a solid background).
- Never add the texture to card surfaces — paper texture is for the page only.

---

## Light Mode / Dark Mode

Both modes preserve the same design language. Dark mode is not an inversion — it's a recolour.

### Toggle Implementation

```html
<button id="mode-toggle" aria-label="Toggle dark mode">
  <!-- Sun icon in dark mode, Moon icon in light mode -->
</button>
```

```javascript
const toggle = document.getElementById('mode-toggle');
toggle.addEventListener('click', () => {
  document.documentElement.classList.toggle('dark');
  localStorage.setItem('mode', document.documentElement.classList.contains('dark') ? 'dark' : 'light');
});

// On load
if (localStorage.getItem('mode') === 'dark' ||
    (!localStorage.getItem('mode') && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
  document.documentElement.classList.add('dark');
}
```

```css
:root {
  --paper: #F5F2ED;
  --surface: #FFFFFF;
  --ink: #111111;
  --ink-muted: #555555;
  --orange: #E85D00;
}

html.dark {
  --paper: #141210;
  --surface: #1E1B18;
  --ink: #F0EDE8;
  --ink-muted: #999693;
  --orange: #F07030;
}
```

### Rules

- The toggle sits in the top-right of the nav. Icon only — no label.
- Toggle icon colour is always `--orange` regardless of mode.
- Respect `prefers-color-scheme` as the default before any user interaction.
- Persist preference to `localStorage`.

---

## Components

### Primary Button

```css
.btn-primary {
  background: var(--orange);
  color: #FFFFFF;
  border: 2px solid var(--ink);
  box-shadow: 4px 4px 0px var(--ink);
  padding: 12px 24px;
  font-family: Inter;
  font-weight: 600;
  font-size: 14px;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  border-radius: 0;
  cursor: pointer;
}

.btn-primary:hover {
  transform: translate(-2px, -2px);
  box-shadow: 6px 6px 0px var(--ink);
}

.btn-primary:active {
  transform: translate(2px, 2px);
  box-shadow: 2px 2px 0px var(--ink);
}
```

### Secondary Button

```css
.btn-secondary {
  background: transparent;
  color: var(--ink);
  border: 2px solid var(--ink);
  box-shadow: 4px 4px 0px var(--ink);
  /* same padding, font as primary */
}

.btn-secondary:hover {
  background: var(--ink);
  color: var(--paper);
}
```

### Tag / Badge

```css
.tag {
  display: inline-block;
  padding: 4px 10px;
  border: 1.5px solid var(--ink);
  font-family: Inter;
  font-weight: 600;
  font-size: 11px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  border-radius: 0;
}

.tag.active {
  background: var(--orange);
  color: #FFFFFF;
  border-color: var(--orange);
}
```

### Divider

```css
hr {
  border: none;
  border-top: 2px solid var(--ink);
  margin: var(--space-lg) 0;
}
```

No soft grey hairlines. The divider is the same weight as card borders.

---

## Do / Don't

### ✓ Do

- Use Playfair Display for all H1–H2 headings, every time.
- Use `--orange` for the single action you most want the user to take on any screen.
- Give cards room — pad generously and space sections widely.
- Keep the hard shadow consistent — all interactive cards, all buttons.
- Respect the dot texture as ambient. It should feel like paper, not wallpaper.
- Use dark mode tokens exactly — never manually darken light-mode values.

### ✗ Don't

- Don't add a second accent colour — not teal, not gold, not a "soft orange."
- Don't round card corners — not even `border-radius: 4px`.
- Don't use `box-shadow` with blur radius — shadows here are architectural, not atmospheric.
- Don't set headings in Inter or body text in Playfair Display.
- Don't use orange for decorative elements — it must always signal action or focus.
- Don't skip the border on cards — the hard outline is what makes the shadow read as offset.

---

*Last updated: June 2026*
