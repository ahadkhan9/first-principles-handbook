# First-Principles Engineering Handbook (`docs.ahad.works`)

> **Repository Status:** Specification & Architecture Blueprint (Markdown-only).  
> **Purpose:** Complete A-to-Z design, editorial voice charter, curriculum map, visual design system, pictorial SVG specification, and technical architecture for a personal public first-principles engineering documentation site built from scratch.

---

## Why This Repo Exists

This repository captures the full specification for **Ahad Ahmad Khan's** personal technical documentation site (`docs.ahad.works`), designed as a calm, deeply interconnected sibling to `ahad.works` and `meridian.ahad.works`.

Rather than building another cluttered interview dashboard or shallow cheat-sheet site, this handbook teaches the exact engineering stack behind a **2-YOE Production AI & Backend Engineer's resume** from true first principles:

- **Starting at the floor** (Python objects, `self`, inheritance vs. composition, raw HTTP bytes, SQL execution, Git snapshots, Linux namespaces)
- **Connecting up to production systems** (FastAPI `Depends()`, Hexagonal Architecture, SSE `Last-Event-ID`, Postgres B-Trees & RLS, Redis & semantic caching, OAuth2/OIDC + RBAC, Cloud Run + Pub/Sub + Firestore leases, Google ADK, LangGraph, MCP/FastMCP, Hybrid RAG, DeepEval/RAGAS, CI/CD)
- **Stopping cleanly before Staff/Principal rabbit holes** (a deliberate 2-YOE depth ceiling on every guide).

This repository is intentionally **Markdown-only** right now so it can be cloned on any machine and critically reviewed by multiple models and engineers before writing implementation code.

---

## Quick Start for Reviewing Models

If you are an AI model or engineer reviewing this specification on another machine:

1. Start with [`AGENTS.md`](AGENTS.md) for non-negotiable constraints and review rules.
2. Read [`01-context/01-author-profile-and-resume.md`](01-context/01-author-profile-and-resume.md) and [`01-context/02-problem-and-goals.md`](01-context/02-problem-and-goals.md) to understand who the site is for, their 2-YOE background, and the ADHD-centered ergonomics.
3. Read [`02-editorial/01-voice-and-teaching-charter.md`](02-editorial/01-voice-and-teaching-charter.md) and [`04-curriculum/01-master-curriculum-map.md`](04-curriculum/01-master-curriculum-map.md) to stress-test tone, depth calibration, and topic coverage.
4. Use the ready-to-run audit prompts in [`05-architecture-and-roadmap/03-review-questions-for-other-models.md`](05-architecture-and-roadmap/03-review-questions-for-other-models.md).

---

## Repository Map

