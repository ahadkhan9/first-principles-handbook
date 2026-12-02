# Running Reference System: The Document Review Service

> **Purpose:** Instead of inventing throwaway `foo` / `bar` / `PetStore` snippets in every article, all 26 guides anchor their examples to **one cohesive, realistic production system** modeled directly on the author's real-world experience (Capgemini Document Review Platform + Meridian).

---

## 1. Why One Running System Matters

When every chapter introduces a brand-new toy domain (`TodoApp`, `BankAccount`, `ECommerceOrder`), your working memory has to re-learn new domain nouns before it can absorb the technical mechanism.

By reusing **one shared domain**—a multi-tenant **Document Review Service**—from Layer 0 all the way to Layer 6:
- A `ReviewRequest` class you build in **Layer 0 (Python Classes & Pydantic v2)** is the exact payload validated at the **Layer 1 (FastAPI + REST)** boundary.
- The `DocumentRepository` port in **Layer 1 (Hexagonal Architecture)** is the exact SQL table indexed in **Layer 2 (B-Trees & Postgres RLS)**.
- The `POST /v1/reviews` endpoint that blocks in **Layer 1** is the exact endpoint you decouple onto **Cloud Run Jobs + Pub/Sub + Firestore leases** in **Layer 5**.
- The extracted clauses stored in `pgvector` + `tsvector` become the exact hybrid retrieval corpus queried by **Google ADK + LangGraph + MCP + DeepEval** in **Layer 6**.

Concepts click together because you watch the **same system evolve under real constraints**.

---

## 2. System Overview & Architecture Evolution

### Stage A — Single-Process API (Layers 0–2)
- **Domain Entities:** `Tenant`, `Document`, `ReviewJob`, `Citation`, `AuditEvent`.
- **API Boundary:** FastAPI (`async def`) receiving `POST /v1/reviews` with `Pydantic v2` schemas, validating `Idempotency-Key` headers, and storing metadata in Cloud SQL PostgreSQL.
- **Hot-Path Reads:** `GET /v1/reviews/{id}` and `GET /v1/documents?tenant_id=...` backed by composite B-Tree indexes and Redis cache-aside.

### Stage B — Secure Multi-Tenant Boundary (Layer 3)
- **AuthN & AuthZ:** Incoming bearer JWT verified via OAuth2/OIDC JWKS (plus RFC 7662 token introspection for opaque/revoked tokens), extracting `tenant_id` and `role`, enforced both at FastAPI route dependencies (RBAC) and inside Postgres via Row-Level Security (`app.current_tenant_id`).
- **AI Guardrails:** Deterministic input checks (file size, MIME magic bytes, prompt-injection patterns, PII redaction before external LLM calls).

### Stage C — Containers, CI/CD & Cloud Distribution (Layers 4–5)
- **Packaging & Delivery:** GitHub flow → GitHub Actions running Pytest + Ruff + DeepEval/RAGAS golden-set gates → Docker multi-stage image → Terraform-managed GCP infrastructure.
- **Async Decoupling on GCP:**
  1. **FastAPI on Cloud Run** accepts `POST /v1/reviews`, creates a `PENDING` job record, publishes a message to **Cloud Pub/Sub**, and returns `202 Accepted` + a `job_id`.
  2. **Cloud Run Job / Worker** pulls from Pub/Sub, acquires a versioned **Firestore lease + fencing token**, runs OCR/extraction (spilling large intermediate tables to **GCS**), and writes periodic **checkpoints** so retries remain idempotent.
  3. **Live Progress Streaming:** Workers publish progress events to Pub/Sub/Firestore; FastAPI relays them to the browser over **SSE** with `Last-Event-ID` replay (eliminating aggressive client polling).
  4. **Observability:** OpenTelemetry propagates `traceparent` / `X-Cloud-Trace-Context` from HTTP ingress → Pub/Sub attributes → worker spans → structured Cloud Logging.

### Stage D — Hybrid RAG, Agentic Review & Evals (Layer 6)
- **Extraction & Retrieval:** Stateless parser extracts PDF/DOCX/XLSX tables into Markdown chunks, indexes dense embeddings (`pgvector`) + sparse keywords (`tsvector` BM25), merges with Reciprocal Rank Fusion (RRF), and applies semantic reranking + cosine semantic caching for repeat queries.
- **Agentic Orchestration:**
  - **Google ADK** coordinates parallel domain reviewers (e.g., *Legal*, *Compliance*, *Financial* sub-agents) with deterministic Python citation verification.
  - **LangGraph** handles stateful Corrective RAG (CRAG) loops and Postgres-checkpointed `interrupt_before` Human-in-the-Loop (HITL) approvals.
  - **FastMCP** (`stdio` / JSON-RPC) exposes internal lookup tools dynamically to agents.
- **Quality Gates:** Golden-set evaluation suite running **DeepEval** and **RAGAS** (faithfulness, context precision, answer relevancy) inside CI/CD before deploying new prompts or retrievers.

---

## 3. Canonical Entities & Naming Convention Across Code Snippets

To maintain total consistency across all 26 articles, code snippets use these exact canonical names whenever illustrating the Document Review Service:

| Concept | Canonical Name in Code Snippets |
|---|---|
| Core entities | `ReviewJob`, `DocumentChunk`, `Citation`, `TenantContext` |
| API endpoints | `POST /v1/reviews`, `GET /v1/reviews/{job_id}`, `GET /v1/reviews/{job_id}/events` (SSE) |
| Hexagonal ports | `ReviewRepository`, `JobQueuePort`, `LeaseStorePort`, `LLMGatewayPort` |
| Postgres tables | `documents`, `document_chunks`, `review_jobs`, `audit_logs` |
| Firestore collections | `review_leases/{job_id}`, `review_streams/{job_id}/events/{seq}` |
| Pub/Sub topics | `review-jobs-requested`, `review-events-progress`, `review-jobs-dlq` |
| ADK / Agent names | `ReviewCoordinator`, `ComplianceReviewerAgent`, `CitationVerifierTool` |

*Note:* Guides in Layer 0 (e.g., Python classes or MRO) may introduce brief standalone snippets first to isolate syntax cleanly, then immediately apply the pattern to `ReviewJob` or `LeaseStorePort` in the second half of the article.
