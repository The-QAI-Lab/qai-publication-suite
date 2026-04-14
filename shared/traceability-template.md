# Traceability Map Template

Use this table to preserve claim continuity across manuscript, rebuttal, and submission QA.

Schema reference: `shared/publication-contracts.schema.json#/$defs/TraceabilityRow`

| Artifact claim (`claim_id`) | Upstream source | Supporting evidence (`evidence_id`) | Downstream artifact reuse | Unresolved gap |
|---|---|---|---|---|
|  |  |  |  |  |

## Usage notes

1. Use one row per publication-relevant claim.
2. Keep IDs stable across module outputs to avoid remapping overhead.
3. Mark unresolved gaps explicitly; do not silently carry weak claims forward.
4. Reuse this map in `abstract-writer`, `rebuttal-writer`, and `submission-checker` outputs.
