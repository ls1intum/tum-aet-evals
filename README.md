# TUM AET Evals

> In design. The first implementation will be tested with a live chatbot.

TUM AET Evals is a framework and cookbook for continuous evaluation of generative AI applications. The goal is to help researchers and engineers build evaluations they can reproduce and use to make decisions, from the first experiment to production.

A chatbot can retrieve the right page and still give the wrong answer. Those are different failures and call for different checks. The framework is designed around that distinction: curate cases for the question, combine automated measures with human judgment where useful, and compare changes against a versioned baseline. When monitoring reveals a failure, turn it into a case the next version has to pass.

## Design principles

- **Start with the claim.** Define what you want to learn and choose evidence that can support it. A small synthetic suite can catch known failures; a production sample answers a different question.
- **Make results inspectable.** Record the cases, application configuration, and scoring criteria. Keep missing results and disagreements visible, and explain where the conclusions apply.
- **Keep studies portable.** Version study definitions and shareable evidence with the code. Keep the runner usable on premises without requiring a hosted evaluation platform.

A project of the Applied Education Technologies research group at the Technical University of Munich.

[Contributing](CONTRIBUTING.md) · [Citation](CITATION.cff) · [Security](SECURITY.md) · [MIT License](LICENSE)
