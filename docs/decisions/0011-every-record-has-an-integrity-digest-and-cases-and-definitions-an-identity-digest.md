# ADR 0011: Every record has an integrity digest of its stored bytes, and cases and definitions also have an identity digest of a declared projection

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0002](0002-evaluation-records-live-with-their-application.md), [ADR 0005](0005-definitions-and-records-are-schema-validated-files.md), [ADR 0010](0010-formats-are-provisional-during-the-first-worked-studies-and-stable-formats-keep-a-read-path.md)

## Context

[ADR 0001](0001-a-study-organizes-the-inquiry.md) cites every record by a digest of its content. It says a case's identity ignores the case's ID and the file it is written in. [ADR 0005](0005-definitions-and-records-are-schema-validated-files.md) requires independent implementations to agree on every digest, and it lists RFC 8785 with Unicode normalization as a candidate. Neither ADR fixes the mechanics, and every record kept from now on depends on them.

The open questions break real cases:
- **Two jobs for one digest.** A reference has to prove that the bytes it points to are unchanged. A comparison has to know whether two cases are the same case after a move, a reformat or a format upgrade. One digest cannot do both jobs.
- **Rescoring.** Rescoring a saved answer under a new rubric is a new assessment, or a new annotation, of the same answer. If the score were written into the answer, every citation of the answer would break.
- **Evaluators that read data.** A scorer may read an index built from the application's corpus, which is rebuilt every night. Its code is unchanged, and its scores still change. An identity that covers only code hides that change.
- **Authored and resolved definitions.** Authors may write a study in code that resolves into a language-neutral resolved record (the proposed ADR 0019). Moving a helper between source files must not change what the resolved record means.
- **Normalization.** Unicode normalization changes evidence. NFC rewrites U+2126 OHM SIGN to U+03A9. NFKC rewrites µ (U+00B5) to μ (U+03BC) and m² to m2.
- **Parsers.** Plain JSON parsers silently keep the last of two duplicate keys, strip a leading byte order mark, and merge the IDs 2^53 and 2^53+1 into one number. Two YAML parsers read `no`, `1e3` or a date differently.
- **Restricted content.** A plain digest of short personal text can reveal the text, as [ADR 0002](0002-evaluation-records-live-with-their-application.md) notes.

## Decision drivers

- Two implementations in different languages produce the same digests from published vectors alone.
- Stored evidence is never transformed in order to be hashed.
- A comment, a reordered key or a moved file never changes identity. A changed meaning always does.
- An old digest stays checkable after every schema change and every profile change.
- No custom scheme where a standard one is enough.

## Considered options

1. **Two digests: the stored bytes for integrity, and RFC 8785 over a declared projection for identity, with no normalization.** It uses standard parts only. The work is in the projections.
2. **One digest: RFC 8785 with NFC over the whole record.** There is one number per record. It changes evidence and depends on the runtime's Unicode version. A move or a format upgrade changes identity.
3. **One digest of the raw bytes.** It is trivial to specify. A reformatted case becomes a different case, and "versions must be true" fires on whitespace.
4. **Authored definitions in JSON or TOML only.** There is no YAML ambiguity. Files are harder to write by hand. This stays the fallback if the YAML subset fails in two implementations.

## Decision

Option 1.

**Decided here:** the two digests and what each is for, which records have an identity, what an evaluator's identity covers, the rescoring rule, no normalization, and keyed safe references. **Provisional:** the parse rules, the YAML subset, the member list of each projection, the manifest form, the algorithm and the digest string. Together they form the **digest profile**. It stays at version 0 until both first worked studies have tested it ([ADR 0010](0010-formats-are-provisional-during-the-first-worked-studies-and-stable-formats-keep-a-read-path.md)).

### Integrity: every record, every file

