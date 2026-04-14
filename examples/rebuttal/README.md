# Rebuttal and Revision Workflow (End-to-End)

## Objective
Turn reviewer critiques into a structured revision cycle and a traceable response package.

## Upstream integration

- Claim/evidence audit logic from `qai-research-core`.
- Domain-specific reviewer expectations from `qai-research-domains`.

## Recommended sequence

1. `revision-mapper` (critique -> action/dependency plan)
2. Targeted rewrites (`methods-writer`, `results-writer`, `discussion-writer`, `limitations-writer`, as needed)
3. `rebuttal-writer` (comment-level responses with manuscript traceability)
4. `journal-adapter` (if venue expectations changed)
5. `submission-checker` (resubmission QA gate)

## Expected outputs

- revision matrix with priorities and dependencies,
- revised manuscript sections,
- response letter with comment-to-change traceability,
- final readiness report.

## Typical failure points to monitor

- missing response to low-visibility reviewer comments,
- “addressed” claims not traceable to manuscript changes,
- unresolved vulnerabilities carried into resubmission.

## Worked mini-case

- `worked-mini-case.md` demonstrates comment -> action -> rebuttal -> readiness risk gating.
