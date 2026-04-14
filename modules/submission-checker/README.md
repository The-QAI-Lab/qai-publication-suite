# submission-checker

Acts as a final publication QA and risk-audit gate before submission or resubmission.

## Use when

- manuscript package is complete,
- figures/tables and references are frozen for a submission pass,
- venue constraints are known,
- claim/evidence trace objects are available.

## Do not use when

- core sections are still being drafted,
- evidence artifacts are not synchronized with text,
- venue target is not defined,
- revision mode is active but action/rebuttal trace data is missing.

## Helps most

Labs and authors needing auditable readiness decisions under submission pressure.

## Typical upstream inputs

- outputs from all section modules,
- artifact plans and final visuals,
- venue adaptation outputs and policy checklists,
- standardized claim/evidence/risk/trace objects in `shared/`.

## Typical downstream consumers

- submission decision process,
- `revision-mapper` for remediation planning,
- resubmission preparation pipeline.

