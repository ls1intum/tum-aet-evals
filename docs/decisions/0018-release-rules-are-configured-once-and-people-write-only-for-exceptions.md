# ADR 0018: Release and rollback rules are declared once per standing study, routine decisions are recorded without narrative, and people write a rationale only for exceptions

**Status:** Proposed
**Date:** 2026-12-08
**Authors:** Felix T.J. Dietrich
**Builds on:** [ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md), [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md), [ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md), [ADR 0013](0013-scores-record-what-produced-them-and-model-judges-are-validated-at-their-level-of-use.md), [ADR 0015](0015-refinements-to-accepted-decisions-from-the-first-worked-studies.md), [ADR 0016](0016-a-saved-baseline-is-reused-while-it-stays-comparable.md), [ADR 0017](0017-the-ordinary-production-sample-incidents-and-monitoring-are-separate-evidence.md)

## Context

A running application that improves through release comparisons decides about a release many times a year. [ADR 0001](0001-a-study-organizes-the-inquiry.md) lets an analysis plan declare a decision rule with a margin, a reason and a date. [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md) lets a role adopt a rule as a gate, and asks every decision record to list the warning groups its report showed and how each was weighed.

Three problems show up when this repeats:
- **Narratives decay.** When every release needs a written justification, people copy the last one. The text stops carrying information, and nobody reads it.
- **Rules drift.** A margin chosen after the results are in, or a floor relaxed for one release, turns the gate into a formality ([ADR 0006](0006-runs-follow-a-protocol-declared-before-they-start.md)).
- **Severities blur.** A broken answer on a case the team has declared critical can vanish in an average that improved. A small, uncertain dip in a score can block a release as if it were a defect.

When a new evaluator replaces an old one, a further temptation appears. Teams tune the new evaluator until its aggregate score matches the old one. The old score was often weak, and two evaluators can agree on the aggregate while disagreeing on many cases.

## Decision drivers

- A routine release costs no writing.
- The rules a release is judged by are fixed before its results are seen.
- A person's time goes to the decisions that depart from the rules.
- A verified critical failure is never averaged away.
- An uncertain difference is judged by a declared statistical rule, never by eye.

## Considered options

1. **Rules declared once and versioned, evidence recorded automatically, a routine decision record generated, and a written rationale only for exceptions.** It costs an up-front rule set and a definition of what counts as an exception. A poorly chosen rule repeats its mistake until someone versions it.
2. **A written narrative for every decision.** It gives the most context per release. Narratives turn into boilerplate, delay releases and stop being read.
3. **Automatic release on the gate result, with no role holding authority.** It is the fastest. [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md) makes a gate result a decision only when a role adopts it, and nothing would handle a case the rules did not foresee.
4. **Rules set per release.** It adapts to each change. Margins and floors are chosen after the results are visible, so the gate tests nothing.

## Decision

Option 1.

### Release rules are declared once

A standing study declares its **release rules** once. They contain:
- the gates, each with its measure, rule kind, margin, the reason for the margin and the date it was declared ([ADR 0001](0001-a-study-organizes-the-inquiry.md)),
- the **coverage floors:** the share of planned trials that must be completed and assessable on each side before a gate result can be met,
- the **critical cases** and what counts as a failure on each,
- the handling of each warning group of [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md): whether it makes the gate result invalid or is noted,
- the rollback rules: which signals in the production follow-up window ([ADR 0017](0017-the-ordinary-production-sample-incidents-and-monitoring-are-separate-evidence.md)) start a rollback decision,
- whether release decisions use a saved baseline ([ADR 0016](0016-a-saved-baseline-is-reused-while-it-stays-comparable.md)), which deviates from [ADR 0012](0012-a-result-states-its-cases-the-part-of-the-application-it-covers-and-its-interim-analyses.md)'s default of a fresh interleaved pair, with the reason,
- the owner role.

The rules change only by a new version. A new version applies to comparisons whose protocol is fixed after it. A version made after a result was seen is recorded as such in the study's change log, and the analysis that uses it is exploratory.

A person holding the release owner role adopts each rules version once, as that role's standing decision rule for the study. The adoption is itself a decision record, written and signed by that person. It is what turns a later gate result into a decision ([ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md)).

### Evidence is recorded automatically

- The run, provenance, comparison, gate result and the warnings the report showed are recorded by the tooling.
- Nobody types a number that the records already hold.

### Routine decisions

A **routine decision** is one where the release follows the gate result and every warning group shown is covered by the declared handling. Its decision record is generated from the gate result. It names the owner role whose standing adoption of the release rules is the decision, and it cites:
- the release rules version and the adoption record,
- the comparison and the gate result,
- each warning group the report showed, with the handling the rules declared for it.

No narrative is written. The generated record is never an endorsement by a person. Its authority comes only from the adoption it cites.

This refines two rules of [ADR 0007](0007-reports-lead-with-findings-that-cite-their-results.md):
- "Decision: an action, such as release or hold, recorded in a decision record by a role with the authority to take it." For a routine decision, the role records the decision once, through its standing adoption, and each generated record names that role and cites the adoption.
- "A decision record lists the warning groups its report showed and how each was weighed." For a routine decision, the weighing is the handling the adopted rules declare, and the generated record lists it per warning group.

