# Interconnectivity Model: How Everything Connects Without Overwhelm

> **Design Goal:** A reader opening Guide #20 (*Cloud Run & Cloud Run Jobs*) or Guide #25 (*Google ADK & LangGraph*) should immediately see how it builds on Python classes, HTTP idempotency, and Postgres transactions—**without** having to open 6 tabs just to understand one paragraph.

---

## 1. Diátaxis Alignment (Keeping Every Page Clean)

Instead of mixing tutorials, dry CLI flags, and deep explanations on one messy page, this handbook follows a clear **Explanation-First** adaptation of Diátaxis:

- **Primary Artifact (90% of pages) = Explanation Guides:** *"Understand how X works from the ground up, why it breaks, and when to use it."*
- **Embedded Micro-Checks = Compact Verification:** Inside a guide, 1–2 optional `<details>` *"See it yourself"* commands (`curl -v`, `EXPLAIN (ANALYZE, BUFFERS)`) give hands-on proof without derailing the reading flow into a 15-step setup tutorial.
- **Canonical Reference = Glossary + Trail Hubs:** Shared definitions and reading sequences live cleanly in dedicated index hubs rather than being duplicated unevenly inside 26 separate posts.

---

## 2. Five Concrete Mechanisms That Connect the Handbook

### 1. The 7-Layer Dependency Spine
The sidebar organizes all 26 guides strictly from **bottom to top**:
- `Layer 0: Python Foundations` → `Layer 1: HTTP & FastAPI` → `Layer 2: Databases & Caching` → `Layer 3: Auth & Boundaries` → `Layer 4: Git, Docker & CI/CD` → `Layer 5: GCP & Distributed Systems` → `Layer 6: Production AI & Agents`.
- Lower layers never depend on higher layers. A concept introduced in Layer 5 (e.g., Cloud Pub/Sub message redelivery) links *downward* to Layer 1 (`Idempotency-Key`) and Layer 2 (`Transactions & Locks`), never sideways into mystery.

### 2. Top Prerequisite Strip ("Builds On")
Every guide header displays a quiet 1-line prerequisite strip rendered from frontmatter `prerequisites`:
- Example on **Hexagonal Architecture in FastAPI**:
  `Builds on: Inheritance, MRO & Composition · FastAPI Internals & Depends()`
- Each item is a direct link with a 1-sentence tooltip/preview on hover—and **every article still stands alone gracefully** (briefly recapping the 1-sentence core invariant inline before linking down for the full derivation).

### 3. Inline Section-Level Cross-Links
Instead of re-explaining B+Trees inside the Caching guide or re-explaining JWKS inside the Cloud Run guide, writers link straight to the exact `#section-id`:
- *"Because Cloud Run proxies can retry timed-out POST requests, your handler needs the same [idempotency key contract](/guides/http-and-rest#idempotency) we built for `POST /v1/reviews`."*
- Automated link checking guarantees every `#section-id` target actually exists at build time.

### 4. The Canonical Glossary Contract (`src/content/glossary.md`)
When a 2-YOE engineer reads across Python, FastAPI, Docker, and GCP, overloaded words like **worker**, **thread**, **process**, **task**, **session**, **idempotency**, and **state** cause huge confusion if used loosely.

We maintain **one single-source glossary** that pins exact meanings across the entire handbook:

| Term | Canonical Meaning Across This Handbook |
|---|---|
| **OS Process** | Isolated memory space + Python interpreter instance (e.g., one `uvicorn` worker process). |
| **OS Thread** | Scheduled execution unit sharing a process's memory space (used by AnyIO for sync `def` FastAPI routes; governed by the GIL for Python bytecode). |
| **Coroutine / Task** | Heap-allocated suspendable Python execution frame (`async def`) scheduled cooperatively on a single-threaded `asyncio` event loop. |
| **Port / Adapter** | Abstract interface (`Protocol` / ABC) owned by the domain vs. concrete framework/DB implementation (*Hexagonal Architecture*). |
| **Idempotency** | Property where applying the same operation *N* times produces the same final state as applying it once (whether via HTTP `PUT`, `Idempotency-Key`, or Firestore fencing). |
| **Lease & Fencing Token** | Time-bounded lock held by a worker (`lease`) paired with a monotonically increasing version number (`fencing token`) so zombie workers cannot overwrite newer state. |
| **Golden Set** | Curated, version-controlled input + expected-output/reference dataset used in CI/CD to catch RAG/agent regressions before deploy. |

### 5. Three Curated Reading Trails + "Connects Next" Footer
At the bottom of every article, a calm two-link footer shows:
- **Next in Layer** (linear progression)
- **Next in Trail** (cross-layer architectural journey — e.g., jumping from *SSE Streaming* straight into *Pub/Sub + Firestore Relay* along Trail B).

*(Full details of the 3 Reading Trails live in [`04-curriculum/03-reading-trails.md`](../04-curriculum/03-reading-trails.md).)*

---

## 3. Graph Integrity Rules (CI Check)

Every build runs a graph check over the 26 guides:
- **Zero Orphan Pages:** Every guide must belong to 1 Layer and at least 1 Reading Trail.
- **DAG Ordering:** A guide in Layer $L$ may declare prerequisites in Layer $\le L$ (never a forward dependency on a higher layer).
- **Zero Dead Anchors:** Every `[text](/guides/slug#anchor)` link is verified against the compiled `h2`/`h3` IDs of the target file.
