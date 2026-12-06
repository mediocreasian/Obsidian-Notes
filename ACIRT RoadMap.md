# ACIRT — Project Roadmap

## M0 — Research & Project Foundation

**Learning objectives:** FinOps unit economics, competitor architectures and project scoping.

- [ ] Investigate MarginCI and Bencher
- [ ] Review Infracost and OpenTelemetry architecture
- [ ] Define cost terminology and MVP boundaries
- [ ] Create project overview and architecture decision records
- [ ] Initialize Java Maven repository

**Definition of done:** Documented problem statement, scope and competitor assessment.

## M1 — Deterministic Cost Engine

**Learning objectives:** Financial data modelling, BigDecimal and rate-card design.

- [ ] Define resource usage model
- [ ] Define business outcome model
- [ ] Implement fixed per-call rate cards
- [ ] Implement total cost and cost per success
- [ ] Implement baseline versus candidate comparison
- [ ] Implement unit tests

**Definition of done:** Calculate cost regressions from synthetic JSON inputs.

## M2 — Policy Engine & CLI

**Learning objectives:** CLI development, configuration parsing and quality gates.

- [ ] Implement YAML configuration
- [ ] Implement configurable regression thresholds
- [ ] Implement PASS, FAIL, INCONCLUSIVE and ERROR
- [ ] Implement JSON and console reports
- [ ] Implement CLI exit codes
- [ ] Implement reproducibility and input validation

**Definition of done:** A standalone CLI capable of enforcing cost policies.

## M3 — Runtime Measurement

**Learning objectives:** WireMock, integration testing and observable resource consumption.

- [ ] Build sample Spring Boot payment service
- [ ] Create mock fraud screening API
- [ ] Create mock payment gateway API
- [ ] Measure actual request counts
- [ ] Execute baseline and candidate workloads
- [ ] Generate usage reports automatically

**Definition of done:** Detect a real application-level cost regression in a synthetic payment workflow.

## M4 — CI/CD Integration

**Learning objectives:** Artifact generation, pipeline integration and merge request reports.

- [ ] Automate baseline and candidate tests
- [ ] Generate JUnit-compatible reports
- [ ] Integrate GitHub Actions
- [ ] Create GitLab integration example
- [ ] Package FinCost as a container

**Definition of done:** Automatically detect and report cost regressions before merge.

## M5 — Distributed Cost Intelligence

**Learning objectives:** OpenTelemetry, trace correlation and asynchronous workflow attribution.

- [ ] Ingest OpenTelemetry spans
- [ ] Define financial workflow correlation identifiers
- [ ] Associate usage with individual business operations
- [ ] Support multi-service execution
- [ ] Detect duplicated or missing observations
- [ ] Evaluate instrumentation overhead

**Definition of done:** Compare costs across multiple distributed services.

## M6 — BYOM AI Analysis

**Learning objectives:** Spring AI, model abstractions, structured outputs and AI guardrails.

- [ ] Define AI analysis provider interface
- [ ] Integrate the first LLM provider
- [ ] Integrate a second provider
- [ ] Build evidence-based analysis prompts
- [ ] Sanitize source code and trace context
- [ ] Implement inference budgets and provider restrictions
- [ ] Generate AI advisory reports

**Definition of done:** Consumers can use their own approved LLM to investigate cost regressions.

## M7 — Initial Open-source Release

**Learning objectives:** Packaging, documentation, developer experience and product validation.

- [ ] Publish sample integration projects
- [ ] Document supported pricing models
- [ ] Document accuracy and measurement limitations
- [ ] Establish licensing and contribution policies
- [ ] Evaluate usability with external developers
- [ ] Publish initial release

**Definition of done:** A documented, reusable and self-hostable cost regression toolkit.