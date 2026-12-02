# Problem Statement, Goals & ADHD-Centered Ergonomics

---

## 1. The Problem With Traditional Study & Docs Sites

Most developer notes fail for one of two opposite reasons:

1. **Fragmented Cheat Sheets & Dashboard Sprawl:** Tracking apps with 14 navigation tabs, dense metric cards, and dozens of floating tags create **executive-function paralysis** before you even start reading. You spend more energy deciding *what* to open than actually understanding a mechanism.
2. **Dry Reference Manuals or Senior-Only Rabbit Holes:** Official documentation assumes you already share its mental model, while deep academic/Staff-level blog posts bury a practical question under 4,000 words of edge-case minutiae.

Meanwhile, the author's existing first-principles HTML guides (`GCP Cloud Run`, `Database Indexing`, `REST APIs`, `AuthN/AuthZ`, `Python Async`) already proved what *does* work: **calm, warm typography + failure-first narrative + selective wire traces and crisp SVG diagrams**. What's missing is a dedicated, cohesive, interconnected **handbook** built around the author's real production stack from true foundations upward.

---

## 2. Core Goals

1. **Public Engineering Handbook (`docs.ahad.works`):**
   - A clean, standalone static documentation site deployed at `docs.ahad.works` (sibling to `ahad.works` and `meridian.ahad.works`).
   - Serves two purposes simultaneously:
     - **Personal First-Principles Brain:** One authoritative place to re-ground in Python, FastAPI, SQL, Auth, Git, Docker, GCP, and Agentic AI.
     - **Public Engineering Craft Artifact:** Demonstrates clear systems thinking and writing depth to hiring engineers and peers.
2. **Ground-Up + Interconnected Knowledge Graph:**
   - Start at true layer-zero mechanics (classes, inheritance, composition, HTTP verbs, relational tables, Git snapshots) and trace upward into distributed Cloud Run Jobs, Firestore leases, and Google ADK pipelines.
   - Connect chapters explicitly so every abstraction feels **earned**, never memorized.
3. **Calibrated for ~2 YOE:**
   - Deep enough to trace bytes, state, and failure modes at 3 AM or in a rigorous backend/AI interview.
   - Deliberately stops before Staff/Principal internals that create overwhelm without practical leverage at 2 YOE.

---

## 3. ADHD-Centered UX Principles (Balanced & Centered)

The author has self-diagnosed ADHD, which informs the ergonomics of both the **site UI** and the **prose structure**—with one strict guardrail: **support focus through calm structure and pacing, never by turning the site into a carnival of diagrams or gamified widgets.**

### What We Build In
1. **Low-Friction Entry (`Continue Reading` + 3 Trails):**
   - The landing page shows **1 "Continue reading" card** (persisted in `localStorage`) plus **3 clear Reading Trails** and the **7-Layer Track Index**. No stat walls, tag clouds, or competing CTAs.
2. **3-Second Mental Anchor at the Top of Every Guide:**
   - Every article opens with:
     - **The Illusion** (1 concrete failure hook: *what breaks in production*)
     - **TL;DR / Mental Model Strip** (5–6 scannable bullets + 1-click *Copy Cheat Sheet*)
     - **Prerequisites Pill Row** (1–3 clickable ground-up links if something feels rusty)
3. **Calm, Centered Reading Column:**
   - Single `~700px` (`68ch–72ch`) centered reading column flanked by a quiet left track tree and a minimal right "On this page" TOC.
   - **Focus Mode (`F` shortcut or button):** Collapses both sidebars cleanly so only the reading column and a hairline progress bar remain.
4. **Chunked Prose Pacing:**
   - Strict **2–4 sentence paragraphs**. Descriptive subheadings (`h2` kickers + `h3` anchors). Active verbs.
   - Visual/structural rhythm breakers (a table, a `:::compare` card, an annotated ```` ```wire ```` block, or a **purposeful** SVG diagram) every ~200–300 words—never endless walls of prose, and never stacked diagrams.
5. **Progressive Disclosure (`<details>`):**
   - Optional *"See it yourself"* local commands (`curl -v`, `EXPLAIN (ANALYZE, BUFFERS)`, `git cat-file -p`), *"Predict before expanding"* checks, and edge-case notes live inside clean `<details>` disclosures so the default scroll path stays uncluttered.
6. **Zero-Latency Search (`⌘K`):**
   - Instant static Pagefind search across titles, section headings, code symbols, and glossary terms.

### What We Explicitly Reject
- **Diagram Spam:** Diagrams are capped at **2–4 per article** and used only when spatial or temporal relationships genuinely beat prose.
- **Noisy Gamification:** No streak counters, XP points, badges, or fake "completion percentages" that induce guilt.
- **Interactive Simulator Overload:** No range sliders, HTML5 `<canvas>` games, or embedded quiz banners inside articles.

---

## 4. Explicit Non-Goals

- **Not a generic encyclopedia or official docs clone:** We do not document every CLI flag, Pydantic field validator, or Cloud Run annotation.
- **Not a resume-defense crib sheet:** No "Interview Question: Answer this in 60 seconds" corporate scripts. The prose stays pure engineering explanation; resume alignment happens implicitly by choosing the exact topics and failure modes that matter in production.
- **Not an LMS or note-taking app:** No backend database, no user accounts, no login gate, no transcript importer. Everything is static Markdown in Git.
