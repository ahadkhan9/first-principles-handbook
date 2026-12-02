# Pictorial SVG Diagram Engine & Restraint Spec

> **Philosophy:** Diagrams exist to offload spatial, multi-lane, or temporal complexity from working memory—**never** to decorate a page. Every article uses **at most 2–4 diagrams**, spaced cleanly between prose and typographic blocks.

---

## 1. Core Rendering Architecture

- **Compile-Time Native SVG Renderer (TypeScript):** Replaces the standalone Python script (`scripts/diagrams.py`) with a deterministic TypeScript SVG compiler invoked during Astro's Markdown build pipeline.
- **100% Theme-Aware CSS Variables:** Zero hardcoded light-only hex fills inside `<svg>`. Every shape references `var(--paper)`, `var(--g50)`, `var(--oat)`, `var(--clay)`, `var(--clay-bg)`, `var(--olive)`, `var(--olive-bg)`, `var(--rust)`, `var(--rust-bg)`, `var(--sky)`, `var(--sky-bg)`, `var(--slate)`, `var(--g500)`, `var(--g300)`. Switching Light ↔ Dark re-themes every diagram instantaneously.
- **Fixed Coordinate Contract:** `viewBox="0 0 700 H"`, responsive `width: 100%; height: auto`, `<figure class="diagram">` frame with mono `Diagram N` label, title, `<svg role="img" aria-label="...">`, and a 1-sentence `<figcaption>`.
- **Zero JS Runtime Required:** Pure declarative `<svg>` markup with crisp `<defs><marker>` arrowheads and reusable pictorial `<symbol>` glyphs.

---

## 2. Semantic Tone Contract (Consistent Across All 26 Guides)

| Tone Key | Meaning Across Handbook | Light / Dark Styling |
|---|---|---|
| `neutral` | Standard component / healthy baseline | `--paper` fill, `--g300` stroke |
| `muted` | Background / inactive / host environment | `--g50` fill, `--g300` stroke |
| `oat` | Client / boundary / conceptual grouping | `--oat` fill, `--g300` stroke |
| `clay` | Active request path / primary focus / highlight | `--clay-bg` fill, `--clay` stroke |
| `olive` | Success / fixed state / valid / verified | `--olive-bg` fill, `--olive` stroke |
| `rust` | Failure / bottleneck / dropped packet / OOM / error | `--rust-bg` fill, `--rust` stroke |
| `sky` | Database / storage / queue / cloud infra | `--sky-bg` fill, `--sky` stroke |
| `amber` | Conditional / retry / partial / lease pending | `--amber-bg` fill, `--amber-tx` stroke |

---

## 3. All 10 Supported Diagram Primitives

### A. Existing 5 Primitives (Preserved & Upgraded for Backward Compatibility)

1. **`sequence`** — Multi-lane request/race/handshake timeline (2–4 lanes)
   - Supports phase `bands`, forward/return arrows, `dashed` async responses, `drop: true` (`×` marker + `drop_note`), self-lane `pill` annotations, and outcome `badge` pills.
   - *Upgrade:* Auto-resolve horizontal offset if a step carries both `badge` and `pill` so labels never collide.

2. **`pipeline`** — 1- or 2-row linear/serpentine architecture flow
   - Supports boxed `group` sub-sections and right-hand stacked `branches`.
   - *Upgrade:* Support optional **`edge_labels`** (`["JWT valid", "cache miss"]`) centered neatly above connecting arrows.

3. **`lanes`** *(with `timeline` mode)* — Horizontal execution tracks
   - *Existing mode:* Serial vs. multiplexed protocol blocks.
   - *Upgraded `timeline` mode:* True `x_axis` with `ms` time ticks (`0ms`, `100ms`, `200ms`), `(start, duration)` positioned bars, and vertical dashed sync markers (e.g., `await`, `GIL released`, `TTFT`, `Commit`). Ideal for Python `asyncio.gather`, SSE replay, and Cloud Run cold starts.

4. **`concept-map`** — 2–3 connected side-by-side conceptual cards
   - Supports kickers, bullet items, nested monospace `{code: [...]}` blocks, single/bidirectional arrows, and `footer_note`.
   - *Upgrade:* Support optional label on the connecting arrows (`arrow_label`).

