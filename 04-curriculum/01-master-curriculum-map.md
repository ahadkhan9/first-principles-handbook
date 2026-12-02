# Master Curriculum Map (7 Layers · 26 Interconnected Guides)

> Every guide has a strict **true floor**, **2-YOE production core**, **key visual anchors**, and an explicit **Depth Ceiling ("Stop Here")** so nothing drifts into Staff/PhD rabbit holes. All code examples trace back to the shared [**Document Review Service**](../01-context/03-running-reference-system.md).

---

## Layer 0 · Python from the Ground Up (5 Guides)

### 01. Objects, Classes, `self` and the Python Data Model
- **Slug:** `python-objects-classes-and-data-model`
- **Prerequisites:** None (Entry guide)
- **Core Concepts:**
  - Variables as **name-to-object bindings** (references, mutability vs. rebinding, why mutable default arguments `def f(items=[])` bite).
  - What a `class` actually allocates: `__dict__`, instance namespace vs. class namespace, how `job.start()` desugars to `ReviewJob.start(job)` (the truth about `self`).
  - `__new__` vs `__init__`, `@dataclass` (and `frozen=True` value objects), `@property` invariants.
  - Python's Data Model (`__repr__`, `__eq__`, `__hash__`, `__len__`) — why two objects with equal fields aren't dict keys until you define `__eq__` + `__hash__`.
- **Key Anchors:** `memory-layout` diagram (name bindings + stack frame → heap `PyObject` + class `__dict__`); *Fluent Python*-style `:::compare` showing raw class boilerplate vs. clean `@dataclass`.
- **2-YOE Depth Ceiling (Stop Here):** Skips custom metaclasses (`type.__new__`), C-API `PyObject_HEAD` struct macros, and `__slots__` memory micro-tuning.
- **Resume Anchors:** `Python`, `Type Hints`, `Hexagonal Domain Entities`
- **Connects Next:** `python-inheritance-mro-and-composition`, `pydantic-v2-from-first-principles`

### 02. Inheritance, MRO and Composition
- **Slug:** `python-inheritance-mro-and-composition`
- **Prerequisites:** `python-objects-classes-and-data-model`
- **Core Concepts:**
  - Attribute lookup order: instance → class → base classes.
  - How `super()` works and why **C3 Linearization (MRO)** exists (avoiding the diamond problem without calling base `__init__` twice).
  - Why deep inheritance hierarchies rot in production backends (tight coupling, fragile base class problem).
  - **Composition over Inheritance** using `abc.ABC` vs. structural subtyping with `typing.Protocol` — setting up the exact `ReviewRepository` Port used later in Hexagonal FastAPI.
- **Key Anchors:** `tree` diagram (Diamond Inheritance MRO traversal order vs. flat Composition with `Protocol` ports); `:::compare` (4-level `BaseExtractor` subclass hierarchy vs. composed `Parser + StoragePort`).
- **2-YOE Depth Ceiling (Stop Here):** Skips deriving C3 merge algorithms by hand and `ABCMeta.__instancecheck__` internals.
- **Resume Anchors:** `Hexagonal Architecture`, `Type Hints`, `Python`
- **Connects Next:** `hexagonal-architecture-in-fastapi`, `functions-decorators-and-context-managers`

### 03. Functions, Decorators, Context Managers and Type Hints
- **Slug:** `functions-decorators-and-context-managers`
- **Prerequisites:** `python-objects-classes-and-data-model`
- **Core Concepts:**
  - Functions as first-class objects, lexical closures, and late-binding closure traps in loops.
  - How `@decorator` works (`fn = wrapper(fn)`), preserving metadata with `functools.wraps`, and parameterized retry/timing decorators.
  - Context managers (`with` / `async with`, `__enter__`/`__exit__`, `@contextmanager`) for deterministic DB connection/lock cleanup even on exceptions—directly explaining FastAPI `yield` dependencies.
  - Modern Type Hints (`Annotated`, `TypeVar`, `Generic`, `Union`/`|`) as runtime-inspectable metadata used by Pydantic and FastAPI.
- **Key Anchors:** `sequence` / `steps` walkthrough showing `yield` execution before and after an endpoint exception; `:::traces` of leaked vs. context-managed DB connections.
- **2-YOE Depth Ceiling (Stop Here):** Skips writing custom mypy plugins and `ParamSpec` higher-kinded type gymnastics.
- **Resume Anchors:** `Python`, `Type Hints`, `FastAPI Depends yield`
- **Connects Next:** `pydantic-v2-from-first-principles`, `fastapi-internals-and-di`

### 04. Pydantic v2 from First Principles
- **Slug:** `pydantic-v2-from-first-principles`
- **Prerequisites:** `python-objects-classes-and-data-model`, `functions-decorators-and-context-managers`
- **Core Concepts:**
  - Why Python runtime dictionaries fail silently at network/LLM boundaries ("parse, don't validate").
  - How Pydantic v2 separates the Python API from the Rust `pydantic-core` schema validator (`SchemaValidator`), and why it is dramatically faster than v1.
  - `BaseModel` vs. `dataclass` vs. `TypedDict`; `ConfigDict(strict=True, from_attributes=True, extra="forbid")`; `Field` constraints; `field_validator` / `model_validator`.
  - Structured LLM outputs (`response_format` / JSON Schema generation via `model_json_schema()`).
