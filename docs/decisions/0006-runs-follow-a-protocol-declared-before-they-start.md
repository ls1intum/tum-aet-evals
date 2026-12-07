# ADR 0006: Runs follow a protocol declared before they start, with the same records locally, in CI, on a schedule and by import

**Status:** Accepted
**Date:** 2026-12-07
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0002](0002-evaluation-records-live-with-their-application.md), [ADR 0004](0004-one-default-workflow-that-other-tools-join.md), [ADR 0005](0005-definitions-and-records-are-schema-validated-files.md)

## Context

Evaluations run on laptops, in CI and as scheduled jobs next to a deployment, sometimes on premises with restricted data. Many are run by other tools and only imported. Some studies have no runs, only annotations or outcomes.

Runs differ in design:
- A fixed benchmark lists every trial in advance.
- An adaptive design admits follow-up trials from results, under rules declared in advance.
- Exploration changes the plan after looking at results.

An agent or a simulated user acts in an environment, such as a sandbox, a database state or a user simulator, and that environment changes results as much as the application does.

Runs cost money and time. They fail partway, get interrupted and get cut short on purpose. Hosted models retire mid-study. Generated code and agent actions can reach the host or a live system. Annotations can arrive weeks after the outputs.

Results become hard to trust when nobody can tell a deliberate subset from an interrupted run, a failure from a missing result, an agent that hit its step limit from a crash, or a planned follow-up from one added after looking. An early or partial result is easily read as a final conclusion.

## Decision drivers

- A study means the same thing locally, in CI, on a schedule or through import.
- No always-on service is required, and no application routes its traffic through the framework.
- Scope, environment, isolation and budget are visible before anything is spent.
- Fixed, adaptive and exploratory work are all allowed, and each is visible as what it is.
- Every trial's state is derived from the records, and nothing is silently skipped.
- Cheap checks run often, and expensive runs run when they are worth it.
- The language, runner and host stack can be chosen later, on evidence.

## Considered options

1. **One set of commands over a protocol declared before the run and an append-only run record, with the executor behind a narrow interface.** We maintain the protocol and the run record.
2. **An always-on evaluation service with its own scheduler.** This handles queues and dashboards. It must be hosted, secured and owned, and it duplicates CI schedules.
3. **An existing runner as the core, such as Inspect.** It has mature execution, retries and sandboxes. It does not record why a trial was admitted, and the core would follow its release pace. It stays a strong candidate executor and import source.
4. **Evaluations triggered from inside the application.** This is easy for operators. It mixes evaluation traffic into production data and couples the application to the framework.

## Decision

Option 1.

### Same semantics everywhere

- Study, run, trial and assessment mean the same thing whether a run happens locally, in CI, on a schedule or comes from an import.
- The framework reaches an application through an adapter, or imports results another tool produced. It adds no code to the application's normal path.
- Code that samples production traffic belongs to the application, and its output enters as a signal source.

### Protocol before the run

A run starts from a protocol that is fixed before the first call. Changing it creates a new protocol. It covers:
- the cases and the application configurations, with one run per configuration,
- the **environment:** user simulator, sandbox, initial state, tool mocks and documents supplied by cases, the same for every configuration unless a difference is declared,
- **isolation:** sandboxed, mocked or live. A live trial against a real external system needs a recorded reason,
- model call settings and the number of repeats per case,
- **budget:** calls, tokens, cost and time, including limits per trial for agents,
- stopping and retry rules,
- for an adaptive design, its admission rules.

Before anything is spent, a preview shows the scope, the trial counts, the budget and a cost estimate with its basis.

### Three kinds of design

- **Fixed:** every trial is listed in advance.
- **Adaptive:** a follow-up trial is admitted by a declared rule. The admission is recorded before the trial starts, with the rule, the results that triggered it and whether the rule was declared in advance.
- **Exploratory:** a change made after seeing results creates a new protocol marked exploratory, which lists the results seen.

### Trial states

- **Pending.**
- **Completed,** with an end reason: natural end, a limit reached (and which), ended by the user or simulator, abstained, or refused by the provider. A limit reached inside a trial is part of the trial's behaviour, never a failure.
- **Failed,** with a class: infrastructure, application or invalid configuration. Every attempt is kept.
- **Not run,** with a reason: budget, stopped, out of scope or model retired.

