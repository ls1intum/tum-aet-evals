<p align="center">
  <a href="docs/logo-light.svg#gh-light-mode-only"><img src="docs/logo-light.svg#gh-light-mode-only" width="72" height="72" alt="TUM AET Evals logo"></a>
  <a href="docs/logo-dark.svg#gh-dark-mode-only"><img src="docs/logo-dark.svg#gh-dark-mode-only" width="72" height="72" alt="TUM AET Evals logo"></a>
</p>

<h1 align="center">TUM AET Evals</h1>

<p align="center">
  <strong>Evidence for decisions about generative AI applications</strong><br>
  Applied Education Technologies, Technical University of Munich · In design
</p>

TUM AET Evals is an open-source framework and methods cookbook for evaluating and improving generative AI applications throughout their lifecycle. It helps teams decide with evidence whether a change is ready to release, why something failed, and whether a fix holds in production. **Nothing is implemented yet.** This README describes the planned design, and [Contributing](CONTRIBUTING.md) explains how to take part now.

The central unit is a **study**. A study starts with a question or a decision, for example whether a faster model meets the same quality requirements. It could compare response time and output quality on the same cases and report where the faster model meets the requirements, where it falls short, and which cases the comparison covers.

<p align="center">
  <a href="docs/framework-light.svg#gh-light-mode-only"><img src="docs/framework-light.svg#gh-light-mode-only" width="480" alt="Diagram of TUM AET Evals. The cookbook supplies methods and their limits for study design. The runner runs or imports evaluations: it reads cases from a shared, versioned study and adds results. The study holds criteria, runs, annotations, and cases, and is the evidence for a decision record, such as to release, hold, or investigate. After a release, production monitoring can add signals to the study, and a confirmed failure can become a regression case."></a>
  <a href="docs/framework-dark.svg#gh-dark-mode-only"><img src="docs/framework-dark.svg#gh-dark-mode-only" width="480" alt="Diagram of TUM AET Evals. The cookbook supplies methods and their limits for study design. The runner runs or imports evaluations: it reads cases from a shared, versioned study and adds results. The study holds criteria, runs, annotations, and cases, and is the evidence for a decision record, such as to release, hold, or investigate. After a release, production monitoring can add signals to the study, and a confirmed failure can become a regression case."></a>
</p>

## Planned scope

- **Design a study** around a question or decision, and define what evidence would answer it and how to assess it.
- **Curate cases** by designing them, drawing them from an existing dataset, or deriving them from authorized records of real use. Each case records where it came from. The cases have to fit the claim. Estimating how often a problem occurs, for example, needs a representative sample.
- **Run evaluations** on a whole application or a single component. The **runner** will generate new outputs, score recorded ones, or import results from other tools. Each run stores its outputs and the versions it used, so others can check and re-score it.
- **Score outputs automatically** where a check is valid for the criterion. A model used as a judge is trusted only after it agrees well enough with human judgment on similar cases.
- **Record human judgment** against a versioned rubric. When several people rate the same output, their agreement and disagreements stay visible.
- **Compare alternatives** on the same cases under the same protocol, and **record each decision** with its evidence and what would reopen it.
- **Monitor production** by tracking service health and output quality separately. Operational signals, user feedback, and traces can each start an investigation.
- **Reproduce failures** as regression cases and check that each fix holds in later versions and after release. Regression cases stay separate from representative samples.

## Evaluation reports

An **evaluation report** will show the evidence behind a decision. Its **scorecard** will summarize results by criterion, including counts, failed or missing results, and uncertainty where the study supports an estimate. Readers will be able to open the outputs, annotations, and traces behind each number.

## Cookbook

The **cookbook** will explain which methods fit which questions, how to apply them, and what conclusions they support. It will also show how far a small first study can go, so teams can start with one question and a few cases.

## Where it runs

The framework will run **standalone on infrastructure you control**, including on premises. It can run locally, in CI, or next to a deployment. Study definitions and shareable evidence are versioned with the project. **Restricted data stays in approved systems**, and the study refers to it without copying it. Integrations with other tools are optional.

## Project and license

[Glossary](GLOSSARY.md) · [Decisions](docs/decisions/README.md) · [Contributing](CONTRIBUTING.md) · [Citation](CITATION.cff) · [Security](SECURITY.md)

Copyright (c) 2026 TUM Applied Education Technologies. Licensed under the [MIT License](LICENSE).
