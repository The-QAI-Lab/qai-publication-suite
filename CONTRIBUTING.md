# Contributing

Contributions must improve this repository as an auditable publication execution framework, not a generic writing toolkit.

## Contribution scope

Acceptable contributions:

1. Stronger publication workflows and module interoperability.
2. Better evidence traceability and claim-calibration logic.
3. Venue adaptation, reviewer resilience, and submission QA improvements.
4. High-quality examples and behavioral test criteria.

Out-of-scope contributions:

1. Reimplementing research reasoning from `qai-research-core`.
2. Reimplementing field-specific method constraints from `qai-research-domains`.
3. Generic stylistic writing advice detached from research artifacts.

## Required module structure

Every module must include:

```
modules/<module-name>/
  README.md
  module.md
  examples.md
  tests.md
```

## Required shared contract usage

Module changes that introduce or transform claims, evidence, revision actions, or readiness risks must use:

- `shared/claim-block-template.md`
- `shared/evidence-block-template.md`
- `shared/revision-action-template.md`
- `shared/submission-risk-template.md`
- `shared/traceability-template.md`
- `shared/publication-contracts.schema.json`

If a module output cannot be traced through these contracts, it is not merge-ready.
Contract-shaped data should validate against the canonical schema before merge.

## Quality requirements for module changes

### 1) Input/output contract discipline

Each module must define:
- required inputs and optional inputs,
- output schema (fields, sections, traceability notes),
- upstream and downstream module dependencies.

### 2) Evidence and claim discipline

Each module must explicitly handle:
- claim calibration (supported vs unsupported),
- evidence anchoring (where each major claim comes from),
- interpretation boundaries,
- ID stability across module handoffs.

### 3) Publication realism

Module workflows must reflect real publication constraints:
- venue limits and adaptation requirements,
- reviewer-vulnerability risks,
- section-role discipline (methods/results/discussion boundaries),
- manuscript-to-poster/talk compression tradeoffs.

### 4) Failure mode handling

Every module must document realistic failure modes and detection checks, including:
- overclaiming,
- unsupported summary statements,
- misalignment across text/figures/tables,
- non-compliance with venue requirements,
- broken trace continuity across artifacts.

## Standards for `examples.md`

Each module must include three examples:

1. **Student-oriented** scenario.
2. **STEM research-oriented** scenario.
3. **QAI-style applied** scenario.

Each example must include:
- realistic input artifacts,
- practical constraints (word/page/figure/reviewer/venue),
- expected output shape and quality characteristics.

## Standards for `tests.md`

`tests.md` files define behavioral validation, not software unit tests.  
Tests should verify:

1. structured and operational output quality,
2. evidence traceability and claim ID continuity,
3. claim calibration and overclaim prevention,
4. handling of ambiguity and incomplete inputs,
5. downstream usability by other modules,
6. publication-convention and venue-readiness alignment.

## Review checklist for pull requests

Before merge, confirm:

1. Boundaries with `qai-research-core` and `qai-research-domains` remain explicit.
2. Module contracts are clear and interoperable.
3. Shared contract templates are applied where required.
4. Examples are realistic and non-toy.
5. Tests are behavioral and publication-rigor focused.
6. Tone remains serious, academic, and operational.
