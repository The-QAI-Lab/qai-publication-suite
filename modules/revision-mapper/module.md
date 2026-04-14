# Module Specification: revision-mapper

## Purpose
Produce a prioritized revision matrix that translates critique into concrete actions.

## Scope
- In scope: issue normalization, prioritization, dependency mapping.
- Out of scope: drafting final rebuttal prose.

## Required inputs
- critique items with source IDs
- manuscript structure map
- known analysis/artifact dependencies

## Optional inputs
- ownership by author role
- submission timeline constraints

## Workflow steps
1. normalize and deduplicate critique items.
2. classify severity and issue type.
3. map each issue to section/action/dependency.
4. order actions by submission risk and dependency.
5. output unresolved/blocker list.

## Output structure
- revision matrix
- dependency notes
- high-risk unresolved register

## Quality checks
- all critiques are mapped
- high-severity items prioritized correctly
- dependencies are explicit

## Common failure modes
- duplicate workstreams for same issue
- low-value edits prioritized above blockers
- incomplete visibility into analysis dependencies

## Integration notes
- uses issue-taxonomy support from `qai-research-core`
- applies domain severity priorities from `qai-research-domains`

## Example invocation patterns
- “Map 30 reviewer comments into revision actions with blocker tracking.”
- “Convert internal mock-review notes into assignable revision matrix.”

