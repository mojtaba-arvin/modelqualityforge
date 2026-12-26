# Data governance and readiness

## Current readiness

No canonical evaluation dataset, benchmark suite, metric threshold, consumer contract, or production monitoring source has been selected or acquired for this capability. No consumer data, model output, prompt, embedding, or evaluation artifact is committed as a shared dataset.

The capability remains **DEFER standalone repository/package; PACKAGE/EXTEND by default**. Data governance is a prerequisite for any future package or consumer integration.

## Dataset ownership and permissions

Before an evaluation dataset is used:
1. Identify the data owner and accountable consumer.
2. Record source, provenance, collection context, license, contract, and permitted purpose.
3. Confirm whether access, evaluation, derivative labels, storage, sharing, and commercial use are allowed.
4. Define dataset version, label version, split isolation, and known limitations.
5. Define retention, correction, deletion, revocation, and audit obligations.
6. Keep third-party dataset rights separate from the license of any code that loads or evaluates the data.

A public listing or software repository license is not blanket permission for underlying images, documents, speech, records, annotations, or customer data.

## Evaluation-data isolation

Evaluation sets must remain isolated from training and tuning by default. Never train, fine-tune, select prompts against, or otherwise optimize on evaluation data without explicit dataset-governance approval and a documented split/contamination policy.

Golden, adversarial, and held-out cases must be protected against accidental inclusion in training or prompt-development loops. Preserve dataset and split lineage for every reported metric.

## Privacy and sensitive data

Evaluation artifacts may contain personal, customer, clinical, financial, employment, legal, or operational information. Apply:
- Data minimization and purpose limitation.
- Sensitive-data redaction where appropriate.
- Least-privilege access and reviewer authorization.
- Tenant isolation and prevention of cross-customer data exposure.
- Encryption, audit, retention, deletion, and revocation.
- Restricted access to raw prompts, outputs, embeddings, labels, and reviewer notes.

No cross-customer pooling or shared training is authorized by this document.

## Consumer and domain authority

Each consumer retains:
- Data ownership and access permission.
- Domain-specific label definitions and adjudication.
- Metrics, thresholds, and acceptance decisions.
- UX, operational policy, and final decisions.
- Clinical, legal, safety, financial, employment, or other regulated approval.
- Release authority and rollback decision.

A shared benchmark or generic test suite does not establish product-specific acceptance. The shared capability does not make domain decisions.

## Package-entry readiness

Before any package/SDK/adapter/contract is authorized:
- An accountable canonical maintainer and repository owner must be named.
- At least two actual consumers must be identified with explicit maintainer confirmation.
- A stable versioned contract, dependency policy, supported runtimes, compatibility, and deprecation strategy must be defined.
- Consumer-facing acceptance tests and conformance fixtures must exist.
- The smallest suitable distribution form must be demonstrated.

A standalone service additionally requires independent deployment/versioning evidence. A standalone repository/package remains deferred under the current disposition.

## Evidence not obtained

No dataset rights review, consumer data access, benchmark execution, cross-consumer integration, privacy/security review, tenant-isolation test, release gate, or production monitor was completed as part of this documentation change.
