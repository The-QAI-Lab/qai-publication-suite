# Module Specification: talk-outline-builder

## Purpose
Generate slide-intent and timing plans that maintain evidence-first storytelling.

## Scope
- In scope: narrative sequencing, timing allocation, transition planning.
- Out of scope: slide graphic design implementation.

## Required inputs
- core argument and evidence stack
- time budget
- audience knowledge profile

## Optional inputs
- Q&A priorities
- contingency cut preferences

## Workflow steps
1. define opening problem and decision goal.
2. map evidence sequence to narrative arc.
3. allocate realistic timing by segment.
4. assign slide-level intent and transitions.
5. include contingency cuts for overrun control.

## Output structure
- timed segment outline
- slide intent map
- contingency cut list
- delivery risk notes

## Quality checks
- timing sums to target duration
- evidence precedes broad interpretation
- audience fit is explicit

## Common failure modes
- overloaded middle section
- weak transition logic
- no overrun management

## Integration notes
- uses argument structure from `qai-research-core`
- uses domain presentation norms from `qai-research-domains`

## Example invocation patterns
- “Create 12-minute conference talk outline from abstract and top 3 figures.”
- “Build 30-minute lab seminar outline with expanded methods segment.”

