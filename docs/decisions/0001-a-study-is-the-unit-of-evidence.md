# ADR 0001: A study is the unit of evidence

**Status:** Proposed
**Date:** 2026-12-07
**Authors:** Felix T.J. Dietrich

## Context

Teams want evidence that helps them decide what to improve and whether to release a change.
The evidence comes from evaluation runs, annotations, production signals, and sometimes from people using the application, such as observed workflows or learning outcomes.
If each kind of evidence lives in its own tool, nobody can see which evidence supports a decision or what it covers.

## Decision drivers

- A decision must link to the evidence behind it and to what would reopen it.
- People, CI jobs and optional automated agents must read and write the same records.
- A study must stay small when the question is small.
- A change to the evaluation method must not look like an improvement to the application.

## Considered options

1. **The run is the top-level record.** This is simple and matches several existing tools. A decision then has no home, and evidence from annotations or production has to be attached to runs it did not come from.
2. **The study is the top-level record.** A study holds its question, criteria, cases, runs, annotations and production signals. Decision records cite the studies they rely on. This adds one level of structure.
3. **Evidence is independent, and a decision record links to it.** A baseline run or an annotation set can serve several decisions without being copied. It is harder to see what a decision covers, and evidence can change under a decision that cites it.

## Decision

Option 2.

- Every run, annotation and production signal belongs to exactly one study.
- A study states its question or decision and which evidence each criterion uses.
- Each comparison and decision record cites the studies whose evidence it uses.
- A comparison records whether the application or the evaluation method changed. A changed rubric or evaluator gets its own validation before results across that change are compared.
- People, CI jobs and agents use the same operations on the same records. No operation exists only for agents.
- A study may use any subset of these kinds of evidence. None is required.

## Consequences

- Good: a reader can follow a decision back to its evidence and see what the study covers.
- Good: one record format serves people, CI and agents.
- Bad: a baseline run that several studies need must be referenced from each study or run again.
- Bad: queries across many studies need an index built from the records.

## Confirmation

Not enforced. Review of the first record format and the first worked study checks that runs, annotations and production signals belong to a study, and that decision records cite it.

## Revisit trigger

A worked study needs evidence that cannot belong to a single study, or teams routinely skip the study level.

## Sources

- [ACM SIGSOFT General Standard](https://www2.sigsoft.org/EmpiricalStandards/docs/standards?standard=GeneralStandard): a study states its purpose or research question and links conclusions to explicit evidence. This sets what the top-level record holds.
- [Inspect eval logs](https://inspect.aisi.org.uk/eval-logs.html): a current tool writes one log for each evaluated task, which shows what option 1 looks like in practice.