- **Key Anchors:** `pipeline` diagram (Untrusted JSON bytes → `pydantic-core` Rust tree → validated `ReviewRequest` → Domain Entity); `:::compare` (lax coercion trap `"false"` → `True` vs. `StrictBool` / boundary config).
- **2-YOE Depth Ceiling (Stop Here):** Skips writing custom `GetPydanticSchema` core-schema hooks and PyO3 Rust FFI internals.
- **Resume Anchors:** `Pydantic v2`, `Structured Outputs`, `FastAPI`
- **Connects Next:** `fastapi-internals-and-di`, `google-adk-langgraph-and-mcp`

### 05. Python AsyncIO and the Event Loop
- **Slug:** `python-async-and-event-loop` *(Migrate & streamline existing `python-async-first-principles.html`)*
- **Prerequisites:** `functions-decorators-and-context-managers`
- **Core Concepts:**
  - Thread stack vs. heap-allocated coroutine frame (`async def` returns an unstarted coroutine object; `await` yields control).
  - Single-threaded cooperative scheduling: the `asyncio` event loop, ready queue, timer heap, and OS I/O selector (`epoll`/`kqueue`).
  - The GIL scope: why CPU-bound work and sync blocking (`requests.get`, `time.sleep`) freeze the loop, and `asyncio.to_thread` vs. `ProcessPoolExecutor`.
  - `asyncio.gather` vs. `TaskGroup` structured concurrency and `asyncio.Semaphore` backpressure.
- **Key Anchors:** `memory-layout` (OS thread stack vs. heap coroutine frame); `state-machine` (Coroutine lifecycle `CREATED → RUNNING ↔ SUSPENDED → CLOSED`); `lanes` timeline (`asyncio.gather` vs. sequential `await`).
- **2-YOE Depth Ceiling (Stop Here):** Skips CPython `ceval.c` bytecode frame evaluation and custom `AbstractEventLoop` C extensions.
- **Resume Anchors:** `Python AsyncIO`, `Event Loop`, `AnyIO`, `FastAPI`
- **Connects Next:** `fastapi-internals-and-di`, `streaming-sse-and-websockets`

---

## Layer 1 · HTTP, REST and FastAPI Craft (4 Guides)

### 06. HTTP and REST from First Principles
- **Slug:** `http-and-rest-from-first-principles` *(Migrate existing `2026-12-02-rest-api-first-principles.html`)*
- **Prerequisites:** None (or light bridge from Layer 0)
- **Core Concepts:**
  - Raw HTTP/1.1 wire bytes over TCP (`POST /v1/reviews HTTP/1.1`, headers, `\r\n`, body).
  - What each HTTP verb promises: `GET` (safe + idempotent + cacheable), `POST` (non-idempotent create/action), `PUT` (idempotent full replace), `PATCH` (partial update), `DELETE` (idempotent delete).
  - Status codes as client instructions (`200/201/202/204`, `304`, `400/401/403/404/409/422/429`, `500/502/503/504`).
  - `Idempotency-Key` and optimistic concurrency (`ETag` + `If-Match` → `412`) for retry-safe APIs.
- **Key Anchors:** ```` ```wire ```` raw HTTP trace; `sequence` diagram (dropped ACK retry without vs. with `Idempotency-Key`); `lanes` timeline (HTTP/1.1 HoL blocking vs. HTTP/2).
- **2-YOE Depth Ceiling (Stop Here):** Skips RFC 9114 HTTP/3 QUIC packet encryption and TCP congestion window math.
- **Resume Anchors:** `REST APIs`, `Idempotency`, `HTTP`
- **Connects Next:** `fastapi-internals-and-di`, `streaming-sse-and-websockets`, `event-driven-pubsub`

### 07. FastAPI Internals and Dependency Injection (`Depends`)
- **Slug:** `fastapi-internals-and-di`
- **Prerequisites:** `http-and-rest-from-first-principles`, `pydantic-v2-from-first-principles`, `python-async-and-event-loop`
- **Core Concepts:**
  - How ASGI (`scope`, `receive`, `send`) connects Uvicorn → Starlette → FastAPI.
  - The **Two Doors** routing trap: `async def` runs directly on the event loop; plain `def` is offloaded to AnyIO's worker threadpool (default 40 tokens)—and how blocking inside `async def` starves the entire worker.
  - How `Depends()` builds and resolves a **per-request Directed Acyclic Graph (DAG)**, why sub-dependencies are cached per request by default (`use_cache=True`), and how `yield` dependencies guarantee cleanup after response streaming.
  - Clean testing without mocks-everywhere via `app.dependency_overrides`.
- **Key Anchors:** `branch-flow` diagram (Incoming request → `async def` event loop vs `def` AnyIO threadpool + `Depends()` DAG); ```` ```wire ```` ASGI lifecycle events (`http.request` → `http.response.start` → `http.response.body`).
- **2-YOE Depth Ceiling (Stop Here):** Skips writing custom ASGI servers and Starlette's `Routing` radix/regex compiler details.
- **Resume Anchors:** `FastAPI`, `Pydantic v2`, `AsyncIO`, `Pytest`
- **Connects Next:** `hexagonal-architecture-in-fastapi`, `streaming-sse-and-websockets`

