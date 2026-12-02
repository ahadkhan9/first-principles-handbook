# Curated Reading Trails

> **Why Reading Trails Exist:** Reading 26 guides in linear numerical order isn't always how curiosity—or interview prep—works. These 3 trails stitch guides across layers into cohesive real-world narratives.

---

## Trail A · How a Request Travels End-to-End
*Best for building rock-solid backend & API fundamentals from Python objects up to Cloud Run.*

1. **[01] Objects, Classes, `self` & the Data Model** — What Python actually puts in memory.
2. **[02] Inheritance, MRO & Composition** — Designing clean `Protocol` ports instead of tangled inheritance.
3. **[04] Pydantic v2 from First Principles** — Validating untrusted JSON at the system edge.
4. **[06] HTTP & REST from First Principles** — Verbs, headers, status codes, and `Idempotency-Key`.
5. **[07] FastAPI Internals & `Depends()`** — ASGI routing, `async` vs threadpool, per-request DI graphs.
6. **[08] Hexagonal Architecture in FastAPI** — Isolating domain logic so tests run in milliseconds.
7. **[14] AuthN, AuthZ, OAuth2/OIDC & RBAC** — Verifying JWKS/RFC 7662 tokens and enforcing Postgres RLS.
8. **[11] Database Indexing & B-Trees** — Why indexed lookups take 3 page hops instead of scanning gigabytes.
9. **[13] Caching from First Principles** — Redis cache-aside, stampede protection, and TTLs.
10. **[17] Docker & Containers** — Packaging the FastAPI app safely without OOM `Exit 137`.
11. **[20] Google Cloud Run & Jobs** — Shipping the stateless container behind Google's L7 proxy.

---

## Trail B · Async Work, Streaming & Distributed Reliability
*Best for mastering concurrency, event-driven decoupling, and "what breaks when workers crash or retry?"*

1. **[03] Functions, Decorators & Context Managers** — Why `yield` and `async with` protect resources on failure.
2. **[05] Python AsyncIO & the Event Loop** — Cooperative scheduling, `epoll`/`kqueue`, and the GIL.
3. **[09] Streaming APIs: SSE (`Last-Event-ID`) & Backpressure** — Replayable streams and killing polling overhead.
4. **[12] Transactions, Locks & MVCC** — Why read-modify-write races happen and how locking prevents them.
5. **[16] Git & [18] CI/CD + Terraform** — Shipping changes safely with automated tests and declarative infra.
6. **[19] Cloud Infrastructure Mental Model** — VPCs, IAM Workload Identity, and private service boundaries.
7. **[20] Google Cloud Run & Jobs** — Why request-only CPU throttles background tasks.
8. **[21] Event-Driven Decoupling with Cloud Pub/Sub** — At-least-once delivery, ack deadlines, and DLQs.
9. **[22] Firestore Contracts & GCP AI Infra** — Distributed leases, fencing tokens, checkpoints, and idempotency.
10. **[23] Observability: OpenTelemetry & Cloud Trace** — Following one `trace_id` across FastAPI, Pub/Sub, and workers.

---

## Trail C · Production AI, Hybrid RAG and Agentic Systems
*Best for connecting solid software engineering directly to modern GenAI backends.*

1. **[04] Pydantic v2 from First Principles** — Strict structured outputs for LLM tool calls.
2. **[09] Streaming APIs: SSE (`Last-Event-ID`)** — Streaming tokens and citations cleanly to users.
3. **[13] Caching from First Principles** — Cosine semantic caching for sub-15ms repeat hits.
4. **[15] API Boundaries & AI Guardrails** — Defending against prompt injection, PII leaks, and ungrounded claims.
5. **[22] Firestore Contracts & GCP AI Infra** — GCS document spill, Vertex AI, and Document AI OCR.
6. **[24] RAG, Hybrid Search & Document Extraction** — `tsvector` BM25 + `pgvector` HNSW + RRF + CRAG + Mindscape RAG.
7. **[25] Google ADK, LangGraph & MCP** — Multi-agent review pipelines, Postgres HITL (`interrupt_before`), and FastMCP (`stdio`/JSON-RPC).
8. **[26] AI Evals, CI Gates & Local Model Serving** — DeepEval/RAGAS golden sets in CI + LoRA/PEFT and INT4 quantization via Ollama.
