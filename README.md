# QAI Publication Suite

`qai-publication-suite` is the publication execution layer of the QAI research ecosystem.  
It converts validated research outputs into submission-grade communication artifacts: manuscript sections, abstracts, figure/table plans, reviewer responses, revision plans, posters, talks, and final submission QA reports.

## Repository role and boundaries

This suite is intentionally narrow in scope:

- **`qai-research-core`**: research reasoning and evidential logic (question structure, inference discipline, uncertainty handling).
- **`qai-research-domains`**: discipline-specific constraints (field reporting norms, methodological standards, venue/domain policy details).
- **`qai-publication-suite`**: communication execution (how research outputs become publication artifacts and audited submission packages).

### What this repository does

1. Converts structured research outputs into publication-ready drafts.
2. Enforces claim calibration and evidence traceability in communication artifacts.
3. Supports venue-aware adaptation (journal, conference, poster, talk).
4. Supports reviewer-resilient revision and rebuttal workflows.
5. Provides final pre-submission quality checks across the package.

### What this repository does not do

1. It does not infer scientific conclusions from raw data.
2. It does not replace domain-specific methodological adjudication.
3. It does not provide generic writing-assistant advice detached from research evidence.

## Shared contract layer (trace continuity)

The `shared/` directory now includes structured interoperability templates:

- `claim-block-template.md`
- `evidence-block-template.md`
- `revision-action-template.md`
- `submission-risk-template.md`
- `traceability-template.md`
- `publication-contracts.schema.json` (canonical machine-readable contract schema)

These templates standardize claim, evidence, revision, and risk objects so module outputs can be reused downstream without manual remapping.

## Who this is for

- Undergraduate and master’s students preparing first submissions
- PhD researchers and postdocs managing publication pipelines
- Faculty and PIs coordinating manuscript quality
- Labs and interdisciplinary teams standardizing research-output quality

## How to use the suite

### 1) Independent use (standalone)

Use when your team already has structured project outputs (study design, analyses, claim map, literature synthesis, critique log).  
Run modules as communication transformers to produce publication artifacts.

### 2) Workflow use (within this repository)

Typical manuscript path:

1. `title-and-keywords` and `figure-table-planner`
2. `related-work-writer`, `methods-writer`, `results-writer`, `discussion-writer`, `limitations-writer`
3. `abstract-writer`
4. `journal-adapter`
5. `cover-letter-writer`
6. `submission-checker`

Post-review path:

1. `revision-mapper`
2. manuscript updates
3. `rebuttal-writer`
4. `submission-checker` (re-run)

Dissemination path:

1. `poster-builder`
2. `talk-outline-builder`

### 3) Integrated use with upstream repositories

1. Pull reasoning artifacts from `qai-research-core` (claim hierarchy, inference bounds, evidence map).
2. Pull field and venue constraints from `qai-research-domains` (disciplinary reporting requirements, domain terminology, policy constraints).
3. Use this suite to execute publication communication and packaging.

## Module model

Each module is an operational publication component with:

- explicit input contract,
- explicit output contract,
- quality checks and failure risks,
- examples for student/STEM/QAI-style contexts,
- behavioral tests for rigor (not software unit tests).

Modules are designed to be composable: upstream module outputs should be usable by downstream modules with minimal reinterpretation, using the shared contract layer.

## Worked mini-cases

- `examples/journal-paper/worked-mini-case.md` demonstrates claim/evidence handoffs through manuscript synthesis and final QA.
- `examples/rebuttal/worked-mini-case.md` demonstrates reviewer comment -> revision action -> rebuttal -> readiness risk flow.

## Artifact classes supported

- Structured abstracts
- Titles and discoverability keywords
- Related work, methods, results, discussion, and limitations sections
- Figure/table plans and caption-intent maps
- Journal/conference adaptation packages
- Rebuttals and revision memos
- Posters and talk outlines
- Submission cover letters
- Submission readiness QA reports and risk registers

## Repository map

- `modules/` — publication workflow modules
- `shared/` — reusable templates, interoperability contracts, and execution forms
- `examples/` — end-to-end publication workflow examples
- `SUITE_INDEX.md` — operational module matrix and dependency mapping
- `CONTRIBUTING.md` — quality standards for module evolution

## Evolution priorities

1. Tighten cross-module claim/evidence ID continuity checks.
2. Strengthen venue-specific adaptation and readiness profiles.
3. Expand reviewer-risk diagnostics and rebuttal trace systems.
4. Add more real-world publication case playbooks.

All evolution must preserve boundaries with `qai-research-core` and `qai-research-domains`.
