# Module Specification: submission-checker

## Purpose
Assess whether a manuscript package is submission-ready by auditing support, coherence, and compliance risks.

## Scope
- In scope: claim-support auditing, section coherence checks, artifact alignment checks, venue-readiness diagnostics.
- Out of scope: rewriting manuscript text or generating new analyses.

## Required inputs
- full manuscript draft
- figure/table set with captions
- reference list and citation map
- venue checklist (format, policy, declarations)
- module outputs for methods/results/discussion/limitations/abstract

## Optional inputs
- previous reviewer critiques
- internal lab publication standards
- cover letter and supplementary package

## Workflow steps
1. Run structural completeness check (all required sections/components present).
2. Perform claim-support audit (headline claim -> evidence source linkage).
3. Verify text-artifact alignment (values, labels, interpretations).
4. Evaluate section-role discipline (methods/results/discussion boundaries).
5. Check venue-specific compliance (format, declarations, limits).
6. Generate blocker/warning report with remediation priorities.

## Output structure
- readiness status (ready/not ready/ready with warnings)
- blocker list (must-fix before submission)
- warning list (high/medium risk reviewer vulnerabilities)
- claim-support audit table
- venue compliance summary
- remediation recommendations linked to module owners

## Quality checks
- no unsupported central claim
- no critical mismatch between text and figures/tables
- no missing mandatory section/declaration
- no unbounded conclusion language relative to limitations

## Common failure modes
- “ready” decision with unresolved support gaps
- focusing on formatting while ignoring evidence vulnerabilities
- missing cross-section inconsistencies (abstract vs results vs discussion)

## Integration notes
- consumes evidence maps from `qai-research-core`
- consumes domain/venue compliance requirements from `qai-research-domains`
- feeds remediation path into `revision-mapper` and section modules

## Example invocation patterns
- “Run pre-submission QA for journal package with supplementary appendix and strict reporting checklist.”
- “Run post-revision QA focused on claim-support, rebuttal consistency, and venue compliance.”

