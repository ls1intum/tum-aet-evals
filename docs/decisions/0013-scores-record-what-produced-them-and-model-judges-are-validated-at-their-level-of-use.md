# ADR 0013: Scores record what produced them and what was seen, and a model used as a judge is validated against a separate human-reviewed set at its level of use

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0002](0002-evaluation-records-live-with-their-application.md), [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md), [ADR 0011](0011-every-record-has-an-integrity-digest-and-cases-and-definitions-an-identity-digest.md), [ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md)

## Context

Studies get scores from deterministic checks, from models used as judges and from people. [ADR 0001](0001-a-study-organizes-the-inquiry.md) defines the validation record. [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md) asks annotations to state who judged, whether they were independent and what they could see. Two worked studies show where this falls short. One is a running application that improves through release comparisons and production feedback. The other is an expert-rating study of generated material, with a benchmark.

**Ranked tiers mislead.** A design that ranks evaluators as tiers, with people on top as "ground truth", invites two errors. A gap between a judge and an expert reads as judge error, even when experts legitimately disagree. An automated tier reads as interchangeable with people once it passes an agreement threshold.

**References have a history.** A reference answer can be written by a person, drafted by a model, or drafted by the configuration under evaluation. Scoring a configuration against its own drafts rewards it for agreeing with itself. No record says which happened.

**What a judge receives changes what it measures.** A grounding judge that receives the reference answer, and not the retrieved text, measures agreement with the reference. The criterion keeps its name.

**Validation can flatter a judge.** A rating made after the rater saw the judge's output is not independent of it. A consensus label is less noisy than a single rater, so a judge's agreement with it cannot be compared with the agreement between two raters. A judge tuned on the items it is validated on looks better than it is. Agreement on single items also does not show that a judge ranks systems well.

**One grade hides what moved.** In the running application, one composite score mixed retrieval, citation and correctness. A correct but unhelpful answer could still score well.

**Annotation records are too narrow.** Real studies have partial submissions, backups who stand in for a planned rater, tie-breakers assigned because two judgments disagreed, and deliberately blank answers. The wording shown to raters can change while the version label stays the same.

## Decision drivers

- Every score says what produced it and what its evaluator or annotator received.
- Disagreement among qualified people is kept and reported, never averaged away by default.
- A judge's results outside the use it was validated for are labelled unvalidated.
- Distinct qualities stay distinct, so a reader can see which one moved.
- A study's own design, such as its tiers, stages and scales, stays its own choice.

## Considered options

1. **Record evaluator kind, inputs, visibility and reference provenance, and validate judges against a separate human-reviewed set at a named level of use.** It fits programs, judges and people alike. It adds fields to annotations, references and validation records, and the validation set costs human review time.
2. **A fixed tier ladder: deterministic checks, then model judges, then people.** It is easy to teach. It ranks evaluators by authority and ignores whether each one fits its use. It also flattens designs that differ legitimately.
3. **Validate a judge on the items used to develop and calibrate it.** It needs no extra human review. Tuning inflates the agreement, and the result says little about new items.
4. **Leave judgment design to each study.** It gives the most freedom. Judges are reused beyond their validation, and readers cannot tell which judgments were independent.

## Decision

Option 1. A study may group its evaluators into tiers or stages, and that is its own design. The framework records kind and fitness, and no rank.

### Kind and combination

- Every evaluator or annotation source records its **kind**: deterministic check, model or person.
- **Deterministic checks are used where references are reliable,** such as a structured fact, a required link or an exact value. A judge is used where no reliable deterministic check exists.
- Scores from different kinds are never combined silently. An analysis may combine them only through a declared method, such as prediction-powered inference, where a random subset labelled by people corrects a judge's scores. The report also shows each kind's scores on their own.
- Before the analysis runs, its plan names the assessment or annotation set that each primary measure uses.
- Reports name annotations by who made them, such as expert annotations, and show their agreement. They never call them "ground truth".

### Distinct criteria

