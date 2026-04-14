# Module Specification: discussion-writer

## Purpose
Produce a discussion section that interprets findings with calibrated certainty, literature grounding, explicit scope limits, and trace continuity to results evidence.

## Scope
- In scope: interpretation, comparison to prior work, significance framing, future implications grounded in limits.
- Out of scope: new results reporting and speculative claims without evidence support.

## Required inputs
- ranked findings from results output
- prior-work comparison structure
- limitations and uncertainty notes
- target audience/venue context
- result claim blocks and evidence blocks from upstream modules
- traceability rows from results and related-work outputs

## Optional inputs
- translational or policy relevance constraints
- reviewer sensitivity areas from prior rounds
- venue-specific framing risk notes (`shared/submission-risk-template.md`)

## Workflow steps
1. Re-state core findings at interpretation-ready granularity.
2. Link each interpretation claim to supporting evidence.
3. Compare with prior work using explicit agreement/divergence logic.
4. Calibrate significance statements to design strength and limitations.
5. Propose future directions only where linked to observed limitations.
6. Run overreach and ambiguity checks.
7. Emit interpretation/implication claim blocks with evidence and boundary notes.

## Output structure
- interpretation opening (core findings and meaning)
- prior-work comparison block
- significance/implication block with boundary qualifiers
- limitations-linked future direction block
- claim-evidence-literature trace table
- discussion claim blocks (`claim_type = interpretation/implication/limitation`)
- traceability rows linking discussion claims to result evidence and citations

## Quality checks
- interpretation claims are evidence-backed and bounded
- causal language matches study design strength
- implications are specific and audience-appropriate
- no repetition of raw results beyond necessary reminders
- interpretation claims include allowed strength language and explicit boundary notes

## Common failure modes
- broad significance claims unsupported by design
- selective comparison to favorable prior work
- future work section detached from actual limitations
- interpretation claims cannot be mapped to upstream result evidence IDs

## Integration notes
- consumes inference bounds from `qai-research-core`
- consumes domain translational constraints from `qai-research-domains`
- feeds calibrated conclusion language into `abstract-writer`
- should preserve claim IDs for abstract synthesis and submission QA continuity

## Example invocation patterns
- “Draft discussion for observational study with mixed robustness evidence and cautious policy implications.”
- “Prepare conference discussion focused on significance and boundaries in under 400 words.”