- **The integrity digest covers the bytes as stored,** with no parsing or canonicalization. Every exact reference carries it. Resolving a reference checks it before any upgrade on read.
- **An append-only file,** such as a run ledger, has an integrity digest for each line, and one for the whole file once it is closed.
- **A file tree,** such as an evaluator's code, is digested through a manifest. The manifest maps the relative path of each regular file to the integrity digest of its bytes. Links, file modes and directories do not enter. Absolute paths, `..` segments and paths that collide on a case-insensitive file system are errors. The manifest digest is both the integrity and the identity digest of the tree.
- **Restricted content is never cited by a plain digest.** It is cited by the safe reference of ADR 0002, made with a keyed one-way function such as an HMAC. The key is held in the approved store and never in the repository. The proposed default is one key per pseudonymisation domain. This narrows an open item of ADR 0002 and takes effect only after institutional data protection review agrees. The record that stores the content keeps its own integrity digest, restricted along with the content.

### Identity: only where it is needed

- **Which records have one.** Cases, configuration identity, and definitions under "versions must be true" have an identity digest. Definitions include evaluators, criteria, rubrics, datasets, a benchmark's protocol, environment definitions and resolved records. Records that tools write and never rewrite, such as runs, outputs, assessments, annotations and ledger lines, have only an integrity digest.
- **Canonical form.** The identity projection of the parsed value is serialized with RFC 8785, and that form is hashed.
- **Each record type declares its identity projection,** with a version. A record type may also declare further named projections for a narrower purpose, each with its own version and digest. The record's identity digest always uses its own identity projection. A projection lists included members, which always contain the record type and its major version, and known excluded members, such as the ID, notes and version labels. Any other member is an error. Set-like arrays declare a sort key. All other arrays, such as the turns of a conversation, keep their order. A cited part enters as its identity digest if it has one, and otherwise its integrity digest. Nothing is trimmed, defaulted or normalized.
- **A new record type, or a new named projection, adds its projection** with published vectors before its first digest under it is recorded. A record type without a declared projection has only an integrity digest.
- **A resolved record excludes authoring metadata from identity.** Authoring metadata says how the resolved record was produced: the source files, how they were loaded, the inputs read while resolving, the resolving tool's version, and the map from values back to sources. Two sources that resolve to the same content have the same identity. Authoring metadata keeps its integrity digests for review.
- **An evaluator's identity covers what can change its scores.** That is its code tree, its runtime, such as the interpreter version and the dependency lock or image digest, its rubric and judge prompt and requested judge identity where it has them, and the data files it reads. Data that changes between uses, such as a rebuilt index, enters as the digest of the snapshot the evaluator read. The run records that snapshot. This applies ADR 0001's evaluator version.
- **Comparison.** Digests of a projection are compared only under the same projection and projection version, after both records are upgraded on read. Digests under different projection versions are reported as not comparable, unless a published mapping bridges them. References to a case carry both digests. Resolution checks the integrity digest. Comparability, pooling and ADR 0001's method-change label use the identity digest. An upgrade that leaves the identity digest unchanged is a format-only change, as ADR 0010 uses the term.

### Rescoring

- A score cites the output it judges by integrity digest, and its rubric or evaluator by identity digest. A rescore writes a new assessment whose scores cite the same output and a different rubric or evaluator. Annotations follow the same rule. The output is never edited.
- **A rescore of an evaluator that reads data is possible only with that data's recorded snapshot.** If the snapshot is not available, the rescore stops with the reason, as ADR 0002 requires. Scoring with other data is a different evaluator identity, which ADR 0001 treats as a method change.

### Parse rules and the YAML subset (provisional)

RFC 8785 assumes valid I-JSON and leaves parsing to the caller. The version 0 rules reject input and never change text:
- UTF-8 only, with no byte order mark.
- Duplicate member names after unescaping, lone surrogates, noncharacters, NaN and infinities are errors.
- A number whose magnitude is 2^53 or more is an error. Identifiers, counters and other values that can reach it are strings. This is the one home of the safe-integer rule that ADR 0010 cites.
- Content that breaks these rules, such as a raw provider response, is stored as bytes and cited by its integrity digest.
- **Authored YAML** uses a strict YAML 1.2 subset. It has no anchors, aliases, tags, merge keys, duplicate keys or non-scalar keys. A plain scalar is lower-case `null`, `true` or `false`, a plain decimal number in the safe range, or text that starts with an ASCII letter and that YAML 1.1 would not read as a boolean or a special number. Anything else is quoted. The validator checks these rules on the parser's events, before any schema assigns types.

