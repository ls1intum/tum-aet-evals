# ADR 0020: Applications and the framework meet through narrow extension capabilities

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0004](0004-one-default-workflow-that-other-tools-join.md), [ADR 0005](0005-definitions-and-records-are-schema-validated-files.md), [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md), [ADR 0010](0010-formats-are-provisional-during-the-first-worked-studies-and-stable-formats-keep-a-read-path.md), [ADR 0019](0019-studies-are-authored-as-trusted-typescript-and-resolve-to-inspectable-language-neutral-records.md)

## Context

[ADR 0004](0004-one-default-workflow-that-other-tools-join.md) lists eight extension points and says that an extension declares the isolation and the credentials it needs. [ADR 0005](0005-definitions-and-records-are-schema-validated-files.md) names "extension interfaces as processes that exchange JSON" as a candidate.

Four questions are still open:
- **Who owns what.** An application already has its own client, corpus and domain criteria. The framework must not copy them, and the application must not rebuild a runner.
- **How an extension declares itself.** A reader needs to know what an extension reads, calls and changes before it runs.
- **How extensions combine.** Many tools offer lifecycle hooks and event buses. Their order is hard to state, a hook can change inputs after a plan is fixed, and installing a package can switch code on.
- **Where analyses and case selection live.** ADR 0005 already lets code enter through "declared extension interfaces, such as adapters, evaluators and analysis scripts". ADR 0004's list of extension points has no slot for analysis scripts, and none for code that chooses cases.

The two worked studies show the split. A running application that improves through release comparisons and production feedback keeps its own client and its own scorers. An expert-rating study of generated material, with a benchmark, imports annotations and runs a statistical analysis in another language.

## Decision drivers

- Each side owns what it knows best, and nothing is built twice.
- What an extension can read, call and change is visible before it runs, without running it.
- A change to an extension tells, from its declaration, whether a comparison is a method change.
- The order in which extensions run never changes a score.
- An extension in any language joins the same way.

## Considered options

1. **Narrow capabilities, each declared in a static manifest and run over one process protocol.** We define and maintain the protocol, the manifest schema and a conformance kit. Conveniences such as a message after every run become the caller's own script over the command output.
2. **General lifecycle hooks and an event bus.** Flexible and familiar. Order needs several rules, as in Vite. A hook can change model input or keys, as in Inspect. An observer with network access can leak restricted content.
3. **In-process plugins loaded as objects.** Fast and fully typed. They share the core's memory and credentials, fix the language, and invite merge rules where a later plugin silently overrides an earlier one, as in ESLint.
4. **Entry-point discovery,** where installing a package enables its extensions. No registration step. Installing a package changes what runs, and the study does not show it.

## Decision

Option 1. The public API, the message format, the manifest schema, file names and the definitions of the isolation levels stay **provisional** until both worked studies have pressure-tested them.

### What this refines in ADR 0004

ADR 0004 keeps its status. This ADR refines two of its rules:
- **The list under "Extension points",** from "application adapters" to "archive exporters". It keeps all eight entries and adds analysis methods and case selectors.
- **"An extension declares the isolation and the credentials it needs."** Refined: an extension declares these and more in a static manifest, and the host enforces every declaration.

### Responsibilities

- **The application owns** invocation, its corpus and its domain criteria. It also owns production sampling, as [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md) says.
- **The framework owns** the runner, saved comparisons, the ingestion of judgments and reporting.
- Application code joins as an extension and is never copied into the framework. An application's existing scorers stay its evaluators of record.

### Extension points

- All eight extension points of ADR 0004 stay.
- **Analysis methods** are added. An analysis method reads records by exact reference and writes analysis records with its method, version and inputs.
- **Case selectors** are added. A case selector chooses cases at planning. It runs at the lowest isolation level, with no credentials and no network. Its output, the selected cases and the selector's digest, is recorded in the protocol.
- Production samplers stay with the application.
- Report sections and lookup resolvers stay part of the framework until a second real use appears.

### The manifest

Each extension declares itself in a **static manifest** that discovery reads without running any code. The manifest lists:
- its kind,
- what it reads,
- credentials by name,
- network hosts, none by default,
- its isolation level,
- whether it is deterministic,
- its **materiality**.

It also names its version, the digest of its files and the protocol major it speaks. The host enforces every declaration. An extension never receives an input it did not declare to read, and an undeclared credential is never in its environment.

