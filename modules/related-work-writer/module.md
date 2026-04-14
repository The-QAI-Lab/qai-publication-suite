# Module Specification: related-work-writer

## Purpose
Generate a fair, specific related-work narrative that clarifies contribution boundaries.

## Scope
- In scope: comparator framing, citation placement, gap articulation.
- Out of scope: literature search itself and novelty adjudication logic.

## Required inputs
- prioritized related-work corpus
- contribution and novelty boundaries
- comparison dimensions (method/data/scope/performance)

## Optional inputs
- venue citation density constraints
- canonical references required by field

## Workflow steps
1. cluster literature by relevant comparison dimensions.
2. summarize nearest comparators neutrally.
3. position current work with bounded distinction.
4. surface unresolved gaps and alignment points.
5. run fairness and citation adequacy checks.

## Output structure
- thematic related-work blocks
- explicit comparator table (optional)
- contribution positioning paragraph
- transition into methods/problem framing

## Quality checks
- strongest comparators are included
- comparison claims are citation-supported
- novelty language is bounded and specific

## Common failure modes
- strawman comparator use
- omission of nearest competing work
- rhetorical novelty claims without evidence

## Integration notes
- consumes reasoning boundaries from `qai-research-core`
- aligns citation/field norms from `qai-research-domains`

## Example invocation patterns
- “Draft related work with explicit baseline comparison for methods-heavy journal.”
- “Create concise conference related-work section with three comparator clusters.”

