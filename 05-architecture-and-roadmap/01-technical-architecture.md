# Technical Architecture (`docs.ahad.works`)

> **Build Principle:** Pure static-first reading experience (**zero JS shipped for article prose or SVG diagrams**), instant `⌘K` search, strict build-time validation, and one-command deployment on Vercel.

---

## 1. Framework Choice: Astro Static SSG (Over Next.js)

| Criterion | Astro Static (`output: "static"`) | Next.js App Router |
|---|---|---|
| **Runtime JS for prose + SVGs** | **0 KB** (HTML + CSS only) | React hydration bundle even on static docs |
| **Native Markdown / Content Collections** | First-class typed `zod` schema + remark/rehype hooks | Requires extra MDX wiring (`next-mdx-remote` / `velite`) |
| **Search (`⌘K`)** | **Pagefind** indexes final HTML at build time (zero backend, chunked lazy load) | Needs custom JSON index or external service |
| **Interactive Enhancements** | Tiny targeted scripts/islands (`ThemeToggle`, `FocusMode`, `Copy`, `SearchModal`) | Full React tree |
| **Vercel Deployment** | Native static CDN output (`dist/`), sub-20s builds | Serverless/edge functions not needed for public docs |

**Verdict:** Use **Astro (Static SSG)** + **TypeScript** + **Pagefind** + **Vercel** (`docs.ahad.works`). Keep `ahad.works` (Next.js) and `Interview Coach` (Next.js private OS) focused on their own jobs while this public handbook stays blazing-fast and minimal.

---

## 2. Proposed Directory Tree (When Phase 1 Implementation Begins)

```text
first-principles-docs/
├── astro.config.mjs              # Static output, remark/rehype pipeline, sitemap
├── package.json                  # astro, pagefind, shiki, zod, unified/remark, vitest
├── tsconfig.json
├── CHARTER.md                    # Distilled editorial voice & 2-YOE depth rules
├── src/
│   ├── content.config.ts         # Typed Astro Content Collections (guides + glossary)
│   ├── content/
│   │   ├── glossary.md           # Single-source canonical definitions
│   │   └── guides/
│   │       ├── 00-python/        # Layer 0 (Guides 01–05)
│   │       ├── 01-http-fastapi/  # Layer 1 (Guides 06–09)
│   │       ├── 02-databases/     # Layer 2 (Guides 10–13)
│   │       ├── 03-auth-security/ # Layer 3 (Guides 14–15)
│   │       ├── 04-git-cicd-containers/ # Layer 4 (Guides 16–18)
│   │       ├── 05-gcp-infra/     # Layer 5 (Guides 19–23)
│   │       └── 06-ai-agents/     # Layer 6 (Guides 24–26)
│   ├── lib/
│   │   ├── remark-handbook.ts    # Custom plugin: ## Kicker | Title, :::containers, ```wire
│   │   ├── svg-diagrams/         # TypeScript 10-primitive pictorial SVG renderer
│   │   │   ├── index.ts
│   │   │   ├── tokens.ts         # CSS variable mappings + bounding math
│   │   │   ├── sequence.ts
│   │   │   ├── pipeline.ts
│   │   │   ├── lanes.ts          # Includes timeline mode
│   │   │   ├── concept-map.ts
│   │   │   ├── stack.ts
│   │   │   ├── memory-layout.ts  # New pictorial
│   │   │   ├── tree.ts           # New pictorial
│   │   │   ├── branch-flow.ts    # New pictorial
│   │   │   ├── state-machine.ts  # New pictorial
│   │   │   └── boundary-map.ts   # New pictorial + cylinder/pipe/bucket/shield glyphs
│   │   ├── curriculum.ts         # Layer metadata, Reading Trails A/B/C, prev/next resolver
│   │   └── audit.ts              # Build-time prose, link, SVG bounds, and cap checks
│   ├── styles/
│   │   ├── tokens.css            # Exact warm Anthropic Light & Dark tokens
│   │   ├── prose.css             # Typography, dark-mode compensation, tables, callouts
│   │   └── layout.css            # 3-zone shell, Focus Mode, print styles
│   ├── components/
│   │   ├── Masthead.astro        # Wordmark, ⌘K trigger, Focus (F), ThemeToggle, ahad.works ↗
│   │   ├── SidebarNav.astro      # 7 collapsible Layers (only active Layer open)
│   │   ├── TocRail.astro         # Sticky right "On this page" with scroll spy
│   │   ├── PrereqStrip.astro     # Top "Builds on" links + Cheat Sheet copy button
│   │   ├── ContinueCard.astro    # Client localStorage "Continue reading" card on home
│   │   ├── TrailFooter.astro     # Bottom "Next in Layer" + "Next in Trail"
│   │   └── SearchModal.astro     # ⌘K Pagefind UI dialog
│   ├── layouts/
│   │   └── GuideLayout.astro     # 3-zone reading layout + no-flash head script + progress bar
│   └── pages/
│       ├── index.astro           # Calm home: Continue Reading + 3 Trails + 7 Layers
│       ├── trails.astro          # Detailed Trail A / B / C roadmap page
│       ├── glossary.astro        # Canonical glossary & cross-references
│       └── guides/[slug].astro   # Individual guide renderer
└── tests/
    ├── svg-renderer.test.ts      # Vitest checks on all 10 SVG primitives + text bounds
    └── audit.test.ts             # Graph DAG, link integrity, and editorial lint tests
```

---

## 3. Build & Quality Pipeline

```text
pnpm build:
  1. astro check                  # TypeScript + Content Collection schema validation
  2. audit-handbook               # Verify prereq DAG, zero broken #anchors, <=4 SVGs/guide,
                                  # zero banned words, zero SVG text overflow
  3. astro build                  # Compile Markdown -> static HTML + inline theme-aware SVGs
  4. pagefind --site dist         # Generate static chunked search index into dist/pagefind/
```

- **Local Search in Dev:** Copy/symlink `dist/pagefind` or run a lightweight pre-dev build hook so `⌘K` works identically in `pnpm dev` and production.
- **Domain & Hosting:** Connect `ahadkhan9/first-principles-docs` to Vercel (`docs.ahad.works`), auto-deploying on pushes to `main`. Zero secrets or auth required because the handbook is intentionally public.
