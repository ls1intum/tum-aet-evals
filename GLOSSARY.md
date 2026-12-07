# Glossary

Use these terms in the cookbook, runner, and reports.

## Study design

| Term | Meaning |
| --- | --- |
| **Study** | An investigation designed to answer a question or inform a decision. The study design specifies the evidence needed, such as evaluation runs, annotations, production signals, or evidence from people using the application, for example observed workflows or learning outcomes. |
| **Evaluation** | A procedure for assessing an application's behavior against defined criteria. A study can include several evaluations. |
| **Criterion** | An aspect of behavior to assess, such as factual correctness or usefulness. |
| **Rubric** | Instructions for applying one or more criteria consistently, often with examples or descriptions for each rating. |
| **Evaluation case** | One unit of evaluation, such as a question, a conversation, or a task, with the input and context needed to assess it. Use **case** when the context is clear. |
| **Dataset** | A collection of cases selected for a defined purpose, such as development, a held-out comparison, or regression testing. |
| **Reference** | Material used to assess an output, such as source evidence, a reference answer, or a set of acceptable answers or end states. |
| **Benchmark** | A documented evaluation protocol with defined cases, criteria, and reporting rules that support comparison. |

## Execution and measurement

| Term | Meaning |
| --- | --- |
| **Application configuration** | The code, prompts, models, settings, tools, and data sources that determine how an application runs. |
| **Baseline** | A configuration used for comparison, such as the current release or a simpler method. |
| **Candidate** | A configuration the evaluation compares with the baseline. |
| **Run** | One execution of an evaluation for a specific application configuration and dataset version. A run generates new outputs or imports outputs from another tool. It does not hold scores. Scores imported with the outputs become an imported assessment. A fresh run of the same evaluation is a **rerun**. |
| **Trial** | One attempt to execute a case within a run. Count each repetition as a separate trial. Trials of the same case are not independent observations. A trial that fails because of infrastructure, the application or its configuration is a failed trial, not a low score. |
| **Output** | What a trial produces for a case, such as a response, a conversation, an action, or a component result. |
| **Evaluator** | An automated procedure that applies a criterion, such as a deterministic check or a model used as a judge. A person applying a criterion produces an annotation. |
| **Annotation** | A recorded human judgment of saved content, such as an application's output or an interview transcript, tied to the exact content it judges and the rubric or codebook version. It can include a rating or an explanation. A summary of several annotations is a metric, not an annotation. |
| **Assessment** | The scores from applying one automated evaluator version to saved outputs. Human judgments are recorded as annotations. Scoring saved outputs again is a **rescore**. It creates a new assessment and does not call the application. |
| **Score** | A result of applying a criterion to one output or to a pair of outputs for the same case. It can come from an automated evaluator, as part of an assessment, or from an annotation, and can be a number, a category, a preference, or a pass or fail judgment. |
| **Result** | What a check or an analysis returned, quantitative or qualitative, such as an estimate with its uncertainty, a set of coded themes, or a gate result. |
| **Metric** | A quantity computed from scores or measurements, such as error rate or median response time. State how it is calculated, whether it counts cases or trials, and how trials of the same case are combined. |
| **Provenance** | Where a case, output, or judgment came from and what changed or produced it. |

## Reporting and operation

| Term | Meaning |
| --- | --- |
| **Finding** | A scoped observation or interpretation worth surfacing. It states its scope, cites the exact results and evidence that support it, and names its material limits. A finding drafted by automation stays a draft until a person endorses it. |
| **Conclusion** | A person's answer to a study question, citing the findings and evidence it rests on. |
| **Evaluation report** | A presentation of findings, results, supporting evidence, and limitations that readers can inspect. |
| **Scorecard** | The part of an evaluation report that summarizes results by criterion. |
| **Decision record** | A record of a decision, the evidence supporting it, and what would cause it to be reconsidered. |
| **Trace** | A record of events during an application execution, such as retrieval, tool calls, and timing. |
| **Signal source** | A source of observations recorded outside any study, such as user feedback or traces from production. It records its owner, how items are selected, and how they may be used. |
| **Production monitoring** | Observation of a live application to detect changes that need investigation. |
| **Regression case** | A case that reproduces a known failure. A regression test checks whether the failure returns in a later configuration. |

## Writing conventions

**Design** a study. **Curate** cases. **Run** an evaluation. **Score** an output. **Annotate** an output. **Compare** runs. **Report** results. **Monitor** production. **Reproduce** a failure.

Use **reference answer** for an answer accepted as correct for a case, **annotation** for a recorded human judgment, and **comparison** for an analysis of two or more runs. Use **rerun** for a fresh run and **rescore** for scoring saved outputs again. Keep **result**, **finding**, **conclusion**, and **decision** apart: a check returns a result, a finding cites results, a conclusion answers a study question, and a decision record records an action.

## Terminology references

**Standards.** The [ACM SIGSOFT Empirical Standards](https://www2.sigsoft.org/EmpiricalStandards/) inform the use of **study** for the design and evidence behind a conclusion.

**Peer-reviewed research.** [HELM](https://openreview.net/forum?id=iO4LZibEqW) (TMLR, 2023) separates scenarios (task, domain, and language) from metrics (what to measure). [SPHERE](https://aclanthology.org/2025.findings-acl.70/) (Findings of ACL, 2025) documents who participates in an evaluation. This glossary separates annotators, who judge application behavior, from people whose use of the application provides evidence.

**Software documentation.** These pages describe how current tools work, not research evidence. [Inspect](https://inspect.aisi.org.uk/tasks.html) calls the individual unit a *sample* and separates [scorers from metrics](https://inspect.aisi.org.uk/metrics.html). [Langfuse](https://langfuse.com/docs/evaluation/core-concepts) uses datasets and experiment runs for offline evaluation and scores traces from production. [MLflow](https://mlflow.org/docs/latest/genai/eval-monitor) groups evaluation and monitoring and uses tracing for both. Other tools name the same objects differently. A case corresponds to an Inspect *sample* or a Langfuse *dataset item*. An evaluator corresponds to a *scorer* in Inspect and MLflow, and a model used as a judge is often called an *LLM judge*. A run corresponds to a Langfuse *experiment run* or an Inspect eval log. Repeated trials correspond to Inspect *epochs*, and a reference answer corresponds to an Inspect *target* or a Langfuse *expected output*.
