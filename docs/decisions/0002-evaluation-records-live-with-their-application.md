# ADR 0002: Evaluation records live with their application, and restricted evidence is referenced with its handling and availability facts

**Status:** Accepted
**Date:** 2026-12-07
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md)

## Context

The framework must run standalone on infrastructure a team controls, including on premises.
Evaluation records range from small shareable files, such as study definitions, rubrics and conclusions, to large or restricted content, such as conversations with real users, traces, annotators' free text and work by study participants.

Two questions about restricted content are easy to merge and should not be:
- **What was done to the content.** Is it raw, pseudonymised, aggregated, synthetic or anonymised? Does it relate to people? Is it restricted for another reason, such as a licence, a sealed test set or a partner's confidentiality?
- **Who may do what with it.** For which purpose, by whom, for how long, and whether it may be exported or published.

A transformation does not answer the second question. Pseudonymised data can still be personal data, so pseudonymisation alone never authorizes sharing. A claim that data is anonymous needs support.

Content also changes state. Retention periods end, consent can be withdrawn, people can ask for erasure, and hosted platforms retire data. A study must stay readable afterwards, and a reader must be able to tell missing evidence from evidence that never existed.

The rules that decide approved stores, retention, legal bases and anonymisation thresholds belong to each institution and deployment, not to the framework.

## Decision drivers

- One discoverable place per application, and no service required.
- Restricted content stays in systems approved for it, and the framework never needs a raw copy.
- Every action on restricted content is allowed or refused on recorded facts, never on a guess.
- Research designs and access routes differ legitimately, from fully public to strictly controlled.
- Decisions and conclusions stay readable after their inputs expire or are erased.
- Commitments that need validation or institutional agreement stay open until they have it.

## Considered options

For where records live:
1. **Everything in the repository.** This is simple and reviews like code. It leaks restricted content and does not scale.
2. **Shareable records with the application, and restricted content in approved stores, referenced with its facts.** This needs reference resolution, recorded facts and a check that restricted content never leaks.
3. **A required evaluation server or database.** This handles access control and queries. It adds a service to run and secure, and it excludes teams that cannot host it.
4. **A hosted platform.** This is the least setup. It moves restricted content outside approved systems.
5. **One repository per study.** This isolates access per study. It fragments references, shared baselines and CI.

For how restricted content is described:

6. **One data class label,** such as public, internal or restricted. It is simple. It mixes what was done to the content with who may use it, so pseudonymised or licensed content is either over-shared or locked away.
7. **Two separate sets of facts,** one about the content and its transformations and one about permitted access and release. It needs more fields, and it matches how data protection law and research practice treat the two.

## Decision

Option 2 for where records live, and option 7 for how restricted content is described.

### Layout

- Evaluations live with the application that owns them, under one evaluation directory. In a repository that holds several applications, each application has its own directory.
- Each evaluation root has an index of its studies, cited benchmark versions, signal sources and the access routes they use.
- **A benchmark moves into its own repository** when a second application depends on it, when it has its own owners or release cadence, or when its access rules differ from the application's code.
- No repository is created per study.
- A study of a system the team does not own lives with the evaluating team.

### What the content is

Every content record and source of evidence records:
- **Lineage:** its origin and the records it was derived from.
- **Transformations:** each step applied, such as pseudonymisation, redaction, aggregation, synthesis or anonymisation, with its method.
- **Relation to people:** whether it relates to identifiable people.
- **Restriction reasons:** personal, licence, sealed or confidential. More than one may apply.
- **Trust:** whether it comes from users, third parties or the web. Such content is passed to judges and agents as data, never as instructions.

Two rules apply to these facts:
- **Pseudonymisation does not change access.** A pseudonymised record keeps the access facts of its source.
- **An anonymisation claim names its support:** the method, its parameters, the evidence that re-identification is not reasonably likely, and who approved it. Without that, the content is treated as relating to people.

### Who may do what

Every restricted content record and source of evidence records:
- **Purposes:** the purposes it was collected for and the purposes allowed now.
- **Access route,** one of:
  - **approved restricted storage,** the default for personal or confidential content,
  - **reviewer access** limited to a named purpose and a time window,
  - **controlled access on request,** through a named process,
  - **public release after review,** which may be mixed: public parts with restricted parts listed and their access route stated.
