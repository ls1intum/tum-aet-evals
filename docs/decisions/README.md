# Architecture decision records

An architecture decision record (ADR) records one decision that shapes TUM AET Evals, the options we rejected, and the reasons.
Each ADR is one file in this directory. Its file name starts with its number.
The format follows [Nygard](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) and [MADR 4](https://github.com/adr/madr/blob/4.0.0/template/adr-template.md).

These files stay in the repository. A future documentation site links to them and does not publish them.

## Write an ADR

Write an ADR for a choice that changes the record format, where data lives, or what contributors must install.
Copy [the template](0000-template.md) and use the next free number.

- **One decision per ADR.** The title states the decision as a sentence.
- **Considered options** give the real cost of each option. Rejected options stay in the file.
- **Decision** is a set of rules that a reviewer can check.
- **Consequences** include the bad ones.
- **Sources** name one to three trusted sources and what each one changes in the decision. Scientific claims cite peer-reviewed work. Standards cite the official standard. Tool behavior cites the tool's official documentation. A practice in another public project cites the file that shows it.

## Status

| Status | Meaning |
| --- | --- |
| `Proposed` | The decision is open for review and not yet in force. |
| `Accepted` | The decision is in force. |
| `Superseded by NNNN` | A later ADR replaces this one. |
| `Deprecated` | The decision no longer applies, and no ADR replaces it. |

A rejected proposal is a closed pull request, not a status.
An ADR records a decision and is not a changelog. When a decision changes, write a new ADR that supersedes the old one.
When a later ADR changes only part of an accepted ADR, the accepted ADR keeps its status, and the later ADR names each rule it refines and quotes it.

## Index

| ADR | Decision | Status |
| --- | --- | --- |
| [0001](0001-a-study-organizes-the-inquiry.md) | A study organizes the inquiry, and evidence keeps exact provenance | Accepted |
| [0002](0002-evaluation-records-live-with-their-application.md) | Evaluation records live with their application, and restricted evidence is referenced with its handling and availability facts | Accepted |
| [0003](0003-the-documentation-site-uses-docusaurus.md) | The documentation site uses Docusaurus | Proposed |
| [0004](0004-one-default-workflow-that-other-tools-join.md) | TUM AET Evals provides one default evaluation workflow that other tools join | Accepted |
| [0005](0005-definitions-and-records-are-schema-validated-files.md) | Definitions and records are language-neutral files validated against published schemas | Accepted |
| [0006](0006-runs-follow-a-protocol-declared-before-they-start.md) | Runs follow a protocol declared before they start, with the same records locally, in CI, on a schedule and by import | Accepted |
| [0007](0007-reports-lead-with-findings-that-cite-their-results.md) | Reports lead with findings that cite their results, and keep results, findings, conclusions and decisions apart | Accepted |
| [0008](0008-checking-saved-evidence-is-separate-from-rerunning.md) | Checking saved evidence is separate from rerunning, and a release states what a reader can check | Accepted |
| [0009](0009-routine-changes-need-one-maintainer-and-lasting-commitments-an-independent-second-review.md) | Routine changes need one maintainer, and lasting commitments need an independent second review | Proposed |
| [0010](0010-formats-are-provisional-during-the-first-worked-studies-and-stable-formats-keep-a-read-path.md) | Formats are provisional during the first worked studies, and every stable format keeps a documented way to read retained records | Proposed |
| [0011](0011-every-record-has-an-integrity-digest-and-cases-and-definitions-an-identity-digest.md) | Every record has an integrity digest of its stored bytes, and cases and definitions also have an identity digest of a declared projection | Proposed |
| [0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md) | A result states which cases and which part of the application it covers and how often it was analysed, and no finding or conclusion reaches beyond them | Proposed |
| [0013](0013-scores-record-what-produced-them-and-model-judges-are-validated-at-their-level-of-use.md) | Scores record what produced them and what was seen, and a model used as a judge is validated against a separate human-reviewed set at its level of use | Proposed |
| [0014](0014-evidence-is-copied-out-of-expiring-stores-and-every-artifact-records-where-it-sits.md) | Evidence a decision relies on is copied out of expiring stores, every artifact records where it sits and for how long, and every conclusion has a plain rendering | Proposed |
| [0015](0015-refinements-to-accepted-decisions-from-the-first-worked-studies.md) | Accepted decisions are refined where the first worked studies showed them wrong, too narrow or too strong | Proposed |
| [0016](0016-a-saved-baseline-is-reused-while-it-stays-comparable.md) | A saved baseline of the current release is reused while it stays comparable, and is refreshed as a new record when it stops being comparable | Proposed |
| [0017](0017-the-ordinary-production-sample-incidents-and-monitoring-are-separate-evidence.md) | A routine quality estimate comes only from an ordinary production sample with a recorded review, and incidents and monitoring stay separate evidence | Proposed |
| [0018](0018-release-rules-are-configured-once-and-people-write-only-for-exceptions.md) | Release and rollback rules are declared once per standing study, routine decisions are recorded without narrative, and people write a rationale only for exceptions | Proposed |
| [0019](0019-studies-are-authored-as-trusted-typescript-and-resolve-to-inspectable-language-neutral-records.md) | Studies are authored as trusted TypeScript and resolve to inspectable, language-neutral records | Proposed |
| [0020](0020-applications-and-the-framework-meet-through-narrow-extension-capabilities.md) | Applications and the framework meet through narrow extension capabilities | Proposed |
| [0021](0021-the-core-and-cli-are-typescript-and-proven-methods-in-other-languages-join-through-the-process-protocol.md) | The core and CLI are TypeScript, and proven methods in other languages join through the process protocol | Proposed |
