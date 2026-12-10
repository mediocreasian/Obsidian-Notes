# Development Roadmap

> [!info] FinDoc · Note 09/09
> Testing, observability, development milestones and remaining design work.
> Updated 8 December 2026: approved simplified MVP design; original business requirements retained.
>
> Original numbered sections retained where applicable.

Back to [[01 - Project Overview]].

---

## 27. Testing and Observability

### MCP Server Testing

- Unit tests for service layer logic.
- Unit tests for request validation.
- Repository integration tests.
- PostgreSQL integration tests.
- Liquibase migration tests.
- MCP tool discovery tests.
- MCP tool invocation tests.
- Authentication and authorisation tests.
- Transaction rollback tests.
- Idempotency and duplicate detection tests.
- Atomic finalisation rollback and stale claim recovery.
- User-only category approvals and rule management.
- Overlapping/corrected statement handling and reporting safeguards.

Testcontainers may be evaluated for PostgreSQL integration testing.

### Agent Testing

- Bank identification tests.
- PDF extraction tests.
- Transaction normalisation tests.
- Financial reconciliation tests.
- File storage tests.
- Duplicate statement tests, including consolidated PDF retries.
- Multi-account page transitions and repeated headers.
- DBS running-balance and credit-card liability reconciliation.
- Internal transfer pair matching and ambiguous counterparts.
- Contextual merchant/amount rule, effective-date changes and manual overrides.
- PayLah/PayNow reporting, cashback/refund offsets and OTHER review status.
- Historical recurrence evidence and missed statements.
- MCP Client integration tests.
- LLM structured response tests.
- Recurring transaction detection tests.
- Retry and recovery tests.

Use synthetic or anonymised bank statements for testing.

### Container Testing

- Verify Docker images build successfully.
- Verify application startup.
- Verify non-root execution.
- Verify environment configuration.
- Verify persistent volume permissions.
- Verify service-to-service networking.
- Verify health checks.
- Verify data survives redeployment.
- Verify application shutdown behaviour.

### End-to-End Testing Architecture

```mermaid
flowchart TD
    A[Synthetic Bank Statement]
    A --> B[Python Agent Container]
    B --> C[MCP Client]
    C --> D[MCP Server Container]
    D --> E[(Test PostgreSQL)]
    E --> F[Verify Persisted Records]

    B --> G[Test PDF Volume]
    G --> H[Verify Archived PDF]

    F --> I[Integration Test Result]
    H --> I
```

### Logging

Application logs should be written to standard output and standard error for container-based logging.

Proposed structured log fields:

- timestamp
- service
- environment
- level
- request_id
- statement_id
- operation
- processing_status
- duration_ms
- error_code

Logs must not include full bank statements, credentials or unnecessary personal financial information.

### Monitoring

Potential application monitoring metrics:

- Number of processed statements.
- Successful statement processing count.
- Failed statement processing count.
- Processing duration.
- Duplicate statement count.
- MCP request count.
- MCP request failures.
- LLM request duration.
- LLM request failures.
- LLM token usage.
- PostgreSQL connection pool utilisation.

Financial dashboards and application monitoring dashboards should be treated as separate concerns.

---

## 28. Development Roadmap

### Phase 1 — Project Foundation

- [x] Define project objectives.
- [x] Define high-level architecture.
- [x] Decide multi-repository architecture.
- [x] Select Python for the Agent.
- [x] Select Python MCP SDK for MCP Client.
- [x] Select Spring Boot for MCP Server.
- [x] Select PostgreSQL.
- [x] Select Liquibase.
- [x] Select Grafana for MVP.
- [x] Select Docker for containerisation.
- [x] Select Docker Compose for local development.
- [x] Select Railway for deployment.
- [x] Create MCP Server repository.
- [x] Create Agent repository.
- [x] Review Citibank and DBS sample statement formats.
- [x] Confirm MVP business rules and supported banks.
- [x] Draft financial domain model and initial 11-table design.
- [x] Approve simplified seven-table MVP with five-table foundation first.
- [ ] Finalise physical column definitions and constraints for the five-table foundation.
- [ ] Finalise MCP tool contracts before implementation.

### Phase 2 — MCP Server Foundation

Bootstrap verification (8 December 2026): the seven Liquibase changesets
applied on PostgreSQL 17.12 and a restart applied none. Python MCP SDK 1.29.0
negotiated protocol `2025-11-25`, discovered `find_categories` with the exact
catalogue schemas, and verified a seeded category lookup and a safe domain
error. The anonymous request returned HTTP 401. Container startup and the
remaining financial tools and workflows still need verification.

On 10 December 2026, `register_account` was advertised with a fail-closed
`ACCOUNT_NOT_VERIFIED` response pending trusted onboarding.

