# ADR 0005: Definitions and records are language-neutral files validated against published schemas

**Status:** Accepted
**Date:** 2026-12-07
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0002](0002-evaluation-records-live-with-their-application.md)

## Context

People and agents write studies, datasets, criteria, evaluators and adapters. Tools in several languages read the records that runs, assessments and analyses produce, sometimes years later.
[ADR 0001](0001-a-study-organizes-the-inquiry.md) cites every record by digest, so the written form of a record decides whether two implementations agree on its identity.

Four forces pull on that form:
- **Writing by hand.** Contributors make mistakes in configuration files, and many of them are values a checker could reject before anything runs. Nobody types a digest correctly, and declared versions are often not bumped when content changes.
- **Code-first definitions.** They are popular, but they fix the implementation language, and a definition must be executed to be known.
- **Notebooks.** They are a common way to explore, and they rarely run again with the same results.
- **Change over time.** If a schema change rewrites stored records, every digest and every reference to them breaks.

Existing standards each cover one slice, such as provenance relations, packaging or dataset metadata. None covers a study, a protocol or the state of trials.

## Decision drivers

- A quick check grows into a registered study by adding to the same definitions, not by rewriting them.
- People and agents write the same definitions, and mistakes are found before a run.
- Nobody types a digest, and every exact reference is still recorded.
- Two implementations in different languages agree on every digest.
- The implementation language and the formats can be chosen on evidence, after the first worked studies.

## Considered options

1. **Language-neutral, readable files with published schemas, where code enters only through declared extension interfaces.** Definitions review like code and any language can read the records. It costs a schema per record type and rules for evolving them.
2. **A code-first definition language, such as decorated functions.** It is familiar to programmers. It fixes the core language now, and knowing a definition means executing it.
3. **An SDK that writes into a database as the source of truth.** It suits teams with a service. It needs a service, and definitions leave normal code review.
4. **Notebooks as the study.** They are the lowest barrier for exploration. Hidden state and missing dependencies make them rarely reproducible.
5. **An existing standard as the record format.** It brings interoperability. The core would live in extension fields, and the standard's release pace would set ours.

## Decision

Option 1. The commitments below are stable. The formats and mechanics under "Candidates" are tested on the first worked studies before any becomes a rule.

### Stable commitments

- **Readable files.** Definitions and records are text files that a person can read and diff, in a data format that does not depend on the implementation language. Opaque content, such as images, audio or archives, is stored as content and cited by digest.
- **Published schemas.** Each file names its record type and schema version. Every schema is published, and every definition is validated before a run.
- **No execution to know a definition.** Code enters only through declared extension interfaces, such as adapters, evaluators and analysis scripts. Each has an identity made of its declared version and a digest of its files.
- **No hand-written digests.** Definitions cite other records by short reference, such as type, ID and version. The tooling resolves each one to an exact reference and records it. An ambiguous reference is an error, never a guess.
- **Versions must be true.** An evaluator, criterion, rubric or dataset whose content changed while its declared version did not fails validation.
- **Generated, not typed.** The tooling writes the index, the change log, status and resolved references. People supply reasons.
- **Reproducible digests.** Digests are computed so that independent implementations agree, which published test vectors check.
- **Schema changes never rewrite stored records.** Readers upgrade old records when they read them, and a field name is never reused with a new meaning. Erasure of content follows [ADR 0002](0002-evaluation-records-live-with-their-application.md), not this rule.
- **Own the core, map on export.** The framework owns its core records and maps to established standards on export, when a reader needs them.
- **Notebooks and SDKs are not the source of truth.** A notebook may explore, and its results enter as imported records marked as not re-executed. An SDK may later write the same files.

### Candidates

These are the current leading candidates, to be tested before adoption:
- YAML for authored definitions and JSON or JSON Lines for records,
- JSON Schema for the schemas,
- the JSON canonicalization of RFC 8785, with Unicode normalization, for record digests,
- a lock file per study for resolved references,
- extension interfaces as processes that exchange JSON,
- hash-chained run ledgers for tamper evidence,
- W3C PROV meanings for provenance relations.

## Consequences

- Good: definitions review like code, and an agent's change is a readable diff.
- Good: schema errors, false versions and ambiguous references fail before any paid call.
- Good: any language can read and check the records, so the implementation language stays open.
- Good: old records keep their digests through every schema change.
- Bad: teams used to code-first tools must write files or wrap their code behind an extension interface.
- Bad: readers must carry upgrade logic for every old schema version they accept.
- Bad: leaving the formats open delays the first code until the candidates are tested.

## Confirmation

Not enforced. Planned checks:
- Every definition and record validates against its schema in CI.
- Published test vectors give the same digests in two implementations.
- A fixture set of old records keeps its digests after each schema change.
- CI fails when a content digest changed without a version change.

Until then, pull request review checks these rules, starting with the records of the first worked studies.

## Revisit trigger

- Most teams author through code and wrap every definition behind an extension interface.
- A candidate fails its test on a worked study.
- A standard appears that covers studies, protocols and trial states.

## Sources

- [Pimentel et al., a large-scale study about quality and reproducibility of Jupyter notebooks](https://doi.org/10.1109/MSR.2019.00077) (MSR, 2019): of 863,878 attempted executions of valid notebooks, 24.11% ran without errors and 4.03% produced the same results. This keeps notebooks out of the source of truth.
- [Yin et al., an empirical study on configuration errors in commercial and open source systems](https://doi.org/10.1145/2043556.2043572) (SOSP, 2011): 38.1% to 53.7% of parameter mistakes are illegal values that violate a format or rule, which motivates an automatic checker. This is why every definition has a published schema and is validated before a run.
- [RFC 8785, JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785) (informational RFC): a canonical JSON form that independent implementations can hash identically, without Unicode normalization. This makes it the leading candidate for reproducible record digests, with normalization added.
