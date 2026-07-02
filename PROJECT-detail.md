# PROJECT-detail.md — Supply Chain / Logistics Analyzer (bottlenecks, optimization)

## Executive Summary
`supply-chain-logistics-analyzer` is a Claude Skill in the **Business Operations & Strategy** cluster (idea #80). It acts as a supply-chain and logistics operations analyst who diagnoses bottlenecks across routing, inventory and cost using OR and Lean methods. It runs a research-first, evidence-graded harness that profiles the input, selects named world-renowned frameworks, scores the subject across 6 dimensions, challenges its own conclusions, and emits a professional deliverable with a prioritized improvement roadmap.

## Problem Statement
SMEs lose margin to hidden bottlenecks in inventory, routing and lead times. This skill analyzes the supply chain end-to-end, finds constraints, and scores operational efficiency against supply-chain frameworks.

Domain context: practitioners in business operations & strategy need decisions grounded in citable, current methodology rather than ad-hoc opinion. This skill enforces the evidence hierarchy (Systematic Review > Meta-Analysis > RCT > Cohort > Expert Opinion > Blog) and keeps its knowledge current through a weekly crawl.

## Target Users & Use Cases
- **Trigger example A:** User says *"Evaluate / score / optimize my supply chain / logistics analyzer"* → skill runs the full harness and returns a scored report + roadmap.
- **Trigger example B:** User provides an artifact (document, dataset, design, plan) → skill audits it against the frameworks below.
- **Trigger example C:** User asks *"What should I improve first?"* → skill returns the impact/effort-ranked roadmap section only.

## Harness Architecture
```
USER INPUT
   |
   v
[Stage 1] sub-stakeholder-mapper  --> scoped profile / context
   |
   v
[Stage 2] sub-requirements-gatherer  --> selected frameworks (SCOR model (Plan-Source-Make-Deliver-Return), ...)
   |
   v
[Stage 3] RESEARCH (WebSearch/WebFetch) --> evidence pack  (fallback: SECOND-KNOWLEDGE-BRAIN.md)
   |
   v
[Stage 4] sub-scoring-engine  --> 6-dimension score
   |
   v
[Stage 5] sub-improvement-roadmap  --> challenge / validation
   |
   v
[Stage 6] MAIN HARNESS --> final deliverable (score table + prioritized roadmap)
```

## Full Sub-Skill Catalog

### sub-stakeholder-mapper
- **Purpose:** Map the supply-chain nodes, flows and owners (SCOR Plan-Source-Make-Deliver-Return).
- **Inputs:** scoped context from prior stage + user artifact
- **Outputs:** structured findings passed to the next stage
- **Tools used:** Read, WebSearch, WebFetch, Write
- **Quality gate:** output must be evidence-linked and complete before the harness advances

### sub-requirements-gatherer
- **Purpose:** Collect inventory, lead-time, cost and demand data needed for analysis.
- **Inputs:** scoped context from prior stage + user artifact
- **Outputs:** structured findings passed to the next stage
- **Tools used:** Read, WebSearch, WebFetch, Write
- **Quality gate:** output must be evidence-linked and complete before the harness advances

### sub-scoring-engine
- **Purpose:** Score the chain across six dimensions and locate the binding constraint (TOC).
- **Inputs:** scoped context from prior stage + user artifact
- **Outputs:** structured findings passed to the next stage
- **Tools used:** Read, WebSearch, WebFetch, Write
- **Quality gate:** output must be evidence-linked and complete before the harness advances

### sub-improvement-roadmap
- **Purpose:** Prioritize de-bottlenecking and inventory/routing fixes by cost-impact.
- **Inputs:** scoped context from prior stage + user artifact
- **Outputs:** structured findings passed to the next stage
- **Tools used:** Read, WebSearch, WebFetch, Write
- **Quality gate:** output must be evidence-linked and complete before the harness advances

## Skill File Format Specification
Frontmatter schema (all skill files):
```yaml
---
name: supply-chain-logistics-analyzer            # or sub-<name>
description: <one-line summary shown in /help>
---
```
Required sections in `main.md`: Role & Persona, Workflow (Harness Flow), Sub-skills Available, Tools, Output Format, Quality Gates.

## E2E Execution Flow
1. Parse user request and artifact; if ambiguous, ask targeted intake questions.
2. Run `sub-stakeholder-mapper` to build the scoped profile.
3. Run `sub-requirements-gatherer` to lock frameworks: SCOR model (Plan-Source-Make-Deliver-Return), Theory of Constraints (TOC), EOQ & safety-stock inventory models, Lean & Just-In-Time....
4. Research: issue WebSearch queries (supply chain bottleneck optimization; inventory management EOQ; logistics route optimization); WebFetch top authoritative hits; grade evidence. On failure, fall back to SECOND-KNOWLEDGE-BRAIN.md and label the degradation.
5. Run `sub-scoring-engine` to score the 6 dimensions.
6. Run `sub-improvement-roadmap` challenge pass.


8. Synthesize the final deliverable.

## Scoring Dimensions
1. Bottleneck / constraint severity
2. Inventory efficiency
3. Transport & routing cost
4. Lead-time & reliability
5. Demand-supply alignment
6. Resilience & risk

Each dimension is scored 0–5 with an evidence citation and a one-line justification; the overall score is the weighted mean (weights set by `sub-requirements-gatherer`).

## SECOND-KNOWLEDGE-BRAIN Integration
- **Sources:** ArXiv (math.OC, cs.CE); APICS/ASCM SCOR model, MIT CTL supply-chain research, arXiv math.OC & cs.CE, Gartner Supply Chain reports, Council of Supply Chain Management Professionals.
- **Crawl config:** weekly cron via `tools/knowledge_updater.py` (crawl4ai).
- **Append format:** scored entries (title, authors, year, DOI/URL, key finding, relevance) added to the Knowledge Update Log with a date stamp and dedup by URL/DOI hash.

## Supporting Tools Spec
`tools/knowledge_updater.py`:
- **Inputs:** search queries (above), ArXiv categories, last-run timestamp.
- **Outputs:** appended entries in `SECOND-KNOWLEDGE-BRAIN.md`.
- **Schedule:** weekly.

## Quality Gates (must all be TRUE before final output)
- Every dimension scored with a cited source or explicit fallback label.
- At least one framework from the catalog explicitly applied.
- Challenge phase documented (≥3 counter-arguments considered).


- Roadmap items carry impact + effort ratings.

## Test Scenarios (summary; full set in tests/)
1. Happy-path full audit of a typical business operations & strategy artifact.
2. Ambiguous/incomplete input → intake clarification path.
3. Offline/degraded mode → graceful fallback to knowledge brain.
4. Edge artifact stress test (adversarial input).
5. Roadmap-only request → returns prioritized recommendations.

## Key Design Decisions
1. Framework-grounded scoring only — no ad-hoc criteria.
2. Research-first with explicit graceful degradation.
3. Mandatory challenge phase before synthesis.
4. Impact/effort roadmap is always the final artifact.
5. Self-improving knowledge base via weekly crawl.