### 08. Hexagonal Architecture in FastAPI
- **Slug:** `hexagonal-architecture-in-fastapi`
- **Prerequisites:** `python-inheritance-mro-and-composition`, `fastapi-internals-and-di`
- **Core Concepts:**
  - The failure mode of "fat route handlers" (Pydantic schemas mixed with SQLAlchemy queries and SDK calls—impossible to test without live Postgres and LLM keys).
  - Ports & Adapters (*Cosmic Python* pattern): Pure **Domain** (`ReviewJob` dataclasses/entities) → **Application / Service Layer** → **Ports** (`Protocol` interfaces: `ReviewRepository`, `LLMGatewayPort`) → **Adapters** (FastAPI router, Postgres repo, Vertex AI adapter).
  - Strict boundary rule: Pydantic v2 models stay at the HTTP driving adapter; ORM/SQL rows stay in the DB driven adapter; Domain stays framework-free.
  - Testing the entire review state machine in milliseconds using in-memory Fake adapters + `dependency_overrides`.
- **Key Anchors:** `boundary-map` diagram (Driving HTTP/CLI Adapters → Hexagon Ports → Pure Domain Core → Driven Postgres/Firestore/Vertex Adapters); `:::compare` (tangled route handler vs. clean Port + Fake test).
- **2-YOE Depth Ceiling (Stop Here):** Skips full Event-Driven DDD CQRS Event Sourcing frameworks and multi-package monorepo build orchestration.
- **Resume Anchors:** `Hexagonal Architecture`, `FastAPI`, `Pydantic v2`, `Pytest`
- **Connects Next:** `relational-sql-execution`, `cloud-run-and-jobs`

### 09. Streaming APIs: SSE (`Last-Event-ID`), WebSockets and Backpressure
- **Slug:** `streaming-sse-and-websockets`
- **Prerequisites:** `http-and-rest-from-first-principles`, `fastapi-internals-and-di`
- **Core Concepts:**
  - Why LLM token and progress streaming picks **Server-Sent Events (SSE)** over WebSockets for unidirectional streams (HTTP-native, automatic reconnect, works through proxies/Cloud Run).
  - Exact SSE wire format (`id:`, `event:`, `data:`, `\n\n`), `Last-Event-ID` header on reconnect, and replay from a bounded event log.
  - Replacing expensive DB polling (`4 reads/sec`) with a Pub/Sub + Firestore relay (`0.2 reads/sec` — 95% reduction).
  - Connection timeouts, heartbeats (`: keep-alive\n\n`), client disconnects (`request.is_disconnected()`), and backpressure.
- **Key Anchors:** ```` ```wire ```` SSE event stream + `Last-Event-ID` reconnect header; `sequence` diagram (Client disconnect mid-stream → reconnect with `Last-Event-ID: 42` → replay missed events → live Pub/Sub relay).
- **2-YOE Depth Ceiling (Stop Here):** Skips WebSocket RFC 6455 binary frame bitmasking and custom nginx `epoll` kernel socket buffer tuning.
- **Resume Anchors:** `SSE Last-Event-ID`, `WebSockets`, `Firestore + Pub/Sub Relay`
- **Connects Next:** `event-driven-pubsub`, `firestore-and-gcp-ai`

---

## Layer 2 · Databases and Caching (4 Guides)

### 10. Relational Databases and the SQL Execution Model
- **Slug:** `relational-databases-and-sql-execution`
- **Prerequisites:** None (or `hexagonal-architecture-in-fastapi`)
- **Core Concepts:**
  - Why relational schemas (primary keys, foreign keys, `CHECK`/`UNIQUE` constraints) enforce invariants once at the data boundary rather than hoping every microservice remembers.
  - Logical SQL writing order (`SELECT ... FROM ... WHERE`) vs. **actual engine execution order** (`FROM` → `JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`).
  - Connection pooling (`asyncpg` / `psycopg` pool) and why serverless containers exhaust Postgres `max_connections` without pooling.
  - Reading `EXPLAIN (ANALYZE, BUFFERS)` without guessing.
- **Key Anchors:** `pipeline` diagram (SQL Parser → Planner/Cost Estimator → Executor → Buffer Pool); ```` ```wire ```` annotated `EXPLAIN (ANALYZE, BUFFERS)` output.
- **2-YOE Depth Ceiling (Stop Here):** Skips writing custom PostgreSQL query planner cost constants and genetic query optimization (`GEQO`).
- **Resume Anchors:** `SQL`, `Cloud SQL PostgreSQL`, `Async Postgres`
- **Connects Next:** `database-indexing-and-btrees`, `transactions-locks-and-mvcc`

