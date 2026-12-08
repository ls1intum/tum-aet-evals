# ADR 0014: Evidence a decision relies on is copied out of expiring stores, every artifact records where it sits and for how long, and every conclusion has a plain rendering

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0002](0002-evaluation-records-live-with-their-application.md), [ADR 0004](0004-one-default-workflow-that-other-tools-join.md), [ADR 0008](0008-checking-saved-evidence-is-separate-from-rerunning.md), [ADR 0010](0010-formats-are-provisional-during-the-first-worked-studies-and-stable-formats-keep-a-read-path.md)

## Context

[ADR 0004](0004-one-default-workflow-that-other-tools-join.md) says interchange formats are never the record of truth. [ADR 0008](0008-checking-saved-evidence-is-separate-from-rerunning.md) asks each study to list its artifacts and whether each one is public, controlled or unavailable. Neither covers the commonest way evidence disappears. It sits in a place that deletes it on a schedule.

Hosted platforms state these schedules in their documentation. CI services keep artifacts and logs for a limited time. Trace stores delete traces and scores after a retention window, even when they are linked to datasets. Providers hold batch results for a few weeks. A hosted evaluation platform can shut down and delete everything it held.

Other stores expire less visibly:
- **Unmerged branches.** A decision can cite a commit on a branch that is later deleted or force-pushed. Git then prunes the commit after a grace period, and the cited configuration is gone.
- **Host journals.** A command run as a service on a host writes its output into the host's journal. The journal has its own retention, and administrators can read it.
- **Sources with no documented retention.** Some stores never state how long they keep content, so a copy cannot inherit a deletion date.

Picture a release decision written only as a pull request comment, with its numbers in a local run store that version control ignores. The comment keeps the reasoning. The numbers are lost once the store is gone.

Teams adopting the framework also hold older evidence. Its retention and authorization are often unclear. Old runs used models and services that have since changed, so they cannot be run again under the same conditions.

A record format can also outlive the tool that reads it. [ADR 0010](0010-formats-are-provisional-during-the-first-worked-studies-and-stable-formats-keep-a-read-path.md) gives stable formats a documented read path, but a reader years later may not have the tool.

## Decision drivers

- A decision stays readable for as long as the study keeps it, whatever a hosted store does.
- A reader can tell how long each check stays possible.
- A conclusion can be read without installing anything.
- Copying never breaks ADR 0002's facts about restricted content.
- Adopting the framework never waits on copying history.

## Considered options

1. **Copy decision-relevant evidence into records, record each artifact's location and retention, and keep a plain rendering of every conclusion and decision.** It is durable and cheap for numbers. It duplicates data that a hosted store also holds.
2. **Reference hosted stores and trust their retention.** Nothing is copied. Evidence expires silently, and decisions lose their numbers.
3. **Mirror everything from every store.** Nothing is lost. It copies restricted content into places not approved for it, and it stores evidence no decision uses.
4. **Archive all historical evidence before adopting the framework.** Old evidence is kept in one place. It delays adoption, it copies content whose retention and authorization are unresolved, and it suggests that old runs can be repeated.

## Decision

Option 1.

### Copy by value

- An importer from a hosted platform or CI copies into records the scores, the evaluator facts, and the content it may copy under ADR 0002.
- It records the source's retention as observed at import: the plan or setting, the page it was read from, and the date. Retention can shorten later.
- A reference without a copy is marked as depending on that retention.
- Results that a provider holds for a stated period, such as batch results, are fetched before that period ends. The protocol records the deadline.
- A decision record's snapshot ([ADR 0002](0002-evaluation-records-live-with-their-application.md)) embeds the numbers it relied on. A decision written only in a pull request comment or a chat message is not a decision record.

### Branches and host journals are stores

- **A commit that a decision cites** and that is not on a protected branch is preserved, for example under a reserved reference or as a bundle in an approved store. Otherwise it gets an availability state.
- **The host journal** is listed in the inventory with its retention. The framework's commands write only counts and references to it. Case content and outputs never go there.

### Restricted copies and retention

- **A copy of restricted content inherits its source's deletion date.** When restricted content is copied out of a store whose retention was set for data protection, the copy keeps that deletion date and is scheduled for erasure on it. This applies ADR 0002's narrowest-of-sources rule to time. Whether erasure reaches backups and archives stays open under ADR 0002.
- **Undocumented retention.** When a source has no documented retention, a restricted copy records "retention: undocumented". It stays in approved restricted storage. Every action beyond inspection is refused until the source's owner sets a retention period. The copy then takes that period's deletion date.

### Historical evidence

- **Permitted historical evidence is preserved separately** from new records, and only after its retention and authorization are resolved.
- Copying history is **never a precondition** for adopting the framework. A study can start from new runs alone. Nothing here asks a team to archive its history now.
- **A preserved copy supports inspection only.** It is labelled as preserved history and keeps the facts of its source. It never implies that the history can be rerun.

