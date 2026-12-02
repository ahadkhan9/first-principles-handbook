# Agent & Reviewer Instructions (`AGENTS.md`)

> Read this file first before reviewing, critiquing, or implementing anything in `first-principles-handbook`.

---

## 1. Current State of This Repository

This repository is currently a **Markdown-only specification and architectural blueprint**. There is intentionally no application code (`package.json`, Astro templates, CSS, or Python scripts) yet. The goal of this phase is to allow the author to clone this repo on another machine and pressure-test every decision—tone, curriculum ordering, 2-YOE depth calibration, visual system, SVG diagram primitives, and technical stack—using multiple code and reasoning models before writing implementation code.

Do **not** scaffold application code unless the user explicitly asks to move from specification review into Phase 1 implementation.

---

## 2. Non-Negotiable Product & Design Constraints

Any review, critique, or future implementation MUST respect these constraints:

1. **Public Engineering Handbook (`docs.ahad.works`):**
   - Public-facing, portfolio-grade technical documentation site for **Ahad Ahmad Khan** (sibling to `ahad.works` and `meridian.ahad.works`).
   - Never include private phone numbers, internal company secrets, client data, or private interview-prep notes.
2. **Calibrated for ~2 Years of Experience (No Senior/Staff Rabbit Holes):**
   - Start from true foundations (Python classes/`self`/inheritance, HTTP `GET`/`POST`, relational tables, Git snapshots) without assuming unspoken background.
   - Go deep enough to understand production failure modes and defend every claim on the author's Nov 29, 2026 resume.
   - Stop explicitly before Staff/Principal/PhD minutiae (e.g., Paxos/Raft proofs, WAL binary byte layouts, CPython bytecode evaluator C macros, kernel eBPF hooks).
3. **Warm Anthropic-Inspired Light & Dark Theme:**
   - Preserve the warm ivory (`#FAF9F5`) light palette and warm charcoal (`#151513` / `#161614` / `#111110`) dark palette with terracotta clay (`#D97757` / `#E08567`), sage olive (`#788C5D` / `#93A976`), rust (`#B04A3F` / `#D46D62`), and muted sky (`#5A7D9A` / `#86ACC9`) from the author's existing `first-principles-guide` aesthetic.
   - Do **not** replace this palette with cold generic corporate blue, neon accents, or pure `#000000` / `#FFFFFF` high-glare contrast.
4. **ADHD-Friendly Through Calm Restraint, Never Gimmicks:**
   - Centered `~700px` reading column (`68ch–72ch` measure), 2–4 sentence paragraphs, top mental-model TL;DR, Focus Mode (`F`), "Continue reading" state, `⌘K` instant search, and `<details>` progressive disclosure.
   - **No diagram spam:** Maximum **2–4 purposeful SVG diagrams per guide**, never stacked back-to-back. Simpler comparisons stay in typographic HTML blocks (`:::compare`, `:::pairs`, ```` ```wire ````, tables).
   - **No noisy gamification:** No XP counters, streaks, confetti, or fake interactive emulators/sliders.
5. **Authentic Master-Writer Voice & Hard Bans:**
   - Model the voice on **Luciano Ramalho**, **Percival & Gregory**, **Martin Kleppmann**, **Dan Abramov**, **Julia Evans**, and **Bob Nystrom**: calm, peer-to-peer, failure-first, concrete, zero condescension.
   - Hard-ban filler and AI-slop words (`simply`, `obviously`, `basically`, `just`, `magic`, `seamless`, `unlock`, `game-changing`, `delve`, `tapestry`) and cartoon analogies (restaurant waiters, post offices, librarians).
6. **Impeccable Read-Mode Standards:**
   - Content-first typography, generous spacing above headings, `tabular-nums` on kickers and tables, dark-mode perceptual compensation (slightly looser line height and tracking), full keyboard accessibility, and zero horizontal overflow on mobile.

---

## 3. How to Critique or Extend This Blueprint

When asked to review this repository:
- Check for **missing foundational bridges** (e.g., is a concept used in Layer 5/6 explained cleanly in Layer 0–3?).
- Flag **depth drift** in [`04-curriculum/01-master-curriculum-map.md`](04-curriculum/01-master-curriculum-map.md) — both places that are too shallow (hand-wavy) and places that slip into 6-YOE Staff territory.
- Audit **interconnectivity** — verify that prerequisites, inline links, and the running **Document Review Service** reference system reinforce each other without forcing readers to jump across 5 tabs just to understand one paragraph.
- Validate the **pictorial SVG specs** in [`03-design-and-diagrams/02-pictorial-svg-diagram-spec.md`](03-design-and-diagrams/02-pictorial-svg-diagram-spec.md) for visual clarity, dark-mode contrast, and bounding-box safety.
