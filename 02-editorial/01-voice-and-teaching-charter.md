# Voice, Teaching Craft & 2-YOE Calibration Charter

> **Core Premise:** Great engineering writing does not simplify by hiding truth, and it does not prove intelligence by burying readers in jargon. It traces physical reality—bytes, objects, frames, queries, and failures—in the voice of a sharp, honest teammate sitting next to you.

---

## 1. The Master Writers We Model

Rather than inventing an arbitrary "AI blog voice," every guide in this handbook synthesizes concrete techniques from six proven technical authors:

| Author & Work | Core Craft Technique | Where It Shines in This Handbook |
|---|---|---|
| **Luciano Ramalho** (*Fluent Python*) | **Data-Model Precision & Idiomatic Contrast:** Shows *"code that works vs. code that fits Python's data model"*, explaining `__dunder__` protocols and object behavior cleanly without academic dryness. | Python Classes/`self`, Inheritance vs. Composition, MRO, Context Managers, AsyncIO |
| **Harry Percival & Bob Gregory** (*Architecture Patterns with Python / Cosmic Python*) | **Pain-Driven Abstraction:** Never drops `Hexagonal` or `Repository` on page 1. Writes the coupled naive handler first, shows how testing or DB changes break it, then *earns* the Port/Adapter boundary. | FastAPI `Depends()`, Hexagonal Architecture, Pytest DI overrides |
| **Martin Kleppmann** (*Designing Data-Intensive Applications*) | **Failure-First Systems Thinking:** Explains what happens when a network packet drops, a worker crashes mid-write, or two instances race—then shows the contract (`lease`, `fencing token`, `idempotency`) that solves it. | Postgres Transactions/Locks, Caching, Cloud Run, Pub/Sub, Firestore Contracts |
| **Dan Abramov** (*overreacted.io*) | **Tracing Execution & Dismantling Illusions:** Treats the reader as a peer debugging a subtle misconception together (*"Why does this feel like X, when the runtime actually does Y?"*). | Mental models, Pydantic validation boundaries, LangGraph/ADK state transitions |
| **Julia Evans** (*jvns.ca / Wizard Zines*) | **Curiosity Over Ego & Real Artifacts:** Demystifies "scary" infrastructure (`HTTP`, `DNS`, `Git`, `Docker`, `OAuth2`) using actual wire captures, `curl -v`, `EXPLAIN`, and `git cat-file`—zero pretension, zero filler. | REST & HTTP, Git Internals, Docker/OOM `137`, OpenTelemetry, OIDC/JWKS |
| **Bob Nystrom** (*Crafting Interpreters / Game Programming Patterns*) | **Incremental Construction:** Builds systems step-by-step from the simplest working version to the real engine, leaving the intermediate design friction visible so you remember *why* each piece exists. | FastAPI request lifecycle, Hybrid RAG + RRF pipeline, ADK multi-agent orchestration |

---

## 2. The 4-Beat Narrative Arc

Every deep-dive guide follows this exact narrative structure (6–7 numbered sections, `~1,700–2,200` words, ~8–11 min read):

1. **Beat 1 — The Familiar Illusion (Section `01`):**
   - Open with what the developer expects to happen—and the concrete moment it breaks in production or staging.
   - *Example (Cloud Run):* Saving `/tmp/export.csv` works in local testing, then fails randomly for 50% of users behind a load balancer.
   - *Example (FastAPI):* Writing `def endpoint(): time.sleep(2)` works fine for one user, or `async def endpoint(): requests.get(...)` silently freezes the entire event loop under load.
