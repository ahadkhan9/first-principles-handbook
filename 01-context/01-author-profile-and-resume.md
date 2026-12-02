# Author Profile, Resume Capture & Coverage Matrix

> **Privacy Note:** Public portfolio contact details only (`ahadkhan5547@gmail.com`, `github.com/ahadkhan9`, `linkedin.com/in/ahadkhan9`, `ahad.works`, `meridian.ahad.works`). Private phone numbers and internal client identifiers are intentionally excluded from this public specification.

---

## 1. Candidate Snapshot

- **Name:** Ahad Ahmad Khan
- **Location:** Bengaluru, India
- **Experience Level:** ~2 Years of Experience (Dec 2024 – Present at Capgemini; B.Tech IT 2020–2024)
- **Role Focus:** AI Engineer / Backend & Distributed LLM Systems Engineer
- **Public Links:**
  - Website: `ahad.works`
  - Flagship Project Live: `meridian.ahad.works`
  - GitHub: `github.com/ahadkhan9`
  - LinkedIn: `linkedin.com/in/ahadkhan9`
  - Email: `ahadkhan5547@gmail.com`

---

## 2. Canonical Nov 29, 2026 Resume Capture

Two tailored PDF variants of the November 29, 2026 resume are included in this repository:
- [`resume/Ahad_Ahmad_Khan_AI_Engineer_Resume_Backend.pdf`](resume/Ahad_Ahmad_Khan_AI_Engineer_Resume_Backend.pdf) — *Distributed LLM Backends, Async FastAPI & Cloud Systems* emphasis
- [`resume/Ahad_Ahmad_Khan_AI_Engineer_Resume_GenAI.pdf`](resume/Ahad_Ahmad_Khan_AI_Engineer_Resume_GenAI.pdf) — *Production LLM Systems, RAG, Agents & Cloud APIs* emphasis

Both share the exact same underlying experience, projects, and skill set. Below is the complete union captured verbatim in structure.

### Headlines & Summaries

- **Variant A (Backend/Distributed Focus):**
  - *Headline:* **AI Engineer | Distributed LLM Backends, Async FastAPI & Cloud Systems**
  - *Summary:* AI Engineer at Capgemini with ~2 years of experience building distributed async Python and FastAPI LLM backends, event-driven Cloud Run Jobs, and multi-cloud AI APIs on GCP and Azure. Focuses on Pydantic v2, SSE streaming, Pub/Sub, Firestore, PostgreSQL RBAC, OAuth2/OIDC, and Docker.
- **Variant B (AI/Agents/RAG Focus):**
  - *Headline:* **AI / GenAI Engineer | Production LLM Systems, RAG, Agents & Cloud APIs**
  - *Summary:* AI Engineer at Capgemini with ~2 years of experience shipping multi-agent platforms, hybrid RAG pipelines, and async FastAPI services on GCP and Azure. Builds stateful LLM orchestration (Google ADK, LangGraph, MCP), pgvector/Azure AI Search retrieval across 5,000+ documents, and DeepEval/RAGAS CI gates.

### Technical Skills Taxonomy

| Category | Exact Skills Listed |
|---|---|
| **Languages & Backend** | Python (`AsyncIO`, `Pydantic v2`, Type Hints), SQL, FastAPI, REST APIs, Microservices, Server-Sent Events (SSE), WebSockets, Redis, Hexagonal Architecture |
| **Cloud, Data & DevOps** | Google Cloud (Cloud Run, Cloud Run Jobs, Pub/Sub, Firestore, Cloud SQL PostgreSQL, GCS, Vertex AI), Microsoft Azure (Azure OpenAI, Cosmos DB, Blob Storage), Docker, GitHub Actions CI/CD, Terraform, LLMOps / MLOps |
| **Agentic AI & LLMs** | Generative AI (GenAI), Large Language Models (LLMs), Agentic AI / AI Agents, Multi-Agent Systems, Google ADK, LangGraph, LangChain, AutoGen (AG2), Model Context Protocol (MCP), FastMCP, Tool/Function Calling, Prompt Engineering, Structured Outputs, Human-in-the-Loop (HITL), LoRA/PEFT, INT4 Quantization, Ollama |
| **RAG & Search** | Retrieval-Augmented Generation (RAG), Hybrid Search (BM25 + Dense Vector + RRF), Corrective/Adaptive RAG, Semantic Reranking, Embeddings, NLP, Vector Databases (`pgvector`, `ChromaDB`), Vertex AI Search, Azure AI Search, Document AI (OCR & Table Extraction), Semantic Caching |
| **Evals, Security & Observability** | DeepEval, RAGAS, LLM-as-a-Judge, Golden-Set CI Gates, Latency & Cost Optimization, OpenTelemetry, Cloud Trace, Cloud Logging, OAuth2/OIDC (JWKS, RFC 7662), PostgreSQL RBAC, Prompt-Injection & PII Guardrails, Pytest |

