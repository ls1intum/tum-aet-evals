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
| **Baseline** | A configuration used for comparison, such as the current release or a simpler method. A baseline reused across comparisons is a saved baseline. |
| **Saved baseline** | A baseline run of the current release on an approved case-set version, kept with its outputs, traces, configuration identity, protocol, and a snapshot of the content the application drew on. Later comparisons and rescores reuse it while it stays comparable. |
| **Drift signal** | A recorded fact that a configuration may no longer behave as it did when its baseline was captured, such as a changed served model identity or a drift check that exceeded its tolerance. |
| **Drift check** | A rerun of a saved baseline's configuration on a declared subset of cases in the current window, compared with the saved outputs. It detects drift since capture. It is not a variation check, which uses the same window and interleaving as the comparison it supports. |
| **Candidate** | A configuration the evaluation compares with the baseline. |
| **Run** | One execution of an evaluation for a specific dataset version and one application configuration, or several configurations whose trials the protocol interleaves in time. A run generates new outputs or imports outputs from another tool. It does not hold scores. Scores imported with the outputs become an imported assessment. A fresh run of the same evaluation is a **rerun**. |
| **Trial** | One attempt to execute a case within a run. Count each repetition as a separate trial. Trials of the same case are not independent observations. A trial that fails because of infrastructure, the application or its configuration is a failed trial, not a low score. |
| **Output** | What a trial produces for a case, such as a response, a conversation, an action, or a component result. |
| **Evaluator** | An automated procedure that applies a criterion, such as a deterministic check or a model used as a judge. Its identity covers its code, runtime, and the data it reads. A person applying a criterion produces an annotation. |
| **Annotation** | A recorded human judgment of saved content, such as an application's output or an interview transcript, tied to the exact content it judges and the rubric or codebook version. It can include a rating or an explanation. A summary of several annotations is a metric, not an annotation. |
| **Assessment** | The scores from applying one automated evaluator version to saved outputs. Human judgments are recorded as annotations. Scoring saved outputs again is a **rescore**. It creates a new assessment and does not call the application. |
| **Score** | A result of applying a criterion to one output or to a pair of outputs for the same case. It can come from an automated evaluator, as part of an assessment, or from an annotation, and can be a number, a category, a preference, or a pass or fail judgment. |
| **Result** | What a check or an analysis returned, quantitative or qualitative, such as an estimate with its uncertainty, a set of coded themes, or a gate result. |
| **Metric** | A quantity computed from scores or measurements, such as error rate or median response time. State how it is calculated, whether it counts cases or trials, and how trials of the same case are combined. |
| **Provenance** | Where a case, output, or judgment came from and what changed or produced it. |
| **Reference provenance** | How a reference was drafted (by a person, a model, the configuration under evaluation, or unknown) and how it was verified. |
| **Validation set** | Human-reviewed cases held apart from the items used to develop and calibrate a judge, used only to validate it. |
| **Variation check** | A comparison of a configuration with an identical copy of itself, also called an A/A check. It uses the same interleaving and time window as the comparison it supports. A flag is a diagnostic, never a false-positive rate. |
| **Integrity digest** | A digest of a record's bytes as stored. It shows that the content a reference points to is unchanged. |
| **Identity digest** | A digest of a declared projection of a case or definition. Under the same projection version, equal identity digests mean the same case or definition, whatever its file, ID, or formatting. |
| **Digest profile** | The versioned rules that produce both digests: parse rules, projection members, the algorithm and the digest string. It stays at version 0 until the first worked studies have tested it. |
| **Lasting commitment** | A change that others rely on to stay as written once merged, such as refining an accepted ADR, declaring a format stable, or changing machine output that scripts depend on. It needs an independent second review. |
| **Resolved record** | The language-neutral, schema-validated definition that a study source evaluates to, one per mode. Plan, run, assess, analyse, and report read only resolved records. |
| **Lock** | A committed record of the exact references and lookups a study resolved to. Only a separate, trusted step updates it. |
| **Configuration phase** | The recorded step that evaluates a TypeScript study source into resolved records. It runs with no secrets and no network, takes inputs only through a declared context, and is evaluated more than once to detect nondeterminism. |
| **Mode** | A named resolution of one study, such as a pull request check or a release run. A study declares which modes produce evidence. |
| **Invariant core** | The members of a study that no mode may change, such as dataset identity, measures, evaluators, rubrics, judges, analyses, gates, margins, and configuration identity. |
| **Extension manifest** | A static file that declares an extension's kind, inputs, credentials by name, network hosts, isolation, determinism, and materiality. It is read without running code. |
| **Materiality** | What a change to an extension means for comparisons: a change of method, configuration, selection, or presentation. |

