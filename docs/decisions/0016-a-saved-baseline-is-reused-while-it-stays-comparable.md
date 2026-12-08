# ADR 0016: A saved baseline of the current release is reused while it stays comparable, and is refreshed as a new record when it stops being comparable

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0002](0002-evaluation-records-live-with-their-application.md), [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md), [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md), [ADR 0008](0008-checking-saved-evidence-is-separate-from-rerunning.md), [ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md), [ADR 0014](0014-evidence-is-copied-out-of-expiring-stores-and-every-artifact-records-where-it-sits.md), [ADR 0015](0015-refinements-to-accepted-decisions-from-the-first-worked-studies.md)

## Context

A running application that improves through release comparisons compares every candidate with the current release. [ADR 0001](0001-a-study-organizes-the-inquiry.md) says a baseline is cited by its run, and that one baseline can serve several comparisons. It does not say how long that reuse stays sound.

Running the baseline again for every comparison is expensive. A comparison against old outputs is cheap, but it is only as good as the conditions it shares with the candidate run:
- The cases can change between the two runs.
- The content the application draws on, such as a website it answers from, changes every night in some applications.
- A hosted model can change its behaviour under an unchanged name.
- A revised rubric can make old scores incomparable with new ones.

[ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md) and [ADR 0015](0015-refinements-to-accepted-decisions-from-the-first-worked-studies.md) prefer runs that interleave both configurations in time, because interleaved configurations meet drift alike. [ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md) makes an interleaved, paired comparison the default for release questions. A saved baseline gives that up on purpose. This ADR states when that trade is acceptable.

Teams also hold older evidence: scorecards, exports and run stores from before any of these rules existed. It is tempting to treat them as a baseline. They were produced under other cases, content, models and evaluators, and most of them cannot be produced again.

## Decision drivers

- A comparison costs one candidate run in the common case.
- A comparison against a saved baseline is never mistaken for a comparison in the same time window.
- Revised criteria can be applied to the baseline without calling the application.
- Every comparison stays readable after the baseline it used is replaced.
- Nothing suggests that history can be rerun.

## Considered options

1. **Rerun the baseline for every comparison.** Each comparison is fresh. It doubles the cost of every comparison. Unless both configurations are interleaved in one run, drift between the baseline run and the candidate run still enters the difference.
2. **Capture the baseline once, reuse it while it stays comparable, and refresh it as a new record when it does not.** It costs one capture per refresh, a set of declared drift signals and a small drift check in each comparison window. Drift below the check's tolerance can still enter the difference.
3. **Capture a baseline once and never refresh it.** It is the cheapest. The baseline goes stale as cases, content and hosted models change, and comparisons against it measure the passage of time.
4. **Import historical results as the baseline.** It needs no new run. Historical results used other cases, content and evaluators, and they cannot be produced again. A comparison against them is not comparable and cannot be checked by a rerun.

## Decision

Option 2.

### Capture

A **saved baseline** is a baseline run of the current release on an approved case-set version, kept with everything a later comparison or rescore needs. An approved version is one the evaluation owner has reviewed and released for comparisons. The baseline record holds or cites:
- the outputs, and the retrieval and tool traces of every trial,
- the case-set version and the version of each case,
- the configuration identity, with requested and served model identity per trial ([ADR 0001](0001-a-study-organizes-the-inquiry.md)),
- the protocol,
- a **corpus snapshot,** meaning a snapshot of the content the application drew on, such as the pages of a website it answers from.

These artifacts are copied out of expiring stores at capture ([ADR 0014](0014-evidence-is-copied-out-of-expiring-stores-and-every-artifact-records-where-it-sits.md)). Restricted traces stay in approved stores under [ADR 0002](0002-evaluation-records-live-with-their-application.md). A baseline whose outputs have expired is no longer reusable, and its record says so.

### Comparable

A saved baseline is **comparable** with a candidate run when all of these hold:
- the same case-set version,
- the same corpus snapshot, unless the corpus is the declared difference under test,
- the same protocol apart from the candidate's declared differences, including the environment, the presentation, the model call settings and the repeats,
- both sides assessed by the same evaluator versions,
- no drift signal flagged.

A **drift signal** is a recorded fact that the baseline configuration may no longer behave as it did at capture. The signals are:
- the served model identity reported in the current window differs from the one recorded at capture, including a fallback or a new model snapshot,
- the provider announced a change or retirement for a model the baseline uses, judges included,
- a drift check in the current window exceeds its declared tolerance,
- the baseline is older than the maximum age of its standing study ([ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md)).

A **drift check** reruns the baseline configuration on a declared subset of cases in the same window as the candidate run, and compares the new outputs with the saved ones. Its subset, its tolerance and the number of checks are declared before the first check runs. A drift check compares two time windows, so it is not a variation check, which uses the same window and interleaving as the comparison it supports ([ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md)).

A comparison against a saved baseline neither interleaves its configurations nor uses several runs per configuration. It therefore carries [ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md)'s label "confounded with its runs" and its warning. It also cites the baseline record, the drift check and the drift signals it checked.

