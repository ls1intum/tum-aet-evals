# ADR 0001: A study organizes the inquiry, and evidence keeps exact provenance

**Status:** Accepted
**Date:** 2026-12-07
**Authors:** Felix T.J. Dietrich

## Context

Teams want evidence that helps them decide what to improve, whether to release a change, or what to publish.
Real inquiries vary:
- A quick check has one question and a few cases.
- A release comparison repeats for every change of a live application and never ends.
- A research study can have several questions, phases and methods, and it often moves from exploration to confirmation.
- An interview or expert study may have no hypotheses and no application runs at all.
- A validation study checks a judge or a rubric, not an application.

Evidence is reused across inquiries. A baseline run or a variation check is cited by several later comparisons, and production signals exist before anyone asks a question about them.

A score means only what its criterion and evaluator measure. A judge or rubric is valid for some uses and not others, and it changes over time. Recorded outputs can be scored again without calling the application, unless the score needs something that no longer exists, such as a removed sandbox or a changed web page.

The things being compared are harder to pin down than they look:
- A branch name moves, and the code it named can disappear.
- A hosted model keeps its ID while the serving around it changes. It can answer with a fallback model, and it is retired on the provider's schedule.
- A retrieval corpus can be rebuilt under unchanged cases.

## Decision drivers

- Intent, changes, evidence and conclusions are linked, so a reader can see what supports each conclusion.
- The researcher chooses the study design. The framework does not force one shape or one level of rigor.
- Every number traces to the exact records behind it, even when they come from another study.
- A changed rubric, judge or environment never looks like an improvement to the application.
- A score carries what it claims to measure and the evidence for and against that claim.
- Identity claims say who vouches for them: the team, a provider or a check.

## Considered options

1. **The run is the top-level record.** This matches several existing tools. A conclusion has no home, and evidence from annotations or production has to be attached to runs it did not come from.
2. **A study with one question and one hypothesis.** This is simple to validate. It breaks qualitative, mixed-method, estimation and exploratory-then-confirmatory studies, and it forces one study per question, which breaks shared baselines.
3. **A study with a small required core and optional structured parts.** Every record has one origin, and other studies cite it by exact reference. Benchmarks and instruments are their own record types. This adds reference resolution and identity rules.
4. **A shared pool of evidence that decisions link to directly, with no study.** This gives the most reuse. Nothing records intent or the order of changes, and evidence can change under a decision that cites it.

## Decision

Option 3.

### Study

- **Required core:** ID, owner role, purpose, scope (what is covered and what is not), at least one question, status and a change log.
- **Optional parts, structured when present:**
  - phases,
  - hypotheses attached to questions,
  - methods per phase or question,
  - analyses,
  - conclusions,
  - the decision the study informs,
  - a link to an external registration,
  - a population, for studies with participants,
  - approvals, or a note that none were sought and why.
- **Standing study:** a study can stay open with a review date and collect one comparison and one decision per change. A recurring release comparison works this way.
- **Question kinds** include estimating, comparing, exploring and validating an instrument.
- **No evidence kind is required.** A study may use runs, annotations, production signals, outcomes measured on people, or any subset of them.

### Analyses and conclusions

- **Analysis label:** each analysis is labelled confirmatory or exploratory, with the time the data it analyses were first seen relative to its plan.
  - The study itself has no label, because one study can hold both kinds.
  - A conclusion carries the weakest label of the analyses it rests on.
  - An analysis without a dated plan is exploratory by default, so a quick check needs no extra input.
- **Decision rules (optional):** an analysis plan may state a measure, a margin or smallest meaningful effect with its reason, and the date it was declared. A comparison under such a rule records met, not met, or invalid with reasons.
- **Conclusions** answer the study's questions. Each states its claim and cites the findings and evidence it rests on by exact reference. Results, findings, conclusions and decisions are kept apart as [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md) defines them.
- **Change log:** append-only and free of personal content. Each entry records what changed, why, and whether results had been seen at that time. Deviations from a registered plan are entries here.

### Benchmarks and cases

- **Benchmark:** a separate record that holds a versioned dataset with its criteria, evaluators and protocol, plus owners.
  - Its version has two parts. One marks changes that affect comparability, and results are never pooled across it. The other marks interface changes.
  - A study of the benchmark itself, such as a validation of its judge, is an ordinary study.
- **Case:**
  - **Kind:** a single input, a fixed history with a final turn, scripted turns, or a scenario for a simulated user or an agent.
  - **Input and reference answer are separate.** The framework never passes a reference answer to the application. An environment that needs part of it, such as a simulator's goal, declares what it receives.
  - **Pool:** development, held-out or sealed, so results from tuning data are not cited as held-out evidence.
  - **Identity:** a case's identity ignores its ID and the file it is written in, so a case can move without losing comparability.

### Instruments

- **Criterion:** a criterion record states the concept, its intended uses, how it is operationalized (evaluator, rubric and aggregation), and links to validity and reliability evidence, for and against. Empty evidence is allowed and shown.
- **Validation record:** a dated record that checks a model judge or a user simulator against people for one criterion. It names:
  - the level of use it supports: single items, an aggregate rate or a ranking of systems,
  - its scope: criterion, domain, language and kind of case,
  - the validation set and how it was selected,
  - the agreement among people on the same items,
  - the counts behind any statistic,
  - an expiry, such as a review date or a change of the judge.

  It holds no thresholds.