## Reporting and operation

| Term | Meaning |
| --- | --- |
| **Finding** | A scoped observation or interpretation worth surfacing. It states its scope, cites the exact results and evidence that support it, and names its material limits. A finding drafted by automation stays a draft until a person endorses it. |
| **Conclusion** | A person's answer to a study question, citing the findings and evidence it rests on. |
| **Evaluation report** | A presentation of findings, results, supporting evidence, and limitations that readers can inspect. |
| **Scorecard** | The part of an evaluation report that summarizes results by criterion. |
| **Decision record** | A record of a decision, the evidence supporting it, and what would cause it to be reconsidered. |
| **Trace** | A record of events during an application execution, such as retrieval, tool calls, and timing. |
| **Signal source** | A source of observations recorded outside any study, such as user feedback or traces from production. It records its owner, how items are selected, how they may be used, and when its detection channel was last verified to deliver. |
| **Production monitoring** | Observation of a live application to detect changes that need investigation. |
| **Regression case** | A case that reproduces a known failure. A regression test checks whether the failure returns in a later configuration. |
| **Ordinary sample** | Production units drawn by a declared rule, as a census or a probability sample with recorded inclusion probabilities, and reviewed under a rubric. Only an ordinary sample supports a routine quality estimate. |
| **Triage** | Acting on an incident or a feedback report to confirm a failure and, where useful, turn it into a regression case. Triage never feeds a quality rate. |
| **Release rules** | The gates, margins, coverage floors, critical cases, warning handling, and rollback rules a standing study declares once and changes only by a new version. |
| **Material exception** | A release decision that departs from the release rules, such as releasing on a gate result of not met or invalid. It needs a short written rationale. |

## Writing conventions

**Design** a study. **Curate** cases. **Run** an evaluation. **Score** an output. **Annotate** an output. **Compare** runs. **Report** results. **Monitor** production. **Reproduce** a failure.

Use **reference answer** for an answer accepted as correct for a case, **annotation** for a recorded human judgment, and **comparison** for an analysis of two or more runs. Use **rerun** for a fresh run and **rescore** for scoring saved outputs again. Keep **result**, **finding**, **conclusion**, and **decision** apart: a check returns a result, a finding cites results, a conclusion answers a study question, and a decision record records an action.

## Terminology references

**Standards.** The [ACM SIGSOFT Empirical Standards](https://www2.sigsoft.org/EmpiricalStandards/) inform the use of **study** for the design and evidence behind a conclusion.

**Peer-reviewed research.** [HELM](https://openreview.net/forum?id=iO4LZibEqW) (TMLR, 2023) separates scenarios (task, domain, and language) from metrics (what to measure). [SPHERE](https://aclanthology.org/2025.findings-acl.70/) (Findings of ACL, 2025) documents who participates in an evaluation. This glossary separates annotators, who judge application behavior, from people whose use of the application provides evidence.

**Software documentation.** These pages describe how current tools work, not research evidence. [Inspect](https://inspect.aisi.org.uk/tasks.html) calls the individual unit a *sample* and separates [scorers from metrics](https://inspect.aisi.org.uk/metrics.html). [Langfuse](https://langfuse.com/docs/evaluation/core-concepts) uses datasets and experiment runs for offline evaluation and scores traces from production. [MLflow](https://mlflow.org/docs/latest/genai/eval-monitor) groups evaluation and monitoring and uses tracing for both. Other tools name the same objects differently. A case corresponds to an Inspect *sample* or a Langfuse *dataset item*. An evaluator corresponds to a *scorer* in Inspect and MLflow, and a model used as a judge is often called an *LLM judge*. A run corresponds to a Langfuse *experiment run* or an Inspect eval log. Repeated trials correspond to Inspect *epochs*, and a reference answer corresponds to an Inspect *target* or a Langfuse *expected output*.
