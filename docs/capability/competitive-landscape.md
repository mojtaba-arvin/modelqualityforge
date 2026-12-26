# Competitive landscape

## Review scope

This is a directional comparison based on the public documentation identified in naming research. Vendor/project descriptions are not independently validated by a hands-on benchmark. Features, licensing, pricing, and support may change.

## Developer-tool comparators

| Tool | Publicly described capabilities | Overlap | Open question |
|---|---|---|---|
| [Promptfoo](https://www.promptfoo.dev/docs/) | LLM evaluation, prompt testing, red-teaming, datasets, and developer/CI workflows | Prompt/model evaluation and regression | Does a consumer need broader task-specific metrics, human adjudication, drift/operations evidence, and release governance beyond the existing tool? |
| [DeepEval](https://deepeval.com/docs/introduction) | LLM evaluation metrics, datasets, test cases, and CI-oriented workflows | Evaluation harnesses and repeatable model comparison | Which cross-modal task families and model-operations evidence are genuinely missing in the target consumer workflow? |
| [OpenAI Evals](https://github.com/openai/evals) | Evaluation framework and dataset/benchmark workflows | Custom evaluation tasks and model comparisons | Is an additional shared package necessary, or can consumers use/extend existing evaluation frameworks? |

## Positioning hypothesis

ModelQualityForge could be a reusable cross-product capability that combines task-specific evaluation with regression, human adjudication, model/prompt/dataset version references, runtime quality monitoring, safety tests, and release evidence.

This is not a validated differentiator or market gap. The current scope may be better delivered as a package, SDK, adapter, contract, or extension under an existing canonical owner. A standalone service or repository is not justified by the current evidence.

## Required validation

- Confirm the canonical owner and maintainer.
- Obtain explicit confirmation from at least two actual consumers.
- Map each consumer's existing evaluation tools, datasets, metrics, CI gates, and monitoring.
- Identify exactly which shared primitives are missing and which remain domain-owned.
- Demonstrate a stable versioned contract and consumer-facing conformance fixtures.
- Prove that a package/SDK/adapter/contract is the smallest useful distribution form.
- Complete package-registry, domain, social, competitor, and trademark checks only after the distribution form is known.

## Sources

- [Promptfoo documentation](https://www.promptfoo.dev/docs/)
- [DeepEval documentation](https://deepeval.com/docs/introduction)
- [OpenAI Evals repository](https://github.com/openai/evals)
