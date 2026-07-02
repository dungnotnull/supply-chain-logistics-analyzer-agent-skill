# CLUSTER-INTEGRATION.md — Business Operations & Strategy Cluster

## Purpose
This document defines the shared integration points and standardized output formats for all skills in the `business-operations` cluster. This ensures consistency across sibling skills and prevents duplication of sub-skill logic.

## Cluster Members
- `supply-chain-logistics-analyzer` (idea #80) — Lead skill
- Future siblings TBD

## Shared Sub-Skills

### 1. Stakeholder Mapping (cluster-shared)
- **File:** `skills/cluster-shared/sub-stakeholder-mapper.md`
- **Purpose:** Map stakeholders, nodes, flows, and ownership for any business operation
- **Input:** Artifact + context
- **Output:** Structured stakeholder map with roles and responsibilities
- **Shared by:** All business-operations cluster skills

### 2. Requirements Gathering (cluster-shared)
- **File:** `skills/cluster-shared/sub-requirements-gatherer.md`
- **Purpose:** Collect metrics, constraints, and business requirements systematically
- **Input:** Scoped context + artifact
- **Output:** Structured requirements with dimension weights
- **Shared by:** All business-operations cluster skills

### 3. Scoring Engine (cluster-shared)
- **File:** `skills/cluster-shared/sub-scoring-engine.md`
- **Purpose:** Score operations across standardized dimensions
- **Input:** Requirements + evidence
- **Output:** Dimension scores with justifications
- **Shared by:** All business-operations cluster skills

### 4. Improvement Roadmap (cluster-shared)
- **File:** `skills/cluster-shared/sub-improvement-roadmap.md`
- **Purpose:** Generate prioritized, framework-based improvement recommendations
- **Input:** Scores + challenges + constraints
- **Output:** Prioritized roadmap table
- **Shared by:** All business-operations cluster skills

## Standardized Output Format

### Roadmap Table Specification
All cluster skills must output roadmaps using this exact format:

```markdown
## Prioritized Improvement Roadmap

| # | Recommendation | Impact (H/M/L) | Effort (H/M/L) | Framework Basis | Expected Outcome |
|---|----------------|----------------|----------------|-----------------|------------------|
| 1 | [Specific action item] | H/M/L | H/M/L | [Named framework] | [Measurable result] |
| 2 | [Specific action item] | H/M/L | H/M/L | [Named framework] | [Measurable result] |
...
```

**Field Specifications:**
- `#`: Sequential priority number (1 = highest impact/effort ratio)
- `Recommendation`: Specific, actionable item (5-10 words)
- `Impact`: H (High), M (Medium), or L (Low) business impact
- `Effort`: H (High), M (Medium), or L (Low) implementation effort
- `Framework Basis`: Must cite a named framework (SCOR, TOC, Lean, etc.)
- `Expected Outcome`: Quantified result where possible

### Scoring Table Specification

```markdown
## Scoring Table

| Dimension | Score (0-5) | Evidence / Framework | Justification |
|-----------|-------------|----------------------|---------------|
| [Dimension name] | X.X | [Framework name] | [One-line rationale with citation] |
...
```

**Field Specifications:**
- `Dimension`: One of the skill's defined scoring dimensions
- `Score`: 0.0-5.0 with one decimal precision
- `Evidence / Framework`: Named framework or explicit "FALLBACK: [source]" label
- `Justification`: Single line with evidence citation

### Quality Gates (Cluster-Wide)

All cluster skills must enforce these quality gates before output:

1. **Evidence Citation:** Every dimension score must cite a source or explicitly label fallback
2. **Framework Application:** At least one named framework must be applied in the analysis
3. **Challenge Documentation:** ≥3 counter-arguments or failure modes must be considered
4. **Roadmap Rankings:** All roadmap items must include both impact and effort ratings
5. **Degradation Labeling:** If research tools failed, output must explicitly state degraded mode

## Evidence Hierarchy (Cluster-Wide Standard)

All cluster skills use this evidence tier system:

| Tier | Type | Weight | Examples |
|------|------|--------|----------|
| 5 | Systematic Review | Highest | Cochrane-style systematic reviews |
| 5 | Meta-Analysis | Highest | Statistical synthesis of multiple studies |
| 4 | RCT | High | Randomized controlled trials |
| 4 | Cohort | High | Longitudinal studies |
| 3 | Case Study | Medium | Detailed business case analyses |
| 3 | Expert Opinion | Medium | Industry experts, academic researchers |
| 2 | White Paper | Low | Vendor/consultancy research |
| 1 | Blog | Lowest | Unverified web sources |

## Knowledge Brain Integration

All cluster skills should maintain a SECOND-KNOWLEDGE-BRAIN.md with:

1. **Core Frameworks:** Named methodologies applicable to the domain
2. **Scoring Dimensions:** All dimensions with 0-5 scale definitions
3. **Knowledge Update Log:** Timestamped entries with deduplication
4. **Degraded Mode Protocol:** Fallback behavior documentation

## Cross-Skill Reuse Protocol

When adding a new skill to the `business-operations` cluster:

1. **Check Shared Sub-Skills First:** Before creating new sub-skills, check if cluster-shared versions exist
2. **Use Standardized Formats:** Apply the roadmap and scoring table formats exactly
3. **Document Deviations:** If a skill needs unique formatting, document why in this file
4. **Contribute Improvements:** If you enhance a shared sub-skill, update it for all cluster members

## Integration Points

### Sub-Skill Invocation Flow
```
USER INPUT
    |
    v
[Shared] sub-stakeholder-mapper  --> stakeholder map
    |
    v
[Shared] sub-requirements-gatherer  --> requirements + weights
    |
    v
RESEARCH (WebSearch/WebFetch)  --> evidence (fallback: knowledge brain)
    |
    v
[Shared] sub-scoring-engine  --> dimension scores
    |
    v
[Skill-Specific] Challenge/Devil's-Advocate  --> counter-arguments
    |
    v
[Shared] sub-improvement-roadmap  --> prioritized roadmap
    |
    v
MAIN HARNESS  --> final deliverable
```

### Data Passing Between Sub-Skills

Each sub-skill receives and returns a structured object:

```python
{
    "stage": "sub-skill-name",
    "input": {...},
    "output": {
        "findings": [...],
        "citations": [...],
        "metadata": {
            "frameworks_applied": [...],
            "evidence_tiers": {...},
            "timestamp": "ISO-8601"
        }
    },
    "quality_gate_passed": True/False,
    "next_stage": "next-sub-skill-name"
}
```

## Version History

| Date | Change | Author |
|------|--------|--------|
| 2026-07-02 | Initial cluster integration standard | supply-chain-logistics-analyzer |
