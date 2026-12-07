<p align="center">
  <a href="docs/logo-light.svg#gh-light-mode-only"><img src="docs/logo-light.svg#gh-light-mode-only" width="72" height="72" alt="TUM AET Evals logo"></a>
  <a href="docs/logo-dark.svg#gh-dark-mode-only"><img src="docs/logo-dark.svg#gh-dark-mode-only" width="72" height="72" alt="TUM AET Evals logo"></a>
</p>

<h1 align="center">TUM AET Evals</h1>

<p align="center">
  <strong>Evidence for decisions about generative AI applications</strong><br>
  Applied Education Technologies, Technical University of Munich · In design
</p>

TUM AET Evals is an open-source framework and methods cookbook for evaluating and improving generative AI applications throughout their lifecycle. It is organized around a versioned **study** that connects evaluation results, human judgment, and the decisions they inform, such as releasing or withholding a change, investigating a failure, or checking whether a fix holds. Nothing is implemented yet: this README describes the planned design, and [Contributing](CONTRIBUTING.md) explains how to take part now.

A study starts with a question or a decision. For example, can a faster model meet the same quality requirements? A study could compare response time and output quality on the same cases and report where the candidate meets the requirements, where it falls short, and which cases the comparison covers.

Existing tools already run evaluations, collect annotations, and monitor production, and peer-reviewed work such as [ASSERT](https://aclanthology.org/2026.emnlp-industry.41/) ties reported results to written measurement specifications. The question this project tests is whether a practical workflow that keeps each decision with its versioned evidence leads to better-supported decisions across different applications, at an effort teams can sustain.

<p align="center">
  <a href="docs/framework-light.svg#gh-light-mode-only"><img src="docs/framework-light.svg#gh-light-mode-only" width="480" alt="Diagram of TUM AET Evals. The cookbook supplies methods and their limits for study design. The runner runs or imports evaluations: it reads cases from a shared, versioned study and adds results. The study holds criteria, runs, annotations, and cases, and is the evidence for a decision record, such as to release, hold, or investigate. After a release, production monitoring can add signals to the study, and a confirmed failure can become a regression case."></a>
  <a href="docs/framework-dark.svg#gh-dark-mode-only"><img src="docs/framework-dark.svg#gh-dark-mode-only" width="480" alt="Diagram of TUM AET Evals. The cookbook supplies methods and their limits for study design. The runner runs or imports evaluations: it reads cases from a shared, versioned study and adds results. The study holds criteria, runs, annotations, and cases, and is the evidence for a decision record, such as to release, hold, or investigate. After a release, production monitoring can add signals to the study, and a confirmed failure can become a regression case."></a>
</p>

## Planned scope

- **Design a study.** State the question or decision. Define what evidence would answer it and how to assess it.
- **Curate cases.** Design cases, draw them from an existing dataset, or derive them from authorized records of real use. Record where each case came from and which situations the dataset covers. Match cases to the claim: targeted cases check specific behaviors, cases held out from development test whether a change carries over to the situations they cover, and estimating how often a problem occurs requires a representative sample of a defined population. A synthetic case can reproduce a known failure, but it does not replace representative evidence.
- **Run evaluations.** The **runner** will evaluate a whole application or one component, generate new outputs or score recorded ones, or import results from another tool. Each run will record the dataset, application configuration, evaluator and rubric versions, sampling settings, and the outputs themselves, so others can check and re-score it even when rerunning a hosted or sampled model gives different outputs.
- **Score automatically.** Use an automated evaluator where it is valid for the criterion: a deterministic check where the behavior can be specified, or a model-based evaluator once it agrees well enough with human judgment on cases like those it will score, including known failure types. Check it again when the evaluator or the application changes.
- **Record human judgment.** Annotate against a versioned rubric, without knowing which configuration produced an output when comparing alternatives. When several annotators rate the same output independently, report chance-corrected agreement and how disagreements were resolved, and keep disagreements and missing judgments visible.
- **Record decisions.** When a decision has alternatives, compare them on the same cases under the same protocol, with enough trials to separate a real difference from run-to-run variation. Record what was decided, the evidence behind it, and what would reopen it; for a release, also what to watch and who responds.
- **Monitor production.** Track service health and output quality separately, scoring a stated sample of authorized traffic where outcomes are delayed or never observed. Operational signals, user feedback, and traces can each prompt an investigation, whether the cause lies in the application, its inputs, or a hosted dependency.
- **Reproduce failures.** Turn a selected failure that can be reproduced into a regression case, referring to restricted records rather than copying them, and keep regression cases apart from representative samples. Replaying the case checks the fix in later configurations; monitoring after release checks whether it holds in real use.

## Evaluation reports

An **evaluation report** will show the evidence behind a decision. Its **scorecard** will summarize results by criterion, with counts, failed trials and other missing results, and uncertainty for estimates and differences when the study supports them. Readers will be able to compare runs, examine production trends, and inspect outputs, annotations, and traces.

## Cookbook

The **cookbook** will explain which methods fit a question, how to apply them, and what conclusions they support. Teams will be able to start with one question and a small dataset; the cookbook will say which conclusions a dataset of that size supports.

## Where it runs

The framework is designed to run standalone on infrastructure you control, including on premises: locally, in CI, or alongside a deployment. Version study definitions and shareable evidence with the project. Keep restricted data in approved systems and refer to it from the study without copying it. Optional integrations can supply runs, annotations, or production signals.

## Project and license

[Glossary](GLOSSARY.md) · [Contributing](CONTRIBUTING.md) · [Citation](CITATION.cff) · [Security](SECURITY.md)

Copyright (c) 2026 TUM Applied Education Technologies. Licensed under the [MIT License](LICENSE).
