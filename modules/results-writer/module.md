# Module Specification: results-writer

## Purpose
Generate a results narrative that reports what was found, with quantitative precision and no interpretive overreach.

## Scope
- In scope: outcome ordering, quantitative reporting, artifact linkage, robustness reporting.
- Out of scope: mechanistic interpretation and policy/practice implications.

## Required inputs
- primary and secondary outcome outputs
- uncertainty metrics and relevant statistical summaries
- figure/table registry and artifact IDs
- terminology and analysis structure from methods

## Optional inputs
- subgroup analyses
- sensitivity/robustness analyses
- preregistered endpoint hierarchy

## Workflow steps
1. Establish reporting order (primary outcomes first).
2. Draft claim-evidence statements with explicit numbers.
3. Attach each statement to relevant figure/table IDs.
4. Distinguish confirmatory and exploratory findings.
5. Run consistency check across text, tables, and figure captions.
6. Flag interpretation creep for transfer to discussion module.

## Output structure
- primary outcome block
- secondary/subgroup block
- robustness/sensitivity block
- claim-artifact trace map
- interpretation-deferral notes

## Quality checks
- numerical anchors for all headline findings
- artifact references are correct and non-ambiguous
- no causal or policy interpretation language in results
- primary findings are not buried by secondary analyses

## Common failure modes
- text values diverge from tables/figures
- exploratory findings framed as confirmatory
- qualitative adjectives replacing quantitative reporting

## Integration notes
- uses evidence structures from `qai-research-core`
- applies domain reporting conventions from `qai-research-domains`
- provides direct inputs to `discussion-writer` and `abstract-writer`

## Example invocation patterns
- “Draft journal-grade results with primary endpoint first and explicit CI reporting.”
- “Produce conference results block with strict page budget and artifact cross-references.”

