# Conference Paper Workflow (End-to-End)

## Objective
Produce a concise, high-signal conference submission without sacrificing evidence discipline.

## How this differs from journal workflow

- more aggressive compression,
- tighter figure/space constraints,
- stronger prioritization of one primary contribution thread.

## Upstream integration

1. `qai-research-core` outputs set claim hierarchy and bounded conclusions.
2. `qai-research-domains` outputs define conference norms and policy constraints.

## Recommended sequence

1. `journal-adapter` (conference-mode constraints first)
2. `title-and-keywords`
3. `figure-table-planner` (high-priority artifacts only)
4. `methods-writer` (compressed reproducibility)
5. `results-writer` (primary findings first)
6. `discussion-writer` + `limitations-writer` (bounded significance)
7. `abstract-writer`
8. `submission-checker`

## Expected package outputs

- conference-format manuscript with clear primary contribution,
- minimal but sufficient methods/results detail,
- calibrated conclusion and explicit limitations.

## Typical failure points to monitor

- over-compression of methods context,
- omission of uncertainty details,
- abstract overstating conference-scale evidence.

