# Cross-Model Review Guide & Critique Prompts

> **How to use this file:** Clone `first-principles-handbook` on another machine and feed these focused prompts to other code/reasoning models (e.g., Claude, GPT/Codex, Gemini) to stress-test gaps before writing code.

---

## 1. Key Questions to Stress-Test

1. **Curriculum Gaps & Ordering (2-YOE Calibration):**
   - Are there any concepts implicitly assumed in Layers 5–6 (e.g., serialization formats, timeouts/retries, async testing, Python packaging/`uv`) that need a clearer home in Layers 0–4?
   - Does any guide's **"2-YOE Depth Ceiling"** stop too early (leaving a gap an interviewer will probe) or go too deep (overwhelming the reader)?
2. **Voice & Tone Alignment:**
   - Does the 4-beat structure + 6-author synthesis feel authentic, or are any rules contradictory (e.g., *Cosmic Python* abstraction rigor vs. *Julia Evans* zine brevity)?
   - Should any specific guardrails be added to the anti-slop linter?
3. **ADHD Ergonomics (Centered, Not Gimmicky):**
   - Are `2–4` diagrams per article + `68ch–72ch` width + Focus Mode (`F`) + `:::predict` disclosures sufficient, or is there still subtle friction (e.g., overly long TOCs or too many reading trails)?
4. **Pictorial SVG Diagram Spec:**
   - Do the 10 primitives cleanly express every core mental model in the 26 guides without forcing boxes where a tree, memory layout, or boundary glyph belongs?
   - Are there edge cases in the JSON schemas (e.g., multi-row `branch-flow` crossing edges or `boundary-map` nested padding) that will be brittle to auto-layout in TypeScript?
5. **Running Reference System:**
   - Does using the **Document Review Service** across all 26 guides work smoothly for Layer 0 basics (like Python `MRO` or `git rebase`), or should Layer 0/4 keep examples lightweight and only bridge into `ReviewJob` at the end?

---

## 2. Copy-Paste Prompts for Cross-Checking on Another Machine

### Prompt A — Full Principal-Engineer & Technical-Editor Critique
```text
Read README.md, AGENTS.md, 01-context/*, 02-editorial/*, and 04-curriculum/* in this repository.
You are acting as a seasoned technical book editor (in the tradition of Martin Kleppmann, Luciano Ramalho, and Julia Evans) reviewing a blueprint for a 2-YOE AI/Backend Engineer's first-principles handbook.

Critique this plan ruthlessly across 5 dimensions:
1. Missing foundational bridges between Python/HTTP basics and GCP/Agentic AI.
2. Any guides in 04-curriculum/01-master-curriculum-map.md whose scope is too bloated (>2,500 words needed) and should be split, or too thin and should be merged.
3. Places where the 2-YOE Depth Ceiling is miscalibrated (either leaving an obvious interview blind spot or going into unnecessary Staff-level minutiae).
4. Any friction in how articles interconnect or how the Document Review Service running example is applied.
5. Concrete edits to specific .md files in this repo to fix every issue you find.
```

### Prompt B — Architecture & Pictorial SVG Renderer Stress-Test
```text
Read AGENTS.md, 03-design-and-diagrams/*, and 05-architecture-and-roadmap/01-technical-architecture.md.
Act as a staff frontend/tooling architect reviewing our Astro + TypeScript SVG compiler design:

1. Audit the 10 SVG diagram JSON schemas in 03-design-and-diagrams/02-pictorial-svg-diagram-spec.md for auto-layout edge cases (crossing lines in branch-flow, text collisions in memory-layout, nested padding in boundary-map) within fixed viewBox="0 0 700 H".
2. Verify whether Light & Dark CSS variables work cleanly for every stroke, marker arrowhead, and fill without inline color bugs.
3. Critique the Astro remark plugin + Pagefind + Focus Mode architecture for simplicity, maintainability, and ADHD-friendly UX.
4. Propose concrete schema refinements so the TypeScript SVG renderer stays simple and bug-free.
```

### Prompt C — Writing a Pilot Chapter to Test the Voice
```text
Read 02-editorial/01-voice-and-teaching-charter.md, 02-editorial/02-authoring-grammar.md, and 01-context/03-running-reference-system.md.
Draft a complete pilot Markdown guide for either:
- Layer 0 Guide 01 ("Objects, Classes, self & the Python Data Model"), OR
- Layer 1 Guide 07 ("FastAPI Internals & Dependency Injection"), OR
- Layer 6 Guide 25 ("Google ADK, LangGraph & MCP")

Strictly enforce: 4-beat arc, 2-4 sentence paragraphs, zero banned AI-slop words, zero cartoon analogies, 2-3 JSON diagram blocks using our spec, an annotated wire block, a :::predict micro-check, and a :::stop-here depth ceiling. Then critique what felt natural vs. forced in the authoring grammar.
```
