<p align="center">
  <a href="docs/logo-light.svg#gh-light-mode-only"><img src="docs/logo-light.svg#gh-light-mode-only" width="72" height="72" alt="TUM AET Evals logo"></a>
  <a href="docs/logo-dark.svg#gh-dark-mode-only"><img src="docs/logo-dark.svg#gh-dark-mode-only" width="72" height="72" alt="TUM AET Evals logo"></a>
</p>

<h1 align="center">TUM AET Evals</h1>

<p align="center">
  <strong>Evidence for decisions about generative AI applications</strong><br>
  Applied Education Technologies, Technical University of Munich · In design
</p>

TUM AET Evals is a framework and cookbook for evaluating and improving generative AI applications throughout their lifecycle. It is designed to support decisions such as releasing or withholding a change, investigating a failure, and checking whether a fix holds in production.

A **study** starts with a question or a decision. For example, can a faster model meet the same quality requirements? A study could compare response time and output quality on the same cases and report where the candidate meets the requirements, where it falls short, and which cases the comparison covers.

<p align="center">
  <a href="docs/framework-light.svg#gh-light-mode-only"><img src="docs/framework-light.svg#gh-light-mode-only" width="480" alt="Diagram of TUM AET Evals. The cookbook supplies methods and their limits for study design. The runner runs or imports evaluations: it reads cases from a shared, versioned study and adds results. The study holds criteria, runs, annotations, and cases, and is the evidence for a decision record, such as to release, hold, or investigate. After a release, production monitoring adds signals to the study, and a confirmed failure becomes a case."></a>
  <a href="docs/framework-dark.svg#gh-dark-mode-only"><img src="docs/framework-dark.svg#gh-dark-mode-only" width="480" alt="Diagram of TUM AET Evals. The cookbook supplies methods and their limits for study design. The runner runs or imports evaluations: it reads cases from a shared, versioned study and adds results. The study holds criteria, runs, annotations, and cases, and is the evidence for a decision record, such as to release, hold, or investigate. After a release, production monitoring adds signals to the study, and a confirmed failure becomes a case."></a>
</p>

## Scope

- **Design a study.** State the question and the claim the study should support. Define the criteria, the comparison, and the evidence the claim needs, and choose methods that fit the question.
- **Curate cases.** Design cases, draw them from an existing dataset, or derive them from authorized observations. Record where each case came from and which situations the dataset covers. Select cases that match the claim: a held-out set tests whether a change generalizes, and estimating how often a problem occurs requires a representative sample. A synthetic case can reproduce a known failure without exposing restricted data, but it does not replace representative evidence.
- **Run evaluations.** The **runner** evaluates a whole application or one component, on new or recorded outputs, or imports results from another tool. Each run records the dataset, application configuration, evaluator, and rubric versions so others can check and reproduce it.
- **Score outputs.** Use automated evaluators where they are valid for a criterion: a deterministic check where the behavior can be specified, or a model-based evaluator once its agreement with independent human annotation is adequate for the decision.
- **Annotate outputs.** Record human judgment where a criterion requires it. Annotate independently against a versioned rubric, report agreement between annotators, and keep disagreements visible.
- **Compare and decide.** Compare a candidate with a baseline or with other candidates under the same protocol. Record the decision, the evidence behind it, and what would reopen it; for a release, also record what to watch after rollout.
- **Monitor production.** Track service health and output quality separately, and investigate changes in live behavior.
- **Reproduce failures.** Turn a confirmed failure into a regression case, and check whether the fix holds after release and in later configurations.

## Evaluation reports

An **evaluation report** shows the evidence behind a decision. Its **scorecard** summarizes results by criterion, with counts, missing results, and uncertainty when the study supports an estimate. Readers can compare runs, examine production trends, and inspect outputs, annotations, and traces.

## Cookbook

The **cookbook** explains which methods fit a question, how to apply them, and what conclusions they support. Teams can start with one question and a small dataset.

## Where it runs

The framework is designed to run standalone and on premises: locally, in CI, or alongside a deployment. Version study definitions and shareable evidence with the project. Keep restricted data in approved systems and refer to it from the study without copying it. Optional integrations can supply runs, annotations, or production signals.

## Project and license

[Glossary](GLOSSARY.md) · [Contributing](CONTRIBUTING.md) · [Citation](CITATION.cff) · [Security](SECURITY.md)

Copyright (c) 2026 TUM Applied Education Technologies. Licensed under the [MIT License](LICENSE).
