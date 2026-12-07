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

## Index

| ADR | Decision | Status |
| --- | --- | --- |
| [0001](0001-a-study-is-the-unit-of-evidence.md) | A study is the unit of evidence | Proposed |
| [0002](0002-study-records-are-files-versioned-with-the-project.md) | Study records are files versioned with the project | Proposed |
| [0003](0003-the-documentation-site-uses-docusaurus.md) | The documentation site uses Docusaurus | Proposed |
