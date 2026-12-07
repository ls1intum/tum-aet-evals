# ADR 0007: Reports lead with findings that cite their results, and keep results, findings, conclusions and decisions apart

**Status:** Accepted
**Date:** 2026-12-07
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0002](0002-evaluation-records-live-with-their-application.md), [ADR 0005](0005-definitions-and-records-are-schema-validated-files.md), [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md)

## Context

Evaluation results are easy to misread. Common ways are:
- a rate taken from cases picked on purpose, or from thumbs-down feedback, read as a rate for all traffic,
- repeated attempts on one case counted as independent evidence,
- "no significant difference" read as "no difference",
- a model judge checked on single items used to rank systems, or used on another language or criterion,
- a fallback model's answers credited to the requested one,
- an outage read as a quality drop,
- a failure counted as a low score,
- an output score read as a learning or user outcome,
- practice performance with a tutor available read as learning.

Good science also differs between studies. Paired designs do not fit observational data or studies that assign people. Scoring both orders applies only to pairwise judges. Several independent annotators are costly, and not every claim needs them.

What a check returned, what someone noticed in it, what a study concludes and what a team decides are different things. A gate result, a draft observation by a model, a researcher's conclusion and a release decision carry different authority, and readers misread evidence when the four are blurred. Researchers will not fill in a limitations form on every run, and many of the facts a reader needs are already known to the tooling.

## Decision drivers

- Facts the tooling knows are captured without asking, and facts it does not know are shown as unknown, not guessed.
- People are asked only for judgments that change a conclusion or a decision.
- A claim the evidence cannot support is visible, without blocking designs that legitimately differ.
- Annotations and outcomes keep their independence, disagreement and missing values.
- Statistical methods are chosen per study and grounded in worked examples, not fixed by the record format.
- A reader sees the key findings first and can drill down to the results, cases, outputs, annotations and runs behind them.
- Automation may draft, but automated output never counts as human endorsement or research sign-off.

## Considered options

1. **Universal gates.** Runs and comparisons refuse unless the design meets fixed rules. It protects strongly. It blocks legitimate designs and fixes unsettled methods into the record format.
2. **Guidance only, in the cookbook.** This is the lightest. Nothing is checked, and reports cannot tell supported claims from unsupported ones.
3. **Captured facts, a few record invariants, design defaults with a recorded reason for deviating, warnings that fire on recorded facts, and methods in the cookbook.** The tooling must compute the facts and the warnings.
4. **A single confidence grade per result.** It is easy to read. It hides which weakness applies, and different methods cannot share one scale.

## Decision

Option 3.

### Results, findings, conclusions and decisions

- **Result:** what a check or an analysis returned, quantitative or qualitative. An assessment's scores, an estimate with its uncertainty, a set of coded themes and a gate result are all results.
- **Finding:** a scoped observation or interpretation worth surfacing. It states its scope, cites the exact results and evidence that support it, and names its material limits. A finding is optional, and a report may have none.
- **Conclusion:** a person's answer to a study question, with the label from [ADR 0001](0001-a-study-organizes-the-inquiry.md). It cites the findings and evidence it rests on. Research sign-off approves conclusions for publication.
- **Decision:** an action, such as release or hold, recorded in a decision record by a role with the authority to take it. It cites the results, findings or conclusions it relied on.

**Provenance and status stay visible.**
- A finding can be drafted by a rule, a model or a person, and it records which.
- A finding drafted by automation stays a draft until a named person endorses or rejects it.
- Endorsing a finding is not research sign-off, and an automated draft never appears as endorsed.

**Gates.**
- A decision rule from [ADR 0001](0001-a-study-organizes-the-inquiry.md) can be marked as a gate.
- Its gate result is a result. The tooling records it with the rule and the rule's owner role.
- A gate result is never a conclusion. It is a decision only when the role with authority has adopted that rule as its decision for that scope, and the decision record says so.

**Examples.**
- **Speedup.** "The candidate is 30% faster overall" is a result. "The speedup is concentrated in short requests, on this dataset" is a finding, when per-length results support it, and it states that long requests were few.
- **Expert interviews.** The coded segments from twelve expert interviews are annotations, and the themes built from them are results. "Experts distrusted feedback on code style in most interviews" is a finding. It cites the coded segments, states its scope of twelve interviews chosen on purpose, and names a limit, such as a single coder without adjudication.
- **Release check.** "p95 latency within the declared margin on these 120 cases" is a gate result. The tooling may draft the finding "no latency regression detected on the fixed release dataset". Whether to release is a decision by the release owner.

### Captured automatically

Where the system has the facts, it records them without asking:
- coverage of cases and configurations,
- versions of everything cited,
- counts of failed, not-run and pending trials, of scores that are not applicable or not assessable, and of missing annotations and outcomes,
- end reasons of trials, environment and isolation,
- differences between requested and served model identity,
- how production cases were selected, as recorded by their source,
- the validation scope of each judge and simulator,
- method changes, the evidence cutoff and deviations from defaults.

There is no per-run limitations form. People are asked only for a reason for deviating from a default, the label of an analysis, endorsement of findings they surface, the claim of a conclusion, how a decision weighed its warnings, and sign-off.

### Record invariants

Validation fails without these. Each allows the value unknown where a source cannot say.

