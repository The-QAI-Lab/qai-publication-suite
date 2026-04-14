# Claim Block Template

Use this object for claims that must be carried across modules.

Schema reference: `shared/publication-contracts.schema.json#/$defs/ClaimBlock`

| Field | Description |
|---|---|
| `claim_id` | Unique claim identifier (e.g., `C-RESULT-01`). |
| `claim_statement` | Exact claim text intended for publication artifact use. |
| `claim_type` | One of: `result`, `interpretation`, `implication`, `limitation`. |
| `evidence_source` | Linked evidence IDs (`E-*`) and source artifact names. |
| `allowed_strength_language` | Permitted confidence language (e.g., “associated with”, “supports”, “suggests”). |
| `boundary_note` | Scope limit, uncertainty caveat, and non-claims. |
| `downstream_consumers` | Modules/artifacts expected to reuse this claim. |

## Example

| Field | Value |
|---|---|
| `claim_id` | `C-RESULT-01` |
| `claim_statement` | Intervention cohort showed lower revision defect rate than baseline cohort. |
| `claim_type` | `result` |
| `evidence_source` | `E-RESULT-03` (Table 2), `E-RESULT-04` (Figure 3) |
| `allowed_strength_language` | “lower”, “associated with reduction”; not “caused” |
| `boundary_note` | Three-lab sample; effect may vary by team maturity level. |
| `downstream_consumers` | `discussion-writer`, `abstract-writer`, `submission-checker` |
