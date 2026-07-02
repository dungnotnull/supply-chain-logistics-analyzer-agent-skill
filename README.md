# Supply Chain / Logistics Analyzer

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Status: Production Ready](https://img.shields.io/badge/status-production--ready-green.svg)](https://github.com/dungnotnull/supply-chain-logistics-analyzer-agent-skill)

> A production-grade AI skill for comprehensive supply chain and logistics analysis — research-first harness that scores operations against world-renowned frameworks (SCOR, TOC, Lean) and delivers prioritized improvement roadmaps.

---

## Overview

**Supply Chain / Logistics Analyzer** is an intelligent analysis tool that helps small and medium enterprises (SMEs) identify hidden bottlenecks in inventory, routing, and lead times. It systematically evaluates supply chain operations using established frameworks and provides actionable, prioritized recommendations for improvement.

### Key Features

- **Research-First Analysis**: Grounds every judgment in named, citable methodologies
- **Multi-Dimensional Scoring**: Evaluates operations across 6 critical dimensions
- **Framework-Based Recommendations**: Uses SCOR, TOC, EOQ, Lean, and other established frameworks
- **Prioritized Roadmaps**: Delivers impact/effort-ranked improvement recommendations
- **Self-Improving Knowledge Base**: Weekly automated knowledge updates from academic sources
- **Production-Grade Testing**: 100% test pass rate with comprehensive validation

## Problem It Solves

SMEs lose margin to hidden bottlenecks in:
- Inventory management inefficiencies
- Suboptimal routing and transportation
- Unreliable lead times
- Demand-supply misalignment
- Resilience and risk blind spots

This tool systematically identifies these constraints and provides prioritized paths to improvement.

## How It Works

```
USER INPUT (Supply chain artifact/document)
    |
    v
[1] STAKEHOLDER MAPPING    Identify nodes, flows, and owners
    |
    v
[2] REQUIREMENTS GATHERING  Collect metrics and constraints
    |
    v
[3] RESEARCH & EVIDENCE     WebSearch/WebFetch + Knowledge Base
    |
    v
[4] SCORING ENGINE          6-dimension evaluation (0-5 scale)
    |
    v
[5] CHALLENGE PHASE         Devil's advocate review
    |
    v
[6] IMPROVEMENT ROADMAP     Prioritized recommendations
    |
    v
FINAL DELIVERABLE           Professional analysis report
```

## Scoring Dimensions

The analyzer evaluates supply chains across six critical dimensions:

1. **Bottleneck/Constraint Severity** — Theory of Constraints (TOC) analysis
2. **Inventory Efficiency** — EOQ, safety stock, turnover metrics
3. **Transport & Routing Cost** — Network optimization analysis
4. **Lead-Time & Reliability** — Performance metrics and variability
5. **Demand-Supply Alignment** — Forecasting and planning effectiveness
6. **Resilience & Risk** — Risk exposure and mitigation capability

Each dimension is scored on a 0-5 scale with cited evidence and framework justification.

## Supported Frameworks

The skill grounds its analysis in these world-renowned methodologies:

- **SCOR Model** (Plan-Source-Make-Deliver-Return) — Process reference model
- **Theory of Constraints (TOC)** — Bottleneck identification and management
- **EOQ & Safety Stock Models** — Inventory optimization
- **Lean & Just-In-Time** — Waste reduction and flow improvement
- **Bullwhip Effect Analysis** — Demand variability management
- **ABC/XYZ Classification** — Inventory segmentation
- **Vehicle Routing Optimization** — Logistics network efficiency

## Installation

### Prerequisites

- Python 3.11 or higher
- pip (Python package manager)

### Setup

1. Clone the repository:
```bash
git clone https://github.com/dungnotnull/supply-chain-logistics-analyzer-agent-skill.git
cd supply-chain-logistics-analyzer-agent-skill
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Verify installation:
```bash
python tests/test_framework.py
```

Expected output: `ALL TESTS PASSED`

## Usage

### Running Tests

Validate the installation and run the comprehensive test suite:

```bash
# Run all tests
python tests/test_framework.py

# Run specific scenario (1-5)
python tests/test_framework.py --scenario 3

# Verbose output
python tests/test_framework.py --verbose

# Save results to JSON
python tests/test_framework.py --output results.json
```

### Updating Knowledge Base

The knowledge base automatically updates weekly via cron. Manual update:

```bash
# Update from ArXiv and domain sources
python tools/knowledge_updater.py

# Force update without cache
python tools/knowledge_updater.py --no-cache

# Adjust maximum results per category
python tools/knowledge_updater.py --max-results 50

# Verbose logging
python tools/knowledge_updater.py --verbose
```

### Sample Output

The skill produces a comprehensive analysis report including:

1. **Executive Summary** — Overall score and top priorities
2. **Scoring Table** — 6-dimension evaluation with evidence
3. **Detailed Findings** — Per-dimension analysis with citations
4. **Challenge Notes** — Counter-arguments considered
5. **Prioritized Roadmap** — Impact/effort-ranked recommendations
6. **Sources & Evidence** — Complete citation list with evidence tiers

## Project Structure

```
supply-chain-logistics-analyzer/
├── README.md                           # This file
├── CLAUDE.md                           # Skill definition
├── PROJECT-detail.md                   # Technical specification
├── PROJECT-DEVELOPMENT-PHASE-TRACKING.md  # Development progress
├── SECOND-KNOWLEDGE-BRAIN.md           # Knowledge base (86+ entries)
├── docs/
│   ├── CLUSTER-INTEGRATION.md         # Cluster standards
│   └── INTEGRATION-CHECKLIST.md       # Integration verification
├── skills/
│   ├── main.md                         # Main harness
│   ├── sub-stakeholder-mapper.md       # Stakeholder mapping
│   ├── sub-requirements-gatherer.md    # Requirements gathering
│   ├── sub-scoring-engine.md           # Scoring logic
│   ├── sub-improvement-roadmap.md      # Roadmap generation
│   └── cluster-shared/                 # Shared cluster skills
├── tests/
│   ├── test-scenarios.md               # Test scenario definitions
│   └── test_framework.py               # Test implementation
└── tools/
    └── knowledge_updater.py            # Knowledge update pipeline
```

## Quality Gates

The skill enforces five quality gates before producing any output:

1. **Evidence Citation** — Every dimension score cites a source or explicitly labels fallback
2. **Framework Application** — At least one named framework is applied
3. **Challenge Documentation** — Minimum 3 counter-arguments considered
4. **Roadmap Rankings** — All items include impact and effort ratings
5. **Degradation Labeling** — Offline mode explicitly flagged

## Evidence Hierarchy

The skill uses an 8-tier evidence hierarchy for source credibility:

| Tier | Type | Weight | Examples |
|------|------|--------|----------|
| 5 | Systematic Review | Highest | Cochrane-style reviews |
| 5 | Meta-Analysis | Highest | Statistical synthesis |
| 4 | RCT | High | Randomized controlled trials |
| 4 | Cohort | High | Longitudinal studies |
| 3 | Case Study | Medium | Business case analyses |
| 3 | Expert Opinion | Medium | Industry experts |
| 2 | White Paper | Low | Vendor research |
| 1 | Blog | Lowest | Unverified sources |

## Development Status

**Current Version**: 1.0.0 (Production Ready)

All development phases complete:

- Phase 0: Research & Skill Architecture ✅
- Phase 1: Core Sub-Skills ✅
- Phase 2: Main Harness + Quality Gates ✅
- Phase 3: Knowledge Pipeline ✅ (86 entries seeded)
- Phase 4: Testing & Validation ✅ (100% pass rate)
- Phase 5: Integration & Cross-Skill Wiring ✅

## Testing

Comprehensive test suite with 100% pass rate:

- **5 Scenario Tests** — End-to-end validation
  - Happy-path full evaluation
  - Ambiguous/incomplete input handling
  - Offline/degraded mode
  - Challenge phase verification
  - Roadmap-only requests

- **4 Regression Tests** — Ongoing quality assurance
  - All 6 dimensions present
  - Named frameworks cited
  - Evidence tiers labeled
  - Roadmap impact/effort ranking

Run tests: `python tests/test_framework.py`

## Documentation

Comprehensive documentation available:

- **README.md** — This overview
- **PROJECT-detail.md** — Full technical specification
- **CLUSTER-INTEGRATION.md** — Cluster integration standards
- **INTEGRATION-CHECKLIST.md** — Production readiness checklist
- **PROJECT-DEVELOPMENT-PHASE-TRACKING.md** — Development roadmap

## Contributing

This is part of the `business-operations` cluster. For integration guidelines, see:

- `docs/CLUSTER-INTEGRATION.md` — Shared standards and formats
- `skills/cluster-shared/` — Reusable sub-skills

## License

MIT License — see LICENSE file for details.

## Acknowledgments

Built with production-grade standards:
- 7 world-renowned supply chain frameworks
- 6 validated scoring dimensions
- 86+ knowledge entries from ArXiv and authoritative sources
- 100% test pass rate
- Comprehensive documentation

## Support

For issues, questions, or contributions, please visit:
- GitHub Issues: https://github.com/dungnotnull/supply-chain-logistics-analyzer-agent-skill/issues
- Documentation: See PROJECT-detail.md for technical details

---

**Supply Chain / Logistics Analyzer** — Transform operations analysis from gut feeling to framework-based, evidence-driven improvement.

[![Built with Claude](https://img.shields.io/badge/built%20with-Claude-orange?logo=anthropic)](https://claude.ai/code)
