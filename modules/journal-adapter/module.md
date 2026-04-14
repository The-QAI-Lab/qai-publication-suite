# Module Specification: journal-adapter

## Purpose
Produce a venue-specific adaptation plan and revised manuscript emphasis map with explicit readiness and risk checks.

## Scope
- In scope: structural adaptation, emphasis shifts, compliance alignment, audience-fit review.
- Out of scope: speculative venue policy interpretation beyond provided guidance.

## Required inputs
- target venue requirements
- current manuscript + artifact profile
- contribution-fit statement
- current traceability map and claim/evidence coverage summary

## Optional inputs
- previous reviewer/editor feedback
- comparable accepted paper signals
- current submission risk register

## Workflow steps
1. Parse venue constraints and audience profile.
2. Compute current-vs-target deltas.
3. Prioritize structural and framing revisions.
4. Map section-level adaptation actions.
5. Generate compliance and audience-fit risk list.
6. Check structured abstract, supplement dependence, and declaration completeness.

## Output structure
- adaptation delta matrix
- prioritized revision queue
- section emphasis map
- compliance risk register
- venue readiness checklist with explicit pass/fail markers

## Quality checks
- fit rationale is venue-specific
- hard constraints are satisfied
- adaptation does not distort claims/evidence
- audience framing does not rely on unstated domain assumptions

## Common failure modes
- cosmetic edits without scope alignment
- hidden non-compliance in declarations/format
- over-compression of methods/results detail
- adaptation pushes critical evidence into supplement-only visibility

## Integration notes
- uses claim hierarchy from `qai-research-core`
- uses venue/domain constraints from `qai-research-domains`
- should emit risk updates for direct ingestion by `submission-checker`

## Example invocation patterns
- “Retarget manuscript from broad-scope journal to methods-focused venue.”
- “Adapt journal draft into conference proceedings format with strict page limits.”

