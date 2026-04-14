# Submission Risk Template

Use this object in pre-submission and resubmission QA passes.

Schema reference: `shared/publication-contracts.schema.json#/$defs/SubmissionRisk`

| Field | Description |
|---|---|
| `risk_id` | Unique risk identifier (e.g., `SR-CLAIM-01`). |
| `category` | `claim_support`, `artifact_alignment`, `venue_fit`, `compliance`, `rebuttal_trace`, `limitation_visibility`, `supplement_dependence`. |
| `severity` | `high`, `medium`, or `low`. |
| `artifact_affected` | Section/artifact impacted (abstract, results, figure, rebuttal, declarations). |
| `reason` | Why this is a risk for submission quality/reviewer resilience. |
| `mitigation` | Required corrective action before readiness confirmation. |
| `status` | `open`, `mitigating`, `resolved`, `accepted_with_rationale`. |

## Example

| Field | Value |
|---|---|
| `risk_id` | `SR-CLAIM-02` |
| `category` | `claim_support` |
| `severity` | `high` |
| `artifact_affected` | Abstract conclusion sentence 2 |
| `reason` | Generalization to multi-institution setting not supported by current sample. |
| `mitigation` | Rewrite conclusion with explicit boundary note and mirror limitation section. |
| `status` | `open` |
