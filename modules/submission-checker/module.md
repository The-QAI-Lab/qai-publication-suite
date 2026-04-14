# Module Specification: submission-checker

## Purpose
Assess whether a manuscript package is submission-ready by auditing claim support, trace continuity, venue fit, and unresolved risk severity.

## Scope
- In scope: claim-support auditing, section coherence checks, artifact alignment checks, venue-readiness diagnostics, revision-mode trace checks.
- Out of scope: rewriting manuscript text or generating new analyses.

## Required inputs
- full manuscript draft
- figure/table set with captions
- reference list and citation map
- venue checklist (format, policy, declarations)
- module outputs for methods/results/discussion/limitations/abstract
- claim blocks and evidence blocks from section modules
- traceability map rows across manuscript artifacts
- submission risk records (`shared/submission-risk-template.md`)

## Optional inputs
- previous reviewer critiques
- internal lab publication standards
- cover letter and supplementary package
- revision-action records and rebuttal trace map (revision mode)

## Workflow steps
1. Run structural completeness check (all required sections/components present).
2. Perform claim-support audit (headline claim -> evidence source linkage).
3. Verify text-artifact alignment (values, labels, interpretations).
4. Evaluate section-role discipline (methods/results/discussion boundaries).
5. Check cross-artifact consistency (abstract/manuscript, conclusions/limitations, rebuttal/revision actions).
6. Run venue-aware readiness checks (structured abstract, word/page/figure limits, supplement dependence, audience fit, declarations).
7. Validate revision-mode traceability (if enabled): reviewer comment -> action -> manuscript change -> rebuttal evidence.
8. Classify and update submission risks; fail readiness if unresolved high-severity risks remain.
9. Generate blocker/warning report with remediation priorities.

## Output structure
- readiness status (ready/not ready/ready with warnings)
- blocker list (must-fix before submission)
- warning list (high/medium risk reviewer vulnerabilities)
- claim-support audit table
- venue compliance summary
- remediation recommendations linked to module owners
- submission risk register with status transitions
- trace continuity audit table (claim -> evidence -> artifact reuse)
- revision-mode audit appendix (if applicable)

## Quality checks
- no unsupported central claim
- no critical mismatch between text and figures/tables
- no missing mandatory section/declaration
- no unbounded conclusion language relative to limitations
- abstract claims are consistent with manuscript claims/evidence
- no unresolved high-severity submission risks at readiness sign-off

## Common failure modes
- “ready” decision with unresolved support gaps
- focusing on formatting while ignoring evidence vulnerabilities
- missing cross-section inconsistencies (abstract vs results vs discussion)
- missing rebuttal-action trace continuity in resubmission mode
- hidden dependence on supplement-only evidence for headline claims
- venue framing mismatch that assumes unstated domain knowledge

## Integration notes
- consumes evidence maps from `qai-research-core`
- consumes domain/venue compliance requirements from `qai-research-domains`
- feeds remediation path into `revision-mapper` and section modules
- consumes and updates standardized risk objects for auditable submission decisions

## Example invocation patterns
- “Run pre-submission QA for journal package with supplementary appendix and strict reporting checklist.”
- “Run post-revision QA focused on claim-support, rebuttal consistency, and venue compliance.”

