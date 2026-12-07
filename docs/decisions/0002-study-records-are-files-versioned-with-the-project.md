# ADR 0002: Study records are files versioned with the project

**Status:** Proposed
**Date:** 2026-12-07
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-is-the-unit-of-evidence.md)

## Context

The framework must run standalone on infrastructure that a team controls, including on premises.
Evaluation data often includes restricted records, such as conversations with real users.
Results must stay checkable after models, prompts or datasets change.

## Decision drivers

- A small install with no required service.
- Restricted data stays in systems approved for it.
- Others can check and re-score a run later.
- Results from other tools can be imported.

## Considered options

1. **Files in the project repository.** Study definitions and shareable evidence are text files under version control. This needs no service and reviews like code. Large or restricted data cannot live there.
2. **A dedicated evaluation server.** This handles large data and access control. It adds a service to run and secure, and teams who cannot host it cannot use the framework.
3. **A hosted platform.** This is the least work to start. It moves restricted data outside approved systems.

## Decision

Option 1, with references for data that cannot live in the repository.

- Study definitions, rubrics, case metadata, run outputs that may be shared, scores and decision records are files in the project repository.
- Restricted data stays in its approved system. The study refers to it by a stable identifier and records where it came from, without copying it.
- Each run stores its outputs and the versions it used, so it can be re-scored without calling the model again.
- Integrations with other tools are optional adapters that import or export records.

## Consequences

- Good: no required service, and changes to a study go through normal review.
- Good: a run can be checked even after a hosted model changes.
- Bad: very large runs need a separate store, referenced like restricted data.
- Bad: a referenced record can disappear when its retention period ends, so the study must show which evidence is no longer available.

## Confirmation

Not enforced. Review of the first worked study checks that no restricted record is committed and that each run can be re-scored from stored outputs.

## Revisit trigger

A worked study cannot keep its shareable evidence in the repository, or reviewers cannot follow references to restricted data.

## Sources

- [Hidden Technical Debt in Machine Learning Systems](https://papers.nips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) (NeurIPS, 2015): input data that changes over time is a hidden dependency, and versioned copies are a mitigation. This supports storing outputs and versions with each run.
- [ACM SIGSOFT Empirical Standards glossary](https://www2.sigsoft.org/EmpiricalStandards/glossary): a study is reproducible when an independent researcher can recreate its results from the original data and code, and publishing data is sometimes impractical. This sets what a run keeps and why restricted data is referenced, not copied.
- [HELM](https://openreview.net/forum?id=iO4LZibEqW) (TMLR, 2023): releases raw prompts and completions next to its results, which supports storing outputs with each run.
