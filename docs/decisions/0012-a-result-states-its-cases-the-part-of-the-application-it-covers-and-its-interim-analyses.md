# ADR 0012: A result states which cases and which part of the application it covers and how often it was analysed, and no finding or conclusion reaches beyond them

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md), [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md)

## Context

[ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md) records a dataset's scope, fixed or sampled. It asks every number to state its estimand and the sources of variation its uncertainty covers. It does not say what follows from the scope.

Four questions keep coming back:
- **Which variation does an interval cover?** A comparison on a fixed set of cases supports a claim about those cases. A claim about traffic or a population also needs case-sampling variation, clustered at the unit that was sampled or assigned.
- **What do all trials of a run share?** A hosted endpoint's load, a silent fallback model or the time of day can shift every trial of a run together. Within one run this looks like signal. With one run per configuration, it cannot be told apart from the configuration's effect.
- **Which part of the application was measured?** A retrieval score measured on its own says little about answers. A score that mixes "did the application search?" with "did the search find the right passage?" measures neither routing nor retrieval.
- **How often were the data analysed?** A standing study or a monitor analyses accumulating data again and again. A fixed-sample test read at every interim analysis raises false alarms far above its nominal rate.

**Incidents are discovery.** User reports and thumbs-down signals show that a failure exists. Most failures are never reported, so a count of reports is no quality rate. A quiet channel says nothing unless someone checked that it still delivers.

## Decision drivers

- A finding or conclusion never claims more than its results support.
- The default needs no particular statistical method.
- Paired release comparisons on a fixed set stay easy, and they do not trip warnings meant for population claims.
- Warnings fire on recorded fields, never on the wording of prose, so a tool can check them.

## Considered options

1. **Record scope, the evaluated part of the application, the run design and interim analyses. Check findings against them.** These are small additions to existing records. Some authors have to state their claims more narrowly.
2. **Require one statistical method for every comparison.** It is uniform and easy to check. It levels designs that legitimately differ, and it fits few studies well.
3. **Leave it to reviewers and the cookbook.** There is nothing to build. The same overreach recurs, and a later reader cannot tell what a number covered.

## Decision

Option 1.

### Cases and variation

- **Uncertainty follows dataset scope by default.**
  - For a fixed scope, it covers trial and evaluator variation, and the claim is about these cases.
  - For a sampled scope, it also covers case sampling, clustered at the unit that was sampled or assigned.
  - A deviation from this default states its reason.
- **Trial variation includes variation shared by every trial of a run.** A comparison therefore does one of two things:
  - it **interleaves its configurations within one run,** in a seeded order per case, as [ADR 0015](0015-refinements-to-accepted-decisions-from-the-first-worked-studies.md) allows,
  - or it **uses several runs per configuration as the units** of its interval.

  A comparison that does neither is labelled as confounded with its runs.
- **A finding records its scope as a field:** these cases, a named sampled population, or the application as deployed.
- **A null shows what it could have detected.** A finding of "not detected" shows the interval on the difference. It shows a minimum detectable effect only if one was declared before the data. Zero failures in n independent units are shown with a one-sided upper bound and its confidence level. Repeated trials of one case are not independent units.
- **A prevalence claim needs a probability sample** with recorded inclusion probabilities. Incidents, user feedback and cases chosen on purpose support existence claims and regression cases, never quality rates.

### Release comparisons

- **For a release question, the default comparison is paired by case.** Configurations are interleaved within a run, and judges and annotators are blind to which configuration produced an output ([ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md)). A study that deviates records why.
- A paired comparison on a fixed set is a legitimate claim about those cases. It does not trip the warning for rates from cases that were not sampled.

### The part of the application

- When a study evaluates part of an application, each configuration states which part it covers, such as the retriever only, the generator with fixed documents, or the full conversation. The protocol lists what the case supplies in place of the rest, such as fixed documents, a fixed history or mocked tools ([ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md)).
- A measure that mixes two parts, such as routing and retrieval, is split or named for both.
- A validation record can link a component or short-term measure to a downstream or later measure, with its scope and counts. This uses the validation record as [ADR 0015](0015-refinements-to-accepted-decisions-from-the-first-worked-studies.md) extends it, comparing an instrument with people or with a downstream measure, and adds no record type.

### Interim analyses and run order

- An analysis that is repeated on accumulating data records the number and dates of its interim analyses. It also records whether its method is valid for those planned analyses, as a group sequential design is, or at any stopping time. Otherwise only the first analysis can be labelled confirmatory.
- A run executes its trials in a randomised, interleaved order across cases and configurations, unless its protocol says why not. A run cut short by a budget, a failure or a decision to stop then leaves a random subset, which can be analysed and labelled as interrupted. A run that executed easy cases or one configuration first leaves a biased subset.

### Variation checks

- **A variation check,** also called an A/A check, compares a configuration with an identical copy of itself. It runs in the same time window and with the same interleaving as the comparison it supports. A check made by splitting one run's repeats records that it is not interleaved, and it does not support an interleaved comparison.
- **An A/A anomaly is a diagnostic.** A flag shows that the procedure can flag a difference when nothing changed, so a decision from a single run of that procedure is not trusted. It is never reported as an estimated false-positive rate. A rate needs many planned checks, and the analysis states how many.
- A hosted model can change behind the same name. A baseline older than the maximum age of ADR 0006 is shown as stale in any comparison that uses it.