- **Evaluator version:** everything that can change a score, including code, rubric, judge prompt, requested judge identity and the runtime of evaluators that execute code.

### Evidence and provenance

- **One origin:** each record has exactly one origin. That is the study that produced it, a signal source for observations recorded outside any study, or an import that names the tool, its version and the source's own identifiers.
- **No edits in place:** a correction is a new record that cites the one it corrects. Content that must be erased is handled by the availability rules of [ADR 0002](0002-evaluation-records-live-with-their-application.md), and records that cite it keep the reference with its state.
- **Exact reference:** a record is cited by origin, record type, ID, version, the case where one applies, and a digest of its content. Restricted content is cited by a safe reference instead, as [ADR 0002](0002-evaluation-records-live-with-their-application.md) requires. An optional selector points into a record: a turn, a step, a file, a span of text or a claim.
- **Digests are recomputed, never copied.** A field named hash or commit in an imported source is kept as the source's identifier, not as the digest.

[ADR 0005](0005-definitions-and-records-are-schema-validated-files.md) sets the rules for how records are written and digests computed, and lists the candidate formats.

### Configuration identity

Each application configuration in a comparison is cited by an immutable identity:
- the full commit, with a flag for uncommitted changes,
- the resolved configuration,
- prompts from a registry, by name, version and digest,
- the dependency lock or image digest,
- for a corpus the application owns, its snapshot and index build.

**Labels are not identity.** A branch name, a prompt label such as `production`, or "the latest run on a branch" is a label next to the identity. A baseline is cited by its run.

**Model identity** has three parts, and each says who vouches for it:
- **Requested:** model, platform, region, API version, deployment, service tier and sampling settings.
- **Served:** what the provider reported for each call, such as the answering model or a fallback.
- **Observed:** dated checks of behaviour, such as variation checks.

Each part is declared, reported by the provider, or verified. Only the weights of a model the team runs itself can be verified. Every hosted model, judges included, is treated as a declaration.

A comparison lists the intended differences between configurations. It flags every other difference, using the served identity of each trial and not only the requested one.

### Runs, assessments and annotations

- **A run never holds scores.** A run generates outputs or imports them.
- **An assessment** applies one automated evaluator version to saved outputs and cites both.
- **A rescore** creates a new assessment from saved evidence. It never calls the application, and it reads only saved content and the evaluator's own fixed environment. A fresh rerun is a new run.
- **What an assessment needs:** saved content, a saved state snapshot, or the live environment. An assessment that needs the live environment is made during the run and is marked as not rescorable.
- **Score status:** a value, not applicable, not assessable (a required input is missing), evaluator failed, refused, or unknown from an imported source. Only a value is a score.
- **Annotations and outcomes** are their own records. An annotation is a person's judgment of saved content. An outcome is measured on people ([ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md)).

### Method change

A comparison is labelled a change of method, never an improvement to the application, when the two sides differ in any of these:
- the evaluator, rubric or criterion version,
- the requested identity or API version of a judge,
- the environment: simulator, sandbox, initial state or documents supplied by cases,
- how outputs were split into the claims that were judged.

This includes a baseline reused from an earlier study. A replacement for a retired judge is always a method change. A bridging validation on saved outputs, run while the old judge is still available, lets results across the two be compared. Without one, the comparison is labelled unbridged.

## Consequences

- Good: a reader can follow every conclusion to its questions, analyses and exact evidence.
- Good: a quick check, a recurring release comparison and a multi-method research study use the same records.
- Good: a baseline or benchmark version is produced once and cited many times.
- Good: a judge checked on single items is not silently used to rank systems.
- Good: silent serving changes, fallbacks and retirements show up as identity facts, not as quality changes.
- Bad: identity rules per record type must be specified and kept stable.
- Bad: a hosted model's identity stays a declaration, however carefully it is recorded.
- Bad: criteria and validation records are more to write. Most start with little evidence, and reports say so.

## Confirmation

Not enforced. A planned validation check will fail when any of these holds:
- a reference does not resolve, its digest does not match, and no availability record explains why ([ADR 0002](0002-evaluation-records-live-with-their-application.md)),
- a run record holds scores,
- a reference answer is passed to an application,
- a confirmatory analysis has no plan dated before its data were observed,
- a comparison does not list its declared differences, or a method change is not labelled.

Until then, pull request review checks these rules, starting with the records of the first worked studies.

## Revisit trigger

- A worked study needs evidence that has no single origin.
- Phases need their own records instead of being dated groupings.
- Following references becomes the main cost of reading a study.
- A provider offers a verifiable identity for hosted models.

## Sources

- [An Agenda for Purely Confirmatory Research](https://doi.org/10.1177/1745691612463078) (Perspectives on Psychological Science, 2012): only analyses planned before the data were seen deserve the label confirmatory. This puts the label on each analysis, not on the study.
- [Wallach et al., evaluating generative AI systems is a social science measurement challenge](https://proceedings.mlr.press/v267/wallach25a.html) (ICML, 2025, position paper): a measurement instrument links a systematized concept to measurements, and its validity must be argued again for each new context, with evidence for and against. This makes the criterion and the validation record their own records.
- [Anthropic model IDs and versions](https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions) (official documentation): weights are fixed for a model ID, while the serving infrastructure, including the router, safety classifiers and sampling logic, can change. This is one provider's statement, and it splits model identity into requested, served and observed parts.