### Materiality

Materiality gives the default answer to what counts as a method change under [ADR 0001](0001-a-study-organizes-the-inquiry.md). A change the table cannot place is treated as a method change until a maintainer records otherwise.

| Materiality | Typical kinds | A change in its identity |
| --- | --- | --- |
| **Method** | evaluator, analysis method, environment provider, annotation source, an importer that splits combined records | is a method change |
| **Configuration** | real adapter | is part of configuration identity and of what is compared. An undeclared one is an undeclared difference |
| **Selection** | case selector | is a different sample, never pooled without a stated reason |
| **Presentation** | archive exporter, and a report section once one becomes an extension | changes no number |

An environment provider is method, because ADR 0001 counts a changed environment as a method change. An annotation source is method, because it shapes what raters see and how their judgments are recorded. A mode may swap a real adapter only for a fake or smoke adapter, whose outputs are labelled smoke and never used as evidence, as [ADR 0019](0019-studies-are-authored-as-trusted-typescript-and-resolve-to-inspectable-language-neutral-records.md) says.

### One process protocol, no hooks

- Every extension speaks one protocol of JSON messages over standard input and output. The host refuses a protocol major it does not support.
- **There are no general lifecycle hooks and no event bus.**
- **Setup is a named operation, never a hook.** Preparing an environment, such as a sandbox or an initial state, is an operation of an environment provider. Its steps run in a fixed order that the protocol defines, and the ledger records them.
- **Progress events are read-only.** They never change a run.
- **Duplicate IDs are errors.** "Later wins" never applies. Reuse is explicit, and the resolved record of [ADR 0019](0019-studies-are-authored-as-trusted-typescript-and-resolve-to-inspectable-language-neutral-records.md) shows the result in full.
- Evaluators run independently over the same saved outputs, so their order cannot change a score. Analyses run in the order their citations imply.

### Isolation and credentials

- Isolation levels range from a subprocess with only its declared environment to a disposable virtual machine. The run uses the stricter of what the extension asks for and what the study or repository requires, and the ledger records the level used.
- **A function kept next to a study has no credentials.** It runs at the lowest level with no network.
- **Credentialed scoring goes through a manifest extension or the first-party judge.** The host keeps the judge's key and passes it only to that judge's process.

## Consequences

- Good: an application keeps its client and scorers, and the framework adds runs, comparisons and reports around them.
- Good: a reader sees every extension's inputs, credentials, hosts and materiality before anything runs.
- Good: method changes from a new evaluator or analysis are labelled without judgment calls.
- Good: a Python scorer, an R analysis and a TypeScript adapter join the same way.
- Bad: we maintain the protocol, the manifest schema and the conformance kit.
- Bad: process boundaries cost time on every call, and short scorers feel it most.
- Bad: conveniences that hooks give for free, such as notifications, live in the caller's scripts.
- Bad: a second use of a report section or resolver waits until it is real.

## Confirmation

Not enforced. A planned conformance kit runs every extension against fixtures:
- discovery reads every manifest without executing extension code,
- an unknown protocol major is refused,
- two extensions with one ID fail,
- an extension that reads an undeclared input or credential gets nothing,
- an injection string in a case and a fake secret in the environment never reach a record.

Until then, pull request review checks every manifest and its materiality.

## Revisit trigger

- A worked study needs a capability that no extension point can express.
- Process overhead dominates the cost of a run.
- A second real use of a report section, a lookup resolver or a production sampler appears.

## Sources

- [Vite, plugin API](https://vite.dev/guide/api-plugin) (official documentation): plugins are ordered by `enforce`, hooks have their own `order`, and plugins injected inside the `config` hook "will have no effect". This is why extensions have no general hooks and no order that can change a result.
- [Inspect, extension hooks](https://inspect.aisi.org.uk/extensions-hooks.html) (official documentation): a hook registered through an entry point "will be enabled for Inspect users that have this package installed", and hooks may mutate model input and override API keys. This rejects entry-point discovery and hooks that change inputs or credentials.
- [ESLint, configuration files](https://eslint.org/docs/latest/use/configure/configuration-files) (official documentation): matching configuration objects merge "with later objects overriding previous objects". This is why duplicate IDs are errors and "later wins" never applies to evidence.