### Missing data

Each analysis states its assumption about missing, refused, failed and not-reached units, or says "complete case, not checked". The counts come from the plan, as ADR 0015 requires. When the comparison is between configurations, the report shows these rates for each side.

### Incidents and signal sources

- A signal source records how its incidents are detected, for example user reports, an alert rule or a review queue.
- **It also records when its detection channel was last verified to deliver,** for example by a test report that reached its reviewers. Counts from a channel show that date. A quiet channel is evidence about the channel only up to that date, and never evidence of quality.
- Incident counts are shown with their window and detection channel. With a cited denominator they give a **report rate**, such as reports per thousand conversations. A report rate is never a quality rate or a failure rate. A prevalence estimate needs the probability-sample rule above.
- The ordinary production sample, which estimates quality on live traffic apart from incidents, is set by the proposed ADR 0017.

### Warnings

Reports warn when:
- a sampled-scope interval omits case sampling,
- a comparison neither interleaves its configurations nor uses several runs per configuration,
- a variation check used a different interleaving or time window from the comparison it supports,
- a flag in a variation check is reported as a false-positive rate,
- a finding whose scope field says "these cases" is cited by a conclusion about a population or the application,
- a rate is cited for traffic or a population from cases that were not sampled,
- a conclusion about the whole application rests only on results from a narrower part, with no linking validation,
- interim analyses used a method that is valid neither for planned interim analyses nor at any stopping time,
- missing, refused or failed rates differ between the compared sides,
- incident counts come from a channel with no recorded verification.

These are warnings and never refusals. A study may go ahead and explain.

### What this refines

- **ADR 0007, Numbers:** "It also states its uncertainty, the method used and which sources of variation the uncertainty covers." This ADR sets the default sources by dataset scope, and adds variation shared by every trial of a run.
- **ADR 0007, Design defaults:** "A comparison states its pairing basis and pairs results by case where the design allows it." For a release question, pairing by case with interleaved configurations is the default.
- **ADR 0007, Design defaults:** "A comparison of an application change cites a variation check of the unchanged configuration whose scope still matches." The variation check must also match the comparison's interleaving and time window.
- **ADR 0007, Warnings:** "The full list lives in the cookbook and grows with worked studies." The warnings above join that list.
- **ADR 0001, Analysis label:** "each analysis is labelled confirmatory or exploratory, with the time the data it analyses were first seen relative to its plan." A repeated analysis keeps the confirmatory label after its first look only with a method valid for its interim analyses.

## Consequences

- Good: a reader can tell a claim about these cases from a claim about users.
- Good: shared shocks such as endpoint load or drift hit both sides of an interleaved comparison alike.
- Good: an alarming A/A flag leads to a better design, and nobody quotes it as a rate.
- Good: incident counts and quiet channels are no longer read as measured quality.
- Bad: some reports have to narrow their wording, which can feel like a downgrade.
- Bad: interleaving needs an executor that can mix configurations in one run. Imported runs often cannot, and they carry the confounding label.
- Bad: many early component studies will have no linking validation, so they cannot support conclusions about the whole application.
- Bad: methods valid at any stopping time give wider intervals than fixed-sample tests read once.

## Confirmation

Not enforced. Planned checks, each a fixture that must produce its warning:
- a sampled scope with an interval that covers trials only,
- two configurations run one after the other, one run each, with no interleaving,
- a variation check made by splitting repeats, cited by an interleaved comparison,
- a conclusion about the whole application that cites only retriever-only results,
- an analysis with three interim analyses and a fixed-sample method, which cannot be labelled confirmatory after its first analysis,
- two compared sides whose failed-trial rates differ,
- incident counts from a signal source with no verification date.

Until these run, review checks findings and conclusions against their scope fields, and comparisons against their run design.

## Revisit trigger

- The warnings fire on most reports without changing what people write.
- A worked study needs a scope that is neither fixed nor sampled.
- Run-level variation turns out to be negligible on the endpoints of both worked studies.
- A peer-reviewed default for small-n paired intervals is established well enough to name.

## Sources

- [Abadie, Athey, Imbens and Wooldridge, when should you adjust standard errors for clustering?](https://doi.org/10.1093/qje/qjac038) (Quarterly Journal of Economics, 2023): the need to cluster follows from how units were sampled or assigned, and the data alone cannot settle it. This sets which variation an interval covers. When a configuration is assigned to a whole run, the run is the unit, so a comparison interleaves or uses several runs.
- [Johari, Koomen, Pekelis and Walsh, always valid inference: continuous monitoring of A/B tests](https://doi.org/10.1287/opre.2021.2135) (Operations Research, 2022): inferences are "wholly unreliable" when users continuously monitor tests designed for a fixed sample size. This is why interim analyses are recorded with their method.
- [Salemi and Zamani, evaluating retrieval quality in retrieval-augmented generation](https://doi.org/10.1145/3626772.3657957) (SIGIR, 2024, short paper): relevance-based evaluation of the retriever "shows a small correlation with the RAG system's downstream performance". This is why a result states which part of the application it covers.
