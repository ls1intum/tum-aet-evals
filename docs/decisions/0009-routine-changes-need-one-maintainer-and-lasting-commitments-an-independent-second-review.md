# ADR 0009: Routine changes need one maintainer, and lasting commitments need an independent second review

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0004](0004-one-default-workflow-that-other-tools-join.md), [ADR 0005](0005-definitions-and-records-are-schema-validated-files.md)

## Context

The accepted ADRs define a shared record contract. It covers schemas, digest and identity rules, the extension points and the machine output of the command line. Each accepted ADR says that pull request review checks its rules until an automated check exists. [ADR 0004](0004-one-default-workflow-that-other-tools-join.md) leaves open who maintains the contract, with a backup, as a readiness question.

Today the project has one maintainer. Two different needs are easily merged into one:
- **Succession and coverage.** Someone must be able to keep the project running when the maintainer is away or leaves. This is about continuity.
- **Independent review of a risky change.** Some changes commit other projects, or change what existing records mean. Such a change deserves a second reviewer who did not write it. This is about error and bias.

A backup maintainer can meet both needs. Neither need should wait for one. The first worked studies must not wait for appointments the group cannot make yet.

The decisions README asks for an ADR for every choice that changes the record format. Read literally, that turns every new optional field into an ADR. A rule that heavy gets routed around.

## Decision drivers

- Routine work stays fast.
- A commitment that other projects or later readers depend on is never approved by its author alone.
- Continuity is planned on its own, apart from review.
- Nothing invents an appointment, and nothing blocks the first worked studies.
- ADRs are kept for real decisions with real alternatives.

## Considered options

1. **One maintainer with ordinary review, an independent second review only for lasting commitments, and succession planned separately.** It fits one maintainer now and grows with the group. Lasting commitments wait when no independent reviewer is available.
2. **A named backup maintainer approves every contract change.** It covers both needs at once. It blocks everything until someone is appointed, and it treats a typo fix like a compatibility promise.
3. **A contract group with one person per consuming project.** Review is strong, and adoption is real. It is too heavy for the current size, and slow.
4. **No rules until more people join.** There is nothing to set up. Lasting commitments are made alone and discovered later.

## Decision

Option 1.

### Lasting commitment

A **lasting commitment** is a change that others rely on to stay as written once it is merged. Others means another project, a script that reads machine output, or a later reader of existing records. A change is a lasting commitment when it does any of these:
- **Supersedes or refines an accepted ADR.** A new ADR that refines one rule of an accepted ADR counts, however small the rule. The accepted ADR keeps its status, and the new ADR names and quotes each rule it refines.
- **Changes how existing records are read or interpreted.**
- **Declares a format stable,** or freezes a digest rule or an identity projection.
- **Changes a record type** that another project writes or reads.
- **Changes machine output** that scripts depend on.

Once a format or the digest profile is stable, lasting commitments also include changes to digest and read-path code, to access facts and safe references, and to release signing.

### Three kinds of change

| Kind | Examples | Review |
| --- | --- | --- |
| **Routine** | Implementation, importers, documentation, cookbook, fixes that change no written record, and any change to a provisional format during the first worked studies | An ordinary pull request, reviewed by a maintainer |
| **Lasting commitment** | Anything in the list above | An independent second review, and a note to the projects it affects before merge |
| **Real decision** | A choice between credible alternatives with lasting consequences, such as where data lives, what contributors must install, or a new extension point | An ADR |

- A change can be of two kinds. An ADR that refines a rule of an accepted ADR is a real decision and a lasting commitment, so it needs an ADR and an independent second review.
- An additive schema change during the first worked studies is routine. After a format is declared stable, an additive change is a lasting commitment. It does not need an ADR unless it is also a real decision.
- **The second reviewer is a different person from the author.** The same person in another role does not count. The reviewer may come from the group or from a consuming project.
- When nobody independent is available, the commitment waits. The first worked studies go on with provisional formats.
- A review by a bot or an AI system can help. It never counts as the second review.
- The pull request says which kind of change it is, and why.

### Succession and coverage

- A maintainers file lists the current maintainers. It states plainly that there is one.
- The repository keeps short handover notes. They say how to release, how to run the checks, which commitments are open, and where the private list of credentials and their holders is kept. That list and the credentials never appear in the repository.
- Repositories, provider keys, archive deposits and trace stores belong to the group's institutional accounts. They do not leave with a person.
- A backup maintainer is named when the group has one. The backup gets push and release access early. Until then, the handover notes are the plan.
- **If nobody maintains the project,** its records stay readable through the documented read paths of [ADR 0010](0010-formats-are-provisional-during-the-first-worked-studies-and-stable-formats-keep-a-read-path.md) and the plain renderings of [ADR 0014](0014-evidence-is-copied-out-of-expiring-stores-and-every-artifact-records-where-it-sits.md). No study depends on the project being maintained to read its own conclusions.

### As the group grows

When a second person can review, independent review of lasting commitments becomes routine. When a second project writes records, it is asked to send a reviewer for changes that affect it.

When this ADR is accepted, the README's rule on when to write an ADR is narrowed in the same change: a schema change takes an ADR only when it is a real decision.

## Consequences

- Good: routine work and the first worked studies never wait.
- Good: no lasting commitment is approved by its author alone, including a partial change to an accepted ADR.
- Good: continuity has a written plan even with one maintainer.
- Bad: lasting commitments may wait for a reviewer.
- Bad: the author makes the first call on whether a change is routine or a lasting commitment.
- Bad: with one maintainer, the project still depends on one person. The handover notes only reduce the damage.

## Confirmation

Not enforced. Planned checks:
- A pull request template asks for the kind of change.
- A required check fails when a change to a format marked stable has no approval from someone other than its author.

Until then, the maintainer labels each pull request with its kind. Review catches an ADR that refines an accepted one without a second reviewer. An independent reviewer is asked before any format is declared stable.

## Revisit trigger

- A second maintainer or a second consuming project joins.
- A lasting commitment turns out to have been merged as routine.
- Lasting commitments wait for review long enough to hold up real work.

## Sources

- [GitHub, about code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) (official documentation): when code-owner review is required, "an approval from any of the owners is sufficient". With one maintainer, code owners alone cannot express independent review. This is why the second review is defined by authorship and not by a file.
- [OpenSSF Scorecard, Code-Review check](https://github.com/ossf/scorecard/blob/main/docs/checks.md) (official documentation): "Review by bots, including bots powered by artificial intelligence / machine learning (AI/ML), do not count as code review." This is why an AI review never counts as the second review.
- [Avelino et al., on the abandonment and survival of open source projects](https://doi.org/10.1109/ESEM.2019.8870181) (ESEM, 2019): among popular projects that lost their core developers, those that survived did so through new core developers, and newcomers named the difficulty of obtaining push access as a barrier. This is why succession is planned apart from review and why a backup gets access early.
