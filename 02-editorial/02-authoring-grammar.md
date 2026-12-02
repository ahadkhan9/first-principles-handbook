# Markdown Authoring Grammar & Build-Time Audit Rules

> **Goal:** Writing a new guide must feel effortless—author one `.md` file using clean, expressive primitives, and let the build pipeline compile semantic HTML, theme-aware SVGs, TOC anchors, `⌘K` search indices, and quality audits automatically.

---

## 1. Frontmatter Schema (YAML)

Every guide in `src/content/guides/<layer>/<slug>.md` declares typed frontmatter validated by Astro Content Collections (`zod`):

```yaml
---
title: "FastAPI Internals, *Dependency Injection* & Hexagonal Ports"
title_em: ""                  # Optional italic suffix if title has no *...*
eyebrow: "Layer 1 · HTTP, REST & FastAPI Craft"
lede: "Why `Depends()` is a per-request dependency graph—not global magic—and how separating Ports from HTTP routes lets you test business rules in 5 milliseconds."
description: "First-principles guide to ASGI, FastAPI Depends() DAGs, async vs sync threadpool routing, and Hexagonal Architecture."
layer: 1
layer_name: "HTTP, REST & FastAPI Craft"
order: 7                      # Global handbook order (1..26)
slug: "fastapi-internals-and-di"
date: "2026-12-03"
read_time: "10 min read"      # Optional override; defaults to ceil(words / 200)
status: "published"           # draft | published
prerequisites:
  - "http-and-rest-from-first-principles"
  - "functions-decorators-and-context-managers"
connects_to:
  - "hexagonal-architecture-in-fastapi"
  - "streaming-sse-and-websockets"
trails:
  - "request-end-to-end"
  - "async-and-distributed"
resume_anchors:
  - "FastAPI"
  - "Depends"
  - "Pydantic v2"
  - "Hexagonal Architecture"
depth_ceiling: "Covers ASGI scope/receive/send, async vs AnyIO threadpool routing, Depends() caching/yield cleanup, and dependency_overrides. Skips Starlette middleware Cython internals."
cheat_sheet:
  - "# FastAPI Internals — Mental Model"
  - "- Every FastAPI endpoint sits behind ASGI: async def runs directly on the event loop; def runs on AnyIO's worker threadpool (default 40 threads)."
  - "- Blocking I/O inside async def stalls every concurrent request on that worker process."
  - "- Depends() resolves a Directed Acyclic Graph per request and caches shared sub-dependencies by default (use_cache=True)."
  - "- Yield dependencies wrap the endpoint like a context manager: teardown runs after the response is built."
---
```

---

## 2. Headings & Inline Syntax

- **Top-Level Sections (`<h2>`):**
  `## Kicker | Section Title {#optional-slug}`
  - Auto-numbered sequentially in the rendered HTML: `.sec-kicker` displays `01 · Kicker`, `02 · Kicker`, etc.
  - Populates the right-hand **"On this page"** sticky TOC automatically.
  - Hard rule: **Never use `&` in `<h2>`** (spell out `and`).
- **Subsections (`<h3>`):** `### Subsection Title {#optional-id}`
- **Inline Formatting:**
  - `inline code`, `**bold**`, `*italic*`, standard `[link text](target)`.
  - **Internal Guide Links:** `[HTTP & REST](/guides/http-and-rest#idempotency)` (checked at build time so no dead links ship).
  - **Glossary Term Tooltip/Links (Optional):** `[[fencing-token]]` resolves cleanly to the canonical glossary definition or its primary guide anchor.

---

## 3. Fenced Code, Wire & Diagram Blocks

### A. Annotated Wire Traces (```` ```wire Title ````)
Inherited from `first-principles-guide`—renders a clean two-column card: left side displays syntax-highlighted wire/terminal/SQL/HTTP bytes; right side displays inline explanations split on ` # `.
- **Copy button behavior:** Strips all `# ...` annotations automatically so the reader copies raw executable payloads/commands.
- **Auto-formatting:** HTTP blocks (`HTTP/`, `GET `, `POST `, etc.) automatically render blank header/body boundaries as `\r\n (blank line)` and highlight verbs, status codes (`200`, `202`, `401`, `429`, `503`), and header names.

````markdown
```wire HTTP Request Entering FastAPI Behind Cloud Run
POST /v1/reviews HTTP/1.1 # GFE already terminated client TLS
Host: review-api.ahad.works # Public service hostname
Authorization: Bearer eyJhbGc... # Short-lived OIDC JWT verified via JWKS
Idempotency-Key: rev_98a1f2 # Protects retries from creating duplicate ReviewJobs
Content-Type: application/json # Body parsed by Pydantic v2 at the adapter edge

{"document_id": "doc_42", "mode": "compliance"} # Validated before touching domain logic
```
````

