# Worked Mini-Case: Revision and Rebuttal Trace Flow

## Case context

A manuscript receives major revision with three critical reviewer concerns:

1. Baseline comparators may be mismatched by team maturity.
2. Results text overstates confidence relative to robustness analysis.
3. Limitations section is too generic.

## Reviewer comments -> revision actions

| Reviewer comment | Issue ID | Revision action | Target location |
|---|---|---|---|
| “Comparator mismatch threatens validity.” | `R1-C3` | Add stratified robustness analysis and update claims. | Results 3.2, Table 4, Discussion para 3 |
| “Confidence language is too strong.” | `R2-C1` | Replace causal phrasing with bounded interpretation terms. | Results + Discussion + Abstract conclusion |
| “Limitations are perfunctory.” | `R2-C4` | Add claim-linked limitations with transferability bounds. | Limitations section paras 1-3 |

## Module sequence and handoff logic

1. **`revision-mapper`**
   - normalizes reviewer items into action records (`R1-C3`, `R2-C1`, `R2-C4`).
   - assigns verification notes and severity labels.
2. **Manuscript revisions**
   - methods/results/discussion/limitations sections updated with stable claim IDs.
3. **`rebuttal-writer`**
   - produces comment-action-change trace table.
   - each response references action ID and exact manuscript location.
4. **`submission-checker` (revision mode)**
   - verifies comment -> action -> manuscript change -> rebuttal continuity.
   - checks unresolved high-severity submission risks.

## Rebuttal traceability outcome

- `R1-C3`: **resolved**; new Table 4 and updated Discussion boundaries referenced.
- `R2-C1`: **resolved**; bounded language now consistent across Results/Discussion/Abstract.
- `R2-C4`: **mitigating**; expanded limitations added, but one downstream implication sentence still overstates external validity.

## Final readiness and risk summary

### Open risk
- `SR-INTERP-04` (high): one implication sentence exceeds revised limitation boundary.

### Decision
- Status: **not ready for resubmission**.
- Required fix: align implication sentence with limitation claim block and re-run submission checker.