- **Actions allowed:** inspect, annotate, derive, export, send to an external service such as a hosted model or judge, and publish.

**Derived records.** A derived record, such as a regression case built from a production conversation, starts with the narrowest purposes and access of its sources and cites them. Only a recorded review or a supported anonymisation changes that, and it is cited, never implied.

**Refusals.** The framework refuses its own operations that the recorded facts do not allow, and it records who acted. Identity and access control stay with the approved store.

### Storage and references

- The repository holds definitions, criteria, rubrics, dataset manifests, comparisons, conclusions and decision records. Content records are committed only when their facts allow it.
- Each repository declares the most restricted content it may hold. A check before commit and in CI refuses anything beyond that.
- Restricted content stays in approved stores. A study references it by logical ID, version and access facts. No store path is committed, and the framework never copies restricted content into the repository, logs or reports.
- **Safe references:** a reference to restricted content must not reveal the content. How such references are formed is chosen with institutional review. A plain digest of short personal text can reveal it, so that is not the default.
- An import records which export it read and its digest, under the facts of its source. Whether the export itself is kept in full or minimized follows the same open question as raw transcripts.

### Availability

- **Explicit states.** Each content record has an availability history that holds no personal content. Its states are available, access restricted, expired, withdrawn, erasure requested, erased, retained under a documented exemption, and unknown. Missing evidence is always one of these states, never a silent gap. An anonymised derivative is a new record with its own facts.
- **Withdrawal and erasure are different events.** Withdrawal of consent stops further processing on that basis. Whether it leads to erasure is a recorded decision.
- **Snapshots:** a conclusion or decision record embeds the numbers it relied on, as aggregates, so it stays readable after its inputs become unavailable. A snapshot carries the narrowest access of what it embeds, and it flags small groups.
- **Refusal to rescore:** a rescore stops, giving the reason from the availability history, when its inputs or the state it needs are not available.

### Not decided here

These need validation and institutional agreement before they become rules:
- approved stores and external services,
- retention periods, legal bases and the purpose vocabulary,
- how safe references are formed, for example with salted or keyed digests,
- whether raw transcripts are kept unchanged or minimized,
- how erasure reaches backups and archives,
- anonymisation methods and thresholds,
- where a group-wide index lives.

## Consequences

- Good: no required service, and evaluations are found where the application is.
- Good: pseudonymised, licensed and sealed content can each be handled correctly instead of under one label.
- Good: controlled and mixed releases are normal routes, not exceptions.
- Good: expiry and erasure show up in every study that cites the content, and old conclusions still render.
- Bad: a fresh clone without access to the stores can read conclusions but cannot rescore.
- Bad: the tooling must guarantee that restricted content never leaves its store. A mistake is a data incident.
- Bad: more facts to record per source. Templates and importers must fill most of them.
- Bad: several important rules wait for institutional answers, so early studies must be reviewed by hand.

## Confirmation

Not enforced. Planned checks:
- **Repository check** before commit and in CI. It fails when a committed record exceeds the repository's declared limit, when a definition contains a store path, or when a secret scan matches.
- **Erasure test.** All personal content in a fixture study is marked erased. Conclusions still render from snapshots, the report shows the availability states, and a rescore stops with the recorded reason.
- **Derivation test.** A case derived from personal content without a review or a supported anonymisation cannot be committed or exported.

Until then, pull request review checks these rules, starting with the records of the first worked studies.

## Revisit trigger

- A worked study cannot keep its shareable records with its application.
- Queries across studies become routine. An index is then built from the records, never as their source of truth.
- Institutional answers arrive for the items under "Not decided here".

## Sources

- [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj) (Regulation (EU) 2016/679): pseudonymised data that could be attributed to a person with additional information should be considered information on an identifiable person (Recital 26). Withdrawal of consent does not affect the lawfulness of earlier processing (Art. 7(3)), and erasure on withdrawal applies where no other legal ground remains (Art. 17(1)(b)). Research needs safeguards such as data minimisation and pseudonymisation (Art. 89(1)). This separates transformation from access, and withdrawal from erasure.
- [FAIR Guiding Principles](https://doi.org/10.1038/sdata.2016.18) (Scientific Data, 2016): metadata stay accessible even when the data are no longer available. This is why availability states and snapshots outlive the content they describe.