### Work Experience — Capgemini (Dec 2024 – Present · Bengaluru, India)

**Role:** AI Engineer

1. **Async FastAPI Orchestrator & SSE Relay:**
   Engineered an async FastAPI and Pydantic v2 orchestrator (Hexagonal architecture) with SSE `Last-Event-ID` replay and a Firestore + Pub/Sub relay that cut open-stream polling reads by 95% (4 to 0.2 reads/sec), instrumented with OpenTelemetry (Cloud Logging, Cloud Trace) and Pytest CI gates.
2. **20+ Workflow Multi-Agent Platform & Cloud Run Decoupling:**
   Co-designed a 20+ workflow document and review automation platform using Python, Google ADK, and Vertex AI (Gemini, Claude), cutting manual review time by ~35%. Decoupled FastAPI on Cloud Run from Cloud Run Job workers using Cloud Pub/Sub and versioned Firestore contracts (leases, fencing, checkpoints, idempotency).
3. **Enterprise Auth, Postgres RBAC & MCP Discovery:**
   Implemented enterprise OAuth2/OIDC authentication (JWKS, RFC 7662 introspection), API gateway policies, and async PostgreSQL RBAC across 22 tested routes; integrated MCP servers for dynamic agent tool discovery, cutting manual data gathering effort by ~50%.
4. **Document Extraction & Hybrid RAG Microservices:**
   Built stateless document extraction microservices (PDF, DOCX, PPTX, XLSX OCR, Markdown tables, GCS spill) for Vertex AI Search and Document AI, and delivered Azure AI Search hybrid RAG (BM25, dense vector, Cosmos DB sessions) across 5,000+ documents serving 1,000+ daily FastAPI requests.
5. **Parallel Review Pipeline & CI Eval Gates:**
   Shipped a parallel multi-domain document review pipeline pairing Google ADK agents with deterministic Python guardrails and page-verified citations, gated in Docker and GitHub Actions CI/CD via DeepEval and RAGAS golden-set checks.

### Projects

#### 1. Meridian — Production Agentic Orchestration & Corrective RAG Server (`meridian.ahad.works`)
*Stack:* Python, FastAPI, LangGraph, FastMCP, `pgvector`, RAGAS
- Engineered cosine semantic caching (<15ms hits), FastMCP (`stdio`/JSON-RPC) tool discovery, Postgres-checkpointed `interrupt_before` HITL resume flows, and SSE token/citation streaming.
- Built a stateful LangGraph agent server with Corrective RAG (CRAG) query rewriting, hybrid retrieval (PostgreSQL `tsvector` BM25, `pgvector`, RRF), and multi-tenant Row-Level Security (RLS) isolation.
- Added prompt-injection and PII redaction guardrails, alongside automated RAGAS checks for faithfulness, context precision, and answer relevancy.

#### 2. MiA-RAG — Mindscape-Aware Retrieval-Augmented Generation (`github.com/ahadkhan9/MiA-RAG`)
*Stack:* Python, Ollama, HuggingFace, LoRA/PEFT, ChromaDB, BM25
- Reproduced hierarchical mindscape RAG (`arXiv:2512.17220`) using chunk-to-global summaries, improving retrieval accuracy by 25% over standard RAG on NarrativeQA via 3-channel hybrid search (ChromaDB, BM25, RRF) and LLM reranking.
- Served INT4-quantized, LoRA-adapted `MiA-Emb-8B` and `Qwen2.5-14B-Instruct` locally via Ollama at zero API cost, paired with a Streamlit LLM-as-a-judge evaluation UI.