### 11. Database Indexing and B-Trees, from Disk Up
- **Slug:** `database-indexing-and-btrees` *(Migrate & upgrade existing `2026-12-02-database-indexing-first-principles.html` with true `tree` + `memory-layout` SVGs)*
- **Prerequisites:** `relational-databases-and-sql-execution`
- **Core Concepts:**
  - Why disks read **8 KB pages** (not individual rows), heap files, and sequential scan buffer eviction.
  - B+Tree fanout (~500 keys/page → 125M keys in 3 hops), leaf page links, and TID pointers.
  - Secondary index random heap I/O vs. Index-Only Scans (`INCLUDE` covering columns).
  - Composite index ordering (equality first, range last, leftmost prefix) and write amplification.
- **Key Anchors:** `memory-layout` (8 KB heap page anatomy: `PageHeader → Line Pointers → Free Space ← Tuples`); `tree` (3-level B+Tree traversal to leaf TID); `sequence` (Secondary index vs. Index-Only Scan).
- **2-YOE Depth Ceiling (Stop Here):** Skips B-link-tree concurrent page split latches and InnoDB undo log segment formats.
- **Resume Anchors:** `PostgreSQL`, `SQL`, `Latency Optimization`
- **Connects Next:** `transactions-locks-and-mvcc`, `rag-hybrid-search-and-extraction`

### 12. Transactions, Locks and Concurrency Basics
- **Slug:** `transactions-locks-and-mvcc`
- **Prerequisites:** `database-indexing-and-btrees`
- **Core Concepts:**
  - ACID without textbook fog: what `BEGIN ... COMMIT` guarantees when a process crashes mid-request.
  - **MVCC (Multi-Version Concurrency Control)** in Postgres: why readers don't block writers (`xmin`/`xmax` tuple visibility).
  - Read-modify-write race conditions (two workers claiming the same `ReviewJob` or decrementing quota simultaneously).
  - Pessimistic locking (`SELECT ... FOR UPDATE SKIP LOCKED`) vs. Optimistic concurrency control (`WHERE version = old_version` / HTTP `ETag`).
- **Key Anchors:** `sequence` diagram (Lost update race vs. Optimistic version check / `FOR UPDATE SKIP LOCKED`); `memory-layout` (MVCC row versions `v1 (xmax=105)` → `v2 (xmin=105)`).
- **2-YOE Depth Ceiling (Stop Here):** Skips Serializable Snapshot Isolation (SSI) `SIREAD` predicate lock graphs and 2PC distributed coordinators.
- **Resume Anchors:** `PostgreSQL`, `Idempotency`, `Concurrency`
- **Connects Next:** `caching-redis-and-semantic`, `firestore-and-gcp-ai`

### 13. Caching from First Principles (Redis and Semantic Caching)
- **Slug:** `caching-redis-and-semantic`
- **Prerequisites:** `http-and-rest-from-first-principles`, `relational-databases-and-sql-execution`
- **Core Concepts:**
  - Why caching trades **staleness for latency** (RAM microsecond reads vs. disk/LLM hundreds-of-ms).
  - Patterns: **Cache-Aside**, Write-Through, TTL jitter, and Eviction (`LRU` / `LFU`).
  - Classic failure modes: **Cache Stampede / Thundering Herd** (singleflight/lock), Hot Keys, and Cache Penetration.
  - **Semantic Caching for LLMs:** Hashing exact strings misses `"What's the refund rule?"` vs `"Explain refund policy"`; embedding the prompt and matching cosine similarity (`>= 0.92`) in Redis/`pgvector` for `<15ms` hits—plus tenant-isolation and threshold traps.
- **Key Anchors:** `branch-flow` diagram (Exact key check → Semantic vector similarity threshold check `>= τ` → Hit `<15ms` vs Miss → LLM + Async Cache Write); `:::compare` (Cache Stampede vs. Jittered TTL + Lock).
- **2-YOE Depth Ceiling (Stop Here):** Skips Redis Raft/Sentinel quorum elections and LFU Morris counter probability math.
- **Resume Anchors:** `Redis`, `Semantic Caching (<15ms hits)`, `Latency & Cost Optimization`
- **Connects Next:** `rag-hybrid-search-and-extraction`, `authn-authz-and-rbac`

---

## Layer 3 · Auth, Security and Boundaries (2 Guides)

### 14. Authentication, Authorization, OAuth2/OIDC and RBAC
- **Slug:** `authn-authz-and-rbac` *(Migrate & enrich existing `2026-12-02-authn-authz-first-principles.html`)*
- **Prerequisites:** `http-and-rest-from-first-principles`, `relational-databases-and-sql-execution`
- **Core Concepts:**
  - **AuthN vs. AuthZ**, opaque stateful sessions vs. stateless signed JWTs (3-segment anatomy + key rotation via **JWKS**).
  - Why stateless JWTs can't be revoked instantly, and when enterprise APIs pair JWTs with **RFC 7662 Token Introspection** (plus short Redis TTL cache).
  - OAuth 2.0 + OIDC + PKCE flow in plain mechanics.
  - Authorization models (**ACL vs. RBAC vs. ABAC vs. ReBAC**) and **Defense-in-Depth**: FastAPI RBAC dependency + **PostgreSQL Row-Level Security (RLS)** (`CREATE POLICY tenant_isolation`) so a bug in Python still cannot leak another tenant's rows.