The exact grammar and the vectors live in the profile's reference documentation.

### No normalization

Text is hashed as stored. The validator warns about authored text that is not in NFC, and about member names that become equal after NFC, so authors can fix the text before a digest is recorded. The warning never affects a digest. A field whose identity must ignore a Unicode or whitespace difference needs a named, versioned rule inside a projection. That rule takes an ADR, and it never changes stored bytes.

### Freezing

- Version 0 of the profile may change as a routine change under [ADR 0009](0009-routine-changes-need-one-maintainer-and-lasting-commitments-an-independent-second-review.md).
- It is frozen as version 1 only after both first worked studies have run their real records through two independent implementations with no disagreement. Freezing it, and every later change to a projection, is a lasting commitment under ADR 0009, because it changes which records ADR 0001 treats as the same.
- The proposed algorithm is SHA-256. The digest names its algorithm. The profile version and the projection version are recorded next to the digest.
- Production code uses a maintained RFC 8785 library behind the strict parser. Two small reference implementations stay in the test suite as oracles.

This refines ADR 0001's single "digest of its content" into the two digests above. It does not adopt ADR 0005's normalization candidate.

## Consequences

- Good: a second implementation needs only RFC 8785, the parse rules, the projections and the vectors.
- Good: comments, key order, moves and refactored sources never change identity, and hashing never alters captured evidence.
- Good: a rescore never touches the answer, so every earlier citation stays valid.
- Good: a scorer whose data changed is visible as a different evaluator.
- Bad: two digests for cases and definitions are more to explain.
- Bad: text that differs only in Unicode normalization gets different identity digests. The validator warns and does not fix the text.
- Bad: a rescore is impossible when an evaluator's data snapshot was not kept.
- Bad: projection vectors pile up and are kept forever, because old digests must stay checkable.

## Confirmation

Not enforced. Planned checks:
- **Vectors.** Published vectors cover the RFC 8785 samples, key order with characters outside the Basic Multilingual Plane, ordered turns, null and absent, NFC and NFD, integers at 2^53, surrogates, byte order marks, duplicates, the YAML pitfalls, manifests, ledger lines, set-like arrays and cited parts. Two implementations in different languages pass them.
- **Moves.** A case moved, renamed and reformatted keeps its identity digest and gets a new integrity digest. A resolved record produced from rearranged sources keeps its identity digest.
- **Evaluator data.** An evaluator fixture whose data file changes gets a new identity digest. A rescore without the recorded snapshot stops with its reason.
- **Rescoring.** A stored output keeps its integrity digest after two assessments under different rubric versions cite it.
- **Restricted content.** A fixture marked restricted is cited by a safe reference, and the validator rejects a plain digest in its place.

Until these run in CI, the maintainer checks the digests of both worked studies in two implementations by hand. Review catches a new record type without a projection.

## Revisit trigger

- Two implementations cannot agree on the YAML subset from the vectors alone. Authored files then move to JSON or TOML.
- A worked study needs a field whose identity must ignore a Unicode or whitespace difference.
- A worked study needs a digest over content the profile cannot express.
- SHA-256 is no longer considered collision resistant.

## Sources

- [RFC 8785, JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785) (informational RFC): Section 3.1 requires I-JSON input and says that all components "MUST preserve Unicode string data" as is. Section 5 leaves it to the receiver to parse the data and verify that it is I-JSON. This is why the identity digest uses RFC 8785 with no normalization, and why the parse rules are separate.
- [RFC 7493, The I-JSON Message Format](https://www.rfc-editor.org/rfc/rfc7493) (proposed standard): it forbids unpaired surrogates and noncharacters, treats names as duplicates "after processing any escaped characters", and recommends strings for integers beyond 2^53. These are the parse rules.
- [YAML 1.2.2](https://yaml.org/spec/1.2.2/) (official specification): its core schema reads `no` as a string, while YAML 1.1 reads it as false. This is why the subset quotes anything YAML 1.1 would type.
