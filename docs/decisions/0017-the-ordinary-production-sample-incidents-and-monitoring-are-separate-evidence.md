# ADR 0017: A routine quality estimate comes only from an ordinary production sample with a recorded review, and incidents and monitoring stay separate evidence

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0002](0002-evaluation-records-live-with-their-application.md), [ADR 0004](0004-one-default-workflow-that-other-tools-join.md), [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md), [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md), [ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md), [ADR 0013](0013-scores-record-what-produced-them-and-model-judges-are-validated-at-their-level-of-use.md)

## Context

A running application produces three kinds of evidence after release:
- **Reviewed conversations** say how often answers are acceptable.
- **Incidents and feedback,** such as a thumbs-down, a user report or a staff flag, say that a failure exists.
- **Monitoring** says whether the service is up, its content is current and its checks still run.

Each answers a different question, and they are easy to blur. A thumbs-down share reads like a failure rate. A quiet feedback channel reads like good quality. A dashboard of incident counts reads like a trend in quality.

Feedback is given by the users who choose to give it, and usually only a small share of answers receives any. Spontaneous reports undercount failures badly, as [ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md) records. A rate needs a denominator that nobody chose on purpose.

Live comparisons, such as a canary or shadow traffic, look like the natural release check. They need volume. Detecting a failure rate that rises from 10% to 20%, at 5% two-sided significance and 80% power, needs about 196 conversations per arm. An application with 20 conversations a week, split evenly, would need about 20 weeks for one comparison.

[ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md) gives recurring runs an owner role and a maximum age. A stale result is shown only in a report that someone opens. A run that never started produces no report at all.

## Decision drivers

- A quality rate always has a denominator chosen by a stated rule.
- A failure report is acted on fast, whether or not it can feed a rate.
- Operations stay with the application's existing monitoring and alerting.
- Restricted conversations are read only by approved people, in approved places.
- No tooling is built before a real bottleneck appears.

## Considered options

1. **Three separate kinds of evidence, each with its own rules.** It costs reviewer time for a recorded review, and no estimate exists until review access is approved.
2. **Feedback and incident rates as the quality estimate.** It is cheap and already collected. Feedback is missing not at random, and incident counts are lower bounds, so the rate has no meaning.
3. **A model judge scores all production traffic, and its average is the estimate.** It scales. The judge must be validated for a rate, a hosted judge can change without notice, and a rate still needs correction from a random human-reviewed subset ([ADR 0013](0013-scores-record-what-produced-them-and-model-judges-are-validated-at-their-level-of-use.md)). It can serve as a pre-screen for triage.
4. **Canary or shadow traffic as the release gate.** A concurrent control is the strongest design. It needs traffic volume, serving infrastructure and a router. Shadow traffic diverges after the first turn of a conversation and sends user content to a second configuration, which is a new purpose under [ADR 0002](0002-evaluation-records-live-with-their-application.md).
5. **A dedicated review interface and dashboard in the framework.** It gives a tailored workflow. It duplicates the application's monitoring and needs hosting and an owner before anyone has shown the existing tools fall short.

## Decision

Option 1.

### Routine quality estimate

A **routine quality estimate** comes only from an **ordinary sample**: conversations or answers drawn by a declared rule, with a recorded review under a versioned rubric. The standing study that produces it states:
- **eligibility:** which traffic is in the frame, and which is excluded, such as internal tests or evaluation traffic,
- **unit:** a conversation or an answer. Answers within one conversation are clustered ([ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md)),
- **window:** the period the estimate covers,
- **inclusion method:** a census, or a probability sample with the inclusion probability of each unit recorded,
- **denominator:** the units in the frame and window, counted from the frame,
- **missing reviews and abstentions:** recorded as statuses with a reason, never as acceptable. The estimate shows bounds that count every missing unit first as acceptable and then as failing,
- **independent overlap:** which units a second reviewer judges independently, and how their disagreement is reported. Agreement is computed before any adjudication ([ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md)).

What a reviewer may see before judging, such as a judge score or user feedback, follows [ADR 0013](0013-scores-record-what-produced-them-and-model-judges-are-validated-at-their-level-of-use.md). With a single reviewer, the estimate states that it reflects one reviewer's judgment, and claims no agreement.

### Incidents and feedback triage

