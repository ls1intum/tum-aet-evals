# ADR 0021: The core and CLI are TypeScript, and proven methods in other languages join through the process protocol

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0004](0004-one-default-workflow-that-other-tools-join.md), [ADR 0005](0005-definitions-and-records-are-schema-validated-files.md), [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md), [ADR 0009](0009-routine-changes-need-one-maintainer-and-lasting-commitments-an-independent-second-review.md), [ADR 0011](0011-every-record-has-an-integrity-digest-and-cases-and-definitions-an-identity-digest.md), [ADR 0019](0019-studies-are-authored-as-trusted-typescript-and-resolve-to-inspectable-language-neutral-records.md), [ADR 0020](0020-applications-and-the-framework-meet-through-narrow-extension-capabilities.md)

## Context

[ADR 0005](0005-definitions-and-records-are-schema-validated-files.md) and [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md) leave the implementation language open until the first worked studies. [ADR 0004](0004-one-default-workflow-that-other-tools-join.md) asks those studies to run end to end, and that needs code.

What decides the language:
- **Who can maintain the core.** The project has one maintainer today. A backup who cannot read the core is no backup.
- **Shared types.** A core in the authoring language checks study sources with the same types that authors see in their editor.
- **Code that must not be rewritten.** Applications under evaluation, their scorers and many statistical methods are written in Python or R. Some are validated, and a rewrite changes their numbers slightly.
- **Authoring.** Under [ADR 0019](0019-studies-are-authored-as-trusted-typescript-and-resolve-to-inspectable-language-neutral-records.md), study sources are TypeScript or hand-written YAML or JSON. Evaluating a TypeScript source needs Node anyway.
- **Extensions.** Under [ADR 0020](0020-applications-and-the-framework-meet-through-narrow-extension-capabilities.md), every extension is a process. Researchers keep writing scorers and analyses in their own language whatever the core is written in.

The risk on the other side is a second runner. Two engines for the same job drift apart, and a small team cannot keep both honest.

## Decision drivers

- Likely contributors can read and maintain the core.
- Authoring and the core share one language, and sound methods stay as they are.
- Each method has one engine, so a reported number has one source.
- Reading saved evidence needs as little installed as possible.
- A reader in a second language can check every record.

## Considered options

1. **A TypeScript core and CLI on Node, with methods in other languages behind the process protocol.** Authoring and the core share one runtime and one set of types. Fewer researchers write TypeScript, its data-analysis ecosystem is weaker, and Python methods pay a process boundary on every call.
2. **A Python-first core.** It is the language of most researchers, application teams and evaluation harnesses. TypeScript authoring would need a second runtime, or authors would lose it and keep only data sources.
3. **Two full implementations.** They prove neutrality. Two runners drift, and one or two maintainers cannot carry both.
4. **Port proven methods into the core language.** One runtime for everything. Each port changes numbers slightly and loses the method's validation history.

## Decision

Option 1, if the spike below passes. Otherwise option 2, in a new ADR.

- **The core and CLI are TypeScript.** The core covers validation, reference resolution and locks, the configuration phase, planning, the runner and its ledger, resume, importers, assessment, comparison and report rendering.
- **Sound Python and statistical methods stay intact.** This includes an application's existing scorers. They join through the process protocol of ADR 0020, and they are not rewritten.
- **One engine per method.** Another implementation of a method is only a **test oracle** on shared fixtures. It never produces a result that a report cites.
- **No duplicate runner.** The framework has one runner, and no other language gets a second one.
- **Results name their engine.** An analysis record cites the implementation and version that computed it.
- **Reading needs no framework.** Records are readable files under [ADR 0005](0005-definitions-and-records-are-schema-validated-files.md), so a person or a program in any language reads them without installing the framework.
- **Running framework commands needs only Node.** Validation, replay, comparison and reports run from a clean checkout with Node plus the pinned runtime of any declared method, such as a locked environment or a container image.
- **Schemas stay the source of truth.** Code types are generated from the published schemas or tested against them.

The public API, package names, distribution channels and command names stay **provisional** until both worked studies have pressure-tested them.

### Spike before acceptance

One slice of the running application's study, built in TypeScript, decides this ADR:
- validation, the lock, planning, a run and a resume with a fake adapter,
- the application's existing Python scorer joined through the process protocol,
- an analysis in another language that writes an analysis record,
- a small reader in a second language that recomputes digests from the published vectors.

It passes when:
- the interruption test of ADR 0006 passes,
- a laptop and CI produce the same protocol digest,
- the second reader reproduces every digest and every validation,
- a report renders from a clean checkout with only Node and the declared method runtimes installed,
- process overhead stays small next to the application and judge calls.

Acceptance waits for the spike and for both worked studies.

### Dissent kept

**Python first.** The strongest case against this ADR is that the applications, their scorers and judges, and most of the interoperability ecosystem are Python. Two findings flip the decision:
- the spike shows that process overhead dominates,
- the backup maintainer or the first consuming team works only in Python.

## Consequences

- Good: authoring and the core share one runtime and one set of types.
- Good: researchers keep their Python and R methods, unchanged and validated.
- Good: every reported number has exactly one engine behind it.
- Good: reading saved evidence needs no framework, and running its commands needs only Node plus any declared method runtime.
- Bad: fewer researchers can work on the core.
- Bad: Python harnesses and scorers join through processes and pay that overhead.
- Bad: the weight given to Python's ecosystem is a judgment until the spike measures the overhead.
- Bad: a language that few contributors read keeps the bus factor at one.

## Confirmation

Not enforced. Planned checks:
- CI runs the second reader over every fixture and fails on any digest or validation mismatch.
- CI fails when generated code types differ from the committed schemas.
- A test oracle's results on shared fixtures are compared with the engine's, and a report that cites an oracle fails validation.

Until then, the spike's pass criteria are checked by hand and recorded.

## Revisit trigger

- The backup maintainer or the first consuming team works only in Python.
- Process overhead dominates the cost of runs.
- An approved host cannot run Node.
- A study needs a harness in process.

## Sources

- [Ajv, JSON Schema](https://ajv.js.org/json-schema.html) (official documentation): "Ajv supports all keywords of JSON Schema draft-2020-12". This removes schema tooling as a reason to prefer Python for the core.
- [Sculley et al., hidden technical debt in machine learning systems](https://papers.nips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) (NeurIPS, 2015): glue code and parallel pipelines are a lasting source of maintenance cost. This is why there is one engine per method and no duplicate runner.
- [Avelino, Passos, Hora and Valente, a novel approach for estimating truck factors](https://doi.org/10.1109/ICPC.2016.7503718) (ICPC, 2016): 65 percent of the 133 studied open-source systems have a truck factor of two or less. This is why the language a backup maintainer can read is a trigger that flips this decision.