- **Key Anchors:** `memory-layout` (JWT Header.Payload.Signature byte anatomy); `boundary-map` (PEP API Gateway / FastAPI → PDP RBAC → Postgres RLS Policy); `sequence` (JWKS verify vs. RFC 7662 introspection).
- **2-YOE Depth Ceiling (Stop Here):** Skips SAML 2.0 XML canonicalization signatures and Google Zanzibar Spanner tuple-graph sharding.
- **Resume Anchors:** `OAuth2/OIDC (JWKS, RFC 7662)`, `PostgreSQL RBAC`, `Multi-Tenant RLS`
- **Connects Next:** `api-boundaries-and-ai-guardrails`, `cloud-infrastructure-mental-model`

### 15. API Boundaries and AI Guardrails
- **Slug:** `api-boundaries-and-ai-guardrails`
- **Prerequisites:** `authn-authz-and-rbac`, `pydantic-v2-from-first-principles`
- **Core Concepts:**
  - API Gateway responsibilities vs. app responsibilities: TLS termination, rate limiting (Token Bucket vs. Sliding Window), payload size caps, request ID injection.
  - **Prompt Injection** (direct & indirect inside uploaded PDFs!) — why LLMs cannot reliably separate "instructions" from "data" in one context window.
  - **Deterministic Python Guardrails** before and after LLM calls: MIME/size checks, regex/NER **PII redaction** before external API egress, strict Pydantic output schema validation, and **page-verified citation grounding** (refusing claims not backed by retrieved chunk IDs).
- **Key Anchors:** `pipeline` diagram (Untrusted PDF → Deterministic Sanitizer & PII Redactor → LLM/ADK → Citation Grounding Verifier → Response); `:::traces` (indirect injection inside DOCX table caught by deterministic boundary).
- **2-YOE Depth Ceiling (Stop Here):** Skips adversarial gradient suffix attacks and mechanistic interpretability safety probes.
- **Resume Anchors:** `API Gateway Policies`, `Prompt-Injection & PII Guardrails`, `Deterministic Python Guardrails`
- **Connects Next:** `google-adk-langgraph-and-mcp`, `ai-evals-and-local-models`

---

## Layer 4 · Git, CI/CD and Containers (3 Guides)

### 16. Git from First Principles
- **Slug:** `git-from-first-principles`
- **Prerequisites:** None (Entry foundational guide)
- **Core Concepts:**
  - Git is not a list of diffs—it is a **content-addressed object store** (`blob`, `tree`, `commit`) where every commit is a full snapshot linked to a parent.
  - Branches and `HEAD` are just 41-byte text files containing a SHA hash.
  - The Three Trees: Working Directory, Staging Index, Repository.
  - **`merge` vs `rebase`**, `cherry-pick`, fast-forward vs 3-way merge, why rebasing shared branches breaks teammates, and rescuing "deleted" commits with **`git reflog`**.
- **Key Anchors:** `memory-layout` / `tree` diagram (Commit → Tree → Blob object graph + `HEAD → main` pointer); `:::compare` (`git merge` history preservation vs. `git rebase` linear replay).
- **2-YOE Depth Ceiling (Stop Here):** Skips zlib packfile delta heuristics and custom Git plumbing protocol v2 wire negotiation.
- **Resume Anchors:** `Git`, `CI/CD`
- **Connects Next:** `docker-and-containers-from-first-principles`, `cicd-and-terraform-iac`

### 17. Docker and Containers from First Principles
- **Slug:** `docker-and-containers-from-first-principles`
- **Prerequisites:** `git-from-first-principles`
- **Core Concepts:**
  - Containers are **not lightweight VMs**—they are ordinary Linux processes sharing the host kernel, isolated by **Namespaces** (`pid`, `net`, `mnt`) and constrained by **cgroups** (CPU/memory limits).
  - Image layers & **OverlayFS** copy-on-write: why `COPY requirements.txt` before `COPY . .` saves 90% of CI build time, and multi-stage builds shrink 1.2 GB Python images to ~180 MB.
  - Container networking (`bridge`, embedded DNS `127.0.0.11`, `0.0.0.0` vs `127.0.0.1` bind trap).
  - Why containers die silently with **`Exit Code 137`**: `SIGKILL` (`128 + 9`) from the Linux OOM Killer when Python + OCR/embeddings exceed the cgroup memory limit.
- **Key Anchors:** `boundary-map` (Host Linux Kernel shared across Container Namespaces + cgroups); `stack` (Multi-stage Dockerfile OverlayFS layers); `:::traces` (`127.0.0.1:8000` unreachable vs `0.0.0.0:8000`, `Exit 137` OOM trace).
- **2-YOE Depth Ceiling (Stop Here):** Skips writing `runc` seccomp BPF filters and CNI eBPF packet routing internals.
- **Resume Anchors:** `Docker`, `Linux OOM / Exit 137`, `Stateless Microservices`
- **Connects Next:** `cicd-and-terraform-iac`, `cloud-run-and-jobs`

