# Changelog

All notable changes to `qai-publication-suite` will be documented in this file.

The format follows Keep a Changelog principles and Semantic Versioning intent.

## [0.1.2] - 2026-04-14

### Added
- Shared interoperability contract templates:
  - `shared/claim-block-template.md`
  - `shared/evidence-block-template.md`
  - `shared/revision-action-template.md`
  - `shared/submission-risk-template.md`
  - `shared/traceability-template.md`
  - `shared/publication-contracts.schema.json` (canonical machine-readable schema)
- Worked mini-cases:
  - `examples/journal-paper/worked-mini-case.md`
  - `examples/rebuttal/worked-mini-case.md`

### Changed
- Strengthened trace continuity contracts in:
  - `modules/methods-writer/module.md`
  - `modules/results-writer/module.md`
  - `modules/discussion-writer/module.md`
  - `modules/abstract-writer/module.md`
  - `modules/revision-mapper/module.md`
  - `modules/rebuttal-writer/module.md`
  - `modules/submission-checker/module.md`
- Upgraded `modules/submission-checker/*` to operate as a structured pre-submission and revision-mode risk audit.
- Added venue-aware readiness checks to:
  - `shared/journal-adaptation-template.md`
  - `modules/journal-adapter/module.md`
  - `modules/submission-checker/module.md`
- Updated root documentation (`README.md`, `SUITE_INDEX.md`, `CONTRIBUTING.md`) to make shared contracts and trace continuity explicit.

## [0.1.1] - 2026-04-14

### Changed
- Hardened root positioning docs with explicit ecosystem boundaries, workflow usage modes, and interoperability contracts.
- Upgraded shared templates from placeholders to execution-ready forms with traceability and readiness checks.
- Strengthened all module `README.md`, `module.md`, `examples.md`, and `tests.md` for publication realism, reviewer resilience, and downstream compatibility.
- Deepened high-value modules (`abstract-writer`, `methods-writer`, `results-writer`, `discussion-writer`, `rebuttal-writer`, `submission-checker`) with stronger claim calibration and evidence-discipline logic.
- Refined end-to-end examples to show realistic manuscript, conference, poster, and rebuttal pipelines integrated with upstream repositories.

## [0.1.0] - 2026-04-14

### Added
- Initial repository scaffold for publication workflows.
- Root documentation: `README.md`, `SUITE_INDEX.md`, `CONTRIBUTING.md`.
- Shared templates for abstracts, sections, rebuttals, revisions, figures, journal adaptation, posters, and talks.
- Fifteen publication modules with specifications, examples, and behavioral tests.
- End-to-end workflow examples for journal papers, conference papers, posters, and rebuttals.
