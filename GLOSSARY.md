# Glossary

Use these terms in the cookbook, runner, and reports. They describe the work, not the software interfaces.

## Study design

| Term | Meaning |
| --- | --- |
| **Study** | An investigation designed to answer a question or inform a decision. A study specifies what evidence it needs and what conclusions that evidence can support. |
| **Evaluation** | A procedure for assessing an application's behavior against defined criteria. A study can include several evaluations. |
| **Criterion** | An aspect of behavior to assess, such as factual correctness or usefulness. |
| **Rubric** | Instructions for applying one or more criteria consistently, often with examples or descriptions for each rating. |
| **Evaluation case** | One unit of evaluation, such as a question, a conversation, or a task, with the input and context needed to assess it. Shorten to **case** where the meaning is clear. |
| **Dataset** | A collection of cases selected for a defined purpose, such as development, a held-out comparison, or regression testing. |
| **Reference** | Material used to assess an output, such as source evidence, a reference answer, or a set of acceptable outcomes. |
| **Benchmark** | A documented evaluation protocol with defined cases, criteria, and reporting rules that support comparison. A dataset alone is not a benchmark. |

## Execution and measurement

| Term | Meaning |
| --- | --- |
| **Application configuration** | The code, prompts, models, settings, tools, and data sources that determine how an application runs. |
| **Baseline** | The configuration used as a point of comparison, not necessarily the one in production. |
| **Candidate** | A configuration being assessed against a baseline. |
| **Run** | One execution of an evaluation for a specific application configuration and dataset. Compare runs to assess changes. |
| **Trial** | One attempt to execute a case within a run. Repeating the same case adds a trial, not a case. |
| **Evaluator** | A procedure that applies a criterion, such as a deterministic check, human assessment, or model-based assessment. |
| **Annotation** | A recorded human judgment tied to an exact output and rubric version. It can include a rating or an explanation. |
| **Score** | A result of applying a criterion to an individual output or trial. It can be a number, a category, or a pass or fail judgment. |
| **Metric** | A defined quantitative measure, such as error rate or median response time. State how it is calculated and what it counts. |
| **Provenance** | Where a case, output, or judgment came from and what changed or produced it. |

## Reporting and operation

| Term | Meaning |
| --- | --- |
| **Evaluation report** | A presentation of results, supporting evidence, and limitations that readers can inspect. |
| **Scorecard** | The part of an evaluation report that summarizes results by criterion. |
| **Decision record** | A record of a decision, the evidence supporting it, and what would cause it to be reconsidered. |
| **Trace** | A record of events during an application execution, such as retrieval, tool calls, and timing. |
| **Production monitoring** | Observation of a live application to detect changes that need investigation. |
| **Regression case** | A case that reproduces a known failure in an affected configuration. A regression test checks whether the failure recurs. |

## Writing conventions

**Design** a study. **Curate** cases. **Run** an evaluation. **Score** an output. **Annotate** an output. **Compare** runs. **Report** results. **Monitor** production. **Reproduce** a failure.

Use **reference answer**, not *ground truth*, for a proposed answer. Use **human judgment** for the act and **annotation** for the record. Use **run** for the execution and **comparison** for what relates runs.

## Terminology references

The [ACM SIGSOFT Empirical Standards](https://www2.sigsoft.org/EmpiricalStandards/) inform the use of **study** for the design and evidence behind a conclusion. [Inspect](https://inspect.aisi.org.uk/tasks.html) calls the individual unit a *sample* and separates [scorers from metrics](https://inspect.aisi.org.uk/metrics.html). [HELM](https://crfm.stanford.edu/2022/11/17/helm.html) distinguishes the broader scenario from the metric. [Langfuse](https://langfuse.com/docs/evaluation/core-concepts) uses datasets and experiment runs for offline evaluation and scores traces from production. [MLflow](https://mlflow.org/docs/latest/genai/eval-monitor) distinguishes evaluation, tracing, and monitoring. The [ACM SIGSOFT Empirical Standards](https://www2.sigsoft.org/EmpiricalStandards/) ground the distinction between a study and the evaluations it uses.
