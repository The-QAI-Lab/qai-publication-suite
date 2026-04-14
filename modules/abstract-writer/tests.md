# Behavioral Tests: abstract-writer

1. **Structure test:** required abstract blocks are present and correctly ordered for venue format.
2. **Evidence-trace test:** each abstract claim maps to a methods/result/discussion evidence source.
3. **Calibration test:** conclusion language reflects study design strength and stated limitations.
4. **Overclaim test:** broad causal/generalization wording is flagged when unsupported.
5. **Specificity test:** primary finding includes quantitative anchor and uncertainty context.
6. **Ambiguity test:** if key inputs are missing, output surfaces explicit gaps rather than fabricating detail.
7. **Downstream utility test:** output can be consumed by `journal-adapter`, `poster-builder`, and `submission-checker` without re-parsing core logic.
8. **Publication fit test:** final abstract satisfies word/heading constraints without dropping critical evidence.