2. **Beat 2 — Ground-Up Mechanism (Sections `02`–`03`):**
   - Strip away the framework wrapper and trace the real machinery: memory frames, HTTP wire bytes, 8 KB database pages, Git blob/tree objects, or Pub/Sub ack deadlines.
   - Introduce **1 high-clarity visual anchor** (a purposeful SVG diagram or an annotated ```` ```wire ```` trace) to ground spatial working memory.
3. **Beat 3 — Earned Abstraction & Real Code (Sections `04`–`05`):**
   - Show how the library or cloud primitive (`Pydantic v2`, `Depends()`, `Row-Level Security`, `Firestore lease + fencing token`, `Google ADK`) solves the exact mechanism you just traced.
   - Anchor code to our shared **Document Review Service** (`ReviewJob`, `DocumentChunk`, `POST /v1/reviews`).
   - Include side-by-side `:::compare` or `:::pairs` showing *naive/broken* vs *production-safe*.
4. **Beat 4 — Failure Modes, Trade-Offs & Depth Ceiling (Section `06`–`07`):**
   - Document the 2–3 ways this tool still bites in production (retries, thundering herds, N+1, silent fallback).
   - Provide a sharp *"When this is the wrong tool"* table.
   - End cleanly with a **`:::stop-here` Depth Ceiling** box telling a 2-YOE engineer exactly what they *don't* need to memorize yet, plus links to where the system connects next.

---

## 3. The 2-YOE Depth Calibration Rule

This rule exists to prevent **Senior/Staff-level "glory-hole" drift** while still giving complete first-principles clarity:

| Dimension | Start Here (True Floor — Never Skip) | Own Cold (2-YOE Target Depth) | Stop Here (Explicitly Skip for Now) |
|---|---|---|---|
| **Python OOP & Types** | What an object holds (`__dict__`, `self` binding), `__init__` | Composition vs. inheritance, `Protocol`/ABC, MRO diamond resolution, Pydantic v2 validation | Custom metaclasses, C-level descriptor slot offsets (`tp_dictoffset`), `__slots__` micro-benchmarks |
| **FastAPI & HTTP** | Raw TCP/HTTP `GET`/`POST`/`PUT`/`PATCH`, status codes, headers | ASGI lifecycle, `async def` vs `def` threadpool, `Depends()` DAG + `yield`, Hexagonal Ports/Adapters, SSE `Last-Event-ID` | Writing a custom ASGI server, HTTP/3 QUIC congestion control math, kernel `SO_REUSEPORT` tuning |
| **Databases & Cache** | Rows, tables, primary/foreign keys, what a query planner does | 8 KB pages, B+Trees, composite index column order, MVCC snapshots, `FOR UPDATE`, RLS, Redis cache-aside & stampede | WAL CRC32 checksum byte layouts, vacuum visibility map internals, Redis cluster gossip slots |
| **Git, Docker & CI/CD** | Commits as snapshots, branches as pointers, image vs container | `merge` vs `rebase`, `reflog`, OverlayFS layers, namespaces/cgroups, OOM `Exit 137`, CI test/eval gates, Terraform state | Git packfile delta compression algorithms, custom `runc` seccomp syscalls, Terraform provider Go RPC |
| **GCP & Distributed** | Why 1 process fails at scale, queues vs HTTP, IAM roles | Cloud Run cold starts/throttling, Pub/Sub at-least-once + DLQ, Firestore leases + fencing tokens, OTel trace propagation | Spanner TrueTime atomic clock hardware, Borg scheduler internals, Envoy xDS C++ filter chains |
| **RAG, Agents & Evals** | Embeddings as geometry, tool calling as JSON contracts | `pgvector` + `tsvector` BM25 + RRF, CRAG/Mindscape, ADK parallel agents + guardrails, LangGraph `interrupt_before`, FastMCP, DeepEval/RAGAS | Implementing HNSW CUDA kernels, training custom transformer attention weights, PPO/DPO math derivations |

---

## 4. Concrete Style & Anti-Slop Rules

### Prose & Rhythm
- **Paragraph limit:** **2–4 crisp sentences** per paragraph (~40–80 words). Never let 3+ paragraphs run without a subheading, table, code/wire block, callout, or diagram.
- **Concrete verbs over nominalizations:** Write *"Cloud Run routes the request to port 8080"* — never *"Request routing execution occurs at port 8080."*
- **State assumptions early:** Always name the exact runtime/engine (*"In CPython 3.12..."*, *"In PostgreSQL MVCC..."*, *"In Cloud Run Gen 2..."*).
- **Real artifacts over toy metaphors:** Show actual HTTP headers, `EXPLAIN (ANALYZE, BUFFERS)` lines, `git cat-file -p` output, or `pytest` assertions.

### Hard Bans (Enforced by Automated Build Linter)
1. **Banned filler / condescension words:** `simply`, `obviously`, `basically`, `just`, `magic`, `seamless`, `effortless`, `unlock`, `game-changing`, `delve`, `tapestry`, `"in today's fast-paced..."`.
2. **Banned cartoon analogies:** Never compare technical components to *restaurant waiters*, *kitchens*, *post offices*, *librarians*, or *traffic cops*. Use real physical mechanisms (sockets, queues, 8 KB disk pages, locks, snapshots).
3. **No `&` in `<h2>` headings:** Write `and` in prose headings.
4. **No unescaped math glitches or raw placeholders:** Plain currency (`$48`), zero `TODO`/`TBD` markers.

---

## 5. Micro-Verification Pattern (Optional `<details>` Checks)

Because interactive JS quiz widgets are banned (to avoid clutter), each guide may include **1–2 compact `<details>` blocks** when helpful:
- ***"Predict before expanding"*** (`:::predict`): Asks one sharp 2-line question about a trace/code snippet (*"What happens if Worker A stalls for 70s after acquiring a 60s Firestore lease?"*) with the answer revealed on click.
- ***"See it yourself"***: A 2–4 line real terminal command (`curl -v`, `python -m dis`, `docker stats`) you can run locally to observe the exact behavior firsthand.
