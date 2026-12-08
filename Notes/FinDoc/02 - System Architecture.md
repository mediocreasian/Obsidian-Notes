# System Architecture

> [!info] FinDoc · Note 02/09
> System boundaries, repositories, MCP Server internals, Grafana, future agents and security.
> Updated 8 December 2026: approved simplified MVP design; original business requirements retained.
>
> Original numbered sections retained where applicable.

Back to [[01 - Project Overview]].

---

## 2. High-Level Architecture

FinDoc separates the intelligence layer from the data management layer.

The Python Agent is responsible for processing and analysing financial documents.

The Spring Boot MCP Server is responsible for managing financial records and enforcing business rules.

```mermaid
flowchart TD
    U[User] -->|Upload Bank Statement| A

    subgraph AGENT["Bank Statement Agent - Python Container"]
        A[FastAPI]
        A --> B[Agent Orchestrator]
        B <--> C[LLM Provider Adapter]
        B --> D[PDF Processor]
        B --> E[File Storage Manager]
        B <--> F[Python MCP Client]
        B --> R[Recurring Transaction Detection]
    end

    subgraph MCP["MCP Server - Spring Boot Container"]
        G[MCP Tools]
        G --> H[Service Layer]
        H --> I[JPA Repository]
        J[Liquibase Migrations]
    end

    F <-->|MCP Streamable HTTP| G

    I <--> K[(PostgreSQL)]
    J --> K

    E --> M[Persistent PDF Storage]
    C <-->|Redacted Data| N[External LLM Provider]

    L[Grafana Container] -->|Read Only| K
```

### Architectural Principles

- The Agent must not directly access PostgreSQL.
- All Agent-driven database operations must go through MCP.
- The MCP Server must remain LLM-agnostic.
- PDF processing belongs to the Agent.
- Original PDF storage belongs to the Agent.
- Database schema and migrations belong to the MCP Server.
- Financial calculations must be deterministic.
- LLMs should be used for reasoning and classification.
- MCP operations must be authenticated and authorised.
- Each application must have its own Dockerfile.
- Application services must be independently deployable.
- Persistent data must survive container redeployments.

---

## 4. Repository Architecture

FinDoc will consist of two independent repositories.

| Repository | Responsibility |
|---|---|
| findoc-agent | Financial intelligence and document processing |
| findoc-mcp-server | Financial data management and MCP tools |

Each repository will contain its own:

- AGENTS.md
- README.md
- CHANGELOG.md
- Dockerfile
- .dockerignore
- Application configuration
- Automated tests
- Documentation

```mermaid
flowchart TD
    subgraph AGENT["Repository: findoc-agent"]
        A[Bank Statement Agent]
        B[PDF Processing]
        C[LLM Integration]
        D[File Storage]
        E[MCP Client]
        AD[Python Dockerfile]

        A --> B
        A --> C
        A --> D
        A --> E
    end

    subgraph SERVER["Repository: findoc-mcp-server"]
        F[MCP Server]
        G[Business Logic]
        H[JPA Repository]
        I[Liquibase]
        SD[Java Dockerfile]

        F --> G
        G --> H
    end

    E <-->|MCP Streamable HTTP| F

    H <--> J[(PostgreSQL)]
    I --> J

    K[Grafana] -->|Read Only| J
```

### Benefits of Multi-Repository Architecture

- Independent development.
- Independent deployment.
- Independent release cycles.
- Clear separation of responsibilities.
- Independent technology stacks.
- Reusable MCP Server.
- Reduced coupling between the Agent and database.
- Ability to introduce additional agents.
- Independent Docker image builds.

### Trade-offs

- MCP tool contracts must be maintained carefully.
- Breaking changes must be coordinated.
- Cross-repository integration testing is required.
- Local development involves multiple services.
- Application versions must remain compatible.

### Repository Ownership

| Component | Repository |
|---|---|
| Python Agent | findoc-agent |
| Python MCP Client | findoc-agent |
| PDF Parsers | findoc-agent |
| LLM Providers | findoc-agent |
| PDF Storage Logic | findoc-agent |
| Spring Boot MCP Server | findoc-mcp-server |
| PostgreSQL Schema | findoc-mcp-server |
| Liquibase ChangeSets | findoc-mcp-server |
| Reporting Views | findoc-mcp-server |
| Grafana Configurations | findoc-mcp-server |
| Local Infrastructure Compose | findoc-mcp-server |