### 18. CI/CD Pipelines and Infrastructure as Code (GitHub Actions and Terraform)
- **Slug:** `cicd-and-terraform-iac`
- **Prerequisites:** `git-from-first-principles`, `docker-and-containers-from-first-principles`
- **Core Concepts:**
  - What a GitHub Actions runner actually executes on push/PR (ephemeral VM, checkout, cache, test, build, artifact push).
  - Gating production merges with fast deterministic checks (`ruff`, `pytest` with Hexagonal Fakes) + **AI Golden-Set Gates** (`DeepEval` / `RAGAS` thresholds before promoting an image).
  - Why clicking Cloud Console settings breaks teams ("ClickOps drift"), and how **Terraform** fixes it via **Declarative State** (`Desired HCL ↔ State File ↔ Real Cloud API` → `plan` → `apply`).
  - Immutable artifact promotion (deploy the tested SHA digest, never rebuild per environment).
- **Key Anchors:** `pipeline` diagram (PR → Lint & Pytest → Docker Build → RAGAS/DeepEval Gate → Push SHA → `terraform apply` / Cloud Run Revision); `concept-map` (Terraform Desired vs. State vs. Real Cloud).
- **2-YOE Depth Ceiling (Stop Here):** Skips writing custom Go Terraform providers and multi-region state-locking DynamoDB/GCS backend internals.
- **Resume Anchors:** `GitHub Actions CI/CD`, `Terraform`, `Pytest CI Gates`, `LLMOps`
- **Connects Next:** `cloud-infrastructure-mental-model`, `ai-evals-and-local-models`

---

## Layer 5 · GCP and Cloud Infrastructure (5 Guides)

### 19. Cloud Infrastructure Mental Model (DNS, Load Balancers, VPC and IAM)
- **Slug:** `cloud-infrastructure-mental-model`
- **Prerequisites:** `http-and-rest-from-first-principles`, `docker-and-containers-from-first-principles`
- **Core Concepts:**
  - Every cloud architecture is just 5 building blocks: **DNS**, **L7 Load Balancers / Reverse Proxies**, **Compute** (VMs vs Containers vs Serverless), **Private Networks (VPCs & Subnets)**, and **Identity (IAM)**.
  - Tracing one HTTPS request from browser DNS lookup → Google Front End (TLS termination) → VPC Egress → Private Cloud SQL.
  - **IAM First Principles:** Service Accounts, Workload Identity / OIDC (`roles/run.invoker`, `roles/cloudsql.client`) — why "Service Account JSON key files" are a leak hazard and Workload Identity replaces static secrets.
- **Key Anchors:** `boundary-map` diagram (Internet → DNS → GFE/LB → Serverless Sandbox → Direct VPC Egress → Cloud SQL + GCS + IAM boundary); `:::compare` (Static JSON key file vs. IAM Service Account + OIDC token).
- **2-YOE Depth Ceiling (Stop Here):** Skips BGP anycast routing tables and custom VPC peering transit ASN design.
- **Resume Anchors:** `GCP`, `IAM`, `Networking`, `Cloud SQL`
- **Connects Next:** `cloud-run-and-jobs`, `event-driven-pubsub`

### 20. Google Cloud Run and Cloud Run Jobs
- **Slug:** `cloud-run-and-jobs` *(Migrate & expand existing `2026-12-02-gcp-cloud-run-first-principles.html`)*
- **Prerequisites:** `cloud-infrastructure-mental-model`, `docker-and-containers-from-first-principles`
- **Core Concepts:**
  - The Container Runtime Contract: `$PORT=8080`, ephemeral in-memory `/tmp` (`tmpfs`), statelessness requirement.
  - Cold starts vs. warm concurrency (`--concurrency`, `--min-instances`, startup probes).
  - **CPU Throttling Trap:** Request-only CPU drops to ~0 the millisecond HTTP responses finish—freezing background `asyncio.create_task()` work unless you offload to **Cloud Run Jobs** or **Pub/Sub**.
  - Immutable **Revisions**, gradual traffic splitting, and Gen 1 (gVisor) vs. Gen 2 (microVM + Direct VPC Egress).
- **Key Anchors:** `boundary-map` (Container Contract); `lanes` timeline (Cold start + request-only CPU freeze vs. Cloud Run Job worker); `state-machine` (Instance `Cold → Active ↔ Idle → Reaped`).
- **2-YOE Depth Ceiling (Stop Here):** Skips gVisor sentry syscall interception internals and Knative autoscaler concurrency math.
- **Resume Anchors:** `Cloud Run`, `Cloud Run Jobs`, `Direct VPC Egress`, `Scale-to-Zero`
- **Connects Next:** `event-driven-pubsub`, `firestore-and-gcp-ai`

