# Skill Reference: `impeccable` (Read Mode & Craft Floor)

> Distilled reference of the `impeccable` design standards (`mode-read.md`, `typeset.md`, `layout.md`, `craft-floor.md`) applied to this documentation handbook.

---

## 1. Surface Mode: `Read`

In `impeccable`, every surface is classified by what visitor success looks like:
- **Read Mode:** *"The visitor understands something. Structure for comprehension, then make the reading experience worth staying in."*
- **Core Law:** **"The world owns the frame and serves the column."**
  - **The Frame** (masthead, sidebar tree, reading progress hairline, chapter openers, code/callout/diagram framing) commits cleanly to a distinct editorial aesthetic.
  - **The Reading Column** stays completely unencumbered: calm ground, clear contrast, `60–75ch` measure, zero background noise behind running text.
  - **Code-Led Path:** Read-mode documents are designed directly in code/tokens rather than static mockups.
  - **No Tool-Costume Clichés:** Draw from reference books, technical manuals, and field guides—never fake IDE windows or control-panel chrome around articles.

---

## 2. Typography Rules (`typeset.md` + `craft-floor.md`)

1. **Measure & Scale:**
   - Body text `>= 1rem` (`16px`; handbook uses `16.5px` desktop / `16px` mobile).
   - Prose width strictly within **`60–75ch`** (`68ch–72ch` target).
   - Headings use `text-wrap: balance`; paragraphs use `text-wrap: pretty`.
2. **Dark-Mode Perceptual Compensation:**
   - Light ink on dark backgrounds exhibits slight halation. Compensate across 3 axes in `[data-theme="dark"]`:
     - Slightly looser `line-height` (`1.70` light → `1.76` dark)
     - Slight `letter-spacing` lift (`+0.005em` to `+0.008em`)
     - High-comfort warm off-white ink (`#D9D6CE` prose / `#F4F2EA` headings on `#141412` ground) rather than harsh `#FFFFFF` on `#000000`.
3. **Spacing & Rhythm:**
   - More vertical space **above** a heading than **below** it so headings bind visually to the prose they introduce.
   - Use paragraph spacing **only** (never combine paragraph bottom margin + first-line indent).
   - Apply `font-variant-numeric: tabular-nums` on section numbers, metrics, tables, and line numbers.
4. **Monospace Discipline:**
   - Reserve monospace (`JetBrains Mono`) for code, wire traces, CLI flags, API identifiers, table metadata, and sequential indices—never running prose.

---

## 3. Craft Floor Checks & Bans (`craft-floor.md`)

1. **Accessibility & Contrast:**
   - Body and placeholder text `>= 4.5:1` contrast; large text `>= 3:1`.
   - On colored/tinted callout surfaces, tint secondary text from that hue (e.g., `--olive-tx`, `--rust-tx`)—never generic gray.
   - Theme native browser surfaces (`::selection`, caret, scrollbars, `:focus-visible` ring, underline offset) from the palette.
2. **Elevation Discipline:**
   - Declare elevation once (`1px` hairline border **or** soft offset shadow—never heavy `border + large shadow`).
   - Avoid card-in-card nesting; use whitespace and `1px` hairline dividers to group related items.
   - **Callout Borders:** Prefer a full subtle border + surface tint + leading label/icon rather than a heavy one-sided bar on a rounded box (`craft-floor.md` ban on one-sided rounded box bars).
3. **SVG & Visual Discipline:**
   - Crisp **geometric vector SVGs** (architecture, memory layouts, trees, state machines, wire diagrams) are first-class media.
   - Never use fake hand-drawn wobble (`feTurbulence` grain, `loose-sketch` / `doodle` styles) or emoji standing in for icons.
   - Keep icons uniform in stroke weight (`1.5px` Lucide or matching inline SVG).
4. **Layout & Responsiveness:**
   - Collapse desktop 3-zone layout cleanly (`sidebar` → slide-over drawer at `<= 1024px`; right TOC → inline `<details>` disclosure at `<= 1200px`), preserving DOM = keyboard = visual order.
   - Contain wide tables and code blocks inside `overflow-x: auto` wrappers so mobile pages have zero horizontal scroll.
   - Ensure `scroll-margin-top` clears the sticky header on all hash anchors.