### B. Standard Code Blocks (```` ```python Title ````)
- Supports syntax highlighting (Shiki / Prism theme-synced for Light & Dark mode) + **Copy** button.
- Keep code lines **`<= 72` characters** where possible so desktop readers never hit horizontal scrollbars, while keeping `overflow-x: auto` for mobile safety.

### C. Declarative Pictorial Diagrams (```` ```diagram ````)
- JSON specification compiled at build time into inline, theme-aware `<figure class="diagram"><svg viewBox="0 0 700 H">...</svg><figcaption>...</figcaption></figure>`.
- Full schema and character budgets are specified in [`03-design-and-diagrams/02-pictorial-svg-diagram-spec.md`](../03-design-and-diagrams/02-pictorial-svg-diagram-spec.md).

---

## 4. Custom `:::` Container Blocks

All container directives open with `:::kind [optional-args]` and close with `:::`:

| Directive | Purpose | Visual Rendering |
|---|---|---|
| `:::tldr [Label]` | Top 5–6 bullet mental-model summary (default: `"Mental Model TL;DR"`). | Calm tinted summary box right below the intro + links to Copy Cheat Sheet. |
| `:::note [Title]` | Contextual insight or nuance. | Left-accented (`--clay`) callout card. |
| `:::note[warn] [Title]` | Production trap or failure mode. | Rust-tinted (`--rust` / `--rust-bg`) warning card. |
| `:::note[tip] [Title]` | Practical rule of thumb or verification command. | Olive-tinted (`--olive` / `--olive-bg`) tip card. |
| `:::cards` | 2-column grid of conceptual principles (`### Kicker \| Title`). | Clean `.constraints` 2-col card grid. |
| `:::pairs` | 2-column contrast (`### **A** vs **B**`). | `.pair-grid` with terracotta emphasis on contrasted terms. |
| `:::compare` | Side-by-side Before/After (`### [rust] Broken` / `### [olive] Production`). | `.compare-grid` tinted panels. |
| `:::traces` | Input → Outcome → Why cards (`- \`input\` \| [yes:Label] \| explanation`). | Stacked `.trace-card` list with semantic pill. |
| `:::steps` | Ordered runtime execution walkthrough (`1.` or `### Step Title`). | Numbered `.step-card` timeline (`01`, `02`, `03`). |
| `:::layers` | Stack of abstractions (`Name \| description`). | Compact 2-column `.layers` rows. |
| `:::predict [Question]` | **NEW:** Collapsible micro-check (`<details>`) to test intuition before seeing the answer. | Clean disclosure panel (`"Predict before expanding: ..."`). |
| `:::stop-here` | **NEW:** Explicit **2-YOE Depth Ceiling** callout at the end of a guide. | Quiet muted-sky panel stating what was intentionally left out. |

---

## 5. Tables & Semantic Status Pills

Standard Markdown pipe tables automatically wrap in `.table-wrap` (with `overflow-x: auto` on narrow screens). Any cell or `:::traces` badge can use semantic pills:
- `[yes:Safe]` → olive-tinted green pill
- `[no:Blocks loop]` → rust-tinted red pill
- `[mid:Conditional]` → amber pill
- `[neu:Optional]` → neutral warm-gray pill

---

## 6. Automated Build-Time Editorial Audit Gate

Every `pnpm build` / `pnpm audit:guides` run automatically enforces:
1. **Valid Frontmatter & Graph Links:** Every `prerequisites` and `connects_to` slug exists; zero broken internal `/guides/...` anchors; zero orphan guides not belonging to a Layer or Trail.
2. **SVG Structural & Overflow Safety:** Every `<svg>` passes XML validation, carries `viewBox`, `role="img"`, and `aria-label`, and has zero text overflowing `<rect>` bounds or `700px` width.
3. **Diagram Restraint Cap:** Fails/warns if a single guide embeds **more than 4** SVG diagrams or places two diagrams back-to-back without intervening prose.
4. **Prose & Editorial Hygiene:**
   - Word count target band: `1,400–2,500` words per core guide (Track Hubs exempt).
   - Zero banned filler words (`simply`, `obviously`, `basically`, `just`, `magic`, `seamless`, `unlock`, `game-changing`, `delve`, `tapestry`).
   - Zero banned cartoon metaphors (`waiter`, `restaurant menu`, `librarian`).
   - Zero `&` inside `<h2>` headings; zero `TODO` / `TBD` markers; zero unrendered `:::` directives.
5. **No Heavy JS Widgets:** Rejects `<canvas>`, `<input type="range">`, and noisy quiz/streak banners inside article Markdown.
