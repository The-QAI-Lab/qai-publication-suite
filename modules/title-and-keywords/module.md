# Module Specification: title-and-keywords

## Purpose
Produce title and keyword candidates that are accurate, searchable, and venue-appropriate.

## Scope
- In scope: title formulation, subtitle options, keyword ranking.
- Out of scope: novelty adjudication and taxonomy creation.

## Required inputs
- contribution statement
- study object (population/system/problem)
- method/approach descriptors
- venue constraints (length/style)

## Optional inputs
- mandatory vocabulary/ontology terms
- audience emphasis priorities

## Workflow steps
1. Extract contribution nucleus and scope boundaries.
2. Draft title variants (descriptive/mechanistic/outcome-focused).
3. Remove overstatement and ambiguity.
4. Generate and rank keywords for precision + discoverability.
5. Validate against venue constraints.

## Output structure
- ranked title candidates
- optional subtitle candidates
- prioritized keyword list with rationale
- risk flags (inflation, vagueness, jargon mismatch)

## Quality checks
- title aligns with evidence-supported contribution
- keywords include domain-standard and study-specific terms
- no exaggerated novelty language

## Common failure modes
- broad titles that conceal scope
- generic keywords with low retrieval value
- omitted method/population descriptors

## Integration notes
- uses claim boundaries from `qai-research-core`
- uses domain terminology constraints from `qai-research-domains`

## Example invocation patterns
- “Generate journal-ready title options under 140 characters with ranked keywords.”
- “Generate conference title emphasizing method and benchmark context.”

