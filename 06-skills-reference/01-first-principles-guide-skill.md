# Skill Reference: `first-principles-guide`

> Distilled reference of the existing `first-principles-guide` toolchain (tested in `/Users/ahadk9/Documents/first-principles-guide/`) so any model reviewing or extending this repo knows every baseline rule, diagram primitive, and audit check.

---

## 1. Core Pipeline (`build_html.py` + `diagrams.py` + `audit_html.py`)

In the original skill, a guide is authored as a compact Markdown file with YAML frontmatter and compiled into a self-contained single-file HTML document:

1. **Frontmatter:** `title` (supports `*italic*` terracotta highlights), `title_em`, `eyebrow`, `lede`, `description`, `date`, `kind`, `themes`, `topics`, `read_time`, `cheat_sheet`.
2. **Narrative Architecture:**
   - 6–7 sections (`## Kicker | Title {#id}`), ~1,500–2,400 words (`--editorial` mode).
   - 4-beat arc: Familiar Intuition → Concrete Failure Hook → Bare-Metal Mechanism → Earned Abstraction & Trade-Offs.
3. **Baseline Diagram Engine (`diagrams.py`, 5 Primitives):**
   - `sequence` (2–4 lanes, bands, drops, badges, pills)
   - `pipeline` (1–2 serpentine rows, optional `group` + right-hand `branches`)
   - `lanes` (horizontal protocol/execution tracks)
   - `concept-map` (2–3 side-by-side cards with items/code + arrows + `footer_note`)
   - `stack` (1–2 vertical layer columns with badges)
   - Fixed `viewBox="0 0 700 H"`, warm CSS variable tones (`neutral`, `muted`, `oat`, `clay`, `olive`, `rust`, `sky`, `amber`).
4. **Annotated Wire & Custom Containers:**
   - ```` ```wire Title ```` (two-column code + `# ` annotations; copy button strips annotations; HTTP verb/header/status highlighting).
   - `:::tldr`, `:::note` / `[warn]` / `[tip]`, `:::cards`, `:::pairs`, `:::compare`, `:::traces`, `:::steps`, `:::layers`.
   - Markdown pipe tables with `[yes:...]`, `[no:...]`, `[mid:...]`, `[neu:...]` pills.

---

## 2. Original Quality & Audit Gates (`audit_html.py`)

Every generated guide must pass automated structural and prose checks:
- **Zero external CDNs or broken asset links** (self-contained or self-hosted).
- **Unique IDs** across all `<section>` and `<svg>` elements; valid TOC `#anchor` resolution.
- **SVG Validation:** Valid XML, explicit `viewBox`, `role="img"`, `aria-label`, and **zero `<text>` overflow** outside enclosing `<rect>` shapes or the `700`-wide `viewBox`.
- **Table & Wire Safety:** Tables with `>= 4` columns get `.wide` horizontal scroll wrappers; `.wire-code` wraps cleanly on mobile.
- **Editorial Hygiene:**
  - Word count checked within target band (`1,500–2,400` words for standard guides).
  - Zero banned words (`simply`, `obviously`, `basically`, `just`, `magic`, `seamless`, `unlock`, `game-changing`, `in today's fast-paced`, `delve`, `tapestry`).
  - Zero banned analogies (`waiter`, `restaurant menu`).
  - Zero `&amp;` in `<h2>` headings; zero `TODO` / `TBD` placeholders; zero straight `'` inside `<meta description>`.
- **No JS Emulators (`--no-emulators`):** Rejects `<input type="range">`, `<canvas>`, `.quiz-card`, `.score-banner`, `.sim-panel`.

---

## 3. How `first-principles-handbook` Extends This Skill

While preserving 100% of the editorial rigor, wire blocks, `:::` containers, and warm Anthropic palette:
1. Upgrades from standalone isolated HTML files to an **interconnected Astro static handbook** with Layer navigation, Prerequisites, Canonical Glossary, Reading Trails, and `⌘K` Pagefind search.
2. Replaces Python HTML generation with a **native TypeScript remark/SVG pipeline** so diagrams and prose render directly in the shell (no iframes) and re-theme dynamically in Light/Dark mode.
3. Adds **5 geometric pictorial SVG primitives** (`memory-layout`, `tree`, `branch-flow`, `state-machine`, `boundary-map` + `timeline` axis mode on `lanes`) while capping diagrams at **2–4 per article**.
4. Calibrates every guide with an explicit **2-YOE Depth Ceiling (`:::stop-here`)** and optional **`:::predict`** micro-checks.
