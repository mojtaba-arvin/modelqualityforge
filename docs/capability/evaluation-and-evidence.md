# Evaluation and evidence requirements

## Purpose

This document describes the proposed evaluation and release-evidence behaviors. It is not a metric standard, benchmark selection, API, schema, model design, or implementation contract.

## Evaluation dataset requirements

Every evaluation set should have:
- Stable dataset identity and version.
- Owner, provenance, source, license/permission, and allowed purpose.
- Label schema, label provenance, reviewer/adjudication status, and known limitations.
- Population, date range, task, and sampling method.
- Train/validation/test or benchmark split definitions with isolation rules.
- Duplicate, leakage, contamination, and overlap checks.
- Retention, deletion, correction, and access controls.

Evaluation datasets are permissioned assets. A public benchmark listing or repository license does not automatically grant rights to all underlying data, derivative labels, or commercial use.

## Task-specific metrics

Metrics must reflect the task and consumer decision. Examples include:
- **Extraction:** field-level exactness, completeness, evidence/citation fidelity, and unsupported-value rate.
- **Retrieval:** recall/precision at K, ranking quality, evidence coverage, and retrieval failure rate.
- **Forecasting:** horizon-specific error, calibration, interval coverage, and performance by segment/regime.
- **Vision:** per-class precision/recall, mAP where appropriate, false-negative/false-positive review, and robustness by camera/condition.
- **Speech:** WER/CER, diarization error, intent/slot quality, and subgroup/language coverage.
- **Classification/ranking:** per-class precision/recall, PR-AUC, calibration, threshold sensitivity, and subgroup behavior.
- **Generation:** task-specific rubric, factual/evidence support, instruction adherence, refusal/abstention, and human preference where appropriate.

These are examples, not mandatory metrics or universal thresholds. No single score can represent quality across unrelated tasks.

## Regression suites

A proposed regression suite may include:
- Golden/reference cases.
- Adversarial and boundary cases.
- Missing, malformed, unauthorized, stale, and ambiguous inputs.
- Multilingual and Persian cases where relevant to the consumer.
- Prior-release comparisons and known regressions.
- Negative cases for refusal, abstention, privacy leakage, and permission boundaries.

A regression result must identify the exact dataset, labels, model/prompt/configuration references, metric definition, and evaluation run.

## Human review

Where automated metrics are insufficient or the decision is consequential, the consumer may require:
- Annotation and reviewer qualification.
- Independent or double review.
- Adjudication of disagreement.
- Reason codes and corrected labels.
- Reviewer identity/role and audit trail.
- Explicit separation between model score and human decision.

The shared capability does not decide which outputs are acceptable for a domain.

## Version and provenance references

Evaluation evidence should reference the exact:
- Model/version or immutable model artifact.
- Prompt/template version.
- Embedding/retrieval configuration.
- Dataset and label version.
- Metric implementation/configuration.
- Evaluation harness and dependency version.
- Runtime/configuration where relevant.

These are references and evidence links, not a decision to implement a full registry.

## Runtime quality monitoring

Proposed monitoring categories:
- Quality proxies and post-deployment outcome signals.
- Latency and availability.
- Inference or processing cost.
- Failures and degraded modes.
- Data quality, missingness, schema drift, and freshness.
- Model/prompt behavior drift.
- Safety/policy violations and abstention behavior.

Each consumer defines its own SLOs, alert thresholds, escalation, and response authority.

## Safety and policy tests

Candidate test categories include:
- Policy boundaries and prohibited-output cases.
- Refusal and abstention behavior.
- Privacy leakage and sensitive-data exposure.
- Permission and authorization checks.
- Tenant-isolation and cross-customer access attempts.
- Adversarial, malformed, and boundary inputs.

These tests do not constitute a complete safety case or regulatory approval.

## Release gates and rollback evidence

A consumer-defined release gate may require:
- Explicit task/domain thresholds.
- Regression comparison against the prior approved version.
- Canary evaluation and limited rollout evidence.
- Human approval or domain-owner sign-off.
- Monitoring readiness and known failure modes.
- Rollback criteria and evidence that rollback is possible.

The shared capability may provide mechanics and evidence; the consumer owns the threshold and release decision. A generic benchmark pass never authorizes a regulated or consequential product release.

## Observability and sensitive-data handling

Trace inputs and outputs sufficiently to reproduce evaluation and investigate behavior while applying:
- Sensitive-data redaction.
- Tenant isolation.
- Least privilege and access audit.
- Purpose-bound retention and deletion.
- Restricted access to raw prompts, outputs, and evaluation examples.

No actual benchmark, metric threshold, monitoring system, release gate, or rollback process is selected or running.
