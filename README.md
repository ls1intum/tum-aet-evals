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

- **Study design and datasets.** Define the question, criteria, and comparison, and choose methods that fit the question. Design cases, draw them from an existing dataset, or derive them from authorized observations, and record where each case came from. Select cases that match the claim: a held-out set tests whether a change generalizes, and estimating how often a problem occurs requires a representative sample. A synthetic case can reproduce a known failure without exposing restricted data, but it does not replace representative evidence.
- **Evaluation runner.** Evaluate a whole application or one component, on new or recorded outputs, or import results from another tool. Record the dataset, application configuration, evaluator, and rubric versions for each run so others can check and reproduce the evaluation. Compare runs only when they follow the same protocol.
- **Scoring and human annotation.** Choose an evaluator for each criterion: a deterministic check where the behavior can be specified, human annotation where it requires judgment, or a model-based evaluator once its agreement with independent human ratings is adequate for the decision.
- **Reporting and decisions.** Compare a candidate with a baseline or with other candidates. Record each decision, the evidence behind it, and what would reopen it; for a release, also record what to watch after rollout. Fast checks can run in CI, and decisions that need more evidence can draw on broader evaluations.
- **Production monitoring and regression testing.** Track service health and output quality separately, and investigate changes in live behavior. Capture a confirmed failure as a regression case, from the authorized observation or a synthetic reproduction, and check whether the fix holds after release.

## Evaluation reports

An **evaluation report** shows the evidence behind a decision. Its **scorecard** summarizes results by criterion, with counts, missing results, and uncertainty when the study supports an estimate. Readers can compare runs, examine production trends, and inspect outputs, annotations, and traces.

## Cookbook and runner

The **cookbook** explains which methods fit a question, how to apply them, and what conclusions they support. The **runner** executes evaluations locally, in CI, or alongside a deployment. Teams can start with one question and a small dataset.

The framework is designed to run standalone and on premises. Version study definitions and shareable evidence with the project. Keep restricted data in approved systems and refer to it from the study without copying it. Optional integrations can supply runs, annotations, or production signals.

## Project and license

[Glossary](GLOSSARY.md) · [Contributing](CONTRIBUTING.md) · [Citation](CITATION.cff) · [Security](SECURITY.md)

Copyright (c) 2026 TUM Applied Education Technologies. Licensed under the [MIT License](LICENSE).