### Location and retention

- The inventory of ADR 0008 records where each artifact sits now, and that location's retention when it is known.
- The feasibility statement says "until" when a check depends on an artifact with a known expiry.
- A replay release never depends on scores held only in a store with a retention policy.
- An availability state records when it was last confirmed. A reference that fails without a recorded state is reported as unknown.

### Plain rendering

- Every conclusion and decision record has a plain-text rendering next to it, with its snapshot numbers, warnings and references. The rendering carries its snapshot's access facts.
- As far as their access facts allow, an export bundles the schema files of every record version it contains, the glossary, the criterion, rubric and evaluator records it cites, and the description of its read path. A reader can then read it without the tool or the people who wrote it.
- External references that can rot, such as model IDs, URLs and hosted judges, are kept as a snapshot or marked "external, not preserved".

### When an application is retired

Records live with their application ([ADR 0002](0002-evaluation-records-live-with-their-application.md)), so retiring an application decides what happens to its evidence. Before an application repository is archived or deleted, its maintainers record where the evaluation root goes: the archived repository, another repository, or a deposit with a persistent identifier. They also record which retention rule applies and until when the evidence is kept. Raw personal content may keep an earlier deletion date, with its reason recorded. If nobody records where the evidence goes, its records take the availability state unknown, and conclusions that cite them show it. This ADR names no custodian, because that is an institutional role.

### Provisional mechanics

The reserved reference name, the bundle format, the retention fields and the layout of plain renderings stay **provisional** until the first two worked studies have used them.

### Accepted rules this ADR refines

The accepted ADRs keep their status. This ADR refines these rules:
- [ADR 0004](0004-one-default-workflow-that-other-tools-join.md): "Interchange formats are imported and exported, and they are never the record of truth." An importer now also copies by value and records the retention it observed.
- ADR 0004: "Nothing has to map one to one, and nothing is backfilled. Earlier results can be cited as imported records." Preserved history now waits for retention and authorization, and it supports inspection only.
- [ADR 0008](0008-checking-saved-evidence-is-separate-from-rerunning.md), inventory: "Each artifact states whether it is public, available under controlled access with its route, or unavailable with its state." It now also states where the artifact sits and that location's retention.
- ADR 0008, feasibility: "This statement is derived from the records, never written by hand." It now says "until" when a check depends on an artifact with a known expiry.
- ADR 0008, releases: "Model judges' raw outputs in a replay release mean that replay never needs the judge." A replay release now also never depends on scores held only in a store with a retention policy.

## Consequences

- Good: release decisions keep their numbers after CI artifacts, local stores and branches are gone.
- Good: a reader knows how long a check stays possible.
- Good: a team adopts the framework without first sorting out its history.
- Good: a conclusion can be read years later with a text editor.
- Bad: scores exist both in the hosted store and in records, and the two can drift.
- Bad: retention settings must be read at import, and they can change afterwards.
- Bad: a copy from a source with undocumented retention is stuck at inspection until an owner acts.
- Bad: historical evidence stays unusable for analysis until retention and authorization are resolved.
- Bad: plain renderings are generated files that must stay in step with their records.

## Confirmation

Not enforced. Planned checks:
- A fixture decision whose run store is deleted still renders, from its snapshot and its plain rendering.
- A fixture import from a store with a short retention marks every uncopied reference as dependent on it.
- A fixture restricted copy marked "retention: undocumented" allows inspection and refuses every other action.
- A fixture decision that cites a commit on a deleted branch shows where the commit is preserved, or its availability state.
- An exported bundle validates with only its bundled schemas and no framework installed.

Until then, review checks that every decision record has a snapshot and a plain rendering, and that cited commits off protected branches are preserved.

## Revisit trigger

- A hosted store offers retention long enough, and contractual enough, to serve as the record of truth.
- Copies and hosted scores drift in practice.
- Copies stuck at "retention: undocumented" pile up without owners acting.
- Plain renderings go unread.

## Sources

- [GitHub, configuring the retention period for GitHub Actions artifacts and logs](https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-organization) (official documentation): artifacts and logs are deleted after 90 days by default, and public repositories cannot keep them longer. This is why CI is never where decision evidence lives.
- [Langfuse, data retention](https://langfuse.com/docs/administration/data-retention) (official documentation): traces, observations and scores outside the retention window are deleted, "including those linked to datasets or experiments". This is why a decision record keeps its own numbers and an import records the retention it observed.
- [Git, git-gc](https://git-scm.com/docs/git-gc) (official documentation): unreachable objects are pruned after two weeks by default, and reflog entries for unreachable commits expire after 30 days. This is why a cited commit on an unmerged branch is preserved.
