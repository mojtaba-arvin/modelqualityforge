# Package-entry discovery questions

These questions are required to resolve the current PACKAGE/EXTEND/DEFER disposition. They do not prescribe a product architecture or authorize implementation.

## Ownership and consumers

1. Who is the accountable canonical maintainer and repository owner?
2. Which two or more concrete consumers need the same capability, and which maintainers have explicitly confirmed adoption?
3. What is the smallest common capability shared by those consumers?
4. Which requirements are domain-specific and must remain consumer-owned?
5. Which existing owner/repository should be extended before creating a new package or service?

## Product form and contract

6. Is the correct distribution form a library, CLI, SDK, adapter, contract, or service?
7. What evidence proves that the selected form is the smallest suitable distribution boundary?
8. What stable versioned contract is required?
9. Which dependency policy, supported runtimes, compatibility guarantees, and deprecation strategy are required?
10. What would justify an independent service deployment/versioning lifecycle?
11. What conformance fixtures and consumer-facing acceptance tests are required?

## Evaluation datasets and metrics

12. Who owns each evaluation dataset, label set, and permission?
13. What provenance, version, split-isolation, leakage, and retention evidence is required?
14. Which task-specific metrics are needed for extraction, retrieval, forecasting, vision, speech, classification, and generation?
15. How will the consumer define thresholds and prevent a generic score from becoming a domain decision?
16. Which golden, adversarial, multilingual, and regression cases must be protected?
17. Who annotates, adjudicates, resolves disagreement, and audits human review?
18. How are model, prompt, embedding, dataset, and configuration versions referenced?

## Monitoring, safety, and release

19. Which quality proxies, latency, cost, failure, drift, and data-quality signals matter to actual consumers?
20. Which policy-boundary, refusal/abstention, privacy-leakage, and permission checks are required?
21. What sensitive-data redaction, tenant isolation, access logging, retention, and deletion rules apply?
22. Who defines release thresholds, canary requirements, approval hooks, rollback evidence, and release authority?
23. Which consumer-specific safety, clinical, legal, financial, employment, or other regulated validations remain outside the shared capability?

## Readiness and naming

24. What evidence demonstrates that existing tools and owner repositories are insufficient?
25. What actual package/CLI/service namespace, domain, social, competitor, and trademark checks are required after product form selection?
26. What evidence would justify changing the current DEFER standalone disposition?