- An incident or a feedback report shows that a failure exists. It is triaged, and it may become a **regression case** ([ADR 0004](0004-one-default-workflow-that-other-tools-join.md)).
- Incidents and feedback never feed a **quality** rate. A count of reports over a cited denominator is a report rate ([ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md)), never a failure rate.
- A unit that is in the ordinary sample stays in the sample when a user also reports it. It may also be triaged. A report never adds a unit to the sample or removes one.
- **The absence of complaints is never evidence of quality.** A quiet channel is evidence only about that channel, and only up to its last tested delivery.

### Monitoring health and freshness

- Health, uptime and content freshness stay with the application's existing monitoring ([ADR 0004](0004-one-default-workflow-that-other-tools-join.md)).
- Each standing study's **freshness** is computed from the age of its latest result, outside the job that produces it. A missed or never-started run is therefore visible.
- The framework exposes each standing study's state so that the application's existing alerting can read it, for example fresh, stale, missing or unknown.
- A state that cannot be computed is reported as unknown, never as fresh.

This refines one rule of [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md): "Recurring runs name an owner role and a maximum age for their results. A result older than that is shown as stale." The owner role and maximum age stay. Staleness is now computed outside the producing job and readable by the application's alerting, so it no longer depends on someone opening a report.

### Reviewers and access

- Reviewers are named people in declared roles, with approved access for the review's purpose and window. Records name the people, and this ADR names only roles ([ADR 0002](0002-evaluation-records-live-with-their-application.md)).
- Raw conversations never go into the repository. Reviews cite them by safe reference, and only aggregates leave the approved store.
- No estimate is produced until the data owner has recorded the purpose, the reviewer roles and the retention.

### Tooling

- Reviews use the tools the application already has, such as an annotation queue in its trace store.
- No dedicated review interface is built until a real bottleneck appears, such as blinding that the existing tools cannot keep, or more reviewers than they can coordinate.

### Live traffic

- A canary or shadow comparison counts as a quality estimate only when its declared traffic volume supports the effect it must detect, by a power calculation recorded in the protocol.
- Otherwise the release gate stays an offline paired comparison ([ADR 0016](0016-a-saved-baseline-is-reused-while-it-stays-comparable.md)), followed by a **production follow-up window**. In that window, monitoring watches health, regression cases run once against the deployed configuration, and the next ordinary sample records which release served each unit.
- A follow-up estimate for a single release is usually inconclusive, and it says so.

### Provisional

The state names, the status interface, the overlap fraction, the review cadence and the interval method are provisional. The first two worked studies test them before they are fixed. Methods live in the cookbook.

## Consequences

- Good: every quality rate has a stated frame, denominator and missing-data bound.
- Good: incidents are acted on at once and still never inflate or deflate a rate.
- Good: a standing study that silently stops is announced by the application's own alerting.
- Good: no new service, dashboard or review interface to host.
- Bad: no quality estimate exists until access for review is approved, and some applications wait months.
- Bad: at low volume, estimates are wide and per-release estimates are usually inconclusive.
- Bad: one reviewer gives an estimate that no agreement figure can support.
- Bad: the application's alerting must be extended to read the framework's state.

## Confirmation

Not enforced. Planned checks:
- a fixture estimate without a recorded inclusion method or denominator is rejected,
- a fixture rate computed from triaged reports warns under [ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md),
- a fixture standing study whose run never started reports missing from a check outside the job,
- a sampled unit that is also reported stays in the sample.

Until then, pull request review checks these rules, starting with the production evidence of the first worked studies.

## Revisit trigger

- Traffic grows enough that a live comparison is powered for the effects that release decisions need to detect.
- Review in the existing tools becomes the bottleneck.
- A validated judge makes a corrected rate from a small human-reviewed subset cheaper than a full review.

## Sources

- [Horvitz and Thompson, a generalization of sampling without replacement from a finite universe](https://doi.org/10.1080/01621459.1952.10483446) (Journal of the American Statistical Association, 1952): unbiased estimation from a sample with unequal, known inclusion probabilities. This is why the inclusion probability of each unit is recorded, and why units chosen on purpose cannot enter the estimate.
- [Marlin and Zemel, collaborative prediction and ranking with non-random missing data](https://doi.org/10.1145/1639714.1639717) (RecSys, 2009): users choose what they rate, so ratings are missing not at random. This is why feedback never feeds a rate and silence is never evidence of quality.
- [Kohavi, Longbotham, Sommerfield and Henne, controlled experiments on the web](https://doi.org/10.1007/s10618-008-0114-1) (Data Mining and Knowledge Discovery, 2009): statistical power and sample size are critical for online experiments. The figure of about 196 conversations per arm is computed with the standard two-proportion formula, not taken from the paper. This is why a live comparison is a quality estimate only when its volume supports it.
