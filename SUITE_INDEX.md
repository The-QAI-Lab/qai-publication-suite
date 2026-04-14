# Suite Index (Operational)

This index maps modules to publication workflow stages, dependencies, and failure risks.

| Module | Primary purpose | Expects as input | Produces as output | Typical workflow position | Common upstream dependencies | Common downstream consumers | Failure risks if misused |
|---|---|---|---|---|---|---|---|
| `title-and-keywords` | Define precise manuscript identity and discoverability metadata. | Contribution statement, population/system scope, method class, venue style constraints. | Ranked title variants, optional subtitle, prioritized keyword set with rationale. | Early framing and pre-submission metadata alignment. | Core claim hierarchy; domain terminology standards. | `abstract-writer`, `journal-adapter`, `cover-letter-writer`, `submission-checker`. | Inflated novelty, vague titles, poor indexing discoverability. |
| `figure-table-planner` | Build evidence-display plan aligned to claim hierarchy. | Claim map, analysis outputs, venue figure/table limits. | Figure/table registry, message intent per artifact, caption skeletons, dependency flags. | Before final results/discussion drafting; adaptation stage. | Core evidence map; domain visualization conventions. | `results-writer`, `discussion-writer`, `poster-builder`, `submission-checker`. | Decorative visuals, missing support for primary claims, artifact overload. |
| `related-work-writer` | Produce comparative related-work section without strawman framing. | Literature synthesis, novelty boundaries, comparator set, citation constraints. | Related-work draft with comparison axes and contribution placement. | Manuscript body drafting (early-mid). | Core novelty boundary logic; domain canon references. | `discussion-writer`, `abstract-writer`, `journal-adapter`. | Missing closest baselines, rhetorical contrast, unsupported novelty framing. |
| `methods-writer` | Convert protocol/design outputs into reproducible methods text. | Study design, sampling/procedures, instruments/materials, analysis plan, ethics details. | Methods section with replication-relevant detail and planned vs exploratory distinctions. | Manuscript body drafting (early-mid). | Core protocol reasoning artifacts; domain reporting standards. | `results-writer`, `abstract-writer`, `submission-checker`, `rebuttal-writer`. | Vague procedure, omitted assumptions, hidden flexibility. |
| `results-writer` | Report findings clearly without interpretation drift. | Statistical/model outputs, uncertainty metrics, artifact registry, outcome hierarchy. | Evidence-first results narrative with artifact references and robustness blocks. | Manuscript body drafting (mid). | Core evidence structures; domain reporting conventions. | `discussion-writer`, `abstract-writer`, `submission-checker`, `poster-builder`. | Interpretation in results, selective emphasis, text-artifact mismatch. |
| `discussion-writer` | Interpret findings with calibrated significance and bounds. | Results outputs, related-work comparisons, limitations map, audience/venue context. | Discussion section with implication tiers, claim boundaries, future work grounded in limits. | Manuscript synthesis (late). | Core inference bounds; domain translational expectations. | `abstract-writer`, `journal-adapter`, `submission-checker`. | Causal overreach, broad generalization, weak link to evidence/prior work. |
| `limitations-writer` | Build specific, non-boilerplate limitations section tied to claims. | Design constraints, data/measurement issues, analytic assumptions, robustness limits. | Limitations section with claim-impact mapping and mitigation notes. | Manuscript synthesis (late). | Core uncertainty maps; domain known-threat patterns. | `discussion-writer`, `abstract-writer`, `submission-checker`, `rebuttal-writer`. | Perfunctory limitation language, major threats omitted, no claim linkage. |
| `abstract-writer` | Synthesize full manuscript evidence into defensible abstract. | Final methods/results/discussion outputs, title/keyword candidates, venue format limits. | Structured or unstructured abstract with calibrated conclusions and evidence trace notes. | Final manuscript synthesis before adaptation/submission. | `methods-writer`, `results-writer`, `discussion-writer`, domain abstract norms. | `journal-adapter`, `submission-checker`, `poster-builder`, `talk-outline-builder`. | Overclaiming, generic summary prose, missing quantitative anchors. |
| `journal-adapter` | Adapt package for target journal/conference constraints. | Manuscript package, target venue rules, artifact limits, fit rationale. | Adaptation matrix, section-level revision queue, compliance risk register. | Pre-submission retargeting and final alignment. | Domain venue constraints; core claim hierarchy. | `cover-letter-writer`, `submission-checker`, `rebuttal-writer` (resubmission cycles). | Scope mismatch, non-compliance, over-compression of critical evidence. |
| `cover-letter-writer` | Produce submission letter aligned to venue fit and manuscript contribution. | Manuscript identity, venue scope, contribution framing, required declarations. | Publication-ready cover letter with fit rationale and compliance statements. | Final submission package assembly. | `journal-adapter`, domain policy constraints, core contribution summary. | `submission-checker`. | Generic fit language, unsupported impact claims, missing declarations. |
| `submission-checker` | Run final publication QA over full package. | Manuscript, figures/tables, references, venue checklist, optional prior reviewer history. | Blocker/warning report, claim-support audit, section alignment findings, readiness status. | Final gate before submission or resubmission. | All manuscript-building modules; domain compliance constraints. | `revision-mapper`, `rebuttal-writer`, revision cycles. | Unsupported claims missed, weak section coherence, latent policy/format issues. |
| `revision-mapper` | Convert critique into executable revision matrix. | Reviewer/internal comments, manuscript map, known analysis dependencies. | Prioritized revision plan with dependencies and ownership-ready action items. | First step in post-review cycle. | `submission-checker` findings; reviewer feedback artifacts; core issue taxonomy. | `rebuttal-writer`, section modules for targeted rewrites. | Unmapped reviewer items, poor prioritization, blocked revisions unnoticed. |
| `rebuttal-writer` | Draft traceable, professional point-by-point reviewer responses. | Reviewer comments, revision matrix, manuscript change log, unresolved-item rationale. | Response letter with comment-level traceability to revisions. | After revision implementation, before resubmission. | `revision-mapper`, updated manuscript sections, domain response norms. | `submission-checker` (final pass), resubmission package. | Defensive tone, untraceable responses, unresolved critiques hidden. |
| `poster-builder` | Convert manuscript outputs into poster communication architecture. | Abstract/results core, top visuals, audience profile, format constraints. | Poster panel plan, compressed text blocks, visual priority map, take-home message. | Dissemination branch (post-acceptance or internal presentation). | `abstract-writer`, `results-writer`, `figure-table-planner`, domain conference norms. | `talk-outline-builder`. | Text-heavy layouts, weak narrative flow, evidence-loss in compression. |
| `talk-outline-builder` | Build timed oral narrative from manuscript evidence. | Abstract, results highlights, figure priorities, audience/time constraints. | Segment+slide intent outline with pacing and contingency cuts. | Dissemination branch (talks/seminars/defenses). | `abstract-writer`, `results-writer`, `figure-table-planner`, domain speaking norms. | Standalone presentation development. | Overpacked content, weak transitions, evidence buried behind claims. |

## Recommended pipeline patterns

### Manuscript submission

1. `title-and-keywords` → `figure-table-planner`
2. `related-work-writer` → `methods-writer` → `results-writer`
3. `discussion-writer` → `limitations-writer` → `abstract-writer`
4. `journal-adapter` → `cover-letter-writer` → `submission-checker`

### Peer-review revision

1. `revision-mapper`
2. targeted section rewrites (`methods/results/discussion/limitations`)
3. `rebuttal-writer`
4. `submission-checker` (re-run)

### Poster/talk dissemination

1. `figure-table-planner` (re-prioritize visuals)
2. `poster-builder` and/or `talk-outline-builder`
3. `submission-checker` (artifact-specific QA mode)