5. **`stack`** — 1- or 2-column vertical abstraction or comparison stack
   - Layers with `name`, `detail`, and right-aligned `badge`.
   - *Upgrade:* Support optional cross-column pointer arrows (`links: [{from_col, from_layer, to_col, to_layer, label}]`) so a stack frame or index page can visually point to a heap object or table page.

---

### B. New 5 Pictorial SVG Primitives (Non-Box Visual Vocabulary)

These break the "everything is a rounded rectangle" limitation and give complex systems genuine visual intuition:

6. **`memory-layout`** *(Byte, Frame & Page Anatomy)*
   - **Visual anatomy:** Segmented horizontal byte/slot strips with offset/size rulers (`0B`, `24B`, `8 KB`), stacked call frames on the left + heap boxes on the right connected by curved SVG Bezier pointer arrows (`→`), and top/bottom callout brackets.
   - **JSON shape:**
     ```json
     {
       "type": "memory-layout",
       "label": "Diagram 2",
       "title": "Thread Stack vs. Heap-Allocated Coroutine Frame",
       "mode": "split-frames",
       "left": {"heading": "OS Thread Stack", "frames": [{"name": "event_loop.run()", "vars": ["ready_q ->"]}]},
       "right": {"heading": "Python Heap", "objects": [{"id": "coro1", "title": "Coroutine Frame (fetch_doc)", "tone": "clay", "fields": ["gi_frame (locals)", "state: SUSPENDED", "ip: line 14"]}]},
       "pointers": [{"from": "left:0", "to": "coro1", "label": "Task ref"}],
       "strips": [{"heading": "8 KB Postgres Heap Page", "segments": [{"label": "Header", "width": 12, "tone": "oat"}, {"label": "Line Pointers", "width": 18, "tone": "clay"}, {"label": "Free Space", "width": 30, "tone": "muted"}, {"label": "Tuples (xmin/xmax)", "width": 40, "tone": "sky"}]}]
     }
     ```
   - **Unlocks:** CPython `PyObject` & coroutine frames, Postgres 8 KB heap pages & MVCC tuples, JWT 3-segment byte anatomy, Git commit → tree → blob object graph.

7. **`tree`** *(Hierarchical Structures & Traversal)*
   - **Visual anatomy:** Parent → child hierarchy with clean orthogonal or curved edges, multi-cell key arrays inside nodes (`[10 | 25 | 40]`), optional horizontal sibling leaf arrows (`↔`), and `active: true` traversal path highlighting.
   - **JSON shape:**
     ```json
     {
       "type": "tree",
       "label": "Diagram 2",
       "title": "3-Level B+Tree Lookup (125M Keys in 3 Page Hops)",
       "leaf_links": true,
       "levels": [
         [{"id": "r", "cells": ["10", "500", "920"], "tone": "clay", "active": true}],
         [{"id": "i1", "parent": "r", "cells": ["10", "25"], "tone": "clay", "active": true}, {"id": "i2", "parent": "r", "cells": ["500", "710"]}],
         [{"id": "l1", "parent": "i1", "cells": ["12 → TID"], "tone": "olive", "active": true}, {"id": "l2", "parent": "i1", "cells": ["28 → TID"]}, {"id": "l3", "parent": "i2", "cells": ["510 → TID"]}]
       ]
     }
     ```
   - **Unlocks:** Postgres B+Trees, Python class/MRO inheritance trees, Google ADK agent hierarchies (`Coordinator → ParallelReviewers → Verifier`), `pgvector` HNSW multi-layer skip graphs.