PostgreSQL-backed Maven verification passed 39 tests and the independent MCP
client verified discovery and the denial.

Podman connectivity was restored.

The current server image was built in Docker format and tested using the
optional Compose server profile against a synthetic PostgreSQL volume.

Both health checks passed and the synthetic data survived container replacement.

Full container acceptance remains outstanding until all tools are implemented.

`find_accounts` was added and a PostgreSQL-backed MCP lookup test passed.

See [[Foundation Implementation Checklist]] for remaining work.

- [x] Create AGENTS.md.
- [x] Initialise Spring Boot project.
- [x] Configure Maven Wrapper.
- [x] Select compatible Spring Boot and Spring AI versions.
- [x] Configure Spring AI MCP Server.
- [x] Configure Streamable HTTP transport.
- [x] Configure PostgreSQL.
- [x] Configure local PostgreSQL Docker Compose service.
- [ ] Finalise database schema.
- [x] Configure Liquibase.
- [x] Implement five foundation table Liquibase ChangeSets and category seeds; no merchant/rule/bank tables.
- [x] Implement JPA entities.
- [ ] Implement repositories.
- [ ] Implement service layer.
- [ ] Implement against the finalised foundation MCP tool contracts.
- [ ] Implement document registration, processing claim and atomic finalisation tools.
- [ ] Implement transaction MCP tools.
- [ ] Implement category MCP tools.
- [ ] Implement authentication and authorisation.
- [x] Implement health endpoints.
- [ ] Implement structured logging.
- [ ] Implement unit tests.
- [ ] Implement integration tests.
- [x] Create multi-stage Dockerfile.
- [x] Create .dockerignore.
- [x] Create .env.example.
- [ ] Verify Docker image build.
- [ ] Verify Liquibase execution at container startup.
- [ ] Document MCP tools.

### Phase 3 — MCP Integration Testing

- [x] Start PostgreSQL locally.
- [x] Start MCP Server locally.
- [x] Verify Liquibase migrations.
- [x] Verify Hibernate schema validation.
- [x] Verify MCP initialisation.
- [ ] Verify tool discovery.
- [ ] Verify tool invocation.
- [ ] Verify authorised database writes.
- [ ] Verify database reads.
- [ ] Verify duplicate prevention.
- [ ] Verify invalid request handling.
- [ ] Verify permission restrictions.
- [ ] Test using an independent MCP Client.
- [ ] Test MCP Server as a Docker container.

### Phase 4 — Python Agent

- [ ] Create AGENTS.md.
- [ ] Initialise Python project.
- [ ] Configure Python dependency management.
- [ ] Configure FastAPI.
- [ ] Configure Python MCP SDK.
- [ ] Implement MCP Client.
- [ ] Implement PDF upload endpoint.
- [ ] Implement document validation.
- [ ] Implement storage abstraction.
- [ ] Implement file hashing.
- [ ] Implement bank identification.
- [ ] Implement Citibank parser.
- [ ] Implement DBS parser.
- [ ] Implement transaction normalisation.
- [ ] Implement financial reconciliation.
- [ ] Identify deterministic internal transfers and exclude both sides from spending/income even before transaction_links exists.
- [ ] Implement processing workflow.
- [ ] Persist results using MCP.
- [ ] Implement retry and recovery mechanisms.
- [ ] Implement health endpoint.
- [ ] Implement unit tests.
- [ ] Implement integration tests.
- [ ] Create Dockerfile.
- [ ] Create .dockerignore.
- [ ] Create .env.example.
- [ ] Verify Docker image build.
- [ ] Verify persistent volume integration.
- [ ] Verify MCP communication between containers.
- [ ] Prove end-to-end ingestion of a synthetic Citibank or DBS PDF into the five-table foundation before adding intelligence tables.

### Phase 5 — Financial Intelligence

- [ ] Implement LLM provider abstraction.
- [ ] Integrate initial LLM provider.
- [ ] Implement structured LLM responses.
- [ ] Implement merchant normalisation.
- [ ] Implement expense categorisation.
- [ ] Retrieve historical transactions via MCP.
- [ ] Add transaction_links and recurring_transactions with Liquibase, including nullable transactions.recurring_id FK.
- [ ] Implement and independently test link and recurring MCP tools.
- [ ] Implement recurring transaction detection and backfill from historical transactions.
- [ ] Implement review status and classification source; defer numeric confidence scoring.
- [ ] Implement manual review workflow and user-only category approvals.
- [ ] Implement Agent-local JSON contextual rules (including amount-based classification), merchant normalisation and effective dates; validate against approved categories.
- [ ] Persist explicit transfer/refund/repayment links and backfill verified historical matches; retain earlier transfer classifications.
- [ ] Implement financial processing summaries.
- [ ] Implement LLM data redaction.