A Git repository does not necessarily represent a single deployed service.

PostgreSQL and Grafana will remain independent runtime services even though their configurations are maintained within the MCP Server repository.

---

## 9. MCP Server

### Repository

`findoc-mcp-server`

### Technology

- Java
- Spring Boot
- Spring AI
- Spring Data JPA
- Hibernate
- PostgreSQL
- Liquibase
- Docker

### Responsibilities

The MCP Server is the financial data management layer.

It is responsible for:

- Exposing MCP tools.
- Managing financial records.
- Enforcing business rules.
- Validating incoming requests.
- Managing database transactions.
- Preventing duplicate records.
- Maintaining referential integrity.
- Managing financial categories.
- Persisting recurring transaction classifications.
- Providing historical transaction data.
- Enforcing authentication and authorisation.
- Managing database schema migrations.

### Restrictions

The MCP Server should not:

- Process PDF documents.
- Store original PDF documents.
- Interact directly with LLM providers.
- Perform AI-based merchant identification.
- Perform agent orchestration.
- Depend on the Agent's internal implementation.

The MCP Server must remain LLM-agnostic.

### Internal Architecture

```mermaid
flowchart TD
    A[External MCP Client] --> B[MCP Protocol Layer]
    B --> C[Authentication and Authorisation]
    C --> D[MCP Tool Layer]
    D --> E[Request Validation]
    E --> F[Service Layer]
    F --> G[Business Rules]
    G --> H[JPA Repository]
    H --> I[(PostgreSQL)]

    J[Liquibase] --> I
```

### Proposed Repository Structure

```text
findoc-mcp-server/
├── AGENTS.md
├── README.md
├── CHANGELOG.md
├── pom.xml
├── mvnw
├── mvnw.cmd
├── .mvn/
├── Dockerfile
├── .dockerignore
├── docker-compose.yml
├── .gitignore
├── .env.example
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/findoc/
│   │   │       ├── config/
│   │   │       ├── tools/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── entity/
│   │   │       ├── dto/
│   │   │       ├── mapper/
│   │   │       ├── enums/
│   │   │       ├── exception/
│   │   │       └── security/
│   │   │
│   │   └── resources/
│   │       ├── application.yml
│   │       └── db/
│   │           └── changelog/
│   │               ├── db.changelog-master.yaml
│   │               └── changes/
│   │
│   └── test/
│
├── grafana/
│   ├── dashboards/
│   └── provisioning/
│
└── docs/
    ├── architecture.md
    ├── database-design.md
    ├── mcp-tools.md
    └── deployment.md
```

The MCP Server should remain stateless.

It should not require a persistent application volume.

All durable financial records belong in PostgreSQL.

---

## 18. Financial Dashboard

### Grafana vs React

| Feature | Grafana | React |
|---|---|---|
| Development Effort | Low | High |
| PostgreSQL Integration | Native | Requires API |
| Financial Charts | Supported | Custom |
| Time Range Filtering | Built-in | Custom |
| Bank Filtering | Built-in | Custom |
| PDF Upload | Separate interface | Supported |
| PDF Viewer | Limited | Custom |
| Transaction Editing | Limited | Supported |
| Agent Chat | Limited | Supported |
| MVP Suitability | High | Medium |
| Long-Term Flexibility | Moderate | High |

### Decision

Grafana will be used for the MVP.

The initial focus is on:

- Agent development.
- MCP implementation.
- Document processing.
- Financial intelligence.
- Reliable financial data management.

A custom React application may be introduced later.

### Dashboard Architecture

```mermaid
flowchart TD
    A[Bank Statement Agent]
    A --> B[MCP Server]
    B --> C[(PostgreSQL)]

    C --> D[Reporting Views]
    E[Grafana Container] -->|Read-only SQL| D

    E --> F[Financial Overview]
    E --> G[Monthly Spending]
    E --> H[Recurring Transactions]
    E --> I[Bank Comparison]
    E --> J[Category Breakdown]
```

### Proposed Dashboards

#### Financial Overview