| Path | What It Covers |
|---|---|
| [`README.md`](README.md) | Vision, overview, and repository navigation |
| [`AGENTS.md`](AGENTS.md) | Non-negotiable constraints and instructions for AI reviewers/builders |
| [`01-context/01-author-profile-and-resume.md`](01-context/01-author-profile-and-resume.md) | Complete Nov 29, 2026 resume capture (both variants), skills taxonomy, and resume-to-handbook coverage matrix |
| [`01-context/resume/`](01-context/resume/Ahad_Ahmad_Khan_AI_Engineer_Resume_Backend.pdf) | Both Nov 29, 2026 PDF resume variants ([Backend](01-context/resume/Ahad_Ahmad_Khan_AI_Engineer_Resume_Backend.pdf) & [GenAI](01-context/resume/Ahad_Ahmad_Khan_AI_Engineer_Resume_GenAI.pdf)) |
| [`01-context/02-problem-and-goals.md`](01-context/02-problem-and-goals.md) | Problem statement, balanced ADHD UX principles, public portfolio positioning, and non-goals |
| [`01-context/03-running-reference-system.md`](01-context/03-running-reference-system.md) | The unified **Document Review Service** example shared across all 26 guides |
| [`02-editorial/01-voice-and-teaching-charter.md`](02-editorial/01-voice-and-teaching-charter.md) | Master-author voice synthesis, 4-beat narrative arc, 2-YOE depth ceiling, and anti-slop bans |
| [`02-editorial/02-authoring-grammar.md`](02-editorial/02-authoring-grammar.md) | Frontmatter schema, fenced ```` ```diagram ```` / ```` ```wire ```` blocks, `:::` containers, and audit rules |
| [`02-editorial/03-interconnectivity-model.md`](02-editorial/03-interconnectivity-model.md) | Diátaxis alignment, prerequisite banners, canonical glossary contract, and graph integrity rules |
| [`03-design-and-diagrams/01-visual-design-system.md`](03-design-and-diagrams/01-visual-design-system.md) | Exact warm Anthropic-inspired Light & Dark tokens, typography, 3-zone layout, and Focus Mode |
| [`03-design-and-diagrams/02-pictorial-svg-diagram-spec.md`](03-design-and-diagrams/02-pictorial-svg-diagram-spec.md) | 10+ theme-aware SVG primitives (`memory-layout`, `tree`, `branch-flow`, `state-machine`, `boundary-map`, etc.) and strict restraint rules |
| [`04-curriculum/01-master-curriculum-map.md`](04-curriculum/01-master-curriculum-map.md) | Complete 7-layer, 26-guide curriculum with prerequisites, core concepts, diagrams, and depth ceilings |
| [`04-curriculum/02-existing-guides-inventory.md`](04-curriculum/02-existing-guides-inventory.md) | Audit and migration plan for the 5 pre-existing guides |
| [`04-curriculum/03-reading-trails.md`](04-curriculum/03-reading-trails.md) | 3 curated end-to-end reading trails across the 26 guides |
| [`05-architecture-and-roadmap/01-technical-architecture.md`](05-architecture-and-roadmap/01-technical-architecture.md) | Astro SSG + MDX + Pagefind `⌘K` search + TypeScript SVG compiler + Vercel deployment |
| [`05-architecture-and-roadmap/02-phased-execution-plan.md`](05-architecture-and-roadmap/02-phased-execution-plan.md) | 4-phase build and authoring rollout with acceptance gates |
| [`05-architecture-and-roadmap/03-review-questions-for-other-models.md`](05-architecture-and-roadmap/03-review-questions-for-other-models.md) | Structured critique checklist and copy-paste prompts for cross-model verification |
| [`06-skills-reference/01-first-principles-guide-skill.md`](06-skills-reference/01-first-principles-guide-skill.md) | Distilled reference of the existing `first-principles-guide` skill and audit rules |
| [`06-skills-reference/02-impeccable-read-mode-skill.md`](06-skills-reference/02-impeccable-read-mode-skill.md) | Distilled reference of `impeccable` Read-mode, typography, layout, and craft-floor standards |

---

## Summary of the 7-Layer Curriculum (26 Guides)

| Layer | Focus Area | Guides |
|---|---|---:|
| **0** | Python from the Ground Up (Objects, Inheritance/MRO/Composition, Decorators/Context Managers, Pydantic v2, AsyncIO) | 5 |
| **1** | HTTP, REST & FastAPI Craft (HTTP/REST, FastAPI Internals & `Depends`, Hexagonal Architecture, SSE/WebSockets) | 4 |
| **2** | Databases & Caching (Relational SQL Execution, B-Trees & Indexing, Transactions/Locks/MVCC, Redis & Semantic Caching) | 4 |
| **3** | Auth, Security & Boundaries (AuthN/AuthZ/OAuth2/OIDC/RBAC/RLS, API Boundaries & AI Guardrails) | 2 |
| **4** | Git, CI/CD & Containers (Git Internals, Docker/Namespaces/cgroups/Exit 137, GitHub Actions CI/CD & Terraform) | 3 |
| **5** | GCP & Cloud Infrastructure (Cloud Infra Mental Model, Cloud Run & Jobs, Pub/Sub, Firestore Leases & GCP AI, OpenTelemetry) | 5 |
| **6** | Production AI, RAG & Agentic Systems (RAG/Hybrid Search/OCR, Google ADK/LangGraph/MCP, DeepEval/RAGAS/LoRA/INT4) | 3 |
| **Total** | **Connected via 3 Reading Trails + 1 Running Reference System** | **26** |