A planned or admitted trial without a state in a closed run is a validation error. A **deliberate subset** declares its selection, so unselected cases are out of scope, not missing. An **interrupted run** shows its pending and not-run trials. A resumed run never repeats a finished trial. Where an application call might repeat after a crash, the adapter receives an idempotency key and the report counts possible repeats.

### Imported, human-only and late evidence

- An imported run records that its protocol was not fixed by the framework, cites any external plan, and states how the source identified trials and how far it detects failures. When failures cannot be detected per trial, failure counts are shown as unknown, never as zero.
- An annotation collection that follows a plan fixes its assignment, rubric and instructions before the first annotation. An iterative codebook versions each change instead.
- Assessments, annotations and outcomes that arrive after a run closes keep their received date. Reports state the evidence cutoff.

### Cadence and cost

- **By default, checks on pull requests are cheap and bounded:** deterministic checks, replay of saved evidence and small fixed samples.
- **Broader paid runs** happen on relevant changes, on deliberate triggers, on a schedule or before a release. Each has a budget and a scope.
- Skipped and not-run work is always visible, with its reason.
- An interim result, from a partial run or an early look, is labelled interim. A finding or conclusion that cites it carries the label, and it never becomes a final conclusion about quality.
- Recurring runs name an owner role and a maximum age for their results. A result older than that is shown as stale.

### Command exit states

Commands tell apart these exit states: done, a declared gate not met, invalid definitions, incomplete and resumable, an environment problem, and refused by recorded facts. CI and agents act on these states without parsing text. The exact codes and output formats belong to the reference documentation.

### Isolation and secrets

- The executor records the isolation used for each trial and each evaluator: the boundary, network access, whether credentials are present, and host mounts.
- Code produced by a model runs with no credentials and no network unless the protocol declares otherwise. Access to the container runtime's socket counts as access to the host.
- Credentials are read at run time and never recorded. Importers scan for secrets and refuse to write records that contain them.

### Not decided here

- The implementation language, the runner or executor backend, and the host stack.
- Names of triggers and tags for CI.
- Who maintains the core. That is an implementation readiness question.

## Consequences

- Good: a fixed run, an adaptive run, an interrupted run, an agent run and an imported run read the same way, and their states cannot disagree with their records.
- Good: reviewers see scope, environment, isolation and cost before anything is spent.
- Good: cheap checks run on every change, and expensive runs are deliberate and visible.
- Good: there is no service to operate.
- Bad: we maintain the protocol and the run record ourselves.
- Bad: exactly-once calls cannot be guaranteed when the application ignores the idempotency key.
- Bad: imported runs carry only what the source recorded, which is sometimes only aggregates.
- Bad: declaring an environment and isolation is extra work for simple checks, so templates must default them.

## Confirmation

Not enforced. A planned interruption test:
1. Case A admits a follow-up, and case B fails a rubric.
2. The process is killed after the admission is recorded and before the follow-up starts.
3. After resume, the run, protocol and trial identities are unchanged, A and B are not called again, the follow-up runs once, and an infrastructure failure on a third case stays failed.

Variants cover a crash after dispatch, an exhausted budget, an agent reaching its step limit, a model retiring mid-run, and a rescore with a new judge. Further checks: a local run and a CI run of the same study share one protocol, and generated code in the default isolation cannot reach the network.

Until then, pull request review checks these rules, starting with the records of the first worked studies.

## Revisit trigger

- The language is chosen, and an existing runner can record protocols, admissions, environments and budgets with little added code.
- Recurring runs on several hosts go stale unnoticed.
- A study needs more parallelism than one host provides.

## Sources

- [False-Positive Psychology](https://doi.org/10.1177/0956797611417632) (Psychological Science, 2011): undisclosed flexibility in data collection and analysis, including when to stop, sharply raises false positives, and disclosure is the remedy. This is why admissions and exploratory changes are recorded when they happen.
- [Inspect sandboxing](https://inspect.aisi.org.uk/sandboxing.html) (official documentation): a non-root user does not contain an adversarial model, and privileged containers, host devices or container runtime sockets can give an agent access to the host. This is why isolation is declared and recorded.
- [GitHub Actions: events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) (official documentation): scheduled workflows can be delayed under high load and are disabled in public repositories after 60 days without activity. This is why recurring runs have an owner and a maximum age.