### 21. Event-Driven Decoupling with Cloud Pub/Sub
- **Slug:** `event-driven-pubsub`
- **Prerequisites:** `cloud-run-and-jobs`, `http-and-rest-from-first-principles`
- **Core Concepts:**
  - Why chaining synchronous HTTP calls for a 45-second PDF + LLM review hits timeouts, cascading failures, and OOM spikes.
  - Topics, Subscriptions, **Push vs. Pull**, **Ack Deadlines**, and why **At-Least-Once Delivery** is the real-world default (meaning your worker *will* receive duplicate messages).
  - Handling poison messages with exponential backoff + **Dead-Letter Topics (DLQ)**.
  - Closing the loop back to **SSE** (`Last-Event-ID` + Pub/Sub relay).
- **Key Anchors:** `sequence` diagram (FastAPI `202 Accepted` → Pub/Sub topic → Worker ack timeout → Redelivery → Idempotent guard + DLQ on max attempts); `:::compare` (Synchronous HTTP chain vs. Pub/Sub decoupled pipeline).
- **2-YOE Depth Ceiling (Stop Here):** Skips Pub/Sub exactly-once delivery regional consensus implementation and Kafka ISR broker internals.
- **Resume Anchors:** `Cloud Pub/Sub`, `Event-Driven Decoupling`, `Idempotency`
- **Connects Next:** `firestore-and-gcp-ai`, `observability-opentelemetry`

