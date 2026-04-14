# Module Specification: limitations-writer

## Purpose
Create a limitations section that meaningfully constrains interpretation and improves publication credibility.

## Scope
- In scope: concrete limitation articulation and claim-impact mapping.
- Out of scope: generic future-work filler and unrelated weakness lists.

## Required inputs
- design and sampling constraints
- measurement/data quality constraints
- analysis assumptions and robustness outcomes

## Optional inputs
- mitigation steps already applied
- planned follow-up analyses

## Workflow steps
1. rank limitations by impact on key claims.
2. describe each limitation concretely.
3. map limitation to affected inference scope.
4. include mitigation/current controls where relevant.
5. align with discussion and abstract boundary language.

## Output structure
- prioritized limitation statements
- claim-impact mapping notes
- mitigation/future direction links

## Quality checks
- limitations are specific and non-perfunctory
- major threats are acknowledged
- claim constraints are explicit

## Common failure modes
- superficial “small sample size” boilerplate
- omission of major confounding threats
- no linkage between limitations and conclusions

## Integration notes
- consumes uncertainty logic from `qai-research-core`
- applies domain-specific threat models from `qai-research-domains`

## Example invocation patterns
- “Draft limitations for observational study with selection and measurement bias risk.”
- “Compress limitations for conference version while preserving claim constraints.”