### Education
- **GL Bajaj Institute of Technology & Management** (2020 – 2024 · Greater Noida, Uttar Pradesh) — B.Tech in Information Technology

---

## 3. Calibration & Coverage Matrix

### Why 2-YOE Calibration Matters
With ~2 years of production experience, the goal of this handbook is **complete command over every foundational and applied layer on the resume**—from Python classes and HTTP methods all the way to Pub/Sub retries and Google ADK—without pretending to be a 12-year Staff distributed systems researcher. Every topic must feel grounded, honest, and mentally traceable end-to-end.

### Resume-to-Handbook Coverage Matrix

| Resume Claim / Keyword | Primary Guide(s) in Handbook |
|---|---|
| Python `AsyncIO`, Type Hints, Classes/OOP, Context Managers | Layer 0: Guides `01`–`03`, `05` |
| `Pydantic v2`, Structured Outputs | Layer 0: Guide `04` (`Pydantic v2 from First Principles`) |
| `REST APIs`, HTTP verbs (`GET`/`POST`/`PUT`/`PATCH`/`DELETE`), Headers | Layer 1: Guide `06` (`HTTP & REST from First Principles`) |
| `FastAPI`, Dependency Injection (`Depends`), ASGI | Layer 1: Guide `07` (`FastAPI Internals & Dependency Injection`) |
| `Hexagonal Architecture` in FastAPI | Layer 1: Guide `08` (`Hexagonal Architecture in FastAPI`) |
| `SSE (Last-Event-ID)`, `WebSockets`, Streaming | Layer 1: Guide `09` (`Streaming APIs: SSE, WebSockets & Backpressure`) |
| `SQL`, `Cloud SQL PostgreSQL`, `B-Trees`, `Row-Level Security` | Layer 2: Guides `10`–`12`; Layer 3: Guide `14` |
| `Redis`, `Semantic Caching` (<15ms hits) | Layer 2: Guide `13` (`Caching from First Principles`) |
| `OAuth2/OIDC (JWKS, RFC 7662)`, `PostgreSQL RBAC`, `RLS` | Layer 3: Guide `14` (`Authentication, Authorization, OAuth2/OIDC & RBAC`) |
| `API Gateway Policies`, `Prompt-Injection & PII Guardrails` | Layer 3: Guide `15` (`API Boundaries & AI Guardrails`) |
| `Git` workflow & internals | Layer 4: Guide `16` (`Git from First Principles`) |
| `Docker`, container internals, memory/OOM | Layer 4: Guide `17` (`Docker & Containers from First Principles`) |
| `GitHub Actions CI/CD`, `Pytest`, `Terraform` | Layer 4: Guide `18` (`CI/CD Pipelines & Infrastructure as Code`) |
| `Cloud Run`, `Cloud Run Jobs`, `VPC`, `IAM` | Layer 5: Guides `19`–`20` |
| `Cloud Pub/Sub` decoupling | Layer 5: Guide `21` (`Event-Driven Decoupling with Cloud Pub/Sub`) |
| `Firestore` contracts (leases, fencing, checkpoints, idempotency), `GCS`, `Vertex AI`, `Document AI` | Layer 5: Guide `22` (`Firestore Contracts & GCP AI Infrastructure`) |
| `OpenTelemetry`, `Cloud Trace`, `Cloud Logging` | Layer 5: Guide `23` (`Observability: OpenTelemetry, Cloud Trace & Structured Logging`) |
| `Hybrid Search (BM25 + pgvector + RRF)`, `CRAG`, `MiA-RAG`, `OCR` | Layer 6: Guide `24` (`RAG, Hybrid Search & Document Extraction`) |
| `Google ADK`, `LangGraph`, `HITL (interrupt_before)`, `MCP / FastMCP` | Layer 6: Guide `25` (`Google ADK, LangGraph & MCP`) |
| `DeepEval`, `RAGAS`, `Golden-Set CI Gates`, `LoRA/PEFT`, `INT4`, `Ollama` | Layer 6: Guide `26` (`AI Evals, CI Gates & Local Model Serving`) |
