# Phased Execution Plan (From Blueprint to Live Site)

> **Philosophy:** Writing 26 high-craft guides in one giant dump produces thin, generic text. We build the platform cleanly in **Phase 1**, then write and review the curriculum layer-by-layer at full craft.

---

## Phase 0 · Blueprint Cross-Check (Current Stage)
- **Deliverable:** This Markdown-only `first-principles-handbook` repository pushed publicly to GitHub.
- **Goal:** Review and stress-test voice, 2-YOE depth ceilings, curriculum sequencing, ADHD reading ergonomics, and pictorial SVG specs across multiple models on another machine before writing build code.

---

## Phase 1 · Core Platform + SVG Engine + First 7 Guides
1. **Scaffold `~/Documents/first-principles-docs`:**
   - Astro SSG + TypeScript + Pagefind `⌘K` search + `Vitest`.
   - Implement exact warm Anthropic Light & Dark tokens, no-flash `<head>` theme script, Focus Mode (`F`), 3-zone calm reading shell, and `"Continue reading"` localStorage card.
2. **Build Authoring Compiler & 10-Primitive SVG Engine:**
   - Support full Markdown grammar (`## Kicker | Title`, ```` ```wire ````, `:::tldr`, `:::compare`, `:::pairs`, `:::traces`, `:::steps`, `:::layers`, `:::predict`, `:::stop-here`, semantic pills).
   - Implement all 10 theme-aware SVG diagram types (`sequence`, `pipeline`, `lanes`/`timeline`, `concept-map`, `stack`, `memory-layout`, `tree`, `branch-flow`, `state-machine`, `boundary-map`) + automated bounding-box & prose linter.
3. **Migrate & Upgrade Existing 5 Guides + Write 2 New Ground-Up Guides:**
   - Migrate `05` (Python Async), `06` (HTTP & REST), `11` (Database Indexing), `14` (AuthN/AuthZ & RBAC), `20` (Cloud Run & Jobs).
   - Write **2 brand-new foundation guides**:
     - `01` **Objects, Classes, `self` & the Python Data Model** (Layer 0 anchor)
     - `07` **FastAPI Internals & Dependency Injection (`Depends`)** (Layer 1 anchor)
4. **Acceptance Gate:** `astro check` + `audit-handbook` + `astro build` + `pagefind` pass cleanly; Playwright/browser visual verification in Light & Dark modes at `1440px` and `390px` with zero overflow or contrast defects; deploy preview to Vercel (`docs.ahad.works`).

---

## Phase 2 · Complete Layer 0–2 Core Foundations (Guides `02`, `03`, `04`, `08`, `09`, `10`, `12`, `13`)
- **Batch 2A (Python Core):** `02` Inheritance/MRO/Composition · `03` Functions/Decorators/Context Managers · `04` Pydantic v2.
- **Batch 2B (FastAPI Craft):** `08` Hexagonal Architecture in FastAPI · `09` Streaming APIs (SSE `Last-Event-ID`, WebSockets, Backpressure).
- **Batch 2C (Data & Cache):** `10` Relational SQL Execution · `12` Transactions, Locks & MVCC · `13` Caching (Redis & Semantic Caching).
- **Acceptance Gate:** **Trail A (Request End-to-End)** is 100% complete and cross-linked with zero broken anchors.

---

## Phase 3 · Security, Git/Containers/CI-CD & GCP Distributed Systems (Guides `15`–`19`, `21`–`23`)
- **Batch 3A (Infra & Delivery):** `16` Git Internals · `17` Docker & Exit 137 · `18` GitHub Actions CI/CD & Terraform IaC.
- **Batch 3B (Boundaries & Cloud):** `15` API Boundaries & AI Guardrails · `19` Cloud Infra Mental Model (DNS, LB, VPC, IAM).
- **Batch 3C (GCP Reliability):** `21` Cloud Pub/Sub Decoupling · `22` Firestore Leases/Fencing/Checkpoints & GCP AI Infra · `23` OpenTelemetry, Cloud Trace & Logging.
- **Acceptance Gate:** **Trail B (Async Work & Distributed Reliability)** is 100% complete; every distributed guide uses `boundary-map`, `sequence`, or `state-machine` diagrams cleanly within the 2–4 diagram cap.

---

## Phase 4 · Production AI, RAG, Agentic Systems & Final Polish (Guides `24`–`26`)
- **Batch 4A:** `24` RAG, Hybrid Search (`pgvector` + `tsvector` + RRF) & Document Extraction · `25` Google ADK, LangGraph (`interrupt_before` HITL) & MCP/FastMCP · `26` AI Evals (DeepEval/RAGAS Golden-Set CI Gates) & Local Model Serving (LoRA/PEFT, INT4).
- **Batch 4B (Handbook Audit):**
  - End-to-end editorial pass across all 26 guides ensuring consistent voice, unified **Document Review Service** code names, and complete **Canonical Glossary**.
  - Final Light/Dark + Mobile + Print + `⌘K` search QA and production launch at `docs.ahad.works`.