A gate result from a comparison against a baseline that is not comparable is invalid ([ADR 0001](0001-a-study-organizes-the-inquiry.md)). Releasing on it is a material exception under [ADR 0018](0018-release-rules-are-configured-once-and-people-write-only-for-exceptions.md).

### Revised criteria

A revised rubric, criterion or evaluator does not invalidate the baseline. The saved artifacts are rescored, which creates a new assessment and never calls the application ([ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0008](0008-checking-saved-evidence-is-separate-from-rerunning.md)). The candidate is assessed with the same new version. The change is labelled a method change. A revision that changes what the application was shown, such as a prompt template imposed by a harness, needs a rerun ([ADR 0015](0015-refinements-to-accepted-decisions-from-the-first-worked-studies.md)).

### Saved baseline or fresh interleaved pair

- **Screening and development comparisons** use the saved baseline freely while it is comparable.
- **Rescoring under revised criteria** uses the saved baseline freely.
- **Release decisions** follow [ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md)'s default, a fresh run that interleaves the baseline and candidate configurations ([ADR 0015](0015-refinements-to-accepted-decisions-from-the-first-worked-studies.md)).
- **A standing study that uses the saved baseline for release decisions** records that deviation from the default once, with its reason, in its release rules ([ADR 0018](0018-release-rules-are-configured-once-and-people-write-only-for-exceptions.md)). The warning still shows on each comparison.
- Under that deviation, a release decision uses the saved baseline only when it is comparable and the drift check in the current window passed. When a drift signal is flagged, the release decision needs a fresh interleaved pair.

The drift check detects drift only above its tolerance and only on its subset. A release decision on a saved baseline accepts that residual risk, and its report states it.

### Refresh

The baseline is refreshed when:
- the case set gets a new version,
- the corpus snapshot changes and the corpus is not the difference under test,
- the protocol changes,
- a drift signal is flagged,
- the study's maximum age has passed ([ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md)),
- a new release ships.

Each refresh is a new baseline record. Earlier baseline records are kept, and comparisons that cited them stay readable. When the released candidate's comparison run meets the capture rules, and its configuration identity equals the deployed one, it may become the next baseline record without another run.

### History

- This ADR creates no archive of earlier evidence.
- Results, scorecards and exports from before the first baseline record are never cited as a baseline.
- Historical evidence cannot be rerun. Its configurations, models and content have changed or are gone.
- Permitted historical evidence may be preserved separately as imported records, only after its retention and authorization are resolved ([ADR 0002](0002-evaluation-records-live-with-their-application.md), [ADR 0014](0014-evidence-is-copied-out-of-expiring-stores-and-every-artifact-records-where-it-sits.md)).

### Provisional

The record layout of a baseline, the form of the corpus snapshot, the default size of the drift-check subset and its tolerance are provisional. The first two worked studies test them before they are fixed.

## Consequences

- Good: most comparisons cost one candidate run.
- Good: a rubric revision reaches the baseline by rescoring, with no call to the application.
- Good: a reader sees whether a comparison shared a time window with its baseline, and which drift signals were checked.
- Good: old comparisons stay readable after every refresh.
- Bad: drift below the drift check's tolerance can still bias a comparison against a saved baseline.
- Bad: storing outputs, traces and a corpus snapshot per baseline costs space, and some of it is restricted.
- Bad: an application that cannot serve from a pinned corpus snapshot must refresh its baseline whenever its content changes.
- Bad: teams lose the comfort of a long history of numbers, because historical evidence is never a baseline.

## Confirmation

Not enforced. Planned checks:
- a fixture comparison whose case-set version differs from its baseline's yields an invalid gate result,
- a fixture with a changed served model identity flags drift, and a release on that saved baseline is shown as a material exception,
- a fixture comparison against a saved baseline carries the "confounded with its runs" warning,
- a fixture rubric revision rescores the baseline without an application call and is labelled a method change,
- a refreshed baseline leaves earlier comparisons rendering from their own baseline record.

Until then, pull request review checks these rules, starting with the release comparisons of the first worked studies.

## Revisit trigger

- A worked study finds drift that the declared signals and the drift check missed.
- Fresh interleaved pairs turn out cheap enough to run for every comparison.
- Baselines are refreshed so often that reuse saves little.

## Sources

- [Chen, Zaharia and Zou, how is ChatGPT's behavior changing over time?](https://doi.org/10.1162/99608f92.5317da47) (Harvard Data Science Review, 2024): the performance and behaviour of the same hosted model name varied greatly between two snapshots a few months apart. This is why reuse ends at a drift signal, and why the drift check runs in the current window.
- [Kohavi, Longbotham, Sommerfield and Henne, controlled experiments on the web](https://doi.org/10.1007/s10618-008-0114-1) (Data Mining and Knowledge Discovery, 2009): controlled experiments with a concurrent control are the best scientific design for establishing a causal relationship between a change and its effect. A saved baseline is a historical control, so release decisions default to a fresh interleaved pair, and always need one under flagged drift.
- [Dietterich, approximate statistical tests for comparing supervised classification learning algorithms](https://doi.org/10.1162/089976698300017197) (Neural Computation, 1998): two systems are compared on the same examples through their paired outcomes. Pairing is by case, so a candidate run can pair with a saved baseline whenever the cases and their versions are the same.
