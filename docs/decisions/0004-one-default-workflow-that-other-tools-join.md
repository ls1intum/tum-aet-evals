# ADR 0004: TUM AET Evals provides one default evaluation workflow that other tools join

**Status:** Accepted
**Date:** 2026-12-07
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0002](0002-evaluation-records-live-with-their-application.md)

## Context

A research group evaluates generative AI applications at very different depths: a quick check of a prompt change, a recurring comparison before each release of a live application, a study published as research, and the monitoring of a running application.
The applications differ too: single answers, multi-turn conversations, agents that use tools, retrieval pipelines, outputs made of several files, and tutors whose effect is measured on learners.

Without a shared default, each team invents its own records and steps. Evidence then cannot be compared across teams, cannot be checked later, and is easy to misread.
Teams already rely on tools that work well for one part of the job, such as a survey tool, a benchmark harness, a trace store, an annotation tool or a statistical analysis in another language.
A framework that forces every step through its own tools pushes these teams away. A framework without a default teaches nothing.

## Decision drivers

- A newcomer can learn one complete path, and an expert can go further without leaving it.
- Evidence reads the same way in every study and for every kind of application.
- Quick checks, release decisions and publishable multi-method research share one path, without one required level of rigor or one score.
- Tools that already do one step well keep doing it.
- Joining never means rewriting finished work.
- People, CI jobs and agents do the same work through the same operations.

## Considered options

1. **One default workflow with one record contract, and extension points for other tools.** Every step has a built-in default, and another tool can take over a step if it writes the same records. It costs a shared contract and importers to maintain.
2. **Each team keeps its own records, and converters join them.** This is cheap to start. Every concept then exists several times, and the converters drift.
3. **A toolbox of components with no default workflow.** This is the most flexible. Nobody learns a complete path, and nothing makes a decision cite comparable evidence.
4. **An existing tool or interchange format becomes the framework.** This is fast if it fits. Existing formats have no study, conclusion, assignment or rubric version, and the tool's scope and release pace would become ours.

## Decision

Option 1.

### The default workflow

- Design a study.
- Curate cases or cite a benchmark, including turning a production trace into a case.
- Plan, then run or import.
- Assess.
- Collect annotations or outcomes, when the study needs them.
- Analyse and compare.
- Report results and findings.
- Conclude and decide.
- Publish or archive, when the study calls for it.

Production signals, incidents and findings lead back into targeted studies and regression cases.

### One set of operations

People, CI jobs and agents use the same operations on the same records. Every operation that creates or changes a definition also works without interactive prompts.

### Extension points

- application adapters,
- environment providers, such as user simulators, sandboxes and fixture states,
- executors,
- importers for results, traces, datasets, scores and annotations from other tools,
- evaluators,
- annotation sources, such as survey and annotation tools,
- signal sources,
- archive exporters.

### Rules for extensions

- An extension writes only record types the framework defines.
- An extension declares the isolation and the credentials it needs.
- Interchange formats are imported and exported, and they are never the record of truth.

### Joining

- A study of annotations alone, of outcomes alone or of production records alone needs no run.
- A survey or annotation tool keeps collecting, and its results enter the study as annotation records.
- Existing evaluations join piece by piece, when the framework offers a useful counterpart. Nothing has to map one to one, and nothing is backfilled. Earlier results can be cited as imported records.

### Scope boundary

- **Monitoring tools stay with the application.** The framework reads their signals, links incidents to evidence, and starts a study or a regression case from them. Its records are not the application's system logs.
- **Evidence, not compliance.** The framework produces evaluation evidence that an organization can cite in its own documentation. It does not classify AI systems, assess conformity or write technical documentation.

### First worked studies

Two contrasting studies test the workflow before it is called stable: a recurring release comparison of a live application, and a publication study built on expert annotations. They are the first cases, not the only ones.

## Consequences

- Good: one path to teach and one way to read evidence, from a five-case check to a published study.
- Good: a team keeps its survey tool, harness, trace store or analysis, and still produces comparable records.
- Good: agents follow the same path as people, with the same checks.
- Bad: the framework maintains importers for the tools teams actually use.
- Bad: an extension that cannot express its result in the shared record types needs a contract change, which is slow on purpose.
- Bad: the shared contract needs an owner. Who maintains it, with a backup, is a readiness question to answer before implementation.

## Confirmation

Not enforced. A planned conformance kit of fixture records and a validator will check every extension's output against the record contract. Its fixtures include an injection string in a case and a fake secret in the environment. An extension fails when it echoes the secret into a record or treats the case text as an instruction.

Until then, the two first worked studies run end to end and review checks that every step wrote only record types the framework defines.

## Revisit trigger

- A common kind of study or application cannot be expressed in the shared record types.
- Maintaining importers costs more than the comparability they buy.
- A binding external documentation format needs records the contract cannot produce.

## Sources

- [Hidden Technical Debt in Machine Learning Systems](https://papers.nips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) (NeurIPS, 2015): glue code and parallel pipelines between systems are a lasting source of maintenance cost. This argues against option 2.
- [NIST AI 600-1](https://doi.org/10.6028/NIST.AI.600-1) (2024): asks for evaluation in real-world use as well as during development. This is why production signals lead back into the same workflow.
- [Shankar et al., how engineers operationalize machine learning](https://doi.org/10.1145/3653697) (CSCW, 2024): teams run monitoring and incident response through their own tools. This is why the framework links to those tools instead of replacing them.
