# ADR 0015: Accepted decisions are refined where the first worked studies showed them wrong, too narrow or too strong

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0002](0002-evaluation-records-live-with-their-application.md), [ADR 0004](0004-one-default-workflow-that-other-tools-join.md), [ADR 0005](0005-definitions-and-records-are-schema-validated-files.md), [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md), [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md), [ADR 0008](0008-checking-saved-evidence-is-separate-from-rerunning.md), [ADR 0011](0011-every-record-has-an-integrity-digest-and-cases-and-definitions-an-identity-digest.md)

## Context

The accepted ADRs were tested against two worked studies. One is a running application that improves through release comparisons and production feedback. The other is an expert-rating study of generated material, with a benchmark. Most rules fit. Some were wrong for a legitimate design, some were too narrow, and some promised more than the framework controls.

Examples from the two studies:
- The application compares two configurations by interleaving their trials in one run. ADR 0006 asks for one run per configuration.
- The application serves its prompt from a registry by label, with a local fallback. ADR 0001 records only name, version and digest.
- A scheduled run against the live deployment can span a deploy, so later trials measure another configuration.
- The expert study collects ratings in an external survey tool, whose wording and assignment plan the framework never sees.
- Content was committed to a repository before it adopted these rules, and version control keeps it.

Each change below alters a rule, so it cannot be an in-place wording fix. One superseding ADR per sentence would bury the reasons in many small files.

## Decision drivers

- Every change names the accepted ADR and the exact rule it changes.
- A rule promises only what the framework controls.
- The accepted ADRs stay readable, with this ADR as their dated refinement.

## Considered options

1. **One refining ADR that lists each change in a table.** There is one file to review. It bundles several small decisions.
2. **One superseding ADR per accepted ADR.** Each accepted ADR has exactly one successor. Large files are rewritten for small changes.
3. **Edit the accepted ADRs in place.** It is the simplest to read. It erases the record of what was decided and when.

## Decision

Option 1. Each row names the accepted rule and its refinement. The refinement replaces or extends that rule from the date this ADR is accepted.

### ADR 0001: a study organizes the inquiry

| Accepted rule | Refinement |
| --- | --- |
| Score status: "not assessable (a required input is missing)" | Not assessable also covers a required input that is present but insufficient, such as a reference too thin to judge against. The score records the reason. Like every status other than a value, it stays out of means. |
| Evaluator version: "everything that can change a score" | An evaluator's identity includes the data it reads, such as an index built from the application's corpus ([ADR 0011](0011-every-record-has-an-integrity-digest-and-cases-and-definitions-an-identity-digest.md)). A run records the snapshot used. A rescore uses that snapshot or is labelled a method change. |
| Configuration identity: "prompts from a registry, by name, version and digest" | A prompt resolved from a registry by label records the label, the resolved version and digest, and whether a fallback was served. **A served fallback is an identity difference.** |
| Configuration identity: a comparison flags differences "using the served identity of each trial" | **The served configuration is checked on every trial.** A mismatch fails the remaining trials as invalid configuration and stops the run. |
| Configuration identity: "the full commit" | A commit that a decision cites, and that git could discard because it sits on an unmerged branch, is preserved as [ADR 0014](0014-evidence-is-copied-out-of-expiring-stores-and-every-artifact-records-where-it-sits.md) describes. Otherwise it gets an availability state. |
| A run never holds scores | An importer that splits a source's combined outputs and scores into a run and an assessment records the split. When the source discarded attempts, the run records that attempts were not kept. |
| Method change: the evaluator, rubric, judge or environment differs | It also covers what a benchmark or harness presents to the application and how it reads the answer: the prompt template, the few-shot examples and their order, the order and labels of answer options, the output mode, stop sequences and length limits, the answer-extraction rule, and how an unparseable answer is scored. For an agent task it also covers the environment image, the initial state, a user simulator's prompt and model, and the step, turn and time limits. It also covers what a judge receives ([ADR 0013](0013-scores-record-what-produced-them-and-model-judges-are-validated-at-their-level-of-use.md)). A change is detected by content identity, never by version label. |
| A rescore "reads only saved content and the evaluator's own fixed environment" | **Saved artifacts are rescored under revised criteria.** A revised criterion, rubric or judge is applied to saved outputs, including a saved baseline, without a rerun. A rescore may change how a saved answer is read. It never changes what was presented, so a change to the presentation, the output mode or the environment needs a rerun. A hosted judge is an external service, and its behaviour can change between rescores. |
| A bridging validation on saved outputs lets results across two methods be compared | **A bridge on saved outputs is enough when the change affects reading only.** Otherwise the bridge needs paired reruns of both methods on the same cases and configurations. It reports item agreement, the shift of each aggregate and, when configurations are ranked, whether their order holds. It covers only those configurations, at the level of use it checked. |
| Case pools: development, held-out or sealed | Each release of a held-out or sealed pool beyond its owners is a dated event that names the recipient and the terms. A result cites the pool's exposure as of its run. Only new cases restore sealing. |
| Benchmark | A translated or adapted benchmark is a new benchmark. Its cases cite their source cases and the derivation method, including any model by identity. Its scores are never pooled with the source's. |
| Analysis label: confirmatory or exploratory | An analysis plan may name primary and secondary measures. That role is separate from the label, which depends only on when the plan was dated relative to the data. |
| Validation record | Tests of an evaluator's code are never recorded as validation. A validation record compares an instrument with people or with a downstream measure. |
| Change log | Deviations are recorded where the evidence lives. The change log holds their kind, count and date, without personal content. |
| Driver: a changed rubric, judge or environment "never looks like an improvement" | A recorded change to the rubric, judge identity or environment is labelled a method change. A change a provider makes without reporting it cannot be detected. |

