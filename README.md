# TUM AET Evals

TUM AET Evals is a framework and cookbook for evaluating and improving generative AI applications throughout their lifecycle. It covers the evidence teams need to choose a release, investigate a failure, and check a fix in production.

> **Project status:** In design.

A **study** starts with a question. Can a faster model meet the same quality requirements? Compare response time and output quality on the same cases. Report where the candidate meets the requirements, where it falls short, and which cases the comparison covers.

<p align="center">
  <a href="docs/framework-light.svg#gh-light-mode-only"><img src="docs/framework-light.svg#gh-light-mode-only" width="480" alt="Diagram of TUM AET Evals. The cookbook guides study design, and the runner reads cases from a shared, versioned study and adds results. The study holds criteria, runs, annotations, and cases, and is the evidence for a decision record. The decision record says what to watch in production. Production monitoring adds signals to the study, and a confirmed failure becomes a case."></a>
  <a href="docs/framework-dark.svg#gh-dark-mode-only"><img src="docs/framework-dark.svg#gh-dark-mode-only" width="480" alt="Diagram of TUM AET Evals. The cookbook guides study design, and the runner reads cases from a shared, versioned study and adds results. The study holds criteria, runs, annotations, and cases, and is the evidence for a decision record. The decision record says what to watch in production. Production monitoring adds signals to the study, and a confirmed failure becomes a case."></a>
</p>

## Scope

- **Study design and datasets.** Define the question, criteria, and comparison. Include the context and references reviewers need. Use synthetic cases to reproduce failures. Use held-out cases to test changes beyond the development dataset. Use representative production samples to estimate how often problems occur.
- **Evaluation runner.** Evaluate a whole application or one component, or import results from another tool. Record the dataset, application configuration, evaluator, and rubric versions for each run. Check that runs follow the same protocol before comparing them.
- **Scoring and human annotation.** Use deterministic checks for behavior you can specify directly. Collect human annotations for criteria that require judgment. Compare model-based judgments with independent human ratings before using those judgments to inform a release.
- **Reporting and release decisions.** Compare the candidate with the baseline. Record the release decision, the evidence behind it, and what to watch after rollout. Run fast checks in CI and use broader evaluations for decisions that need more evidence.
- **Production monitoring and regression testing.** Track service health and output quality separately. Investigate changes in live behavior. Turn confirmed failures into regression cases and check whether fixes hold after release.

## Evaluation reports

An **evaluation report** shows the evidence behind a decision. Its **scorecard** summarizes results by criterion, with counts, missing results, and uncertainty when the study supports an estimate. Readers can compare runs, examine production trends, and inspect outputs, annotations, and traces.

## Cookbook and runner

The **cookbook** explains when to use a method, how to apply it, and what conclusions it supports. The **runner** executes evaluations locally and in CI. Teams can start with one question and a small dataset.

The framework is designed to run on premises. Version study definitions and shareable evidence with the project. Store restricted data in approved systems. Optional integrations can supply runs, annotations, or production signals.

## Project and license

A project of the Applied Education Technologies research group at the Technical University of Munich.

[Glossary](GLOSSARY.md) · [Contributing](CONTRIBUTING.md) · [Citation](CITATION.cff) · [Security](SECURITY.md)

Copyright (c) 2026 TUM Applied Education Technologies. Licensed under the [MIT License](LICENSE).