- **Retrieval, citation support and grounding, factual correctness, and usefulness are distinct criteria.** Each has its own evaluator or rubric and its own result. A study may add others, such as abstention or language.
- **No composite grade** is reported unless the team declares it as a decision rule under [ADR 0001](0001-a-study-organizes-the-inquiry.md), with its parts and how they combine. The parts are reported next to it.

### References

- A reference records how it was **drafted**: by a person, by a model, by the configuration under evaluation, or unknown.
- It also records how it was **verified**: by which role, against which source and on which date, or that it is unverified.
- A warning fires when a configuration is scored against references it drafted itself.

### What the judge received

- A judge validation names what the judge receives: the reference, the retrieved text, the conversation history, or none of them. The same inputs are part of the evaluator's identity, so a change is a method change.
- An annotation records the material it was shown, by content digest, including any automated output shown before or during judging.
- A warning fires when an annotation made after seeing an evaluator's output is used to validate that evaluator.
- The identity of a rubric or evaluator covers every text shown to raters or judges: instructions, examples, response options and the presentation of the material. A change to any of them is a method change under ADR 0001, even when the version label and the answer schema are unchanged. [ADR 0011](0011-every-record-has-an-integrity-digest-and-cases-and-definitions-an-identity-digest.md) computes that identity.

### Blinded comparisons

- When people or judges compare two outputs, they are **blinded** to which configuration produced each one.
- The order of the two outputs is **randomized** per item and recorded. A pairwise judge also scores both orders, as ADR 0007 asks by default. A verdict that changes with the order is recorded with the status **order-dependent**. Reports show how many verdicts had that status. An order-dependent verdict is never silently counted as a win for either side.
- A comparison that could not be blinded says so, and the report shows it.

### Validating a model judge

- **A separate validation set.** A judge is validated on a human-reviewed validation set held apart from the items used to develop and calibrate it. Items that shaped the judge's prompt, examples or thresholds never count as validation.
- **Independent human review.** Reviewers judge before they see judge scores or user feedback on the same items, and without seeing each other's ratings. At least two reviewers cover an overlapping part independently. Until a second independent reviewer exists, a validation claims only agreement with the named reviewer.
- **The human baseline** is the agreement between independent reviewers. Agreement with a consensus or adjudicated label is reported separately. Agreement is reported with counts and per category.
- **Random draws.** Validation items are drawn at random from where the judge will be used, with the probabilities recorded. A purposive set states why it was chosen.
- **Level of use.** The validation names its level of use: single items, an aggregate or a ranking of systems. Each level is checked on its own. Results outside that level, scope or expiry are labelled unvalidated.
- **Lifecycle.** The protocol records the judge model's lifecycle class as the provider states it, such as preview or generally available, and any announced retirement date. A warning fires when a preview model carries a confirmatory analysis.
- **Bridging.** A bridge to a new judge, run on saved outputs, reports item agreement and the shift of each aggregate. A sealed, human-reviewed anchor set lets a new judge be bridged without new reviews, for outputs like those in the set and until the set's review date.

### Disagreement, uncertainty and adjudication

- **Disagreement and uncertainty are kept and reported.** A criterion states whether disagreement among qualified raters is part of the concept or error. When it is part of the concept, the judge is compared with the spread of ratings among people.
- Each analysis declares how it combines several annotations of one target: no combination with the spread reported, majority, mean, or adjudication.
- **Adjudication is kept apart from disagreement.** An adjudicated label is a new annotation that cites the annotations it resolves. Those stay unchanged, and agreement is computed from them.
- Evaluator failures and abstentions keep their status and are counted in the report.
- A conclusion may cite a recorded dissent ([ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md)).

### Assignment and status

- An annotation's status is submitted, partial with the parts submitted, declined, or not reached. Withdrawal of consent follows ADR 0002's availability states.
- A deliberately blank answer is recorded as a value with that meaning. It is never unknown.
- An assignment made after earlier annotations of the same target records its rule, its trigger and whether the rule was declared in advance. Tie-breakers and backups are examples. Triggered annotations are left out of agreement statistics unless an analysis says otherwise.

