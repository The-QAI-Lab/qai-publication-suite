# Module Specification: methods-writer

## Purpose
Produce a methods section that supports reproducibility, interpretability, and reviewer confidence, while preserving trace continuity to protocol evidence.

## Scope
- In scope: design/procedure reporting, analysis-path transparency, planned vs exploratory distinction.
- Out of scope: de novo method selection, domain-level methodological arbitration.

## Required inputs
- design type and study setting
- eligibility criteria and sampling strategy
- instruments/materials/protocol steps
- analysis pipeline (including software/statistical details)
- ethics/compliance statements where applicable
- evidence blocks for protocol-critical statements (`shared/evidence-block-template.md`)

## Optional inputs
- preregistration references
- protocol deviations with rationale
- robustness/sensitivity analysis plan references
- upstream claim blocks requiring procedural support (`shared/claim-block-template.md`)

## Workflow steps
1. Build methods architecture (design, data/sample, procedures, measures, analysis).
2. Populate replication-critical details (timing, thresholds, inclusion rules, preprocessing).
3. Mark planned vs exploratory analyses explicitly.
4. Add ethics/compliance and governance details.
5. Run ambiguity pass to remove unverifiable procedural language.
6. Validate coherence with results and figure-table plan.
7. Build procedural trace links from methods claims to protocol evidence IDs.

## Output structure
- section draft with reproducibility-critical subsections
- procedural dependency notes
- planned vs exploratory indicator map
- unresolved-detail flags for authors
- methods claim blocks with stable IDs and evidence links
- traceability rows for downstream reuse (`shared/traceability-template.md`)

## Quality checks
- enough detail for replication class assessment
- no hidden analytic flexibility
- consistent terminology with results/discussion
- explicit assumptions and procedural constraints
- each procedural claim maps to one or more evidence blocks

## Common failure modes
- procedural vagueness (“standard methods were used”)
- omitted preprocessing or exclusion decisions
- post-hoc changes presented as planned procedures
- missing protocol trace IDs for high-impact methodological claims

## Integration notes
- consumes protocol logic and assumptions from `qai-research-core`
- applies domain reporting requirements from `qai-research-domains`
- should be finalized before `results-writer` and `abstract-writer` finalization
- should emit claim/evidence/trace objects for direct ingestion by `results-writer`, `rebuttal-writer`, and `submission-checker`

## Example invocation patterns
- “Draft methods for a longitudinal cohort study with mixed-effects analysis and preregistered endpoints.”
- “Compress methods for conference constraints while preserving all replication-critical details.”

