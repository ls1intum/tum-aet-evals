# Glossary

These terms describe the research and operational workflow, not an API or a file format. Use the same terms in the cookbook, runner, reports, and documentation.

## Study design

| Term | Meaning |
| --- | --- |
| **Study** | An investigation organized around a research question or a decision. Its design specifies the conditions, cases, evaluation methods, and what the evidence can support. A study can include multiple evaluations. |
| **Evaluation** | A procedure for measuring or judging an application's behavior against defined criteria. An evaluation can assess one configuration or compare several. |
| **Evaluation case** | One unit of evaluation, such as a question, a conversation, a task, or an artifact in context. A case can include inputs, constraints, and reference material. Use **case** where the context is clear. |
| **Dataset** | A collection of cases used for a defined purpose, such as development, a held-out comparison, or regression testing. Record its version and how cases were selected. |
| **Benchmark** | A documented evaluation protocol with defined cases, criteria, and reporting rules that supports comparisons. A dataset on its own is not a benchmark. |
| **Reference** | The answer, source, artifact, or set of acceptable outcomes used to judge a result. Use **reference answer** for a proposed answer; do not call a model-drafted answer ground truth. |

## Execution and measurement

| Term | Meaning |
| --- | --- |
| **Application configuration** | The versioned code, prompts, models, settings, tools, and data sources that determine how the application runs. |
| **Baseline / candidate** | The reference configuration and the configuration under comparison. A baseline need not be the current production version. |
| **Run** | One execution of a defined evaluation against one application configuration and dataset. Record the conditions and outcomes, including attempts that did not produce usable results. A comparison relates two or more runs. |
| **Trial** | One attempt to execute a case under one application configuration. Repeating a case creates another trial, not another case. This is a runner term, not the name of the study. |
| **Criterion / rubric** | A criterion states what to judge. A rubric defines the criteria and the instructions or anchors for applying them consistently. |
| **Evaluator** | A procedure that applies a criterion, such as a deterministic check, a human assessment, or an LLM-as-judge. An automated scoring implementation is a **scorer**. |
| **Annotation / rating** | An annotation is a recorded human judgment attached to the exact output and rubric version. A rating is a categorical or numeric judgment within that record. Retain independent judgments separately from any resolution. |
| **Score / metric** | A score is the result of applying a criterion to an individual output or case execution. A metric is a defined quantitative measure, such as error rate or median response time. State how it is calculated and what it counts. |
| **Reproducibility / replay** | Reproducibility requires enough information to check how a result was produced. Replay applies an evaluation to recorded outputs without generating them again. A new run can differ even under the same configuration. |

## Reporting and operation

| Term | Meaning |
| --- | --- |
| **Evaluation report / scorecard** | The report presents results, limitations, and supporting evidence. The scorecard is its summary by criterion, not a single overall grade. |
| **Decision record** | A record of a release or investigation decision, its supporting evidence, and what would reopen it. |
| **Trace** | A record of what happened during an application execution, such as retrieval, tool use, model calls, and timing. A trace can help explain a result; it is not itself a quality judgment. |
| **Production monitoring** | Observing an application in use to detect changes that warrant investigation. Keep service health and output quality distinct. |
| **Regression / regression case** | A regression is a deterioration in behavior relative to an expected or previous result. A regression case captures a known failure mode; a regression test checks whether it recurs. |
| **Provenance** | The origin and version of a case, output, or judgment, including changes made to it. A synthetic case derived from a production failure should document what it preserves and what it changes. |

Use direct verbs: **design** a study, **curate** a dataset, **run** an evaluation, **annotate** an output, **compare** runs, **report** results, **monitor** production, and **reproduce** a failure.

## Term choices

- From [Ichnaea](https://github.com/hephaestus-build/ichnaea), keep **case**, **trial**, and **run**, and use **baseline** for its **base**. Keep comparisons separate from runs. Keep **non-inferiority margin**, **A/A test**, and specific decision rules in the recipes that use them.
- [Inspect](https://inspect.aisi.org.uk/tasks.html) calls a case a **sample** and separates [scorers from metrics](https://inspect.aisi.org.uk/metrics.html). [HELM](https://crfm.stanford.edu/2022/11/17/helm.html) uses **scenario** for a broader task and setting. Use **case** for the individual unit so it is distinct from a sample drawn for analysis.
- [ACM SIGSOFT’s Empirical Standards](https://www2.sigsoft.org/EmpiricalStandards/) and the [NIST AI Risk Management Framework GenAI Profile](https://doi.org/10.6028/NIST.AI.600-1) inform the distinct roles of study design, evaluation, and monitoring.
