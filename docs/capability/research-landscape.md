# Research landscape

## Review scope

The naming and capability research identified three direct developer-tool comparators. This review is directional and does not establish feature parity, a validated market gap, a package decision, or permission to reuse code.

## Adjacent tools

| Tool | Publicly described focus | Overlap | Boundary to validate |
|---|---|---|---|
| [Promptfoo](https://www.promptfoo.dev/docs/) | Open-source CLI/library for LLM evaluation, prompt testing, and red-teaming | Prompt/model evaluation, adversarial tests, and CI integration | The proposed shared capability includes task families beyond LLM prompt tests and additional model-operations evidence; this breadth is a hypothesis, not a proven gap |
| [DeepEval](https://deepeval.com/docs/introduction) | LLM evaluation framework with metrics, datasets, and CI-oriented testing | Evaluation metrics, test datasets, and regression workflows | Determine whether the needed cross-product and cross-modal scope is already covered by its current APIs and ecosystem |
| [OpenAI Evals](https://github.com/openai/evals) | Evaluation framework and dataset/benchmark workflows | Custom evaluation tasks, datasets, and repeatable model comparisons | Define whether the capability needs to add consumer-owned human review, drift/operations evidence, and release gates beyond a benchmark framework |

## Capability gap hypothesis

The proposed shared boundary combines:
- Evaluation datasets with provenance, permissions, labels, and split isolation.
- Task-specific metrics across extraction, retrieval, forecasting, vision, speech, classification, and generation.
- Golden/adversarial/multilingual regression.
- Human review and adjudication.
- Model/prompt/embedding/dataset/config version references.
- Runtime quality, latency, cost, failure, drift, and data-quality monitoring.
- Safety/policy tests and release qualification evidence.

The research does not prove that these capabilities require a new repository or package. Existing tools, owner repositories, or consumer-local extensions may be sufficient. The current default remains PACKAGE/EXTEND, with standalone creation deferred.

## Reuse and licensing caution

No code was adopted or copied by this documentation change. Before any reuse, inspect the exact repository revision, license, dependency licenses, maintenance, security posture, supported runtimes, and compatibility. Do not infer a code license from documentation or a product website.

## Research limitations

- No live package-registry collision checks were completed.
- No current feature-by-feature hands-on comparison or benchmark was run.
- No package, CLI, SDK, service, runtime, or canonical owner was selected.
- No actual consumer integration or maintainer confirmation was obtained.
- No market, buyer, pricing, or willingness-to-pay research was completed.
