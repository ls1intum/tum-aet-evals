# ADR 0008: Checking saved evidence is separate from rerunning, and a release states what a reader can check

**Status:** Proposed
**Date:** 2026-12-07
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0002](0002-evaluation-records-live-with-their-application.md), [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md)

## Context

Readers check evaluation evidence for different reasons. A reviewer checks a release decision months later. An operator checks why a gate failed. A paper's readers check its numbers years after publication.

These checks are not the same act:
- Replaying numbers from saved scores needs no model call.
- Rescoring saved outputs needs the evaluators, and a hosted judge can change or be retired.
- Rerunning the application is a new measurement, especially with hosted models.

Archives and badges prove less than they seem. An archive proves that files were kept, not that they run. Badged artifacts often fail to be reused years later. Much evaluation evidence cannot be public, because it holds personal or licensed content, yet it can still be checked under controlled access.

## Decision drivers

- A reader can tell which kind of check is possible, for whom, and what it needs.
- Operational and publication use cases both work, under public, controlled or restricted access.
- Public release and archival are first-class when a study calls for them, never universal.
- Claims about checkability are dated and attributed, never permanent labels.
- The export format and archive can be chosen per study.

## Considered options

1. **Links to code and data in a README.** It is the least work. Readers cannot tell what was checked or what is still available.
2. **Venue badges as the record.** They are familiar. Their criteria differ between venues, they read as certification, and they decay.
3. **A mandatory public archive for every study.** It maximizes openness. It excludes restricted evidence and operational studies.
4. **Declared check levels, an inventory of artifacts and dependencies, and dated observations, with optional export to established archives.** It needs an inventory per study and a record type for observations.

## Decision

Option 4.

### Three kinds of check

- **Inspect** saved evidence: definitions, outputs, scores, annotations and reports.
- **Recompute** from saved evidence:
  - replay numbers from saved scores, with no model call,
  - or rescore saved outputs with available evaluators, which creates new assessments ([ADR 0001](0001-a-study-organizes-the-inquiry.md)).
- **Rerun:** a fresh run, which is a new measurement.

### Inventory

Each study, or each release of one, lists its artifacts and their dependencies, from the records:
- definitions and protocols,
- datasets and their versions,
- saved outputs,
- assessments, including the raw outputs of model judges where access allows,
- evaluator versions and their environments,
- model identities, with known retirement dates.

Each artifact states whether it is public, available under controlled access with its route, or unavailable with its state ([ADR 0002](0002-evaluation-records-live-with-their-application.md)).

### Feasibility

From the inventory, the tooling states which checks are possible and for whom. For example: "numbers can be replayed publicly", "outputs can be rescored under controlled access", "outputs cannot be rescored because the judge is retired". This statement is derived from the records, never written by hand.

### Releases

- **Optional.** A release is a record for a study that calls for one. It pins versions, never a reference that moves to newer versions.
- **Levels:** a release declares which checks it supports:
  - **evidence archive,** definitions and conclusions with their snapshots,
  - **replay,**
  - **rescore,**
  - **runnable package.**

  Model judges' raw outputs in a replay release mean that replay never needs the judge.
- **Mixed releases** are normal: public parts with restricted parts listed and their access route stated. Nothing restricted is exported to a public archive.
- **Dated observations.** A check of a release is an observation that names:
  - the verifier and their relation to the authors,
  - what was checked and under which conditions,
  - the tolerance stated before the check,
  - the outcome and the date.

  A retired model makes a check unavailable. It is never recorded as a failed reproduction.
- **No grade.** There is no combined grade and no generic reproducibility badge. A venue badge is stored as an external observation with its exact name and date.
- **Formats and archives** are chosen with the first release that needs one. Candidates include established packaging and dataset metadata standards and persistent public archives.

## Consequences

- Good: a reader knows what can be checked, by whom and since when.
- Good: restricted and operational studies can still be checked under controlled access.
- Good: hosted judge retirement does not make saved numbers uncheckable.
- Bad: storing raw judge outputs and environments costs space, and some are restricted.
- Bad: observations go stale, and readers see the date of the last check rather than a permanent property.
- Bad: no single badge to show, which some venues and readers expect.

## Confirmation

Not enforced. Planned checks:
- a fixture release replays its numbers with no model call,
- an export to a public archive refuses any restricted component,
- the feasibility statement changes when a judge is marked retired,
- an observation without a named verifier is rejected, and a missing pre-stated tolerance is shown as missing.

Until then, pull request review checks these rules, starting with the first publication study.

## Revisit trigger

- A venue or funder requires a release format these records cannot produce.
- Readers do not use the feasibility statement or the observations.
- Controlled access proves unworkable for a real reviewer.

## Sources

- [ACM SIGSOFT Empirical Standards, Open Science supplement](https://www2.sigsoft.org/EmpiricalStandards/docs/supplements): materials go to preserved archives, or the study explains why they cannot be released. Plain code hosting is not an archive. This makes release levels and stated unavailability part of the record.
- [Mirkovic, Liang and Balenson, measuring ease of reuse for security research artifacts with results-reproduced badges](https://doi.org/10.1145/3820002.3828598) (ACM REP, 2026): only 44% of 97 artifacts badged as results reproduced could be reused when examined later. This is why checks are dated observations, not permanent labels.
- [HELM](https://openreview.net/forum?id=iO4LZibEqW) (TMLR, 2023): releases raw prompts and completions next to its results. This supports storing saved outputs so numbers can be inspected and recomputed without rerunning models.
