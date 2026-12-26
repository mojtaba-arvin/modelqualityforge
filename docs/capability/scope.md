# Capability scope and ownership boundaries

## Proposed shared capabilities

| Capability | Proposed behavior | Consumer boundary |
|---|---|---|
| Evaluation datasets | Versioned, permissioned test sets with provenance, labels, and split isolation | Consumer/data owner controls dataset rights, labels, retention, and permitted use |
| Task-specific metrics | Configurable metrics for extraction, retrieval, forecasting, vision, speech, classification, and generation | Consumer defines the metric meaning, target population, acceptance threshold, and trade-offs |
| Regression suite | Golden, adversarial, multilingual, and release-to-release cases | Consumer owns domain fixtures and decides whether a regression blocks release |
| Human review | Annotation, adjudication, disagreement tracking, reviewer audit trail | Consumer owns reviewer qualifications, domain adjudication, and final acceptance |
| Version references | Model, prompt, embedding, dataset, and configuration references | Consumer owns model lifecycle and authoritative version registry |
| Runtime monitoring | Quality proxies, latency, cost, failure, drift, and data-quality monitoring | Consumer defines operational SLOs, escalation, and remediation |
| Safety tests | Policy boundaries, refusal/abstention, privacy leakage, and permission checks | Consumer owns its safety case, legal requirements, and domain validation |
| Release gates | Explicit thresholds, canary evaluation, rollback evidence, and approval hooks | Consumer owns thresholds, approvers, release authority, and rollback decision |
| Observability | Traceable inputs/outputs with sensitive-data redaction and tenant isolation | Consumer owns access, retention, privacy, and incident response |

## Cross-cutting use cases

The feature set may support different task families:
- Structured extraction and document understanding.
- Retrieval and evidence-grounded answers.
- Forecasting and time-series prediction.
- Image/frame detection and visual quality.
- Speech recognition, diarization, and conversation tasks.
- Classification, ranking, and risk scoring.
- Text/image/audio generation and response quality.

These examples describe metric families only. They do not imply that one benchmark, dataset, model, runtime, or acceptance threshold is appropriate across domains.

## Explicit exclusions

- Domain-specific acceptance decisions or policy.
- Clinical, legal, safety, financial, employment, or other regulated approval.
- Product-specific model runtime, inference serving, training, or feature-store ownership.
- A full model registry or deployment platform.
- A generic universal model-quality score.
- Automatic release approval without consumer-defined thresholds and authorized approvers.
- Cross-customer pooling or training on evaluation data without explicit dataset-governance approval.
- Replacing consumer-owned data, UX, operational workflow, or safety validation.
- Standalone service deployment without independent deployment/versioning evidence.
- Standalone repository/package implementation under the current disposition.

## Consumer responsibilities

Each consuming product must:
- Own its domain-specific test cases, labels, metrics, and thresholds.
- Establish data permissions, provenance, privacy, retention, and allowed training/evaluation use.
- Define its target population, time horizon, and split strategy.
- Determine whether human review is required and who is qualified to adjudicate.
- Approve safety, legal, clinical, financial, employment, and other regulated outcomes.
- Decide release acceptance, canary, rollback, and operational escalation.
- Provide conformance fixtures and consumer-facing acceptance tests for any shared package contract.

A passing generic benchmark does not establish clinical, legal, safety, financial, or other domain acceptance.

## Current disposition

The current default is **PACKAGE/EXTEND**, with standalone repository/package creation **DEFERRED**. No package form, API, schema, dependency, runtime, provider, deployment, or architecture is selected.
