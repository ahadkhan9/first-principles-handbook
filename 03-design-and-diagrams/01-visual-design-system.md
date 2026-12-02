# Visual Design System (`docs.ahad.works`)

> **Aesthetic Direction:** Warm Anthropic-inspired editorial paper in Light mode and the author's signature warm-charcoal dark palette in Dark mode—paired with the calm, hairline-ruled Read-mode discipline of `ahad.works`. Zero clutter, zero neon, zero decorative card-in-card nesting.

---

## 1. Color Tokens (Exact Light & Dark System)

Every component, code block, callout, and SVG diagram pulls exclusively from these semantic CSS custom properties so switching Light ↔ Dark requires zero JS re-renders on static elements.

### Light Theme (`:root`, `[data-theme="light"]` — Warm Ivory Paper)

| Token | Hex | Role |
|---|---|---|
| `--bg` (`--ivory`) | `#FAF9F5` | Primary page canvas |
| `--surface` (`--paper`) | `#FFFFFF` | Elevated reading cards, SVG figures, code frames |
| `--surface-subtle` (`--g50`) | `#F7F6F1` | Subtle hover surface, alternate table rows |
| `--surface-elevated` (`--g100`) | `#F0EEE6` | TL;DR box, code-card header, inline code, active TOC bg |
| `--border` (`--g200`) | `#E6E3DA` | Hairline dividers, section rules, table cell rules |
| `--border-strong` (`--g300`) | `#D1CFC5` | Card/figure/input borders, button outlines |
| `--text-muted` (`--g500`) | `#87867F` | Eyebrow kickers, captions, metadata, wire annotations |
| `--text` (`--g700`) | `#3D3D3A` | Primary body prose |
| `--text-strong` (`--slate`) | `#141413` | `h1`–`h3` headings, bold text, code ink |
| `--clay` | `#D97757` | Primary warm terracotta accent, active TOC bar, `h1 em`, progress hairline |
| `--clay-d` | `#B85C3E` | Inline link ink & hover accent (WCAG AA compliant on `#FAF9F5` & `#FFFFFF`) |
| `--clay-bg` | `#FDF3EE` | Warm terracotta callout/badge tint |
| `--olive` / `--olive-bg` / `--olive-tx` | `#788C5D` / `#EFF5EB` / `#355427` | Tip callout, healthy state, `[yes]` badge |
| `--rust` / `--rust-bg` / `--rust-tx` | `#B04A3F` / `#FDECEB` / `#8F2D23` | Warning callout, failure/drop state, `[no]` badge |
| `--sky` / `--sky-bg` | `#5A7D9A` / `#EEF4F8` | Storage/database/cloud secondary diagram track |
| `--oat` | `#E3DACC` | Neutral warm diagram lane/panel fill |
| `--amber-bg` / `--amber-tx` | `#FFF6E6` / `#8F5200` | Conditional / `[mid]` badge |
| `--ring` | `rgba(217, 119, 87, 0.35)` | Keyboard `:focus-visible` ring |

### Dark Theme (`[data-theme="dark"]` — Warm Charcoal Editorial)

Blends the warm charcoal depths of `python-async-first-principles.html` (`#111110`–`#151513` ground) with the contrast-verified `editorial.css` accent tokens so long reading sessions never strain the eyes:

| Token | Hex | Role |
|---|---|---|
| `--bg` (`--ivory`) | `#141412` | Calm warm charcoal page ground (never pure `#000000`) |
| `--surface` (`--paper`) | `#1C1C19` | Figures, code cards, sidebar panels |
| `--surface-subtle` (`--g50`) | `#21211D` | Subtle hover & diagram muted fill |
| `--surface-elevated` (`--g100`) | `#272622` | Code headers, TL;DR box, inline code, active TOC bg |
| `--border` (`--g200`) | `#302F2A` | Hairline rules, table borders, wire annotation rails |
| `--border-strong` (`--g300`) | `#3E3D36` | Card/figure/button borders |
| `--text-muted` (`--g500`) | `#9C9A90` | Metadata, captions, wire annotations |
| `--text` (`--g700`) | `#D9D6CE` | Primary body prose (high comfort without glare) |
| `--text-strong` (`--slate`) | `#F4F2EA` | Headings, bold emphasis, strong code tokens |
| `--clay` | `#E08567` | Primary warm terracotta accent & active indicators |
| `--clay-d` | `#EC9C82` | Lightened link ink for crisp contrast on `#141412` / `#1C1C19` |
| `--clay-bg` | `#2E221D` | Terracotta surface tint |
| `--olive` / `--olive-bg` / `--olive-tx` | `#93A976` / `#20291D` / `#B2CC95` | Tip callout, valid state, `[yes]` badge |
| `--rust` / `--rust-bg` / `--rust-tx` | `#D46D62` / `#301F1D` / `#F0988E` | Warn callout, error/drop state, `[no]` badge |
| `--sky` / `--sky-bg` | `#86ACC9` / `#1D2730` | Database/storage/cloud secondary diagram track |
| `--oat` | `#332F28` | Neutral diagram panel fill |
| `--amber-bg` / `--amber-tx` | `#2E2618` / `#E6B56A` | Conditional / `[mid]` badge |
| `--ring` | `rgba(224, 133, 103, 0.45)` | Keyboard `:focus-visible` ring |

