# ADR 0010: Formats are provisional during the first worked studies, and every stable format keeps a documented way to read retained records

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0002](0002-evaluation-records-live-with-their-application.md), [ADR 0005](0005-definitions-and-records-are-schema-validated-files.md), [ADR 0009](0009-routine-changes-need-one-maintainer-and-lasting-commitments-an-independent-second-review.md)

## Context

[ADR 0005](0005-definitions-and-records-are-schema-validated-files.md) says that each file names its record type and schema version, that readers upgrade old records when they read them, and that schema changes never rewrite stored records. It does not say how long old versions must stay readable, or what readable means.

Three different things hide behind "readable":
- **Reading:** parsing the bytes into fields.
- **Writing:** producing new records in that version.
- **Interpreting:** knowing what a value meant. A score is interpretable only with the rubric, evaluator and scale it was produced under. A field renamed in a later version can parse cleanly and still be misread.

The first worked studies will change the formats. Fixing a compatibility policy before them would be a guess. A small team cannot keep a promise that every future tool reads every old record natively, or that records are stored indefinitely. Storage already follows the retention and availability rules of [ADR 0002](0002-evaluation-records-live-with-their-application.md).

## Decision drivers

- The first worked studies can change formats freely.
- Records retained under a stable format stay readable and interpretable for as long as they are retained, through a documented path.
- Loss is never silent. A reader can tell a missing or approximated value from a recorded one.
- There is no promise of indefinite storage, and no promise that every future tool reads everything natively.
- The detailed policy is chosen on evidence from the first worked studies.

## Considered options

1. **Decide a full compatibility policy now.** It gives early certainty. It guesses before the first worked studies, and changing it later breaks the promise it made.
2. **Provisional formats during the first worked studies, principles now, the detailed policy after them, and a documented read path per stable format.** The first worked studies can learn. Early adopters get fewer guarantees.
3. **Native read support for every version forever.** It is the strongest promise. Readers carry every old version, and the promise outlives the people who keep it.
4. **No promise at all.** There is nothing to maintain. Evidence that a decision cites can become unreadable without notice.

## Decision

Option 2.

### During the first worked studies

- Every format starts **provisional**. A provisional format may change in any way. Reports mark records written in it as provisional.
- A provisional record is never rewritten in place. When its format changes, the tool reads it through an upgrade, or reports it as written in a retired provisional format.
- A format becomes **stable** only after a real study has used it. Declaring it stable is a lasting commitment under [ADR 0009](0009-routine-changes-need-one-maintainer-and-lasting-commitments-an-independent-second-review.md), so it needs an independent second review. A format that both first worked studies use waits for both.

### For every stable format

- **A documented read path,** one or more of:
  - a reader in the current tool,
  - a migration to a newer version, with a recorded mapping,
  - preserved tooling, such as a pinned tool version or image that reads it.

  Each read path records when it was last exercised.
- **Explicit loss.** A migration that drops, approximates or reinterprets a field records what was lost. A reader that cannot interpret a value shows it as not interpretable, never as a default.
- **Interpretation travels with the value.** A score or annotation cites the rubric, evaluator and scale version it was produced under ([ADR 0001](0001-a-study-organizes-the-inquiry.md)). A later version never reinterprets it silently.
- **Unknown is never filled in.** A reader never fills a missing field with a value, unless the schema or an accepted ADR declares a default that asserts no fact about the world.
  - Required fields, such as the invariants of [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md) and the score status of ADR 0001, carry the explicit value `unknown` when the writer does not know them.
  - Optional fields outside ADR 0007's invariants may be absent, which means unknown.
  - A writer that knows a value was deliberately not given records that as a value, such as a blank answer.
- **Null is not absent.** A schema either forbids null for a field or gives null a declared meaning. Writers never use null to mean unknown. Null and absent produce different digests.
- **Integers stay safe,** under the parse rules of [ADR 0011](0011-every-record-has-an-integrity-digest-and-cases-and-definitions-an-identity-digest.md). A field that can exceed the safe range is a string from its first version. Changing a field from number to string is a breaking change.
- **Unavailability is a state.** When no read path remains, the records keep an availability state under ADR 0002. Their snapshots and plain renderings ([ADR 0014](0014-evidence-is-copied-out-of-expiring-stores-and-every-artifact-records-where-it-sits.md)) stay readable without the tool.
- **Specifications outlive the tool.** The schema files, upgrade notes and test vectors of every stable version stay published with the project's releases. Records stay interpretable even when no tool reads them natively.

### What this refines

ADR 0007 says of its record invariants: "Each allows the value unknown where a source cannot say." This ADR refines how that value is written. A required field carries the explicit value `unknown`, and a reader never fills it in.

### Writing

Writers emit only the current version of each format. Readers never re-serialize a stored record. An authored definition in an older version is upgraded in the working tree as an ordinary commit, so its earlier form stays in version control.

### Decided after the first worked studies

These rules wait for evidence from the first worked studies. The compatibility policy that settles them is a real decision, so it takes its own ADR:
- how versions are numbered, per record type or per contract release,
- which changes count as additive and which as breaking,
- how long a stable version is accepted for writing,
- which read path each stable format gets,
- how unknown values in status lists are read.

## Consequences

- Good: the first worked studies can change formats without breaking a promise.
- Good: a reader always knows whether a value is recorded, missing, approximated or not interpretable.
- Good: the read promise is sized to what a small team can keep.
- Bad: records written during the first worked studies may stay readable only through a retired provisional format.
- Bad: preserved tooling decays too, so a read path can expire and must be checked.
- Bad: external teams get no stable format until the first worked studies finish.

## Confirmation

Not enforced. Planned checks:
- A fixture set holds records of every stable version. CI reads them through their documented read path.
- A migration fixture that drops a field produces a loss record, and the report shows it.
- A record with a missing field is reported as unknown, never as a default.

Until then, review catches a provisional record rewritten in place and a reader that fills in a missing value. The maintainer checks the read path before any format is declared stable.

## Revisit trigger

- Both first worked studies finish, and the compatibility policy is drafted.
- A documented read path stops working.
- An external team needs a stable format before the first worked studies finish.

## Sources

- [Kubernetes deprecation policy](https://kubernetes.io/docs/reference/using-api/deprecation-policy/) (official documentation): the API server "must remain capable of decoding/converting previously persisted data from storage" after an old version stops being served. This is the model for a read path that outlives write support. This ADR goes further and never rewrites stored records, because a rewrite would change their integrity digests.
- [Reference Model for an Open Archival Information System, CCSDS 650.0-M-3](https://ccsds.org/Pubs/650x0m3.pdf) (CCSDS recommended practice, December 2024): long-term preservation keeps information "Independently Understandable by a Designated Community, and with evidence supporting its Authenticity", and digital migration is one way to do it. This is why reading and interpretation are a planned path with recorded loss, and why native support is not promised.