- Total income.
- Gross and net expenses (refunds and cashback offsets).
- Net cash flow.
- Monthly spending.
- Month-on-month comparison.
- Total processed documents and account statements.
- PayLah and PayNow transfer reporting.
- Classification review queue and pending category approvals.

#### Bank Comparison

- Spending by bank.
- Spending by account.
- Credit card expenses.
- Savings account activity.
- Monthly financial activity.

#### Category Breakdown

- Spending by category.
- Category trends.
- Highest spending categories.
- Frequently visited merchants.

#### Recurring Transactions

- Active recurring transactions.
- Monthly subscription expenses.
- Annual recurring expenses.
- Expected upcoming payments.
- Newly detected recurring transactions.
- Potentially inactive subscriptions.

### Dashboard Calculation Rules

- Exclude internal transfers from consolidated expenses.
- Exclude credit card repayments from consolidated expenses.
- Gross expenses include purchases, bank fees and interest charges.
- Net expenses subtract refunds and cashback; verified reimbursement allocation remains a proposed detail.
- Show PayLah and unresolved PayNow transfers separately.
- Support transaction-month (default) and statement-month filters.
- Show OTHER transactions requiring review and pending category proposals.
- Include only confirmed recurring patterns in confirmed recurring totals.
- Separate income from expenses.
- Do not aggregate different currencies without conversion.
- Only include successfully processed financial records
  in normal reporting views.

### Dashboard Security

Grafana must use a dedicated read-only PostgreSQL account.

The Grafana account should only have access to approved reporting views.

Grafana must not:

- Insert financial records.
- Update financial records.
- Delete financial records.
- Modify database schemas.

### Grafana Repository Ownership

Grafana configurations will initially belong to:

`findoc-mcp-server/grafana/`

This is because reporting views depend on the database schema.

```text
grafana/
├── dashboards/
│   ├── financial-overview.json
│   ├── monthly-spending.json
│   ├── recurring-transactions.json
│   ├── bank-comparison.json
│   └── category-breakdown.json
│
└── provisioning/
    ├── dashboards/
    └── datasources/
```

A separate repository is unnecessary for the MVP.

If a React application is introduced later, a third repository may be created:

`findoc-web`

---

## 25. Future Multi-Agent Architecture

The MCP Server is designed to be reusable by multiple agents.

```mermaid
flowchart TD
    A[Bank Statement Agent]
    B[Subscription Agent]
    C[Budget Agent]
    D[Financial Assistant Agent]
    E[Anomaly Detection Agent]
    F[Financial Report Agent]

    A --> M[FinDoc MCP Server]
    B --> M
    C --> M
    D --> M
    E --> M
    F --> M

    M --> P[(PostgreSQL)]
```

### Potential Agents

| Agent | Responsibility |
|---|---|
| Bank Statement Agent | Process financial statements |
| Subscription Agent | Identify and monitor subscriptions |
| Budget Agent | Evaluate spending against budgets |
| Financial Assistant Agent | Answer financial questions |
| Anomaly Detection Agent | Identify unusual transactions |
| Financial Report Agent | Generate financial reports |

Each agent should receive only the permissions required for its responsibilities.

### Future Agent Swarm

```mermaid
flowchart TD
    A[User Request] --> B[Orchestrator Agent]

    B --> C[Categorisation Agent]
    B --> D[Recurring Transaction Agent]
    B --> E[Anomaly Detection Agent]

    C --> F[Shared MCP Server]
    D --> F
    E --> F

    F --> G[(PostgreSQL)]

    C --> H[Report Agent]
    D --> H
    E --> H

    H --> I[Consolidated Financial Report]
```

### Containerised Multi-Agent Architecture

```mermaid
flowchart TD
    subgraph AGENTS["Independent Agent Containers"]
        A[Bank Statement Agent]
        B[Subscription Agent]
        C[Budget Agent]
        D[Financial Assistant Agent]
    end

    A --> M[MCP Server Container]
    B --> M
    C --> M
    D --> M

    M --> P[(PostgreSQL)]
    G[Grafana Container] -->|Read Only| P
```

Future agents can be independently deployed and containerised without changing the MCP Server's underlying implementation.

### Agent Swarm Principles