### 22. Firestore Contracts and GCP AI Infrastructure (Leases, Fencing, GCS, Vertex AI)
- **Slug:** `firestore-and-gcp-ai`
- **Prerequisites:** `event-driven-pubsub`, `transactions-locks-and-mvcc`
- **Core Concepts:**
  - **Cloud SQL (Postgres) vs. Firestore vs. GCS:** Choosing the right GCP store (relational queries & RLS → Cloud SQL; hot coordination docs & real-time state → Firestore; large PDFs/parsed Markdown spill → GCS).
  - Solving duplicate Pub/Sub delivery & zombie workers with **Versioned Firestore Contracts**:
    - **Leases** (time-bounded ownership so a crashed worker doesn't lock a job forever)
    - **Fencing Tokens** (monotonically increasing `epoch` checked on every write so a slow zombie worker cannot overwrite a new worker's progress)
    - **Checkpoints & Idempotency** (resuming multi-step document extraction without re-paying LLM tokens).
  - Stateless document extraction microservices spilling large artifacts to GCS for **Vertex AI** and **Document AI**.
- **Key Anchors:** `sequence` diagram (Worker A stalls → Lease expires → Worker B gets `fence=2` → Zombie Worker A write rejected); `memory-layout` / schema card of a versioned `review_leases/{job_id}` document.
- **2-YOE Depth Ceiling (Stop Here):** Skips Firestore Paxos tablet split mechanics and GCS Reed-Solomon erasure coding.
- **Resume Anchors:** `Firestore (Leases, Fencing, Checkpoints, Idempotency)`, `GCS Spill`, `Vertex AI`, `Document AI`
- **Connects Next:** `observability-opentelemetry`, `rag-hybrid-search-and-extraction`

### 23. Observability: OpenTelemetry, Cloud Trace and Structured Logging
- **Slug:** `observability-opentelemetry`
- **Prerequisites:** `fastapi-internals-and-di`, `event-driven-pubsub`
- **Core Concepts:**
  - The Three Signals (**Logs**, **Metrics**, **Traces**) and why `print("error")` fails across async Cloud Run + Pub/Sub workers.
  - How **OpenTelemetry** builds a distributed trace (`trace_id`, `span_id`, `parent_span_id`) and propagates `traceparent` / `X-Cloud-Trace-Context` across HTTP headers **and** Pub/Sub message attributes.
  - Structured JSON logging (`Cloud Logging`) with correlated `trace_id`, `tenant_id`, and `job_id`, plus tracking LLM latency and token cost per workflow.
- **Key Anchors:** `lanes` timeline (End-to-end distributed trace waterfall: `POST /v1/reviews` → `Pub/Sub` → `OCR span` → `Vertex AI span` → `Postgres commit`); ```` ```wire ```` structured Cloud Logging JSON payload.
- **2-YOE Depth Ceiling (Stop Here):** Skips writing custom OTel Collector Go exporters and tail-based sampling cluster topologies.
- **Resume Anchors:** `OpenTelemetry`, `Cloud Trace`, `Cloud Logging`, `Latency & Cost Optimization`
- **Connects Next:** `rag-hybrid-search-and-extraction`, `ai-evals-and-local-models`

---

## Layer 6 · Production AI, RAG and Agentic Systems (3 Guides)

### 24. RAG, Hybrid Search and Document Extraction
- **Slug:** `rag-hybrid-search-and-extraction`
- **Prerequisites:** `database-indexing-and-btrees`, `caching-redis-and-semantic`, `firestore-and-gcp-ai`
- **Core Concepts:**
  - Why naive chunk-and-embed RAG fails on real enterprise PDFs/DOCX/PPTX/XLSX (broken tables, dropped page numbers, exact-ID keyword blindness).
  - Stateless **Extraction Pipeline**: OCR + Markdown table preservation + page metadata + GCS spill.
  - **Hybrid Retrieval:** Combining sparse keyword precision (**PostgreSQL `tsvector` BM25** / Azure AI Search) with dense semantic recall (**`pgvector` HNSW**), merged via **Reciprocal Rank Fusion (RRF)** (`1 / (k + rank)`), followed by cross-encoder/LLM reranking.
  - **Corrective RAG (CRAG)** query rewriting when retrieval confidence is low + **Hierarchical Mindscape Summaries** (*MiA-RAG*: chunk-to-global summaries for long-document reasoning).
- **Key Anchors:** `branch-flow` diagram (Query → `[tsvector BM25 + pgvector HNSW]` → RRF Fusion → Reranker → Confidence Diamond → CRAG Rewrite or Answer); `:::compare` (naive fixed-500-char chunking vs. structure-preserving Markdown table + page metadata).
- **2-YOE Depth Ceiling (Stop Here):** Skips HNSW Voronoi graph math proofs and training dense bi-encoder contrastive loss from scratch.
- **Resume Anchors:** `Hybrid Search (BM25 + pgvector + RRF)`, `CRAG`, `MiA-RAG`, `Document AI OCR`, `Azure AI Search`
- **Connects Next:** `google-adk-langgraph-and-mcp`, `ai-evals-and-local-models`

### 25. Google ADK, LangGraph and MCP (Agentic Orchestration)
- **Slug:** `google-adk-langgraph-and-mcp`
- **Prerequisites:** `pydantic-v2-from-first-principles`, `api-boundaries-and-ai-guardrails`, `rag-hybrid-search-and-extraction`
- **Core Concepts:**
  - What "an agent" actually is at the wire level: a bounded `while` loop sending conversation state + JSON tool schemas to an LLM, validating tool arguments with Pydantic, executing tools, and feeding observations back.
  - **Google ADK (Agent Development Kit):** `Runner`, `SessionService`, specialized sub-agents (Sequential / Parallel / Loop agents) running multi-domain document reviews paired with **deterministic Python guardrails** and page-verified citations.
  - **LangGraph & Durable HITL:** Modeling stateful workflows as explicit graphs (`State`, `Nodes`, `Conditional Edges`) with Postgres-checkpointed **`interrupt_before`** pauses so a human can approve/edit a step and resume safely hours later.
  - **MCP & FastMCP:** Why N×M custom tool integrations break, and how Model Context Protocol (`stdio` / JSON-RPC) standardizes dynamic tool discovery (`tools/list`, `tools/call`).
- **Key Anchors:** `tree` diagram (Google ADK Coordinator → Parallel Domain Reviewers → Citation Verifier); `state-machine` diagram (LangGraph `Checkpointed State → interrupt_before → Human Approval → Resume`); ```` ```wire ```` MCP JSON-RPC `tools/list` + `tools/call` payload.
- **2-YOE Depth Ceiling (Stop Here):** Skips building custom LLM KV-cache token schedulers and multi-node distributed actor runtimes.
- **Resume Anchors:** `Google ADK`, `LangGraph`, `HITL (interrupt_before)`, `MCP`, `FastMCP (stdio/JSON-RPC)`
- **Connects Next:** `ai-evals-and-local-models`

### 26. AI Evals, CI Gates and Local Model Serving (DeepEval, RAGAS, LoRA, INT4)
- **Slug:** `ai-evals-and-local-models`
- **Prerequisites:** `cicd-and-terraform-iac`, `rag-hybrid-search-and-extraction`, `google-adk-langgraph-and-mcp`
- **Core Concepts:**
  - Why "vibes-based prompting" breaks in production: changing one chunk size or prompt line silently degrades retrieval or citation accuracy.
  - **Golden Sets & CI Gates:** Building 50–100+ representative test cases and gating GitHub Actions merges with deterministic checks + **RAGAS / DeepEval** metrics:
    - *Retrieval:* Context Precision, Context Recall
    - *Generation:* Faithfulness (no hallucinated claims), Answer Relevancy
  - **LLM-as-a-Judge Trade-Offs:** Position bias, verbosity bias, and anchoring judges to rubrics + deterministic assertions.
  - **Local Model Serving Intuition:** When local models beat cloud APIs (privacy, zero API cost), what **LoRA / PEFT** actually adapts (low-rank adapter matrices frozen base weights), and why **INT4 Quantization** shrinks a 14B model (`~28 GB` FP16 → `~7–8 GB`) to fit single-GPU / Ollama local serving.
- **Key Anchors:** `pipeline` diagram (Retriever + Generator → RAGAS/DeepEval Triplet Scoring → GitHub Actions Pass/Fail Gate); `memory-layout` (FP16 vs. INT4 weight memory footprint + LoRA $A \times B$ low-rank delta).
- **2-YOE Depth Ceiling (Stop Here):** Skips deriving QLoRA NF4 normal-float quantization tables and CUDA Triton matmul kernels.
- **Resume Anchors:** `DeepEval`, `RAGAS`, `Golden-Set CI Gates`, `LLM-as-a-Judge`, `LoRA/PEFT`, `INT4 Quantization`, `Ollama`
- **Connects Next:** Handbook Complete → [`04-curriculum/03-reading-trails.md`](03-reading-trails.md)