### Exceptions

A **material exception** is any of these:
- releasing on a gate result of not met or invalid,
- holding a release whose gate result is met,
- a warning group shown that the rules do not cover,
- a release decided under a rules version made after its results were seen.

For a material exception, the role with authority writes a short rationale: the rule it departs from, why, and what would reverse it. The record is otherwise generated the same way. Every other decision is routine.

### Critical failures and uncertain differences

- A **verified critical failure** is a failure on a declared critical case, found by a deterministic check or by a person's review. It blocks the release on its own, whatever the aggregate results show.
- A model judge's flag on a critical case is unverified until a deterministic check or a review confirms it ([ADR 0013](0013-scores-record-what-produced-them-and-model-judges-are-validated-at-their-level-of-use.md)).
- Broader quality and latency differences, which are uncertain, go through the declared statistical rule.
- The two are reported apart. A critical failure is never offset by an aggregate gain, and an uncertain aggregate dip is never treated as a critical failure.

### Interim rule

Until a basis for a margin exists, a gate may use an **interim harm-detection rule** with margin 0, declared with its reason and date. In [ADR 0001](0001-a-study-organizes-the-inquiry.md)'s terms:
- **not met:** the comparison shows harm, and the release is blocked,
- **invalid:** the evidence cannot support the rule, for example a coverage floor was missed, and releasing is a material exception,
- **met:** no harm was detected. This never means the candidate is shown to be no worse, and the record says so.

The interim rule is replaced by a version with a margin once the study has a basis for one.

### Evaluator changes

When a new evaluator replaces an old one, both score the same saved outputs, and every case where they disagree is investigated. Each disagreement is attributed: the old evaluator was wrong, the new one was wrong, the reference was wrong, or the criterion is ambiguous. **Matching the old evaluator's aggregate score is never the goal.** The change is labelled a method change and bridged ([ADR 0001](0001-a-study-organizes-the-inquiry.md), [ADR 0015](0015-refinements-to-accepted-decisions-from-the-first-worked-studies.md)).

### Reversible rollout

- When the gate result is met but its interval is wide, or an exception releases on uncertain evidence, a **reversible rollout** is considered where the application supports it: a staged rollout or a fast rollback.
- The decision record names the rollback trigger and the follow-up window.
- A reversible rollout never replaces the gate. A candidate whose gate result is not met is not released on the strength of a rollback plan.

### Provisional

The file format of the release rules, their field names, the layout of the generated record and the default coverage floors are provisional. The first two worked studies test them before they are fixed. Margins belong to each application's owners. Statistical methods live in the cookbook.

## Consequences

- Good: a routine release costs no writing, and a written rationale signals that something departed from the rules.
- Good: rules cannot drift between releases without a visible new version.
- Good: a broken critical case blocks even when the averages improved.
- Good: evaluator replacements are judged by their disagreements, which exposes weak old scores.
- Bad: declaring rules, floors and critical cases up front is work, and early rules will be wrong.
- Bad: a rule that is wrong keeps producing routine decisions until someone notices and versions it.
- Bad: the interim rule with margin 0 can only detect harm, so early releases carry no evidence of being no worse.
- Bad: investigating every disagreement between evaluators is slow when they disagree often.

## Confirmation

Not enforced. Planned checks:
- a fixture decision record that releases on not met without a rationale is rejected,
- a fixture report with a warning group the rules do not cover produces a non-routine decision,
- a fixture with a verified critical failure and an improved aggregate yields a blocked release,
- a fixture rules version dated after its comparison's results marks the analysis exploratory.

Until then, pull request review checks decision records against their release rules, starting with the first worked studies.

## Revisit trigger

- Most decisions turn out to be exceptions, which means the rules do not fit.
- Generated records are never read, or exceptions go unnoticed in them.
- Margins with a basis exist for every gate, so the interim rule can be retired.

## Sources

- [Lakens, equivalence tests](https://doi.org/10.1177/1948550617697177) (Social Psychological and Personality Science, 2017): equivalence tests can reject effects large enough to be considered worthwhile, which a non-significant result alone cannot. This is why a gate with margin 0 only detects harm, and why showing that a candidate is no worse needs a declared margin.
- [Gera et al., JuStRank](https://doi.org/10.18653/v1/2025.acl-long.34) (ACL, 2025): across 48 judge realizations, better instance-level judges were not always better system rankers, and mediocre instance-level performance could still yield an accurate ranking. Agreement at one level says little about the other, so an evaluator replacement is investigated case by case and never tuned to match an aggregate.
- [Ancker et al., effects of workload, work complexity and repeated alerts on alert fatigue](https://doi.org/10.1186/s12911-017-0430-8) (BMC Medical Informatics and Decision Making, 2017): clinicians accepted alerts less often as repeated alerts increased. By analogy, a narrative demanded for every release stops being read, so people write only for exceptions.
