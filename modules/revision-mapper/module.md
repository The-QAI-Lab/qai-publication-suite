# Module Specification: revision-mapper

## Purpose
Produce a prioritized revision matrix that translates critique into concrete actions with verification and trace continuity.

## Scope
- In scope: issue normalization, prioritization, dependency mapping.
- Out of scope: drafting final rebuttal prose.

## Required inputs
- critique items with source IDs
- manuscript structure map
- known analysis/artifact dependencies
- existing claim/evidence trace map for the current draft
- open submission risks (if available)

## Optional inputs
- ownership by author role
- submission timeline constraints
- prior rebuttal history and unresolved action log

## Workflow steps
1. Normalize and deduplicate critique items.
2. Classify severity and issue type.
3. Map each issue to section/action/dependency.
4. Order actions by submission risk and dependency.
5. Output unresolved/blocker list.
6. Emit standardized revision action records for rebuttal and QA reuse.

## Output structure
- revision matrix
- dependency notes
- high-risk unresolved register
- revision actions in shared format (`shared/revision-action-template.md`)
- risk status updates in shared format (`shared/submission-risk-template.md`)

## Quality checks
- all critiques are mapped
- high-severity items prioritized correctly
- dependencies are explicit
- each action has verification note and target manuscript location

## Common failure modes
- duplicate workstreams for same issue
- low-value edits prioritized above blockers
- incomplete visibility into analysis dependencies
- actions cannot be traced to source issue IDs in rebuttal package

## Integration notes
- uses issue-taxonomy support from `qai-research-core`
- applies domain severity priorities from `qai-research-domains`
- outputs are direct inputs for `rebuttal-writer` and revision-mode `submission-checker`

## Example invocation patterns
- “Map 30 reviewer comments into revision actions with blocker tracking.”
- “Convert internal mock-review notes into assignable revision matrix.”