- Agents should have clearly defined responsibilities.
- Independent tasks may run concurrently.
- Dependent tasks must execute in the correct order.
- Each agent should have restricted tool permissions.
- Agents may use different LLM providers.
- Concurrent financial writes must remain consistent.
- Agent outputs must be validated before persistence.
- Duplicate processing must be prevented.

Multi-agent architecture is a future enhancement.

The MVP will start with a single Bank Statement Agent.

---

## 26. Security and Privacy

FinDoc handles sensitive personal financial information.

Security must be considered from the beginning.

### Agent Security

- Authenticate document upload requests.
- Validate uploaded file types.
- Enforce upload size limits.
- Validate PDF contents.
- Protect against malicious PDF documents.
- Treat extracted PDF content as untrusted data.
- Protect against document-based prompt injection.
- Restrict filesystem access.
- Never expose database credentials to the Agent.
- Avoid logging sensitive financial information.
- Redact unnecessary personal information before LLM calls.
- Never commit actual bank statements into Git.

### MCP Server Security

- Authenticate MCP Clients.
- Authorise individual MCP operations.
- Validate tool input schemas.
- Restrict query scope.
- Enforce business rules.
- Prevent unrestricted database queries.
- Maintain audit logs for financial modifications; full classification change history is an outstanding schema design item.
- Enforce user-only category approval and manual correction permissions.

  Agent-local rule configuration is separately protected from Agent/LLM writes.
- Restrict destructive operations.
- Apply request limits and timeouts.

MCP itself is not a security boundary.

Authentication, authorisation and validation must be implemented by the application.

### Database Security

- Use private networking.
- Use dedicated database accounts.
- Apply least-privilege permissions.
- Restrict Grafana to read-only access.
- Protect database credentials.
- Maintain database backups.
- Validate financial records using database constraints.

### File Storage Security

- Use persistent and access-controlled storage.
- Restrict access to original statements.
- Prevent path traversal.
- Avoid exposing sensitive information in filenames.
- Maintain file backups.
- Define document retention and deletion policies.
- Verify encryption-at-rest requirements.

### Docker Security

- Run application containers as non-root users.
- Use maintained and supported base images.
- Pin runtime image versions.
- Scan container images for vulnerabilities.
- Exclude secrets from build contexts.
- Exclude original PDFs from build contexts.
- Do not embed credentials in image layers.
- Avoid unnecessary operating system packages.
- Restrict persistent volume permissions.
- Avoid privileged containers.
- Do not expose the Docker socket to application containers.

### LLM Security

Do not send unnecessary sensitive information to external LLM providers.

Sensitive information includes:

- Full account numbers.
- Full credit card numbers.
- NRIC or FIN.
- Residential addresses.
- Authentication credentials.
- PDF passwords.
- Unnecessary personal identifiers.

Even redacted transaction histories may contain sensitive personal information.

External LLM processing must therefore be configurable.

The Agent should be able to limit data sent externally or use a suitable local model in the future.

### Security Boundary Diagram

```mermaid
flowchart TD
    U[Authenticated User] --> A[Python Agent Container]

    A --> V[Input Validation]
    V --> S[Restricted Persistent File Storage]

    V --> R[Data Redaction]
    R --> L[LLM Provider]

    A --> C[MCP Client]
    C --> M[Authenticated MCP Server]

    M --> P[Tool Authorisation]
    P --> B[Business Rules]
    B --> D[(PostgreSQL)]

    G[Grafana] -->|Restricted Read-only User| D
```

### Database Access Boundary

```mermaid
flowchart LR
    A[Agent] -->|Allowed MCP Tools| M[MCP Server]
    M -->|Controlled Database Access| P[(PostgreSQL)]

    G[Grafana] -->|Read-only Reporting Views| P

    A -.->|Direct Database Access Prohibited| X[Blocked]
```

The MCP Server remains the only application service authorised to modify financial records.

---

## Related notes

- [[01 - Project Overview]]
- [[03 - Business Requirements]]
- [[04 - Transaction Classification]]
- [[05 - PostgreSQL Database Design]]
- [[06 - MCP Tool Contracts]]
- [[07 - Agent Architecture]]
- [[08 - Docker and Railway Deployment]]
- [[09 - Development Roadmap]]
