# Revision Action Template

Use this object for revision planning and rebuttal traceability.

Schema reference: `shared/publication-contracts.schema.json#/$defs/RevisionAction`

| Field | Description |
|---|---|
| `issue_id` | Unique issue identifier (e.g., `R2-COMMENT-05`). |
| `source` | Reviewer ID/comment ID or internal audit source. |
| `severity` | `high`, `medium`, or `low`. |
| `required_action` | Concrete revision step to resolve the issue. |
| `manuscript_location` | Target section/page/line or artifact location to update. |
| `owner_status` | Owner role and status (`pending`, `in_progress`, `done`, `blocked`). |
| `verification_note` | How closure will be verified (text diff, table update, rerun output). |

## Example

| Field | Value |
|---|---|
| `issue_id` | `R1-C3` |
| `source` | Reviewer 1, Comment 3 |
| `severity` | `high` |
| `required_action` | Add robustness analysis stratified by team maturity tier. |
| `manuscript_location` | Results Section 3.2; Table 4; Limitations paragraph 2 |
| `owner_status` | Quant lead / `in_progress` |
| `verification_note` | New Table 4 values and updated limitations text referenced in rebuttal. |
