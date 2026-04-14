# Module Specification: figure-table-planner

## Purpose
Create a prioritized artifact plan where each figure/table has a clear communication job.

## Scope
- In scope: artifact selection, ordering, caption intent, claim coverage.
- Out of scope: plotting code generation and statistical recomputation.

## Required inputs
- core claims
- available analyses/results
- venue artifact limits

## Optional inputs
- accessibility/format constraints
- dissemination reuse needs (poster/talk)

## Workflow steps
1. map each major claim to candidate artifact type.
2. define artifact message intent and failure-risk notes.
3. prioritize artifacts under venue constraints.
4. draft caption intent stubs.
5. flag missing analyses needed for unsupported claims.

## Output structure
- artifact registry
- claim-artifact map
- caption intent notes
- dependency/risk register

## Quality checks
- all major claims have direct artifact support
- no decorative-only artifacts
- captions are evidence-specific and non-overstated

## Common failure modes
- artifact overload diluting primary message
- missing artifact for primary endpoint
- mismatch between caption claims and results text

## Integration notes
- consumes evidence map from `qai-research-core`
- aligns domain visual norms from `qai-research-domains`

## Example invocation patterns
- “Design 4-figure/2-table package for journal submission with primary/secondary endpoints.”
- “Re-prioritize artifact set for conference page limits.”

