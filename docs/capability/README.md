# Shared model-evaluation capability documentation

This directory records the proposed shared model-evaluation and release-quality capability, its scope and consumer boundaries, evidence requirements, governance, research comparators, provisional naming status, and package-entry questions.

## Documents

- [Capability overview](overview.md) — purpose, current disposition, intended role, and package-entry conditions.
- [Capability scope and ownership boundaries](scope.md) — proposed feature matrix and what remains consumer-owned.
- [Evaluation and evidence requirements](evaluation-and-evidence.md) — dataset versioning, task metrics, regression, human review, monitoring, safety tests, release gates, and observability.
- [Data governance and readiness](governance.md) — permission, provenance, split isolation, evaluation-data restrictions, privacy, tenant boundaries, and consumer obligations.
- [Research landscape](research-landscape.md) — adjacent evaluation tools and capability gaps.
- [Competitive landscape](competitive-landscape.md) — directional comparison with Promptfoo, DeepEval, and OpenAI Evals.
- [Naming status](naming.md) — provisional internal label and unverified external identifiers.
- [Package-entry discovery questions](discovery-questions.md) — evidence required before any package or service is authorized.

## Current status

The capability remains **DEFER as a standalone repository/package; PACKAGE/EXTEND by default**. This repository currently exists, but it is not an approved canonical package home. No standalone product, package, service, or implementation is authorized by the current disposition.

No canonical owner, confirmed consumer, versioned contract, package form, dependency policy, supported runtime, benchmark suite, metric threshold, production monitor, or release gate is established. The documents describe a proposed capability boundary, not delivered functionality.

## Documentation principles

- Keep evaluation datasets versioned, permissioned, attributable, and split-isolated.
- Use task-specific metrics; do not collapse unrelated model behaviors into one universal score.
- Preserve model, prompt, embedding, dataset, and configuration version references.
- Include golden, adversarial, and multilingual regression cases.
- Keep human annotation, adjudication, disagreement, and reviewer audit visible.
- Monitor quality proxies, latency, cost, failures, drift, and data quality without replacing domain acceptance.
- Treat privacy leakage, permission boundaries, refusal/abstention, and tenant isolation as explicit test dimensions.
- Each consumer owns domain thresholds, acceptance, UX, data, and regulated/safety decisions.
- Never train on evaluation data without explicit dataset-governance approval.
- A generic benchmark pass does not establish clinical, legal, safety, financial, or other domain acceptance.
- Do not introduce an API, schema, package form, runtime, provider, deployment, or architecture decision through documentation.
