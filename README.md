# TUM AET Evals

TUM AET Evals is a framework and cookbook for evaluating and improving generative AI applications throughout their lifecycle. It connects study design, reproducible evaluations, and production monitoring so researchers and engineering teams can make decisions they can defend with evidence.

> In design. This README describes the intended framework.

## Design a study

Start with a question or a decision. State the intended use, what could go wrong, and what evidence would change your mind. Curate a dataset of evaluation cases: inputs, context, and any reference material needed to judge the result. Use synthetic cases to catch specific failures, held-out cases to check whether changes hold beyond development, and representative samples to estimate how often a problem occurs in production.

The **cookbook** explains when to use a method, how to apply it, and what its results can support. It covers deterministic checks, independent human annotation, model-based evaluation, and comparisons between application versions. Use proven methods where they fit the question; validate a model-based evaluator against human judgments before relying on it for a decision.

## Run evaluations and inspect evidence

The **runner** executes evaluations or imports results from another tool. Evaluate an application end to end or examine an individual component, such as retrieval or classification. Record the dataset, application configuration, evaluator, and rubric versions. Keep individual outputs, annotations, and failures. Compare runs to see what changed and whether they followed the same evaluation protocol.

The **evaluation report** is more than a scorecard. The scorecard summarizes results by criterion, with counts, missing results, and uncertainty where justified. Comparison views show which cases improved or regressed, including differences hidden by an average. Open a case to inspect outputs, references, annotations, and traces where available. Trend views connect changes in production to the versions that served them. These views use the same evaluation records.

## Use results in development and production

Run fast checks in CI and use broader comparisons to inform release decisions. Record what justified the decision, what to monitor after rollout, and when to investigate or roll back. Deployment remains the application's responsibility.

Use production monitoring to distinguish service health, such as response time and errors, from output quality. Turn confirmed failures into regression cases. When a real case cannot be shared, reproduce the behavior with a synthetic case and record what changed. Verify the fix against the case and check whether it holds in production. Review stale cases, references, and evaluators as the application changes.

## Keep studies portable

Start with one evaluation and add evidence where it changes a decision. The framework is designed to run on premises without requiring a hosted evaluation platform. Keep study definitions and shareable evidence versioned with the project; keep restricted data in approved storage. Integrations can supply runs, annotations, or production signals without becoming a requirement for reproducing the evaluation.

A project of the Applied Education Technologies research group at the Technical University of Munich.

[Glossary](GLOSSARY.md) · [Contributing](CONTRIBUTING.md) · [Citation](CITATION.cff) · [Security](SECURITY.md) · [MIT License](LICENSE)