- **Dataset scope:** fixed (results hold for these cases only) or sampled (results generalize, with the frame and inclusion probabilities).
- **Dataset purpose:** for example change detection, development, validation, representative, regression or diagnostic.
- **Production selection:** a case taken from production records whether it was sampled with a known probability, chosen on purpose, or unknown.
- **Annotations:**
  - An annotation is one annotator's judgment, under a rubric, of one target or of a pair of targets for a preference. A target is exact content plus an optional selector, such as one turn or one claim.
  - It records the rubric version, what the annotator could see, the annotator's role and relation to the system, and a status such as submitted, declined or not reached.
  - These facts may be stated once for a whole collection and inherited.
  - Assignment to annotators is recorded as a plan made in advance, as a queue policy, or as unknown.
  - Adjudication is a separate record that cites the originals, and agreement is computed only from independent annotations.
  - Qualitative coding is annotation against a versioned codebook. Themes built from codes are results.
- **Passive feedback,** such as thumbs or comments from users, is a signal, not an annotation, because it was not given under a rubric and an assignment.
- **Outcomes measured on people** are their own records, defined by their target, a participant or a group. Each records:
  - the assignment and its unit,
  - the condition assigned and received,
  - the instrument and its version,
  - whether the system was available during measurement,
  - the time since exposure,
  - the kind: measured performance, self-report, behaviour from logs, or measured on staff,
  - a status such as observed, missing with a reason, withdrawn or excluded.

  Metrics of a simulated user are assessments of a run, never outcomes.
- **Scores:** scores that are not applicable leave the denominator. A missing required input makes a score not assessable, never zero.

### Numbers

- Every reported number states what it estimates: the quantity, the unit, how repeats of a case are combined, and the dataset scope.
- It also states its uncertainty, the method used and which sources of variation the uncertainty covers. Or it states that none was computed, and why.
- Methods are chosen by the study and documented in the cookbook. Statistical defaults are set from worked examples, not fixed in this ADR.

### Design defaults

A study that deviates records why. None is a gate.
- A comparison states its pairing basis and pairs results by case where the design allows it.
- A pairwise model judge scores both presentation orders.
- A comparison of an application change cites a variation check of the unchanged configuration whose scope still matches.
- Where a claim depends on agreement, several independent annotators judge at least an overlapping subset.
- Annotators are blind to which configuration produced an output.

### Warnings

Warnings fire only on recorded facts. The report shows them, still renders, and groups them by threat: selection, uncertainty, instrument, identity and operations, and use. Examples:
- a rate from cases that were not sampled with a known probability,
- an interval that treats repeats of one case as independent,
- a judge or simulator without a validation record for its use, which labels its results unvalidated,
- served model identity that differs from the requested one,
- an output score cited as a user or learning outcome.

The full list lives in the cookbook and grows with worked studies.

### Reports

- **Order:** reports may lead with key findings for the decision at hand. Each finding links to its results, and each result links down to the cases, outputs, annotations and runs behind it.
- **No new numbers:** reports show only results stored in assessment and analysis records, and never compute new ones.
- **No silent pooling:** results across versions that affect comparability are not pooled, unless an analysis pools them on purpose and says so.
- **No grade:** there is no single confidence grade. A null result reads "not detected", unless a declared margin supports "no meaningful difference".
- **Missing results:** reports show available, not applicable, not assessable and missing results separately.
- **Decision records:** a decision record lists the warning groups its report showed and how each was weighed.

### Tightening

A default becomes an invariant only through a new ADR that cites worked studies where deviating led to a wrong conclusion, or an established statistical result.

## Consequences

- Good: researchers write intent once, and the tooling fills in what it knows.
- Good: results, findings, conclusions and decisions cannot be mistaken for each other, and automated drafts cannot pass as endorsed.
- Good: no legitimate design is blocked, and every number traces to a record.
- Good: disagreement, missing annotations and attrition stay visible.
- Bad: a team can ignore warnings, and only the decision record shows it.
- Bad: importers must map each source's fields to these facts. Unknown is valid, and it weakens what reports can say.
- Bad: without fixed statistical defaults, early studies need review to choose methods well.

## Confirmation

Not enforced. Planned checks:
- schema validation rejects records that lack an invariant,
- fixture studies trigger each warning, and tests check that it appears,
- a report rendered twice from the same records is identical, and every number in it traces to a stored record,
- a finding without cited results is rejected,
- an automated draft finding shows its producer and its draft status, and never renders as endorsed,
- a gate result is recorded with its rule and owner role, and a decision record without a role is rejected.

Until then, pull request review checks these rules, starting with the records of the first worked studies.

## Revisit trigger

- Worked studies show that a deviation from a default led to a wrong conclusion.
- Decision records show that a warning group is never acted on.
- Researchers report being asked for facts the tooling could have known.

## Sources

- [Gera et al., JuStRank](https://doi.org/10.18653/v1/2025.acl-long.34) (ACL, 2025): very good instance-level capabilities of a judge do not guarantee accurate ranking of systems. This is why a judge's validation states the level of use it supports.
- [Bastani et al., generative AI without guardrails can harm learning](https://doi.org/10.1073/pnas.2422633122) (PNAS, 2025): with an unguarded tutor, practice performance rose while performance on an unassisted exam fell, and students' self-reports were overly optimistic. This is why outcomes record whether the system was available and what kind of measure they are.
- [Artstein and Poesio, inter-coder agreement for computational linguistics](https://doi.org/10.1162/coli.07-034-R2) (Computational Linguistics, 2008): agreement can be measured only on judgments made independently under a fixed scheme. This keeps adjudication separate and computes agreement before it.