*(Note: Default theme resolves `localStorage.getItem("docs.theme")` → `"system"` → `prefers-color-scheme` via an inline blocking `<head>` script so there is **zero white flash** on page load.)*

---

## 2. Typography & Dark-Mode Perceptual Compensation

- **Font Families** (matching `ahad.works` & `editorial.css`, self-hosted or `font-display: swap` with metric fallbacks):
  - `--serif`: `'Newsreader', ui-serif, Georgia, "Times New Roman", serif`
  - `--sans`: `'IBM Plex Sans', system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`
  - `--mono`: `'JetBrains Mono', ui-monospace, "SF Mono", Menlo, Monaco, Consolas, monospace`
- **Type Scale & Measure:**
  - Body prose: `16.5px` (`1.03125rem`) desktop / `16px` mobile; `max-width: 70ch` (~`680px–720px`) reading column.
  - `h1`: `clamp(32px, 4vw, 44px)`, weight `500`, `line-height: 1.12`, `letter-spacing: -0.02em`, `text-wrap: balance`; `h1 em` styled italic in `var(--clay)`.
  - `h2`: `26px`, weight `500`, `line-height: 1.22`, `letter-spacing: -0.012em`, `margin-top: 48px; margin-bottom: 16px` (stronger top space so headings bind to their following prose), preceded by a hairline top rule + `01 · KICKER` in `11px` uppercase `var(--mono)` `var(--clay)`.
  - `h3`: `20px`, weight `500`, `line-height: 1.3`, `margin: 28px 0 10px`.
  - Body paragraphs: `text-wrap: pretty`, `margin-bottom: 16px` (never combine paragraph gap with `text-indent`).
  - `tabular-nums`: Applied to all `01 ·` section numbers, table metrics, read times, and line numbers.
- **Dark-Mode Perceptual Compensation:**
  - Light mode prose: `line-height: 1.70`, `letter-spacing: 0`.
  - Dark mode (`[data-theme="dark"] .prose`): `line-height: 1.76`, `letter-spacing: 0.006em` to reduce halation of light text on dark charcoal over long reading sessions.

---

## 3. Layout Geometry & Reading Shell

### Desktop 3-Zone Handbook Topology (`max-width: 1320px`, centered)
1. **Minimal Sticky Masthead (`56px` height):**
   - Left: Mobile menu button (`< 1024px`) · Wordmark `docs.ahad.works` (`ahad.works / docs` style)
   - Right: `⌘K` Search trigger · **Focus Mode (`F`)** toggle · **Theme** toggle (`Auto / Light / Dark`) · quiet `ahad.works ↗` outbound link.
2. **Left Navigation Rail (`250px`, sticky):**
   - Top links: `Overview` (`/`), `Reading Trails` (`/trails`), `Glossary` (`/glossary`).
   - **7 Collapsible Layer Groups** (`Layer 0` through `Layer 6`) — **only the active guide's Layer expands by default** to prevent sidebar overwhelm; other layers open cleanly on click.
3. **Center Reading Column (`minmax(0, 720px)` centered):**
   - Breadcrumb (`Layer N · Title`) → Prerequisites Strip (`Builds on: ...`) → Editorial Header (`eyebrow`, `h1`, `lede`, metadata) → Top `:::tldr` + Copy Cheat Sheet button → Article Body (`68ch–72ch`) → Bottom *"Where This Connects Next"* (`Prev` / `Next in Layer` / `Next in Trail`).
4. **Right "On This Page" TOC Rail (`210px`, sticky, `>= 1200px`):**
   - Clean hairline left indicator (`border-left: 2px solid var(--clay)` on active section via `IntersectionObserver`), numbered `01..07`. No heavy box borders.
   - Collapses into a clean inline `<details>` `"In this guide"` disclosure below `1200px`.

### Focus Mode (`F`)
- Pressing `F` (when not in an input) or clicking `Focus` smoothly hides both the Left Navigation Rail and Right TOC Rail, centering the `720px` reading column cleanly in the viewport (`localStorage` persisted).
- Top `3px` hairline reading-progress bar (`var(--clay)` → `var(--olive)` subtle gradient or solid `var(--clay)`) tracks scroll progress quietly.

### Responsive & Accessibility Guardrails
- `scroll-margin-top: 76px` on all `section[id]` and `h2[id]`/`h3[id]` so hash links never hide under the sticky header.
- Touch targets `>= 40px` height in mobile drawer and controls.
- Wide tables (`.table-wrap`) and code blocks contain horizontal overflow internally (`overflow-x: auto`) so the viewport never scrolls horizontally.
- `@media (prefers-reduced-motion: reduce)` disables all transitions.
- Clean `@media print` styles hide masthead, sidebars, copy buttons, and progress bar.