### ADR 0002: records live with their application

| Accepted rule | Refinement |
| --- | --- |
| Repository check: content beyond the declared limit is refused | **Content committed before a repository adopted these rules** is recorded with its facts and a remediation decision. The repository check reports it, and blocks only changes that copy it into new places. |
| Repository check "before commit and in CI" | The check runs before the first commit of a content record, because version control keeps every earlier version. "Not decided here" adds how erasure reaches version-control history and hosted pull-request references. |
| The repository declares "the most restricted content it may hold" | The declared limit is a condition on both sets of facts: what the content is, and who may do what with it. |
| An anonymisation claim names its support | Removing names and other entities from text is recorded as redaction, or as pseudonymisation when a key or mapping is kept, never as anonymisation. A claim that a derived record is anonymous argues singling out, linkage and inference, and names who approved it. Cases derived from incidents start in a restricted pool. |
| Access route: "controlled access on request, through a named process" | It names the role that decides on requests and a fallback when that role is empty. Evidence that must stay accessible beyond the project goes to a repository with its own access process. |
| Layout: "one evaluation directory" | An application may keep evaluations under several directories when tools in different languages need their own, listed in one index. |
| "No store path is committed" | A tool's input file may name a local locator next to the logical ID it resolves to. Records cite only the logical ID. |
| Content is passed "as data, never as instructions" | Untrusted content is placed only in declared data positions, and the components that read it have only the capabilities their protocol declares. |
| The framework "never copies restricted content into the repository, logs or reports" | The framework's own operations do not write restricted content into shareable places. Checks before commit, at push where the host allows it, and in CI refuse it. Content that gets past them is a data incident. |
| Missing evidence is "always one of these states, never a silent gap" | Each state records when it was last confirmed ([ADR 0014](0014-evidence-is-copied-out-of-expiring-stores-and-every-artifact-records-where-it-sits.md)). A reference that fails without a recorded state is reported as unknown. |

### ADR 0004, ADR 0005 and ADR 0008

| Accepted rule | Refinement |
| --- | --- |
| ADR 0004: an extension fails when it "treats the case text as an instruction" | This is a smoke test. It shows the extension did not follow this fixture's injection. |
| ADR 0005: hash-chained run ledgers as a candidate | Not adopted. A ledger line has its own integrity digest, and a closed ledger has the digest of the whole file ([ADR 0011](0011-every-record-has-an-integrity-digest-and-cases-and-definitions-an-identity-digest.md)). A chain would add protection only against a writer who can rewrite the file and its digests together, and no threat model asks for that yet. |
| ADR 0005: two implementations "agree on every digest" | Two implementations agree on the published test vectors. A later disagreement is a bug, fixed by adding a vector. |
| ADR 0008: the feasibility statement is "derived from the records" | It is derived from the records as of a stated date. |

### ADR 0006: runs follow a protocol

