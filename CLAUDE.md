# CLAUDE.md — Supply Chain / Logistics Analyzer (bottlenecks, optimization)

**Skill name:** `supply-chain-logistics-analyzer`
**Tagline:** Supply Chain / Logistics Analyzer (bottlenecks, optimization)
**Source idea:** #80  |  **Cluster:** `business-operations` (Business Operations & Strategy)
**Current phase:** Phase 2 complete (core sub-skills + harness + quality gates). Phase 3 knowledge pipeline scaffolded.

## Problem This Skill Solves
SMEs lose margin to hidden bottlenecks in inventory, routing and lead times. This skill analyzes the supply chain end-to-end, finds constraints, and scores operational efficiency against supply-chain frameworks.

## Harness Flow Summary
1. **Intake / scoping** → `sub-stakeholder-mapper.md` gathers context and constraints.
2. **Framework selection** → `sub-requirements-gatherer.md` chooses the named evaluation frameworks for this case.
3. **Research / evidence** → WebSearch + WebFetch pull authoritative sources; fall back to SECOND-KNOWLEDGE-BRAIN.md if offline.
4. **Scoring / analysis** → `sub-scoring-engine.md` scores across the 6 dimensions.
5. **Challenge phase** → devil's-advocate review (`sub-improvement-roadmap.md`).
6. **Synthesis** → main harness assembles the final professional deliverable (score + prioritized roadmap).

Standard quality gates apply (see Quality Gates below).

## Sub-skills
- `skills/sub-stakeholder-mapper.md` — Map the supply-chain nodes, flows and owners (SCOR Plan-Source-Make-Deliver-Return).
- `skills/sub-requirements-gatherer.md` — Collect inventory, lead-time, cost and demand data needed for analysis.
- `skills/sub-scoring-engine.md` — Score the chain across six dimensions and locate the binding constraint (TOC).
- `skills/sub-improvement-roadmap.md` — Prioritize de-bottlenecking and inventory/routing fixes by cost-impact.

## Tools Required
- WebSearch, WebFetch (research-first evidence gathering)
- Read, Write (deliverable assembly)
- Bash / Python (run `tools/knowledge_updater.py`)

## Knowledge Sources
- ArXiv categories: math.OC, cs.CE
- Domain sources: APICS/ASCM SCOR model, MIT CTL supply-chain research, arXiv math.OC & cs.CE, Gartner Supply Chain reports, Council of Supply Chain Management Professionals

## Supporting Python Tools
- `tools/knowledge_updater.py` — crawl4ai pipeline that refreshes `SECOND-KNOWLEDGE-BRAIN.md` weekly.

## Active Development Tasks
- [x] Scaffold folder + 8 required deliverables
- [x] Define 7 named evaluation frameworks
- [x] Implement 4 sub-skills (min 3)
- [ ] Wire shared cluster sub-skills across `business-operations`
- [ ] First live crawl to seed SECOND-KNOWLEDGE-BRAIN knowledge log

## Reference Docs
- `PROJECT-detail.md` — full technical spec
- `PROJECT-DEVELOPMENT-PHASE-TRACKING.md` — phase roadmap
- `SECOND-KNOWLEDGE-BRAIN.md` — self-improving knowledge base