8. **`branch-flow`** *(Decisions, Fan-Out/Fan-In & Agent Loops)*
   - **Visual anatomy:** True **diamond decision nodes (`◇`)**, labeled conditional edges (`Yes` / `No`, `async def` / `def`), horizontal parallel fan-out/fan-in synchronization bars, and curved loop-back arrows for retries or ReAct agent cycles.
   - **JSON shape:**
     ```json
     {
       "type": "branch-flow",
       "label": "Diagram 1",
       "title": "Hybrid RAG Fan-Out and Corrective Loop",
       "nodes": [
         {"id": "q", "shape": "pill", "label": "User Query", "col": 0, "row": 1},
         {"id": "bm25", "shape": "box", "label": "tsvector BM25", "col": 1, "row": 0, "tone": "sky"},
         {"id": "vec", "shape": "box", "label": "pgvector HNSW", "col": 1, "row": 2, "tone": "sky"},
         {"id": "rrf", "shape": "box", "label": "RRF + Rerank", "col": 2, "row": 1, "tone": "clay"},
         {"id": "eval", "shape": "diamond", "label": "Relevant?", "col": 3, "row": 1, "tone": "amber"},
         {"id": "gen", "shape": "pill", "label": "Stream Answer", "col": 4, "row": 1, "tone": "olive"}
       ],
       "edges": [
         {"from": "q", "to": "bm25"}, {"from": "q", "to": "vec"},
         {"from": "bm25", "to": "rrf"}, {"from": "vec", "to": "rrf"},
         {"from": "rrf", "to": "eval"},
         {"from": "eval", "to": "gen", "label": "Yes", "tone": "olive"},
         {"from": "eval", "to": "q", "label": "No (CRAG rewrite)", "curve": "top", "dashed": true, "tone": "rust"}
       ]
     }
     ```
   - **Unlocks:** FastAPI `async def` vs `def` routing + `Depends()` DAG, Hybrid RAG + CRAG, ADK/LangGraph tool-call & guardrail loops.

9. **`state-machine`** *(Lifecycles & Stateful Transitions)*
   - **Visual anatomy:** Rounded-pill/circle state nodes, solid entry dot (`●→`), double-ring terminal states, and curved forward/backward arcs with guard labels (`[lease_expired]`, `[interrupt_before]`).
   - **Unlocks:** Python coroutine lifecycle (`CREATED → RUNNING ↔ SUSPENDED → CLOSED`), LangGraph HITL pause/resume, Firestore lease acquisition & fencing, Cloud Run instance scaling states, Git `working tree → index → commit`.

10. **`boundary-map`** *(Infrastructure Zones & Pictorial Glyphs)*
    - **Visual anatomy:** Nested dashed/solid zone containers (e.g., `Public Internet`, `VPC / Private Subnet`, `Cloud Run Sandbox`, `Hexagonal Core`) containing distinct **pictorial SVG glyphs** rather than generic boxes:
      - `cylinder` (Postgres / Cloud SQL / Redis / Firestore)
      - `pipe` (Cloud Pub/Sub topic / queue)
      - `bucket` (GCS blob store)
      - `shield` (OAuth2 PEP / IAM / Guardrail)
      - `hexagon` (Domain Core / Port)
      - `cloud` / `proxy` (GFE / Load Balancer / API Gateway)
    - **Unlocks:** Cloud Run + Pub/Sub + Cloud Run Jobs + Firestore + Cloud SQL topology, Hexagonal Ports & Adapters, Docker host vs container namespaces, OAuth2 trust boundaries.

---

## 4. Strict Restraint & Anti-Clutter Rules

1. **Volume Cap:** **2–4 SVG diagrams per guide** (hard ceiling: 4). Never place two SVG diagrams consecutively without meaningful prose/code between them.
2. **Offload Simpler Visuals to HTML:**
   - Binary/multi-option comparisons → `:::compare` or `:::pairs`
   - Ordered execution steps → `:::steps`
   - Request/response cases → `:::traces`
   - Trade-off matrices → Markdown pipe tables with `[yes]/[no]/[mid]/[neu]` badges
   - Wire formats & SQL plans → ```` ```wire ```` annotated cards
3. **Character Budgets (Zero Overflow Guarantee):**
   - Node title `<= 24` chars; subtitle `<= 32` chars; edge/arrow label `<= 26` chars; tree cell `<= 12` chars.
   - Automated build-time bounding check verifies every `<text>` node fits cleanly within its enclosing shape (`<rect>`, `<circle>`, `<polygon>`) and inside `0..700` `viewBox` width.
