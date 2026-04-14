# Module Specification: abstract-writer

## Purpose
Synthesize a full study into a concise abstract that is evidence-linked, venue-compliant, robust to reviewer scrutiny, and traceable to upstream claim objects.

## Scope
- In scope: abstract structure, quantitative anchoring, claim-calibrated conclusion.
- Out of scope: new inference generation (`qai-research-core`) and domain-method validation (`qai-research-domains`).

## Required inputs
- study objective and contribution statement
- design/method summary
- primary and secondary findings with uncertainty indicators
- explicit interpretation bounds and key limitations
- venue format constraints (structured headings, word limit)
- upstream claim blocks and evidence blocks from methods/results/discussion
- traceability rows from section modules (`shared/traceability-template.md`)

## Optional inputs
- title/keyword candidates
- high-risk reviewer vulnerability notes
- previous abstract versions for delta control
- venue risk records from adaptation/QA (`shared/submission-risk-template.md`)

## Workflow steps
1. Extract required components from methods/results/discussion outputs.
2. Build claim-evidence map for every abstract-level assertion.
3. Draft component blocks (background, objective, methods, results, conclusion).
4. Enforce quantitative anchoring for primary finding.
5. Calibrate conclusion language to study strength and limits.
6. Compress to venue limits while preserving evidential integrity.
7. Validate abstract claims against upstream claim/evidence IDs before release.

## Output structure
- abstract draft (structured or unstructured)
- claim-evidence trace table
- flagged risk notes (overclaim, missing anchor, methods ambiguity)
- compliance summary (word count and heading fit)
- abstract claim blocks mapped to upstream claim IDs
- traceability rows showing abstract-to-manuscript claim reuse

## Quality checks
- primary outcome is numerically anchored
- methods statement enables interpretation context
- conclusion is bounded by evidence and limitations
- no new claim appears without direct support
- every abstract claim has `claim_id`, evidence linkage, and boundary note

## Common failure modes
- introducing interpretation not present in discussion evidence
- vague methods statements that weaken credibility
- generic impact statements detached from findings
- abstract introduces claims that cannot be found in upstream traceability map

## Integration notes
- consumes evidence and claim boundaries from `qai-research-core`
- applies domain-specific abstract conventions from `qai-research-domains`
- should be finalized after methods/results/discussion are stable
- should never mint unsupported claim IDs; reuse upstream IDs or explicitly mark derived claims

## Example invocation patterns
- “Generate a 250-word structured abstract with explicit confidence/boundary language.”
- “Generate a conference abstract with one-sentence methods compression and quantitative primary finding anchor.”

