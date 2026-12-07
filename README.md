# TUM AET Evals

TUM AET Evals is a framework and cookbook for continuous evaluation of generative AI applications. It is designed around the study: a question worth answering, cases and methods that can answer it, and enough evidence for another team to check the conclusion. That evidence helps teams decide what to ship, what to investigate, and what to improve.

Suppose a team wants to switch to a faster model. A useful evaluation shows which tasks still work, where quality drops, and what the latency gain costs in practice. It records the decision and what the comparison did not cover, then gives the team something concrete to check after release.

> In design. This README describes the intended framework.

## What the framework brings together

**Study design and datasets.** Say what you want to learn, which behavior matters, and what would count as convincing evidence. Start with a few targeted cases. Expand the dataset as new failure modes emerge, and keep an independent set of cases for comparisons that inform a release.

**Reproducible evaluation.** The runner is designed to evaluate whole applications and individual steps, such as retrieval or classification. Record what actually ran: the cases, application configuration, and scoring criteria. Compare versions on the same cases so a change in the result can be investigated.

**Human judgment and automated scoring.** Use deterministic checks where the expected behavior can be specified directly, and human ratings for criteria that require judgment. Preserve differences between reviewers rather than replacing them with a single verdict. When a model acts as a judge, check it against independent human ratings for that use case. Keep each rating tied to the exact output and rubric it judged.

**Scorecards and release decisions.** Show results by criterion, with case counts, missing results, and uncertainty where the study supports it. A fast check in CI and a larger pre-release comparison serve different purposes. The scorecard should make clear what the evidence supports and what still needs checking.

**Production monitoring and improvement.** Use live signals to investigate failures and changes in behavior. When a finding is confirmed, preserve what matters in a reproducible case and check that the fix holds after rollout. Regression cases tell you whether known failures recur; representative samples tell you how often problems occur in use.

## How teams would use it

The **cookbook** gives students, researchers, and engineers worked examples for choosing methods, collecting evidence, and interpreting results. The **runner** makes those methods repeatable in local development and CI. A team can start with one small evaluation and add human review, release checks, or production sampling as the application grows.

The core is designed to run on premises. Keep study definitions and shareable evidence versioned with the project, and keep restricted data in approved storage. Integrations can supply runs, ratings, or monitoring signals without becoming a requirement for reproducing the evaluation.

A project of the Applied Education Technologies research group at the Technical University of Munich.

[Contributing](CONTRIBUTING.md) · [Citation](CITATION.cff) · [Security](SECURITY.md) · [MIT License](LICENSE)
