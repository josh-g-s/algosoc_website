# AlgoSoc Brand Guidelines

Source of truth for colours and typography. CSS custom properties are defined in `src/styles/globals.css`. A visual preview is at `/brand`.

## Rules

- Never hardcode hex colour values in components. Use Tailwind tokens (e.g. `bg-brand-primary`, `text-brand-accent`).
- To change a colour, edit `src/styles/globals.css` and rebuild.

## Colours

### Core (Algothon look, 30 Nov 2026 restyle)

The whole site follows the Algothon design pack: deep purple, white ink, square corners, hairline dividers, white square buttons with purple text, mono uppercase labels, grayscale photos that return to colour on hover (`.photo`).

| Token | Value | Usage |
|-------|-------|-------|
| `brand-primary` | `#331496` | Page background, text on white buttons |
| `brand-slate` | `#2C1185` | Alternate section background, gradient endpoint |
| `brand-accent` | `#FFFFFF` | Buttons, labels, links |
| `brand-highlight` | `#FFFFFF` | Data highlights |
| `brand-surface` | `#2C1185` | Section backgrounds |
| `brand-muted` | white at 50% | Tertiary text, not for small text (4.07:1 on purple) |
| `brand-foreground` | `#FFFFFF` | Primary text |
| `brand-foreground-muted` | white at 72% | Secondary text |

White on `#331496` is 12.5:1. Corners are square: `--radius-*` tokens are 0 (`rounded-full` is kept only for avatars and carousel dots).

### Purple Accent (brand page only)

| Token | Hex |
|-------|-----|
| `brand-purple` | `#6B46C1` |
| `brand-purple-dark` | `#553C9A` |
| `brand-purple-light` | `#8B5CF6` |

### Women in Trading (`/wit`)

`BaseLayout` sets `data-theme="wit"` on the body for `/wit`. `globals.css` redefines the core tokens under `body[data-theme="wit"]`, so the header and footer follow too. Tokens are plain `@theme` (not `inline`) so this works.

| Token | Hex | Usage |
|-------|-----|-------|
| `brand-wit-green` | `#287447` | Page background |
| `brand-wit-sage` | `#D5DCC8` | Accent: headings, buttons, borders |
| `brand-wit-mid` | `#7F8F79` | Card fills (at 30%) |

White stays as the neutral text colour; on /wit secondary text is white at 94% (4.5:1 or better on green and on the mid/30 cards). Contrast: white on green 5.7:1; green on sage 4.05:1 (below 4.5 AA for small text, used for the buttons; a palette limit); mid on green 1.7:1 (fills only, never text).

## Typography

| Role | Font | CSS Variable | Applies to |
|------|------|-------------|------------|
| Display and body | Inter Tight (100-900, plus italic) | `--font-display`, `--font-sans` | Everything; `h1`/`h2` at 800 with tight negative tracking |
| Labels | JetBrains Mono | `--font-mono` | Uppercase labels (`font-mono label`), code |

All are self-hosted (latin and latin-ext subsets, variable woff2, SIL OFL 1.1) in `public/fonts/`, declared with `@font-face` and `font-display: swap` in `globals.css`, and the latin files are preloaded in `BaseLayout.astro` (latin-ext loads on demand through unicode-range). Licence texts sit beside the files. The filenames carry the upstream version, so a font update means a new filename (the files are served with the long immutable cache).
