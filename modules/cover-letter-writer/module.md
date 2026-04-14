# Module Specification: cover-letter-writer

## Purpose
Produce concise, professional cover letters that communicate fit and compliance credibly.

## Scope
- In scope: fit framing, contribution summary, declaration inclusion.
- Out of scope: editorial policy interpretation not present in input constraints.

## Required inputs
- manuscript title and contribution summary
- target venue scope and article type
- required declarations and compliance statements

## Optional inputs
- suggested reviewers/conflicts
- prior submission history context

## Workflow steps
1. draft submission opening and manuscript identification.
2. summarize contribution with calibrated language.
3. add venue-specific fit rationale.
4. include required policy/declaration statements.
5. run concision and professionalism checks.

## Output structure
- opening submission paragraph
- contribution paragraph
- fit rationale paragraph
- declaration/compliance paragraph
- professional close

## Quality checks
- fit rationale is specific to venue
- contribution claims match manuscript evidence
- all required declarations are present

## Common failure modes
- reusable generic letter language
- inflated novelty claims
- missing disclosure/compliance statements

## Integration notes
- uses contribution framing from `qai-research-core`
- uses venue policy constraints from `qai-research-domains`

## Example invocation patterns
- “Draft journal cover letter with explicit scope-fit rationale and ethics declarations.”
- “Draft concise conference submission letter emphasizing method contribution.”