| Accepted rule | Refinement |
| --- | --- |
| Protocol: "the cases and the application configurations, with one run per configuration" | **Interleaved runs.** A run covers one configuration, or several when the protocol interleaves their trials in time. Each trial then names its configuration, and the run records the order. A paired test pairs by case, so it does not need one run. A hosted model or service can drift during a run, and interleaved configurations meet that drift alike. The glossary entry for **run** changes with this rule. |
| Protocol: "budget: calls, tokens, cost and time" | The protocol declares a **maximum wall-clock span** per run. After that span, the run closes as interrupted, and a later resume starts a new run that cites it. |
| "A resumed run never repeats a finished trial" | **Start-or-resume is idempotent.** The same command resumes the open run of a protocol if one exists, and starts a new run otherwise. A lock stops two processes from writing one run. |
| Driver: "No always-on service is required" | Existing services the application already uses, such as a trace store, a chat channel or a survey server, are allowed. **No service is the record of truth.** The same reading applies to ADR 0002's driver "no service required". |
| An annotation collection "fixes its assignment, rubric and instructions before the first annotation" | **A survey collected outside the framework snapshots its rendered instrument by digest,** at planning and at every import. A digest change labels the later annotations a method change. |
| An imported run "cites any external plan" | **An external assignment plan is imported as a plan record and dated at import,** unless the source proves an earlier date. |
| Imported runs show failure counts as unknown when they cannot be detected | Counts of missing, failed and not-reached units come from the plan: the case set, the protocol or the assignment plan. They never come from what arrived. An import whose source drops planned units records them as not reached. |
| The preview shows "a cost estimate with its basis" | The estimate cites the provider's price page and its date, states batch or synchronous calls, and gives the worst case with no cache hits. Every design that saves cost, such as batching, a subsample, a smaller judge or a stopping rule, is a protocol fact. Compared configurations use the same serving mode unless the serving mode is what is compared. Reports show cost next to quality for each configuration. |

### ADR 0007: reports lead with findings

| Accepted rule | Refinement |
| --- | --- |
| Sources: JuStRank shows that "very good instance-level capabilities of a judge do not guarantee accurate ranking of systems" | The paper's own evidence is narrower. Across 48 judge realizations, better instance-level judges were not always better system rankers. The quoted sentence is one the paper cites from earlier work. The rule it supports, that a validation states its level of use, is unchanged. |
| Design default: cite "a variation check of the unchanged configuration" | A comparison cites every variation check planned for that configuration, measure and scope. The planned number is declared before the first check runs. A check that exceeds its declared tolerance is not repaired by adding checks. |
| Warning: "a rate from cases that were not sampled with a known probability" | It fires when such a rate is cited for traffic or a population. A paired difference on a fixed set for change detection shows the dataset scope instead. |
| Dataset purpose "validation" | It reads "instrument validation", so that it is not mistaken for a tuning split. |
| Results, findings, conclusions and decisions "cannot be mistaken for each other" | They are stored and labelled separately. |
| "No legitimate design is blocked" | No design is refused. Defaults and labels can still misdescribe some methods, and the cookbook says which. |

### Provisional mechanics

Command names, the lock, how the served configuration is read from a deployment, and the fields that record fallbacks, spans and instrument snapshots stay **provisional** until the first two worked studies have used them.

## Consequences

- Good: interleaved paired designs, multi-language repositories, external surveys and partial imports are first-class.
- Good: a deploy or a prompt fallback during a run shows up as an identity fact. It never reads as a quality change.
- Good: a revised criterion reaches saved baselines through a rescore, without rerunning history.
- Good: method changes that hide behind unchanged labels are caught.
- Good: promises match what the framework controls.
- Bad: one ADR bundles many small decisions, so a reviewer must read it row by row.
- Bad: readers of the accepted ADRs must also read this one, until a consolidated edition exists.
- Bad: a per-trial identity check needs the deployment to report what it serves, which some applications cannot do yet.

## Confirmation

Not enforced. Planned checks:
- A fixture interleaved run validates with two configurations and a recorded order.
- A fixture trial whose served prompt came from a fallback shows an identity difference.
- A fixture run whose served configuration changes mid-run stops, and its remaining trials fail as invalid configuration.
- A fixture import that drops a planned unit reports it as not reached.
- A fixture that rescores saved answer letters under a different option order is reported as a method change that needs a rerun.

Until then, review checks new records against the refined rules.

## Revisit trigger

- Refinements pile up until a consolidated edition of the accepted ADRs is clearer than a chain of refinements.
- A refinement here turns out to be its own decision with real alternatives. It then moves to its own ADR.

## Sources

- [Chen, Zaharia and Zou, how is ChatGPT's behavior changing over time?](https://doi.org/10.1162/99608f92.5317da47) (Harvard Data Science Review, 2024): the same hosted model name behaved measurably differently a few months apart. This is why runs may interleave configurations, have a maximum span, and check the served configuration on every trial.
- [Mizrahi et al., state of what art? A call for multi-prompt LLM evaluation](https://doi.org/10.1162/tacl_a_00681) (Transactions of the ACL, 2024): results differ widely, in absolute and relative terms, across paraphrases of the same instruction. This is why the prompt template belongs to the method, and why a change to what was presented needs a rerun.
- [Gera et al., JuStRank: benchmarking LLM judges for system ranking](https://doi.org/10.18653/v1/2025.acl-long.34) (ACL, 2025): across 48 judge realizations, better instance-level judges were not always better system rankers. This is the corrected reading of the sentence ADR 0007 cites.