### Provisional mechanics

Field names, status vocabularies, warning texts and how validation sets are stored stay **provisional** until the first two worked studies have used them. The rules above are the decision.

### Accepted rules this ADR refines

The accepted ADRs keep their status. This ADR refines these rules:
- ADR 0001, method change: a comparison is a change of method when the two sides differ in "the evaluator, rubric or criterion version". The inputs a judge receives and every text shown to raters or judges now count as part of that version.
- ADR 0001, evaluator version: "everything that can change a score, including code, rubric, judge prompt, requested judge identity and the runtime of evaluators that execute code". It now also includes what the judge receives.
- ADR 0001, validation record: "a dated record that checks a model judge or a user simulator against people for one criterion", naming "the validation set and how it was selected". The set is now held apart from development and calibration items and reviewed independently.
- ADR 0007, annotations: "a status such as submitted, declined or not reached". Partial is added, and a deliberately blank answer is a value.
- ADR 0007, annotations: "Adjudication is a separate record that cites the originals, and agreement is computed only from independent annotations." Disagreement and uncertainty are now also reported.
- ADR 0007, design defaults: "A pairwise model judge scores both presentation orders" and "Annotators are blind to which configuration produced an output." Blinding now covers judges, the order is randomized, and order-dependent verdicts are reported.

## Consequences

- Good: an expert study keeps its stages and scales, and its records read the same way as everyone else's.
- Good: a judge validated on single items is not silently used to rank systems.
- Good: references drafted by the system under test cannot quietly flatter it.
- Good: a reader sees whether retrieval, grounding, correctness or usefulness moved.
- Bad: a separate validation set and a second independent reviewer cost human time up front. A study with one reviewer can claim only agreement with that reviewer.
- Bad: annotation, reference and validation records carry more fields, and importers must fill them. Unknown is valid, and it weakens what reports can say.
- Bad: many existing judge validations used consensus labels or tuning items, and they will read as weaker.
- Bad: without a composite grade, a reader weighs several results.

## Confirmation

Not enforced. Planned checks:
- A fixture validation whose items overlap the judge's calibration items produces a warning.
- A fixture validation that uses consensus labels as its human baseline produces a warning.
- A fixture comparison that scores a configuration against references it drafted produces a warning.
- A fixture annotation that saw an evaluator's output, then cited in that evaluator's validation, produces a warning.
- A fixture rubric whose wording changed under an unchanged version is labelled a method change.
- A fixture report that merges several criteria into one grade without a declared decision rule produces a warning.

Until then, review checks validation records, references and pairwise comparisons against these rules.

## Revisit trigger

- Peer-reviewed guidance establishes how fast a hosted judge's validity decays, which would set how often anchor sets are refreshed.
- Recording inputs, visibility and reference provenance proves too costly in the worked studies.
- Teams declare composite grades as decision rules so often that a shared definition is needed.

## Sources

- [Bavaresco et al., LLMs instead of human judges? A large scale empirical study across 20 NLP evaluation tasks](https://doi.org/10.18653/v1/2025.acl-short.20) (ACL, 2025): agreement between model judges and people varies across models, datasets and properties, and model judges "should be carefully validated against human judgments before being used as evaluators". This is why every judge is validated against people on a set of its own, with a stated scope.
- [Gera et al., JuStRank: benchmarking LLM judges for system ranking](https://doi.org/10.18653/v1/2025.acl-long.34) (ACL, 2025): across 48 judge realizations, better instance-level judges were not always better system rankers. This is why a validation names its level of use and ranking is checked on its own.
- [OpenAI, deprecations](https://developers.openai.com/api/docs/deprecations) (official documentation): generally available models are retired with at least six months' notice, and preview models can be retired with much shorter notice, such as two weeks. This is why a judge's lifecycle class and announced retirement are recorded.
