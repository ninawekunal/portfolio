# DESIGN.md

Design rules for the portfolio site.
Read this before any UI change, and match what the code already does.
Source of truth: `src/theme.ts`, `src/app/globals.css`, `src/lib/typography.ts`, `src/app/layout.tsx`, `src/components/SiteTiles.tsx`.

## Character

A calm, warm, paper-like site for recruiters and hiring managers.
Light mode only.
Ink-blue text on cream, with a burnt-orange accent and a teal second accent.
Metrics read as data (monospace), and prose reads as prose.

## Color

Defined in the MUI theme (`src/theme.ts`).
Use theme tokens (`primary.main`, `text.secondary`) in new code where you can.

| Role | Value | Use |
| --- | --- | --- |
| Ink | `#132433` | Body text, nav, dark buttons, borders at low alpha |
| Text secondary | ink at 72% alpha | Supporting copy |
| Background default | `#f6f2ea` | Page |
| Background paper | `#fffdf8` | Cards, panels |
| Nav surface | `#fffaf2` at 92% | Sticky app bar |
| Primary | `#c75b1e` (light `#f0b07b`, dark `#85340d`) | Accent, selection tint, key actions |
| Secondary | `#0f6b62` (light `#5da59e`, dark `#0a4741`) | Second accent |
| Info | `#285873` (dark `#17344d`) | Cool accent, scrollbar |
| Success / warning | `#2f7a49` / `#9b5d08` | Status only |

- Borders and dividers are ink at 8% to 10% alpha: `alpha("#132433", 0.08)`.
- Do not introduce new hex values without a reason.
  `#132433` is hard-coded as `INK` in several components, so keep that constant in step with the theme.
- Page background is a cream gradient with soft orange and blue glows (`globals.css`).
  `main` adds a faint 48px grid and three radial glows.
  Keep both subtle.

## Typography

Three Google fonts, loaded in `layout.tsx` and exposed as CSS variables.

| Variable | Font | Weights | Use |
| --- | --- | --- | --- |
| `--font-body` | IBM Plex Sans | 400, 600, 700 | Body and UI |
| `--font-display` | Space Grotesk | 700 | h1 to h5 |
| `--font-numeric` | IBM Plex Mono | 500, 600 | Every metric |

- Headings are bold with tight tracking (h1 `-0.04em`, h2 `-0.03em`, h3 and h4 `-0.02em`).
- Buttons are not uppercased and use weight 600.
- Every number that is a metric uses `numericSx` from `src/lib/typography.ts` (monospace, tabular digits).
  Do not restyle metrics by hand.
- Section titles: h2 at about `2rem` on desktop and `1.6rem` on mobile.
  Body copy: `0.98rem` to `1.02rem` at line-height about 1.68.
- `subtitle1`, `subtitle2` and `overline` render as `p` or `span`, not headings.
  Real headings must pass `component="h2"` to `"h4"` so the document outline stays in order.
  There is one `h1` per page.
- Use `textWrap: "balance"` on short centered headlines.
- Font payload is deliberately six files.
  Do not add a family or weight without removing one.

## Shape, depth and spacing

- Base radius is 4px.
  Buttons and chips are pills (`borderRadius: 999`).
  Cards use larger radii (10px to 20px, `FlipCard` faces use 10px).
- Paper has a 1px low-alpha ink border and one soft shadow: `0 18px 44px -28px` at 20% ink.
  No MUI elevation, no heavy shadows (`disableElevation` is on for buttons, and `AppBar` has no shadow).
- Page container is `Container maxWidth="lg"` with vertical padding `{ xs: 4, md: 6 }`.
- Section rhythm is `py: { xs: 3.5, md: 5 }`, with a `Divider` above each section.
- Card grids (`TileGrid`) use 1 column on phones, 2 at `sm`, 3 at `md`, with gaps `{ xs: 2.5, md: 3 }`.

## Layout and components

Build pages from the shared pieces before writing new ones:

- `PageShell`, `TileSection`, `TileGrid`, `DarkButton` in `SiteTiles.tsx`.
- `SectionHeading` for a page title and intro.
- `SiteNav`: sticky bar with the name on the left, text links on the right, and a page picker menu on phones (`md` breakpoint).
- `FlipCard`: tap-to-flip card with a front and a back.
  The card itself never navigates; only the links on its back do.
  The date sits beside the logo, and wraps under it when both do not fit.
  The face being hidden is set to `visibility: hidden` at the halfway point, because Safari ignores `backface-visibility` on nested layers.
  Do not remove that.
- `RichText`: renders copy with `[[glossary-id]]` markers from `src/data/glossary.ts`.
  Use it instead of hand-written links in data.
- Use MUI components (`Box`, `Stack`, `Typography`, `Button`) with the `sx` prop.
  Do not use raw `<div>`, `<span>` or `<button>`.
- Responsive values use MUI breakpoint objects (`{ xs: ..., md: ... }`), mobile first.

## Motion and accessibility

- Motion is short and functional (card flip is 520ms).
  Every transition has a `prefers-reduced-motion: reduce` override that turns it off.
- Icon-only buttons need an `aria-label`.
  Nav links set `aria-current="page"` on the active route.
- Links that open a new tab use `target="_blank" rel="noreferrer"`.
- Keep contrast at AA or better.
  Ink on cream is fine.
  Do not put `primary.light` text on a light surface.

## Assets

- Static files in `public/` must be referenced through `withBasePath()` (`src/lib/assetPath.ts`), or they will 404 on GitHub Pages.
- Images are unoptimized (static export), so size files before adding them.
- Technology and company icons live in `public/brand-icons/` and `public/logos/`.

## Do not

- Do not add dark mode, a second theme, or a new UI library.
- Do not link to private repos (omit `repoUrl`).
- Do not hand-style a metric, a heading or a card that an existing component already covers.
