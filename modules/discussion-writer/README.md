# discussion-writer

Builds interpretation sections that connect findings, prior work, and implications while preserving evidential boundaries.

## Use when

- results are finalized and traceable,
- related-work positioning is available,
- limitations are identified.

## Do not use when

- results are still unstable,
- interpretation is being used to compensate for missing evidence,
- conclusions require unsupported causal language.

## Helps most

Researchers preparing defensible interpretation narratives for peer review.

## Typical upstream inputs

- `results-writer` output,
- `related-work-writer` comparisons,
- `limitations-writer` constraints map.

## Typical downstream consumers

- `abstract-writer`,
- `journal-adapter`,
- `submission-checker`.

