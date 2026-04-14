# Evidence Block Template

Use this object to normalize evidence references before claim writing.

Schema reference: `shared/publication-contracts.schema.json#/$defs/EvidenceBlock`

| Field | Description |
|---|---|
| `evidence_id` | Unique evidence identifier (e.g., `E-RESULT-02`). |
| `source_type` | One of: `result`, `table`, `figure`, `citation`, `reviewer_comment`. |
| `source_location` | Precise location (file/section/page-line/table/figure/comment ID). |
| `evidence_summary` | Concise factual summary of what the source supports. |
| `confidence_uncertainty_note` | Effect size, uncertainty bounds, or confidence qualifier. |
| `limitations_note` | Relevant weaknesses affecting how strongly this evidence can be used. |

## Example

| Field | Value |
|---|---|
| `evidence_id` | `E-RESULT-02` |
| `source_type` | `table` |
| `source_location` | `Table 2, primary endpoint row` |
| `evidence_summary` | Defect rate decreased from 0.31 to 0.19 in intervention group. |
| `confidence_uncertainty_note` | Absolute reduction 0.12; 95% CI [0.07, 0.17]. |
| `limitations_note` | Baseline cohorts differ in prior workflow maturity. |
