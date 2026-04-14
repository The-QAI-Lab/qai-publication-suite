# Module Specification: results-writer

## Purpose
Generate a results narrative that reports what was found, with quantitative precision, traceable evidence links, and no interpretive overreach.

## Scope
- In scope: outcome ordering, quantitative reporting, artifact linkage, robustness reporting.
- Out of scope: mechanistic interpretation and policy/practice implications.

## Required inputs
- primary and secondary outcome outputs
- uncertainty metrics and relevant statistical summaries
- figure/table registry and artifact IDs
- terminology and analysis structure from methods
- evidence blocks for each reported finding (`shared/evidence-block-template.md`)

## Optional inputs
- subgroup analyses
- sensitivity/robustness analyses
- preregistered endpoint hierarchy
- upstream claim blocks from methods/discussion planning (`shared/claim-block-template.md`)

## Workflow steps
1. Establish reporting order (primary outcomes first).
2. Draft claim-evidence statements with explicit numbers.
3. Attach each statement to relevant figure/table IDs.
4. Distinguish confirmatory and exploratory findings.
5. Run consistency check across text, tables, and figure captions.
6. Flag interpretation creep for transfer to discussion module.
7. Emit standardized claim blocks and traceability rows for downstream modules.

## Output structure
- primary outcome block
- secondary/subgroup block
- robustness/sensitivity block
- claim-artifact trace map
- interpretation-deferral notes
- result claim blocks (`claim_type = result`) with allowed strength language
- evidence blocks linked to each headline finding
- traceability map rows for `discussion-writer`, `abstract-writer`, and `submission-checker`

## Quality checks
- numerical anchors for all headline findings
- artifact references are correct and non-ambiguous
- no causal or policy interpretation language in results
- primary findings are not buried by secondary analyses
- each headline claim includes stable `claim_id` and linked `evidence_id`

## Common failure modes
- text values diverge from tables/figures
- exploratory findings framed as confirmatory
- qualitative adjectives replacing quantitative reporting
- claim IDs changed between drafts without mapping, breaking downstream trace continuity

## Integration notes
- uses evidence structures from `qai-research-core`
- applies domain reporting conventions from `qai-research-domains`
- provides direct inputs to `discussion-writer` and `abstract-writer`
- should pass claim/evidence/trace objects without semantic re-parsing by downstream modules

## Example invocation patterns
- “Draft journal-grade results with primary endpoint first and explicit CI reporting.”
- “Produce conference results block with strict page budget and artifact cross-references.”

