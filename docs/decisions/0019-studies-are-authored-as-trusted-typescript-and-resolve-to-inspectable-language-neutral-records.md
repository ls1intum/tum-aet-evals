# ADR 0019: Studies are authored as trusted TypeScript and resolve to inspectable, language-neutral records

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0005](0005-definitions-and-records-are-schema-validated-files.md), [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md), [ADR 0009](0009-routine-changes-need-one-maintainer-and-lasting-commitments-an-independent-second-review.md), [ADR 0010](0010-formats-are-provisional-during-the-first-worked-studies-and-stable-formats-keep-a-read-path.md), [ADR 0011](0011-every-record-has-an-integrity-digest-and-cases-and-definitions-an-identity-digest.md)

## Context

[ADR 0005](0005-definitions-and-records-are-schema-validated-files.md) commits to "No execution to know a definition." Its candidates name "YAML for authored definitions". It rejected a code-first definition language because "it fixes the core language now, and knowing a definition means executing it." Its first revisit trigger is "Most teams author through code and wrap every definition behind an extension interface."

The two worked studies press on that choice:
- **A running application that improves through release comparisons and production feedback** compares a production baseline with several candidates. The same study runs as a cheap check on every pull request and as a full release comparison on its host.
- **An expert-rating study of generated material, with a benchmark** shares one evaluator set across several benchmark studies and expands grids of models, prompts and benchmarks.

Written as data, each candidate and each mode is copied and edited by hand. Matrices and modes then need their own constructs inside YAML, which is a small configuration language that every reader must implement.

Tools that configure in TypeScript show another way. Cloudflare's `cf` evaluates a TypeScript module into one complete configuration per mode. The AWS CDK runs a program that writes a template and caches lookups in a committed file.

Executing code to know a definition has known dangers:
- **Nondeterminism.** The clock, random numbers, locale and iteration order change the output.
- **Hidden inputs.** Environment variables, network calls and stray files change the output without a trace.
- **Secrets.** Code that runs where credentials live can read them.
- **Review.** The source diff no longer shows what changed in meaning.

Mature tools state that evaluation has no side effects, and few of them enforce it.

## Decision drivers

- Authors script repeated shapes, matrices and modes in the language the team writes, with types an editor and an agent can check.
- What runs is what reviewers approved, and it is fixed before the run, as [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md) requires.
- Any language reads a definition without running Node.
- Moving a helper never changes a study's identity.
- No user code runs where it can read a secret it did not declare.
- Nondeterminism is caught before any evidence depends on it.

## Considered options

1. **TypeScript sources evaluated in a recorded configuration phase into committed, resolved records.** Real scripting, and records stay data. We build and maintain the phase and its restrictions. Reviewers read the resolved diff as well as the source diff. Determinism is detected, never guaranteed. Python and R authors need Node or the data path. More code runs in pull request jobs, which is acceptable only because those jobs hold no secrets.
2. **TypeScript evaluated at run time,** as several evaluation tools do. There is no extra step. Nothing is fixed before the run, and what runs can differ from what was reviewed. This breaks ADR 0006.
3. **Data-only sources,** YAML or JSON with a published schema. Nothing executes, and any language can write them. Every candidate and mode is written out, and matrices and modes need constructs with their own semantics inside YAML.
4. **Pure serializable helpers.** TypeScript helpers only build plain objects, with no context, no functions and no generated matrices. The source stays close to what runs. Modes need copying, and grids are written out by hand.
5. **A hermetic configuration language,** such as Starlark, Pkl or CUE. Determinism comes by construction, and evaluating untrusted code is safe. Every author learns a second language and toolchain, an interpreter joins the supply chain, and the team's TypeScript code and types cannot be reused.
6. **A fully hermetic TypeScript runtime,** such as an isolate without input or output. It gives real hermeticity in the team's language. It breaks imports of ordinary packages and application types, at a large build cost.

## Decision

Option 1. This refines three rules of ADR 0005 for authored sources and leaves ADR 0005's status unchanged. Hand-written YAML or JSON (option 3) stays an equal source on the same pipeline. Option 5 is the fallback if a spike or a worked study shows that nondeterminism slips past detection.

### Status of this decision

- **This is a lasting commitment** under [ADR 0009](0009-routine-changes-need-one-maintainer-and-lasting-commitments-an-independent-second-review.md). It needs an independent second review. Proposing it now opens that review. Acceptance waits for both worked studies.
- **The mechanics and the public API stay provisional** until both worked studies have pressure-tested them. This covers helper names, file and command names, the exact members of the context, which environment variables the configuration phase sets, how many evaluations it compares, the loader, error codes, the layout of resolved records and the format of provenance. Under [ADR 0010](0010-formats-are-provisional-during-the-first-worked-studies-and-stable-formats-keep-a-read-path.md), changing them until then is routine.

### What this refines in ADR 0005

ADR 0005 keeps its status. This ADR refines three of its rules, for authored sources only:
- **"No execution to know a definition."** Refined: a resolved record is known without executing user code. A source may execute only in the configuration phase below.
- **"YAML for authored definitions"** in the candidates. Refined: TypeScript and hand-written YAML or JSON are equal sources.
- **The rejection of option 2,** "A code-first definition language, such as decorated functions." Refined: code-first authoring is allowed, because its result is data that any language reads.

These refinements invoke ADR 0005's revisit trigger, "Most teams author through code". **Records stay data.** The other commitments of ADR 0005 stand, including published schemas, no hand-written digests, true versions, and notebooks and SDKs that are never the source of truth.

### Authoring

