# Worked Mini-Case: Journal Submission Trace Flow

## Case context

A lab studies whether a structured manuscript workflow reduces revision defects across three research teams.

## Input artifact summary

- Protocol record: intervention rollout, cohort definitions, audit metric definitions.
- Analysis outputs: defect-rate change by cohort, CI estimates, stratified robustness check.
- Figures/Tables: Figure 2 (trend), Table 2 (primary endpoint), Table 4 (stratified robustness).
- Venue constraints: structured abstract required; 300-word abstract; max 6 figures/tables combined.

## Module sequence and handoff logic

1. **`methods-writer`**
   - emits procedural claims (`C-METHOD-01..04`) linked to protocol evidence (`E-PROT-*`).
   - flags one unresolved ambiguity on baseline cohort exclusion criterion.
2. **`results-writer`**
   - emits result claims (`C-RESULT-01..05`) linked to `E-RESULT-*`.
   - maps `C-RESULT-01` to Table 2 and Figure 2.
3. **`discussion-writer`**
   - emits interpretation claims (`C-INTERP-01..03`) referencing `C-RESULT-*` + related-work citations.
   - bounds transferability to comparable lab maturity settings.
4. **`abstract-writer`**
   - reuses `C-RESULT-01` and `C-INTERP-02`; no new unsupported claims introduced.
   - structured abstract fit confirmed at 287 words.
5. **`figure-table-planner`**
   - confirms Table 2 and Figure 2 are primary evidence carriers.
   - marks Table 4 as robustness support rather than headline evidence.
6. **`submission-checker`**
   - audits claim/evidence continuity using traceability map.
   - runs venue readiness checks and risk gating.

## Final QA findings

### Blockers
- `SR-CLAIM-01` (high): Abstract conclusion sentence implied cross-institution generalization beyond `C-INTERP-02` boundary.

### Warnings
- `SR-LIMIT-02` (medium): Limitation on maturity confounding not visible in abstract.
- `SR-VENUE-03` (medium): Figure caption used stronger causal verb than results section.

### Disposition
- Status: **not ready** until `SR-CLAIM-01` is resolved.
- Required remediation: revise abstract conclusion language and align caption verb strength.

