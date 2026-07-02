---
name: sub-stakeholder-mapper
description: (supply-chain-logistics-analyzer) Map the supply-chain nodes, flows and owners (SCOR Plan-Source-Make-Deliver-Return).
---

# Sub-skill: stakeholder-mapper

## Purpose
Map the supply-chain nodes, flows and owners (SCOR Plan-Source-Make-Deliver-Return).

## When the Harness Calls This
Stage matching `sub-stakeholder-mapper` in the `supply-chain-logistics-analyzer` main workflow.

## Inputs
- The user's artifact and any scoped context from prior stages.
- Relevant frameworks: SCOR model (Plan-Source-Make-Deliver-Return), Theory of Constraints (TOC), EOQ & safety-stock inventory models, Lean & Just-In-Time....

## Procedure
1. Read the incoming context and the artifact.
2. Apply the relevant framework(s) for this stage.
3. Use WebSearch/WebFetch to verify any factual claim; grade evidence by tier.
4. Produce structured output for the next stage.

## Outputs
- Structured findings (markdown) passed to the next harness stage.
- Explicit citations or a labeled fallback to `SECOND-KNOWLEDGE-BRAIN.md`.

## Quality Gate
- Output is complete, evidence-linked, and within scope.
- No unsupported claims; ready for the next stage.
