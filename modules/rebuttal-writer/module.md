# Module Specification: rebuttal-writer

## Purpose
Generate rebuttal documents that are complete, respectful, and verifiably linked to revision actions and manuscript updates.

## Scope
- In scope: comment parsing, response drafting, traceability mapping, unresolved-item transparency.
- Out of scope: inventing analyses or claims not present in revised manuscript.

## Required inputs
- reviewer comments with IDs
- revision action matrix
- manuscript change locations (section/page/line or tracked paragraph IDs)
- supporting evidence for disputed points
- revision actions in standardized format (`shared/revision-action-template.md`)
- claim/evidence trace map from revised manuscript

## Optional inputs
- editorial letter constraints
- response length limits
- team tone conventions
- open/closed submission risks relevant to reviewer critiques

## Workflow steps
1. Normalize comment set and classify by issue type/severity.
2. Map each comment to concrete action or justified non-action.
3. Draft response blocks with acknowledgment, action, and evidence.
4. Attach exact manuscript trace references.
5. Flag unresolved/high-risk items explicitly.
6. Run tone and completeness checks.
7. Emit rebuttal traceability map linking comment -> action -> manuscript change -> evidence.

## Output structure
- reviewer-by-reviewer response document
- comment-action-trace matrix
- unresolved issue register with rationale
- final professionalism/completeness checklist
- rebuttal traceability rows in shared format (`shared/traceability-template.md`)
- updated risk entries for unresolved high-severity concerns

## Quality checks
- every comment receives a direct response
- each “addressed” claim is traceable to manuscript evidence
- tone remains professional and non-defensive
- disagreements are reasoned and evidence-based
- every response links to `issue_id` and `verification_note`

## Common failure modes
- vague responses without concrete changes
- omitted low-visibility reviewer comments
- rhetorical disagreement without technical justification
- response references revisions that are not present in action records

## Integration notes
- consumes issue structure and evidence boundaries from `qai-research-core`
- applies domain-specific rebuttal expectations from `qai-research-domains`
- should run after `revision-mapper` and section-level revisions
- outputs should be consumable by revision-mode `submission-checker` without manual remapping

## Example invocation patterns
- “Draft full journal rebuttal with comment-level traceability and unresolved-item register.”
- “Prepare concise conference rebuttal under strict character budget with direct evidence references.”

