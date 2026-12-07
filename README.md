# TUM AET Evals

TUM AET Evals is a framework and cookbook for evaluating and improving generative AI applications throughout their lifecycle. It connects research methods with the decisions teams make about live systems: what to release, what to investigate, and what to change.

> **Project status:** In design.

The starting point is a **study**, not a score. A team considering a faster model needs to know which tasks still work, where quality drops, and whether the speed gain is worth the trade-off. The evaluation should make clear which of those questions the evidence answers and which still need work.

## Scope

- **Study design and datasets.** Define the question, criteria, and comparison. Curate cases with the context and references needed to judge them. Use synthetic cases to catch specific failures, held-out cases to check whether changes hold beyond development, and representative samples to estimate how often problems occur.
- **Evaluation runner.** Run or import evaluations of whole applications or individual components. Record the dataset, application configuration, evaluator, and rubric versions so results can be checked and reproduced.
- **Scoring and human annotation.** Use deterministic checks where possible and human judgment where needed. Check model-based evaluators against independent human ratings before relying on them. Keep disagreements and missing results visible.
- **Reporting and release decisions.** Compare a baseline and candidate, inspect the cases behind a result, and keep a decision record that explains why a release is justified and what to watch after rollout. Use fast checks in CI and broader evaluations when a decision needs more evidence.
- **Production monitoring and regression testing.** Track service health and output quality separately. Investigate changes in live behavior, reproduce confirmed failures as regression cases, and check whether fixes hold after release.

## What the report should show

An **evaluation report** should let a reader inspect the evidence behind a decision. The **scorecard** summarizes results by criterion, with counts, missing results, and uncertainty where justified. Comparison and trend views help readers find what changed, then open the outputs, annotations, or traces behind the change.

## Cookbook and runner

The **cookbook** is for choosing and applying methods: when they fit, how to use them, and what conclusions they support. The **runner** is for executing those evaluations locally and in CI. The aim is to let teams start with one question and a small dataset, then add evidence when it changes a decision.

Designed for standalone, on-premises use. Keep study definitions and shareable evidence versioned with the project, and restricted data in approved storage. Integrations can supply runs, annotations, or production signals without becoming a requirement for reproducing a result.

## Project and license

A project of the Applied Education Technologies research group at the Technical University of Munich.

[Glossary](GLOSSARY.md) · [Contributing](CONTRIBUTING.md) · [Citation](CITATION.cff) · [Security](SECURITY.md)

Copyright (c) 2026 TUM Applied Education Technologies. Licensed under the [MIT License](LICENSE).
