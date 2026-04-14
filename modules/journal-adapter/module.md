# Module Specification: journal-adapter

## Purpose
Produce a venue-specific adaptation plan and revised manuscript emphasis map.

## Scope
- In scope: structural adaptation, emphasis shifts, compliance alignment.
- Out of scope: speculative venue policy interpretation beyond provided guidance.

## Required inputs
- target venue requirements
- current manuscript + artifact profile
- contribution-fit statement

## Optional inputs
- previous reviewer/editor feedback
- comparable accepted paper signals

## Workflow steps
1. parse venue constraints and audience profile.
2. compute current-vs-target deltas.
3. prioritize structural and framing revisions.
4. map section-level adaptation actions.
5. generate compliance risk list.

## Output structure
- adaptation delta matrix
- prioritized revision queue
- section emphasis map
- compliance risk register

## Quality checks
- fit rationale is venue-specific
- hard constraints are satisfied
- adaptation does not distort claims/evidence

## Common failure modes
- cosmetic edits without scope alignment
- hidden non-compliance in declarations/format
- over-compression of methods/results detail

## Integration notes
- uses claim hierarchy from `qai-research-core`
- uses venue/domain constraints from `qai-research-domains`

## Example invocation patterns
- “Retarget manuscript from broad-scope journal to methods-focused venue.”
- “Adapt journal draft into conference proceedings format with strict page limits.”