- A **study source** is TypeScript. It may use helpers, factories, imports of shared definitions, mode-specific selection, generated comparison matrices and typed plugin options.
- Hand-written YAML or JSON is an equal source. It passes through the same validation and yields the same resolved records.
- A matrix expands into configurations whose IDs come from axis values, never from positions. Duplicate IDs are errors.

### The configuration phase

A recorded **configuration phase** evaluates each source into **resolved records**: language-neutral, schema-validated records, one per mode, plus a **lock** of resolved references and lookups.

- **Inputs come only through an explicit context:**
  - the mode,
  - symbolic git references, such as the commit under evaluation or a declared reference by name. Planning pins the full commit,
  - declared files, each logged with its digest,
  - lookups served from the committed lock. A lookup the lock cannot answer stops evaluation, and a separate trusted step updates the lock,
  - locator and secret names, never their values.
- **The phase runs with no secrets, no network and no environment.** At most a minimal locale and time zone are set, for example only `TZ` and `LANG`. It makes no calls to models, the application or jobs.
- **Each source is evaluated more than once,** for example twice. The results are compared with each other and with the committed records. Any difference is an error.
- **Runtime permission flags are a seat belt for trusted code.** They never count as a boundary. The empty environment and the absence of secrets are the guarantees.

### The definition

- **The committed resolved records are the definition.** CI evaluates the sources again and requires the same records.
- **Plan, run, assess, analyse, report and every other reader use only the resolved records and the lock.** They never evaluate a source.
- A resolved record edited by hand fails the check.

### Functions

- **A function appears in a definition only by reference:** module, export, declared version and code digest.
- It runs in a later stage under declared isolation: a case selector at planning, a scorer at assessment.
- **An inline function is an error.**
- A function kept next to a study has no credentials and no network. Credentialed scoring goes through the extensions of [ADR 0020](0020-applications-and-the-framework-meet-through-narrow-extension-capabilities.md).

### Modes

- A **mode** is a named resolution of one study, such as a pull request check or a release run. A study declares which modes produce evidence.
- **A mode may change only members outside the invariant core.**
- The **invariant core** is a named identity projection under [ADR 0011](0011-every-record-has-an-integrity-digest-and-cases-and-definitions-an-identity-digest.md).
  - **It includes** dataset identity, measures, evaluators, rubrics, judges, analyses, gates, margins and configuration identity, including the real adapter.
  - **It excludes** locators, the host, concurrency, timeouts, the budget and declared subsets.
- Its digest must match across all modes of a study. A mismatch is an error.
- **Adapters.** A mode may swap the real adapter only for a fake or smoke adapter. Its outputs are labelled smoke and are never used as evidence, and the invariant core is still computed with the real adapter. Any other adapter change is a configuration change, with materiality "configuration" under ADR 0020, and it changes the invariant core.
- A declared subset comes from the same dataset.

### Identity and secrets

- **Identity comes from resolved content, never from source text.** Moving or reformatting a helper leaves identity unchanged. Authoring facts, such as the entry file, the input log and the framework version, sit next to the record and outside identity.
- **No user or third-party code runs under a process or operating-system user that can read secrets it did not declare.** This covers the configuration phase, selectors, scorers and plugins.
- A secret reaches only the process that declared it, when that process runs, assesses or analyses.

## Consequences

- Good: matrices, modes and shared evaluator sets are written once, with types, and reviewed as a full resolved diff.
- Good: Python, R and any other reader use the records without Node.
- Good: a mode cannot quietly change what a study measures.
- Good: a refactor of helpers leaves every digest unchanged.
- Bad: we build and maintain the configuration phase, the repeated evaluation and the check.
- Bad: reviewers must read the resolved diff. A small source change can expand into a large one.
- Bad: determinism is detected, never guaranteed. An unusual clock source can slip past until another machine evaluates again.
- Bad: a malicious plugin factory can corrupt a resolved record. The reviewed resolved diff is the backstop.
- Bad: two source formats must stay equivalent.

## Confirmation

Not enforced. Planned checks:
- CI evaluates every source again and fails when the result differs from the committed resolved records.
- A fixture source that reads the environment, the clock, the network or an undeclared lookup fails evaluation.
- A fixture whose modes differ in a member of the invariant core fails.
- A fixture with an inline function fails.
- A spike resolves both worked studies on two machines, in two locales and time zones, twice each, and requires identical bytes.

Until then, pull request review reads the resolved diff next to every source diff.

## Revisit trigger

- Nondeterminism reaches a decision and could be neither blocked nor detected. Then the invariant core moves to a hermetic configuration language.
- Reviewers routinely approve source diffs without reading the resolved diff.
- Most authors use the data path, so the configuration phase does not pay for itself.
- A hermetic TypeScript runtime appears that keeps ordinary imports working.

## Sources

- [Cloudflare, programmatic configuration with `cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) (official documentation): the module "can use imports, functions, environment variables, and asynchronous values", and must "return one complete configuration for each mode". This is the model for one resolved record per mode. Its ambient environment and asynchronous values are what this ADR removes from the configuration phase.
- [AWS CDK, context values](https://docs.aws.amazon.com/cdk/v2/guide/context.html) (official documentation): lookups are cached in a context file that "must be committed", and a missing value makes the tool query, store it and run the app again. This is why lookups are served from a committed lock and updated by a separate trusted step.
- [Node.js, permissions](https://nodejs.org/api/permissions.html) (official documentation): the permission model is a "seat belt" that "does not protect against malicious code". This is why permission flags never count as isolation, and why the configuration phase holds no secrets at all.