### Phase 6 — Grafana

- [ ] Configure Grafana Docker service.
- [ ] Create read-only database account.
- [ ] Create reporting views using Liquibase.
- [ ] Configure PostgreSQL datasource.
- [ ] Create financial overview dashboard.
- [ ] Create monthly spending dashboard.
- [ ] Create bank comparison dashboard.
- [ ] Create category breakdown dashboard.
- [ ] Create recurring transaction dashboard.
- [ ] Version dashboard configurations.
- [ ] Verify dashboard provisioning.

### Phase 7 — Local End-to-End Integration

- [ ] Configure shared Docker integration environment.
- [ ] Start PostgreSQL.
- [ ] Start MCP Server container.
- [ ] Start Python Agent container.
- [ ] Start Grafana container.
- [ ] Verify service-to-service networking.
- [ ] Upload synthetic bank statements.
- [ ] Verify archived PDF storage.
- [ ] Verify financial records in PostgreSQL.
- [ ] Verify recurring transaction classifications.
- [ ] Verify Grafana dashboards.
- [ ] Verify application restart recovery.
- [ ] Verify persistent data survives container replacement.

### Phase 8 — Railway Deployment

- [ ] Create Railway project.
- [ ] Deploy PostgreSQL.
- [ ] Configure database persistence.
- [ ] Connect MCP Server repository.
- [ ] Configure MCP Server Docker builds.
- [ ] Configure MCP Server environment variables.
- [ ] Deploy MCP Server.
- [ ] Verify Liquibase migrations.
- [ ] Configure MCP Server health checks.
- [ ] Connect Agent repository.
- [ ] Configure Agent Docker builds.
- [ ] Configure Agent environment variables.
- [ ] Deploy Python Agent.
- [ ] Configure PDF persistent volume.
- [ ] Configure Agent health checks.
- [ ] Deploy Grafana.
- [ ] Configure Grafana provisioning.
- [ ] Configure private networking.
- [ ] Configure authentication.
- [ ] Configure application monitoring.
- [ ] Configure database backups.
- [ ] Configure PDF backups.
- [ ] Test backup restoration.
- [ ] Perform end-to-end integration testing.
- [ ] Verify data survives redeployment.

### Phase 9 — Future Enhancements

- [ ] OCBC parser and additional supported banks.
- [ ] Consider merchant catalogue, merchant aliases and database-driven classification rules only if the local approach becomes limiting.
- [ ] Additional LLM providers.
- [ ] Email ingestion.
- [ ] Telegram ingestion.
- [ ] React dashboard.
- [ ] Subscription Agent.
- [ ] Budget Agent.
- [ ] Financial Assistant Agent.
- [ ] Anomaly Detection Agent.
- [ ] Multi-agent orchestration.
- [ ] Object storage integration.
- [ ] Distributed Agent processing.
- [ ] Horizontal scaling.
- [ ] Advanced financial reporting.

---

## 31. Next Steps

The initial development will focus on:

`findoc-mcp-server`

Before implementing the application, the following documents must be established:

1. AGENTS.md
2. Finalise physical definitions for the approved five-table foundation (seven-table MVP)
3. Liquibase Migration Strategy
4. MCP Tool Contracts
5. Docker and Local Development Strategy
6. README.md

### First Implementation Milestone

A fully functional, independently testable and containerised Spring Boot MCP Server.

The MCP Server must allow an independent MCP Client to:

- Discover available financial tools.
- Register bank accounts.
- Register documents and account statement sections.
- Finalise reconciled documents atomically.
- Persist financial transactions.
- Retrieve historical transactions.
- Propose categories; enforce user-only approval.
- Retrieve historical transactions by normalised merchant name.

Transaction linking and recurring transaction persistence are separate MVP extension milestones after a working foundation ingestion pipeline.

Merchant rules are Agent-local and do not require MCP CRUD tools.

The application must also:

- Start PostgreSQL locally using Docker Compose.
- Build successfully using its Dockerfile.
- Execute Liquibase migrations during startup.
- Validate the database schema using Hibernate.
- Expose a configured health endpoint.
- Enforce authentication and authorisation.
- Prevent duplicate financial records.
- Operate without the Python Bank Statement Agent.

Once the MCP Server is independently tested, development of the Python Bank Statement Agent can begin.

---

## Related notes

- [[01 - Project Overview]]
- [[02 - System Architecture]]
- [[03 - Business Requirements]]
- [[04 - Transaction Classification]]
- [[05 - PostgreSQL Database Design]]
- [[06 - MCP Tool Contracts]]
- [[07 - Agent Architecture]]
- [[08 - Docker and Railway Deployment]]
