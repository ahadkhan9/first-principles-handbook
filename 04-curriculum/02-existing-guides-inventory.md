# Existing Guides Inventory & Migration Plan

> Five first-principles HTML guides already exist in `/Users/ahadk9/Documents/Interview Coach/html-docs/`. Below is the exact audit of their current format, source availability, and how each one migrates cleanly into the new interconnected handbook.

---

## 1. Current Inventory

| # | Existing File (`Interview Coach/html-docs/`) | Words | SVGs | Has `.md` Source? | Target Handbook Layer & Slug |
|---:|---|---:|---:|---|---|
| 1 | `python-async-first-principles.html` | ~5,890 | 4 | **No** (monolithic interactive HTML + JS emulators) | **Layer 0 · Guide 05:** `python-async-and-event-loop` |
| 2 | `2026-12-02-rest-api-first-principles.html` | ~2,199 | 5 | **No** (hand-authored standalone HTML) | **Layer 1 · Guide 06:** `http-and-rest-from-first-principles` |
| 3 | `2026-12-02-database-indexing-first-principles.html` | ~2,055 | 5 | **Yes** (`html-docs-src/2026-12-02-database-indexing-first-principles.md`) | **Layer 2 · Guide 11:** `database-indexing-and-btrees` |
| 4 | `2026-12-02-authn-authz-first-principles.html` | ~2,191 | 5 | **No** (hand-authored standalone HTML) | **Layer 3 · Guide 14:** `authn-authz-and-rbac` |
| 5 | `2026-12-02-gcp-cloud-run-first-principles.html` | ~2,177 | 5 | **Yes** (`html-docs-src/2026-12-02-gcp-cloud-run-first-principles.md`) | **Layer 5 · Guide 20:** `cloud-run-and-jobs` |

*(Note: `python-async-first-principles-sogeti.html` is an alternate 5,749-word variant of #1 with interactive widgets; we preserve the best explanations from both while trimming length and removing interactive JS emulators.)*

---

## 2. Per-Guide Migration & Upgrade Checklist

### 1. `python-async-and-event-loop` *(Major Streamline + Convert to `.md`)*
- **Current issue:** At ~5,890 words with embedded interactive JS widgets/emulators, it is nearly 3× the ADHD-friendly reading length and violates `--no-emulators`.
- **Migration plan:**
  - Distill to **~2,100–2,300 words** keeping the strongest parts (the bytecode coroutine illusion, thread stack vs. heap coroutine frame, `epoll`/`kqueue` selector, GIL scope, `asyncio.to_thread` vs. blocking `async def`).
  - Move FastAPI-specific `"Two Doors"` details cleanly into **Guide 07 (`fastapi-internals-and-di`)** and link directly to it so neither guide feels bloated.
  - Replace hand-coded SVGs with declarative `memory-layout`, `state-machine`, and `lanes` (timeline) ```` ```diagram ```` blocks.

### 2. `http-and-rest-from-first-principles` *(Convert HTML → `.md` + Enrich Basics)*
- **Current state:** Already well-calibrated (~2,199 words, strong `wire` blocks and 5 clean SVGs).
- **Migration plan:**
  - Extract cleanly into `.md` using ```` ```wire ````, ```` ```diagram ````, and `:::` blocks.
  - Ensure **true ground-up verb clarity** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, headers, query vs. path vs. body) sits clearly in Section `01–02` before jumping into `Idempotency-Key` and `ETag` concurrency.
  - Anchor HTTP examples to `POST /v1/reviews` and `GET /v1/reviews/{job_id}`.

### 3. `database-indexing-and-btrees` *(Already `.md` — Upgrade Diagrams + Link)*
- **Current state:** Clean `.md` source already matches the new grammar!
- **Migration plan:**
  - Add new handbook frontmatter (`layer: 2`, `order: 11`, `prerequisites`, `connects_to`, `trails`, `depth_ceiling`).
  - Upgrade Diagram 2 from the 3-card `concept-map` workaround to the new true **`tree`** pictorial SVG (`[10 | 500 | 920]` → internal → leaf `↔` TIDs) and Diagram 1 to **`memory-layout`** (8 KB heap page anatomy).
  - Cross-link directly to Guide 10 (`relational-databases-and-sql-execution`) and Guide 12 (`transactions-locks-and-mvcc`).

### 4. `authn-authz-and-rbac` *(Convert HTML → `.md` + Enrich OIDC Introspection & Postgres RLS)*
- **Current state:** High quality (~2,191 words) with hand-authored SVGs (trust boundary, JWT 3-segment anatomy, OAuth+PKCE, 2×2 ACL/RBAC/ABAC/ReBAC, PEP+PDP).
- **Migration plan:**
  - Convert to declarative `.md`, replacing hand-coded SVGs with `boundary-map`, `memory-layout` (JWT segments), and `sequence` (JWKS + PKCE).
  - Add explicit coverage of **RFC 7662 Token Introspection** (when stateless JWTs aren't enough) and **PostgreSQL Row-Level Security (RLS)** to align directly with the Capgemini + Meridian resume bullets.

### 5. `cloud-run-and-jobs` *(Already `.md` — Enrich Cloud Run Jobs + Pub/Sub Bridge)*
- **Current state:** Clean `.md` source already matches the new grammar!
- **Migration plan:**
  - Add handbook frontmatter (`layer: 5`, `order: 20`, `prerequisites`, `connects_to`, `trails`, `depth_ceiling`).
  - Upgrade Container Contract diagram to **`boundary-map`** (with GFE, sandbox, `$PORT=8080`, `tmpfs`, and Postgres/GCS glyphs) and Instance lifecycle to **`state-machine`**.
  - Sharpen the bridge to **Guide 21 (`event-driven-pubsub`)** showing *why* Cloud Run Services hand off long document reviews to Cloud Run Jobs.
