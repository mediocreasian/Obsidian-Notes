# FinDoc — Bank Statement Processing Agent

## 1. Project Overview

FinDoc is an AI-powered Bank Statement Processing Agent designed to process, organise, categorise and analyse personal financial transactions across multiple banks.

The project separates financial intelligence from financial data management using the Model Context Protocol (MCP).

### Project Objectives

- Explore AI Agent development.
- Understand MCP Client and MCP Server architecture.
- Implement agent tool calling.
- Process and extract structured financial data.
- Identify recurring transactions and subscriptions.
- Support interchangeable LLM providers.
- Explore multi-agent architecture.
- Visualise personal financial data.
- Containerise and independently deploy services.

### Supported Banks

- OCBC
- DBS
- Citibank

### Core Requirements

- Accept bank statements in PDF format.
- Identify the bank, account and statement period.
- Archive original PDFs into bank-specific directories.
- Extract and normalise financial transactions.
- Categorise financial transactions.
- Identify recurring transactions.
- Retrieve historical financial records.
- Persist financial records through MCP.
- Prevent duplicate statement and transaction processing.
- Visualise financial information using Grafana.
- Containerise application services using Docker.
- Deploy independently on Railway.

---

## 2. High-Level Architecture

FinDoc separates the intelligence layer from the data management layer.

The Python Agent is responsible for processing and analysing
financial documents.

The Spring Boot MCP Server is responsible for managing
financial records and enforcing business rules.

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

## 3. Technology Stack

| Component | Technology |
|---|---|
| Agent Language | Python |
| Agent API | FastAPI |
| MCP Client | Python MCP SDK |
| PDF Processing | pdfplumber / PyMuPDF |
| Data Validation | Pydantic |
| Agent Orchestration | Custom Python Workflows |
| LLM Integration | Pluggable LLM Providers |
| MCP Server Language | Java |
| MCP Server Framework | Spring Boot |
| MCP Integration | Spring AI |
| MCP Transport | Streamable HTTP |
| ORM | Spring Data JPA / Hibernate |
| Database | PostgreSQL |
| Database Migration | Liquibase |
| Dashboard | Grafana |
| Containerisation | Docker |
| Local Development | Docker Compose |
| File Storage | Railway Persistent Volume |
| Deployment | Railway |
| Version Control | Git |
| Repository Strategy | Multi-Repository |

### Technology Decisions

Python is selected for the Agent because of its extensive
AI, document processing and agent development ecosystem.

Spring Boot is selected for the MCP Server because it
provides a structured foundation for:

- Business logic.
- Database transactions.
- Data validation.
- Security.
- Persistence.
- MCP tool exposure.

Liquibase will manage database schema changes.

Docker will standardise application runtime environments
across local development and Railway deployments.

The specific LLM providers, Python libraries and compatible
framework versions will be finalised during implementation.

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

A Git repository does not necessarily represent a single
deployed service.

PostgreSQL and Grafana will remain independent runtime
services even though their configurations are maintained
within the MCP Server repository.

---

## 5. Bank Statement Agent

### Repository

`findoc-agent`

### Technology

- Python
- FastAPI
- Python MCP SDK
- Pydantic
- PDF processing libraries
- Pluggable LLM providers
- Docker

### Responsibilities

The Bank Statement Agent is the intelligence layer of FinDoc.

It is responsible for:

- Receiving bank statement PDFs.
- Identifying the bank.
- Identifying the statement period.
- Identifying the account type.
- Extracting financial transactions.
- Normalising financial data.
- Archiving original PDF documents.
- Identifying merchants.
- Categorising transactions.
- Detecting recurring transactions.
- Retrieving historical financial records.
- Invoking MCP tools.
- Generating processing summaries.

### Restrictions

The Agent must not:

- Connect directly to PostgreSQL.
- Maintain PostgreSQL credentials.
- Execute SQL queries.
- Manage database migrations.
- Bypass MCP Server business rules.
- Perform unrestricted filesystem operations.
- Modify financial records outside authorised MCP tools.

### Proposed Repository Structure

```text
findoc-agent/
├── AGENTS.md
├── README.md
├── CHANGELOG.md
├── Dockerfile
├── .dockerignore
├── .gitignore
├── .env.example
├── pyproject.toml
│
├── src/
│   ├── api/
│   ├── agents/
│   │   └── statement_agent.py
│   │
│   ├── mcp/
│   │   └── client.py
│   │
│   ├── parsers/
│   │   ├── base_parser.py
│   │   ├── ocbc_parser.py
│   │   ├── dbs_parser.py
│   │   └── citibank_parser.py
│   │
│   ├── providers/
│   ├── storage/
│   ├── workflows/
│   ├── services/
│   ├── models/
│   ├── tools/
│   ├── prompts/
│   ├── skills/
│   └── config/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
│
└── docs/
    ├── architecture.md
    └── workflows.md
```

The directory structure is an initial proposal and should
evolve according to actual implementation requirements.

---

## 6. Bank Statement Processing Workflow

```mermaid
flowchart TD
    A[Receive PDF] --> B[Validate Document]
    B --> C[Calculate SHA-256 Hash]
    C --> D[Check Existing Statement via MCP]

    D --> E{Existing Statement?}

    E -->|Completed| F[Return Existing Statement]
    E -->|Failed or Incomplete| Y[Resume Existing Processing]
    E -->|No| G[Identify Bank]

    G --> H[Identify Account and Statement Period]
    H --> I[Archive PDF]
    I --> J[Register Pending Statement via MCP]

    J --> K[Select Bank-Specific Parser]
    Y --> K

    K --> L[Extract Transactions]
    L --> M[Normalise Transactions]
    M --> N[Validate and Reconcile Transactions]

    N --> O{Validation Successful?}

    O -->|No| P[Mark Statement for Review]
    O -->|Yes| Q[Identify Merchants]

    Q --> R[Categorise Transactions]
    R --> S[Retrieve Historical Transactions via MCP]
    S --> T[Detect Recurring Transactions]
    T --> U[Validate Proposed Classifications]
    U --> V[Persist Results via MCP]
    V --> W[Mark Statement as Completed]
    W --> X[Return Processing Summary]
```

### Processing Steps

1. Receive the bank statement PDF.
2. Validate the uploaded document.
3. Generate a SHA-256 hash.
4. Check whether the statement already exists.
5. Resume incomplete processing where applicable.
6. Identify the bank and account type.
7. Extract the statement period.
8. Archive the original PDF.
9. Register the statement through MCP.
10. Select the appropriate bank-specific parser.
11. Extract financial transactions.
12. Normalise transactions into a common format.
13. Validate transaction amounts and statement totals.
14. Identify merchants.
15. Categorise transactions.
16. Retrieve relevant historical transactions.
17. Detect recurring transaction patterns.
18. Persist validated results through MCP.
19. Generate a processing summary.

### Statement Processing Statuses

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PROCESSING
    PROCESSING --> COMPLETED
    PROCESSING --> FAILED
    PROCESSING --> REQUIRES_REVIEW
    FAILED --> PROCESSING
    REQUIRES_REVIEW --> PROCESSING
    COMPLETED --> [*]
```

| Status | Description |
|---|---|
| PENDING | Statement registered but not yet processed |
| PROCESSING | Agent is processing the statement |
| COMPLETED | Statement successfully processed |
| FAILED | Processing failed |
| REQUIRES_REVIEW | Manual verification required |

### Processing Principles

- Processing must be recoverable.
- Processing must be idempotent.
- Failed statements must support retry.
- Concurrent processing of the same statement must be prevented.
- Incomplete processing must not create duplicate transactions.
- Processing status must survive container restarts.
- Statements must not be marked completed until all required writes succeed.

---

## 7. Bank Statement File Storage

The Agent is responsible for storing original PDF documents.

PDF files will be stored using a Railway Persistent Volume.

The persistent volume will be mounted at:

`/data`

Bank statements will be stored under:

`/data/bank-statements/`

### File Storage Structure

```text
/data/
└── bank-statements/
    ├── OCBC/
    │   └── 2026/
    │       ├── 10/
    │       │   └── statement-uuid.pdf
    │       ├── 11/
    │       │   └── statement-uuid.pdf
    │       └── 12/
    │
    ├── DBS/
    │   └── 2026/
    │       ├── 10/
    │       ├── 11/
    │       │   └── statement-uuid.pdf
    │       └── 12/
    │
    └── CITIBANK/
        └── 2026/
            ├── 10/
            ├── 11/
            │   └── statement-uuid.pdf
            └── 12/
```

### File Naming Convention

Proposed convention:

```text
{bank}_{masked_account}_{statement_period}_{statement_id}.pdf
```

Example:

```text
CITIBANK_1234_2026-11_550e8400.pdf
```

### Storage Rules

- Organise statements according to their statement period.
- Use the statement ending month as the initial directory convention.
- Do not organise statements according to their upload date.
- Do not overwrite existing statements.
- Use unique statement identifiers.
- Calculate SHA-256 hashes for duplicate detection.
- Preserve original PDF documents.
- Store relative paths or storage keys in PostgreSQL.
- Avoid exposing full account numbers in filenames.
- Validate generated paths to prevent path traversal.

### Storage Abstraction

```mermaid
flowchart TD
    A[Bank Statement Agent] --> B[Storage Interface]

    B --> C[Local File Storage]
    B --> D[Railway Persistent Volume]
    B -.-> E[Future Object Storage]

    E -.-> F[Amazon S3]
    E -.-> G[S3 Compatible Storage]
```

The Agent should use a storage abstraction instead of
directly coupling its business logic to Railway storage.

This allows future migration to object storage.

### Container Storage Architecture

```mermaid
flowchart TD
    subgraph CONTAINER["Python Agent Container"]
        A[Bank Statement Agent]
        A --> B[Storage Manager]
        B --> C["/data/bank-statements"]
    end

    C -->|Mounted Volume| D[Railway Persistent Volume]

    D --> E[OCBC]
    D --> F[DBS]
    D --> G[CITIBANK]
```

The container filesystem should be treated as ephemeral.

Application redeployments must not delete archived PDFs.

The Agent must verify that the configured storage location
is writable before accepting documents.

### Storage Consistency

File storage and PostgreSQL are separate systems.

A database transaction cannot automatically roll back
a file operation.

The workflow must support:

- Retrying failed registrations.
- Detecting orphaned files.
- Recovering incomplete processing attempts.
- Preventing duplicate archived documents.
- Reconciling missing file references.
- Recovering from container restarts.

---

## 8. MCP Architecture

### What is MCP?

Model Context Protocol is a standardised protocol that
allows AI applications to discover and invoke tools
exposed by external systems.

In FinDoc, MCP provides a controlled interface between
the Bank Statement Agent and the financial data layer.

### MCP Components

| Component | Responsibility |
|---|---|
| MCP Host | Python Bank Statement Agent |
| MCP Client | Connects to MCP Server |
| MCP Server | Exposes financial data tools |
| MCP Tools | Authorised financial operations |
| PostgreSQL | Stores financial records |

The MCP Client is embedded within the Python Agent.

It is not a separate microservice.

```mermaid
flowchart TD
    subgraph HOST["MCP Host - Python Agent"]
        A[Agent Orchestrator]
        B[LLM Client]
        C[Python MCP Client]

        A <--> B
        A <--> C
    end

    C <-->|Streamable HTTP| D

    subgraph SERVER["Spring Boot MCP Server"]
        D[MCP Protocol Handler]
        E[Financial MCP Tools]
        F[Service Layer]
        G[JPA Repository]

        D --> E
        E --> F
        F --> G
    end

    G <--> H[(PostgreSQL)]
```

### MCP Client Responsibilities

- Establish communication with the MCP Server.
- Initialise MCP connections.
- Discover available MCP tools.
- Retrieve tool schemas.
- Invoke authorised MCP tools.
- Handle tool responses.
- Handle connection failures.
- Handle timeouts.
- Return tool results to the Agent.

### MCP Communication

The Python MCP Client communicates with the Spring Boot
MCP Server using Streamable HTTP.

The Client and Server do not need to use the same
programming language.

Both components communicate through standardised
MCP messages.

### MCP Tool Discovery

```mermaid
sequenceDiagram
    participant A as Python Agent
    participant C as MCP Client
    participant S as MCP Server

    A->>C: Initialise MCP Client
    C->>S: initialize
    S-->>C: Server capabilities
    C->>S: notifications/initialized

    C->>S: tools/list
    S-->>C: Available tools and schemas

    C-->>A: Registered tools

    A->>C: Invoke financial tool
    C->>S: tools/call
    S-->>C: Tool result
    C-->>A: Tool result
```

The Agent can discover available tools dynamically without
knowing the internal implementation of the MCP Server.

Tool discovery does not automatically grant permission
to invoke every discovered tool.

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

## 10. MCP Tool Design

The MCP Server should expose domain-specific CRUD tools
instead of unrestricted database operations.

### Bank and Account Tools

| Tool | Operation | Responsibility |
|---|---|---|
| find_banks | READ | Retrieve supported banks |
| find_accounts | READ | Retrieve registered accounts |
| register_account | CREATE | Register a bank account |
| get_account | READ | Retrieve account details |

### Bank Statement Tools

| Tool | Operation | Responsibility |
|---|---|---|
| register_statement | CREATE | Register a bank statement |
| get_statement | READ | Retrieve statement metadata |
| find_statements | READ | Retrieve statements by filters |
| check_statement_exists | READ | Check for duplicate statements |
| update_statement_status | UPDATE | Update processing status |

### Transaction Tools

| Tool | Operation | Responsibility |
|---|---|---|
| save_transactions | CREATE | Persist transactions in bulk |
| get_transaction | READ | Retrieve a transaction |
| find_transactions | READ | Retrieve historical transactions |
| update_transaction_category | UPDATE | Update transaction category |

### Category Tools

| Tool | Operation | Responsibility |
|---|---|---|
| find_categories | READ | Retrieve available categories |
| register_category | CREATE | Register an approved category |

### Recurring Transaction Tools

| Tool | Operation | Responsibility |
|---|---|---|
| find_recurring_transactions | READ | Retrieve recurring patterns |
| register_recurring_transaction | CREATE | Register a recurring pattern |
| update_recurring_transaction | UPDATE | Update recurring information |
| link_recurring_transaction | UPDATE | Associate transactions with a pattern |

### Restricted Operations

The following operations must not be exposed:

- execute_sql
- drop_table
- truncate_table
- Unrestricted record updates
- Unrestricted record deletion
- Database credentials
- Arbitrary filesystem access

Destructive operations should not be exposed in the MVP.

Future deletion tools must require explicit authorisation
and account for associated files and financial records.

### Example MCP Tool Invocation

```mermaid
sequenceDiagram
    participant A as Agent
    participant C as MCP Client
    participant M as MCP Server
    participant S as Service Layer
    participant R as JPA Repository
    participant D as PostgreSQL

    A->>C: save_transactions
    C->>M: tools/call
    M->>M: Authenticate and validate
    M->>S: Save transactions
    S->>S: Validate business rules
    S->>R: Persist transactions
    R->>D: Execute database writes
    D-->>R: Write result
    R-->>S: Persisted records
    S->>D: Commit transaction
    D-->>S: Commit successful
    S-->>M: Processing result
    M-->>C: Tool response
    C-->>A: Result
```

### MCP Tool Design Principles

- Each tool must have a clearly defined responsibility.
- Input and output schemas must be documented.
- Tool inputs must be validated.
- Read operations must support bounded filtering.
- Large queries must support pagination.
- Bulk operations should be preferred over individual inserts.
- Write operations should be idempotent where possible.
- Sensitive fields must not be unnecessarily exposed.
- Database constraints must be enforced server-side.
- Breaking tool contract changes must be versioned.
- Financial write operations should be transactional.
- Tool responses must clearly indicate errors.

---

## 11. PostgreSQL Database Design

### Database Ownership

PostgreSQL is an independent infrastructure service.

The MCP Server owns:

- Database schema.
- Liquibase migrations.
- Financial entities.
- Repository implementations.
- Data integrity constraints.
- Database transaction management.
- Reporting views.

The Agent does not have access to PostgreSQL credentials.

### Proposed Tables

| Table | Responsibility |
|---|---|
| banks | Supported financial institutions |
| bank_accounts | Registered bank accounts |
| bank_statements | Bank statement metadata |
| transactions | Individual financial transactions |
| categories | Financial transaction categories |
| recurring_transactions | Recurring transaction patterns |

### Entity Relationship Diagram

```mermaid
erDiagram
    BANKS ||--o{ BANK_ACCOUNTS : contains
    BANK_ACCOUNTS ||--o{ BANK_STATEMENTS : generates
    BANK_STATEMENTS ||--o{ TRANSACTIONS : contains
    CATEGORIES o|--o{ TRANSACTIONS : categorises
    RECURRING_TRANSACTIONS o|--o{ TRANSACTIONS : groups

    BANKS {
        uuid bank_id PK
        string bank_code
        string bank_name
        timestamp created_at
    }

    BANK_ACCOUNTS {
        uuid account_id PK
        uuid bank_id FK
        string account_identifier
        string masked_account_no
        string account_type
        string currency
        timestamp created_at
    }

    BANK_STATEMENTS {
        uuid statement_id PK
        uuid account_id FK
        date period_start
        date period_end
        string file_path
        string file_hash
        string status
        timestamp created_at
        timestamp updated_at
    }

    TRANSACTIONS {
        uuid transaction_id PK
        uuid statement_id FK
        uuid category_id FK
        uuid recurring_id FK
        date transaction_date
        date posting_date
        string description
        string merchant_name
        decimal amount
        string currency
        string transaction_type
        timestamp created_at
        timestamp updated_at
    }

    CATEGORIES {
        uuid category_id PK
        string category_name
        string description
    }

    RECURRING_TRANSACTIONS {
        uuid recurring_id PK
        string merchant_name
        string frequency
        decimal expected_amount
        string currency
        string recurring_type
        decimal confidence_score
        string status
        date last_occurrence
        date expected_next_occurrence
        timestamp created_at
        timestamp updated_at
    }
```

The ERD represents a conceptual database design.

The actual schema, constraints and indexes will be
finalised before implementation.

### Database Design Considerations

- Use PostgreSQL NUMERIC for monetary values.
- Use Java BigDecimal for monetary calculations.
- Use Python Decimal for financial processing.
- Use UUIDs for record identifiers.
- Maintain created_at and updated_at timestamps.
- Enforce foreign key relationships.
- Enforce unique constraints for statement hashes.
- Preserve original transaction descriptions.
- Maintain normalised merchant names separately.
- Support multiple accounts belonging to the same bank.
- Support multiple currencies.
- Support statement reprocessing.
- Do not assume masked account numbers are unique.
- Define consistent debit and credit semantics.

### Proposed Transaction Types

| Transaction Type | Description |
|---|---|
| EXPENSE | Purchase or expense |
| INCOME | Salary or other income |
| REFUND | Refunded transaction |
| TRANSFER | Transfer between accounts |
| CREDIT_CARD_PAYMENT | Credit card repayment |
| FEE | Bank or service charges |
| INTEREST | Interest charged or received |
| UNKNOWN | Requires classification |

Credit card repayments and internal transfers must not
be counted as additional expenses.

### Duplicate Detection

Statement-level duplicate detection:

- SHA-256 file hash.
- Bank account and statement period.
- Existing statement metadata.

Transaction-level duplicate detection:

- Statement identifier.
- Source transaction reference, when available.
- Source transaction row identifier.
- Transaction date and amount.
- Original transaction description.

Identical dates, descriptions and amounts do not
necessarily indicate duplicate transactions.

Legitimate repeated purchases must not be removed.

Overlapping statements and corrected statements require
additional reconciliation rules.

---

## 12. Liquibase Database Migrations

Liquibase will manage database schema changes.

All database migrations belong to the MCP Server repository.

### Proposed Changelog Structure

```text
src/main/resources/db/changelog/
├── db.changelog-master.yaml
└── changes/
    ├── 001-create-banks.yaml
    ├── 002-create-bank-accounts.yaml
    ├── 003-create-bank-statements.yaml
    ├── 004-create-categories.yaml
    ├── 005-create-recurring-transactions.yaml
    ├── 006-create-transactions.yaml
    ├── 007-create-indexes.yaml
    ├── 008-seed-supported-banks.yaml
    ├── 009-seed-categories.yaml
    └── 010-create-reporting-views.yaml
```

### Migration Architecture

```mermaid
flowchart TD
    A[Spring Boot Application Startup]
    A --> B[Liquibase]
    B --> C[Master Changelog]
    C --> D[Database ChangeSets]
    D --> E{Pending ChangeSets?}

    E -->|Yes| F[Apply Database Changes]
    F --> G[(PostgreSQL)]

    E -->|No| H[Skip Applied Changes]

    G --> I[Hibernate Schema Validation]
    H --> I
    I --> J[Application Ready]
```

### Liquibase Responsibilities

- Create database tables.
- Manage schema changes.
- Create indexes.
- Create constraints.
- Seed supported banks.
- Seed predefined transaction categories.
- Create reporting views.
- Track executed ChangeSets.
- Support controlled rollbacks where applicable.

### Migration Principles

- Liquibase is the source of truth for the database schema.
- Hibernate must not automatically modify database schemas.
- Applied ChangeSets should not be modified.
- New changes should use new ChangeSets.
- Database credentials must come from environment variables.
- Migration changes must be version controlled.
- Rollback procedures must be defined where practical.
- Migrations must not execute during Docker image builds.

### Proposed Spring Boot Configuration

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}

  jpa:
    hibernate:
      ddl-auto: validate

    open-in-view: false

  liquibase:
    enabled: true
    change-log: classpath:db/changelog/db.changelog-master.yaml
```

Hibernate validates the existing schema.

Liquibase manages changes to the schema.

### Migration Execution Lifecycle

```mermaid
flowchart TD
    A[Git Push]
    A --> B[Railway Docker Build]
    B --> C[Compile Spring Boot Application]
    C --> D[Package Application JAR]
    D --> E[Create Docker Image]

    E --> F[Start Container]
    F --> G[Connect to PostgreSQL]
    G --> H[Execute Liquibase Migrations]

    H --> I{Migration Successful?}

    I -->|Yes| J[Hibernate Schema Validation]
    I -->|No| K[Application Startup Fails]

    J --> L{Schema Valid?}

    L -->|Yes| M[Application Ready]
    L -->|No| K
```

For the MVP, Liquibase will execute automatically during
Spring Boot application startup.

For production, a dedicated migration role or deployment
migration step may be introduced to restrict the runtime
application's database permissions.

### Important Considerations

- Do not execute migrations during Docker builds.
- Do not include production database credentials in images.
- Database migration failures must prevent application readiness.
- Database changes should remain compatible with existing
  application versions during rolling deployments.
- Database backups should be available before destructive changes.

---

## 13. PDF Processing Architecture

Different banks may use different statement layouts.

The Agent should support bank-specific parsers through
a common parser interface.

```mermaid
flowchart TD
    A[Uploaded PDF] --> B[Bank Identification]
    B --> C[Parser Factory]

    C --> D[OCBC Parser]
    C --> E[DBS Parser]
    C --> F[Citibank Parser]

    D --> G[Normalised Statement]
    E --> G
    F --> G

    G --> H[Transaction Validation]
    H --> I[Categorisation]
    I --> J[MCP Client]
```

### Parser Responsibilities

- Extract statement metadata.
- Extract transaction dates.
- Extract posting dates where available.
- Extract transaction descriptions.
- Extract debit and credit amounts.
- Extract currency.
- Extract account identifiers.
- Extract opening and closing balances where applicable.
- Extract transaction totals where available.

### Normalised Transaction Example

```json
{
  "transactionDate": "2026-11-15",
  "postingDate": "2026-11-16",
  "description": "NETFLIX.COM SG",
  "merchantName": "Netflix",
  "amount": "19.98",
  "currency": "SGD",
  "transactionType": "EXPENSE",
  "category": "ENTERTAINMENT"
}
```

This is an illustrative data structure and not a final
MCP tool contract.

### Parser Strategy

- Prefer deterministic extraction for known statement formats.
- Use bank-specific parsers when layouts differ.
- Use LLMs for ambiguous extraction only when necessary.
- Validate extracted values against available statement totals.
- Flag uncertain records for manual review.
- Support password-protected statements where required.
- Introduce OCR only if scanned statements require it.
- Support multiple statement formats within the same bank
  when necessary.

The Agent must not invent missing transaction information.

---

## 14. Transaction Categorisation

The Agent will categorise extracted transactions into
standard financial categories.

### Proposed Categories

| Category | Examples |
|---|---|
| FOOD_AND_BEVERAGE | Restaurants, cafes |
| GROCERIES | Supermarkets |
| TRANSPORT | Grab, public transport |
| SHOPPING | Retail, e-commerce |
| ENTERTAINMENT | Cinema, streaming |
| UTILITIES | Electricity, water |
| TELECOMMUNICATIONS | Mobile, internet |
| INSURANCE | Insurance premiums |
| HEALTHCARE | Clinics, medication |
| FITNESS | Gym memberships |
| EDUCATION | Courses, books |
| TRAVEL | Flights, hotels |
| BANKING_FEES | Bank charges |
| INCOME | Salary |
| TRANSFER | Internal transfers |
| OTHER | Unclassified transactions |

### Categorisation Workflow

```mermaid
flowchart TD
    A[Raw Transaction Description]
    A --> B[Merchant Normalisation]

    B --> C[Retrieve Existing Merchant Information via MCP]
    C --> D{Known Classification?}

    D -->|Yes| E[Reuse Existing Category]
    D -->|No| F[LLM Categorisation]

    F --> G[Validate Category]
    G --> H{Confident Classification?}

    H -->|Yes| I[Assign Category]
    H -->|No| J[Mark for Review]

    E --> K[Persist via MCP]
    I --> K
    J --> K
```

### Categorisation Principles

- Reuse previously confirmed classifications.
- Avoid unnecessary LLM calls.
- Maintain a standard category list.
- Allow manual corrections.
- Do not overwrite confirmed user classifications automatically.
- Maintain classification confidence where appropriate.
- Preserve original transaction descriptions.
- Keep recurring classifications separate from expense categories.

---

## 15. Recurring Transaction Detection

One of the core intelligence features is recurring
transaction detection across multiple banks.

The Agent will retrieve historical transactions using MCP
and identify potential recurring financial patterns.

### Examples

| Merchant | September | October | November |
|---|---:|---:|---:|
| Netflix | 19.98 | 19.98 | 19.98 |
| Spotify | 11.98 | 11.98 | 11.98 |
| Singtel | 45.90 | 48.90 | 45.90 |
| Gym | 95.00 | 95.00 | 95.00 |
| Amazon | 120.00 | - | 35.00 |

Potential recurring transactions:

- Netflix: Monthly subscription.
- Spotify: Monthly subscription.
- Singtel: Monthly variable bill.
- Gym: Monthly membership.

Amazon should not automatically be classified as recurring
merely because transactions occur at the same merchant.

### Detection Factors

- Merchant name similarity.
- Transaction frequency.
- Historical transaction dates.
- Amount similarity.
- Currency.
- Account information.
- Transaction type.
- Previous recurring classifications.
- User-confirmed recurring patterns.

### Recurring Frequencies

- WEEKLY
- BIWEEKLY
- MONTHLY
- QUARTERLY
- ANNUALLY
- UNKNOWN

### Recurring Types

- SUBSCRIPTION
- UTILITY_BILL
- INSURANCE
- MEMBERSHIP
- LOAN_REPAYMENT
- SALARY
- RECURRING_TRANSFER
- OTHER

### Recurring Detection Workflow

```mermaid
flowchart TD
    A[New Transactions] --> B[Normalise Merchants]
    B --> C[Retrieve Historical Transactions via MCP]
    C --> D[Group Potentially Related Transactions]
    D --> E[Analyse Transaction Intervals]
    E --> F[Analyse Amount Patterns]
    F --> G[Evaluate Recurring Pattern]

    G --> H{Sufficient Evidence?}

    H -->|No| I[Non-recurring or Candidate]
    H -->|Yes| J[Determine Frequency]

    J --> K[Determine Recurring Type]
    K --> L[Calculate Confidence]
    L --> M[Validate Classification]

    M --> N[Register or Update Recurring Pattern via MCP]
    N --> O[Link Transactions to Recurring Pattern]
```

### Example Recurring Transaction Result

```json
{
  "merchantName": "Netflix",
  "frequency": "MONTHLY",
  "recurringType": "SUBSCRIPTION",
  "expectedAmount": "19.98",
  "currency": "SGD",
  "confidenceScore": 0.98,
  "lastOccurrence": "2026-11-15",
  "expectedNextOccurrence": "2026-12-15"
}
```

The example confidence score is illustrative.

The actual scoring strategy must be designed and tested.

### Recurring Transaction Statuses

| Status | Description |
|---|---|
| CANDIDATE | Potential recurring transaction |
| CONFIRMED | Verified recurring pattern |
| INACTIVE | Previously recurring but no longer observed |
| REJECTED | Incorrect recurring classification |

### Important Considerations

- Recurring transactions are not always subscriptions.
- Recurring amounts may vary.
- Merchants may change their transaction descriptions.
- Payment methods may change across banks.
- Multiple subscriptions may belong to the same merchant.
- A recurring transaction may stop unexpectedly.
- Expected payment dates are estimates.
- Insufficient history must not result in false certainty.
- Missing statements must not automatically indicate that
  a recurring transaction has stopped.

---

## 16. LLM Integration

The Agent should support a Bring Your Own LLM architecture.

The application must not be tightly coupled to a single
LLM provider.

### LLM Provider Architecture

```mermaid
flowchart TD
    A[Bank Statement Agent]
    A --> B[LLM Provider Interface]

    B --> C[OpenAI Adapter]
    B --> D[Anthropic Adapter]
    B --> E[Gemini Adapter]
    B --> F[Local LLM Adapter]

    C --> G[OpenAI API]
    D --> H[Anthropic API]
    E --> I[Gemini API]
    F --> J[Local Model]
```

These providers are examples of future integrations.

The MVP only needs one working provider.

### LLM Responsibilities

- Ambiguous merchant identification.
- Transaction categorisation.
- Reasoning about recurring transactions.
- Interpretation of ambiguous document content.
- Generation of financial summaries.
- Selection of permitted MCP tools.

### Deterministic Responsibilities

The following should not depend on LLM reasoning:

- File hashing.
- File movement.
- Financial calculations.
- Date parsing where formats are known.
- Duplicate detection constraints.
- Database transactions.
- Data validation.
- Permission enforcement.
- Financial reconciliation.

### Agent Orchestration

The initial implementation will use custom Python workflows.

Complex agent frameworks will not be introduced until
there is a clear requirement.

Potential future frameworks may be evaluated for:

- Multi-agent coordination.
- Stateful workflows.
- Parallel execution.
- Long-running tasks.
- Agent delegation.

### Agent vs Conventional Processing

```mermaid
flowchart TD
    A[Bank Statement Agent]

    A --> B[Deterministic Processing]
    A --> C[AI Reasoning]

    B --> D[PDF Extraction]
    B --> E[Financial Calculations]
    B --> F[File Operations]
    B --> G[Validation]

    C --> H[Merchant Identification]
    C --> I[Categorisation]
    C --> J[Ambiguous Recurring Patterns]

    D --> K[Validated Financial Records]
    E --> K
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K

    K --> L[MCP Client]
    L --> M[MCP Server]
```

The Agent should combine deterministic application logic
with LLM-based reasoning.

An LLM should not be responsible for every operation.

---

## 17. End-to-End Agent and MCP Interaction

```mermaid
sequenceDiagram
    actor U as User
    participant A as Python Agent
    participant P as PDF Parser
    participant F as File Storage
    participant L as LLM
    participant C as MCP Client
    participant M as MCP Server
    participant D as PostgreSQL

    U->>A: Upload bank statement

    A->>A: Validate PDF and calculate hash

    A->>C: Check existing statement
    C->>M: tools/call
    M->>D: Find existing statement
    D-->>M: Result
    M-->>C: Result
    C-->>A: Result

    A->>P: Extract statement metadata
    P-->>A: Bank and statement period

    A->>F: Archive original PDF
    F-->>A: Storage key

    A->>C: Register pending statement
    C->>M: tools/call
    M->>D: Insert statement metadata
    D-->>M: Success
    M-->>C: Statement ID
    C-->>A: Statement ID

    A->>P: Extract transactions
    P-->>A: Structured transactions

    A->>A: Validate financial records

    A->>L: Categorise redacted transactions
    L-->>A: Proposed categories

    A->>C: Retrieve historical transactions
    C->>M: tools/call
    M->>D: Retrieve financial history
    D-->>M: Historical transactions
    M-->>C: Tool result
    C-->>A: Historical transactions

    A->>A: Analyse recurring candidates
    A->>L: Evaluate ambiguous patterns
    L-->>A: Proposed recurring classifications

    A->>A: Validate proposed classifications

    A->>C: Persist validated transactions
    C->>M: tools/call
    M->>D: Save transactions
    D-->>M: Success
    M-->>C: Success
    C-->>A: Success

    A->>C: Persist recurring patterns
    C->>M: tools/call
    M->>D: Save recurring classifications
    D-->>M: Success
    M-->>C: Success
    C-->>A: Success

    A->>C: Mark statement completed
    C->>M: tools/call
    M->>D: Update statement status
    D-->>M: Success
    M-->>C: Success
    C-->>A: Success

    A-->>U: Processing summary
```

This diagram represents the successful processing path.

The actual workflow must account for duplicate statements,
timeouts, validation failures and partial processing failures.

A domain-specific finalisation tool may be introduced to
perform related database writes atomically.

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
- Total expenses.
- Net cash flow.
- Monthly spending.
- Month-on-month comparison.
- Total processed statements.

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
- Account for refunds consistently.
- Separate income from expenses.
- Do not aggregate different currencies without conversion.
- Only include successfully processed financial records
  in normal reporting views.

### Dashboard Security

Grafana must use a dedicated read-only PostgreSQL account.

The Grafana account should only have access to approved
reporting views.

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

If a React application is introduced later, a third
repository may be created:

`findoc-web`

---

## 19. Bank Statement Ingestion

The Agent should eventually support multiple ingestion methods.

| Ingestion Method | Priority |
|---|---|
| REST API Upload | MVP |
| Minimal HTML Upload Page | MVP |
| Email Attachments | Future |
| Telegram Bot | Future |
| React Application | Future |
| Watched File Directory | Future |

### Ingestion Architecture

```mermaid
flowchart TD
    A[REST API Upload] --> F[Document Ingestion Service]
    B[HTML Upload Page] --> F

    C[Email Attachments] -.-> F
    D[Telegram Bot] -.-> F
    E[React Application] -.-> F

    F --> G[Document Validation]
    G --> H[Bank Statement Agent]
    H --> I[MCP Server]
    H --> J[File Storage]
```

### Initial Implementation

The MVP will use:

- FastAPI multipart file uploads.
- An authenticated upload endpoint.
- A minimal HTML upload interface.
- A processing status response.
- A processing summary.

The ingestion layer should remain independent of the
underlying statement-processing workflow.

Future ingestion methods should reuse the same workflow.

---

## 20. Docker Containerisation Strategy

FinDoc will use Docker for application containerisation
from the beginning of development.

Each application repository will maintain its own Dockerfile.

### Why Docker?

- Consistent runtime environments.
- Reproducible application builds.
- Explicit runtime version management.
- Independent application deployments.
- Simplified dependency management.
- Improved application portability.
- Easier local integration testing.
- Reduced dependency on Railway-specific build mechanisms.
- Support for custom operating system dependencies.

### Containerised Services

| Service | Container Source |
|---|---|
| Python Agent | Custom Python Dockerfile |
| Spring Boot MCP Server | Custom Java Dockerfile |
| PostgreSQL | Railway PostgreSQL Service |
| Grafana | Official Grafana Image with Provisioning |

PostgreSQL and Grafana do not require dedicated application
repositories.

### Docker vs Railway Automatic Builds

| Feature | Dockerfile | Automatic Build |
|---|---|---|
| Runtime Version Control | Explicit | Detected or configured |
| OS Dependencies | Full control | Build system dependent |
| Portability | High | Platform dependent |
| Build Configuration | Manual | Automated |
| Local Reproducibility | High | Build system dependent |
| FinDoc Decision | Selected | Not selected |

### Docker Image Build Architecture

```mermaid
flowchart TD
    subgraph AGENT["findoc-agent Repository"]
        A[Python Source Code]
        B[Python Dockerfile]
        A --> B
    end

    subgraph SERVER["findoc-mcp-server Repository"]
        C[Java Source Code]
        D[Spring Boot Dockerfile]
        C --> D
    end

    B --> E[Python Docker Image]
    D --> F[Java Docker Image]

    E --> G[Agent Container]
    F --> H[MCP Server Container]

    G <-->|MCP Streamable HTTP| H
    H --> I[(PostgreSQL)]
```

### Multi-Stage Docker Builds

Multi-stage Docker builds should be used where appropriate.

Build dependencies should be separated from application
runtime dependencies.

#### Spring Boot MCP Server

```mermaid
flowchart TD
    subgraph BUILD["Stage 1 - Build"]
        A[Java JDK and Maven]
        A --> B[Resolve Maven Dependencies]
        B --> C[Compile Spring Boot Application]
        C --> D[Package Executable JAR]
    end

    subgraph RUNTIME["Stage 2 - Runtime"]
        E[Java Runtime Environment]
        F[Application JAR]
        E --> G[Spring Boot Container]
        F --> G
    end

    D -->|Copy JAR| F

    G --> H[Liquibase Migration]
    H --> I[Application Ready]
```

The runtime image should not contain unnecessary build tools,
Maven caches or application source code.

#### Python Agent

```mermaid
flowchart TD
    subgraph BUILD["Stage 1 - Dependency Build"]
        A[Python Build Environment]
        A --> B[Install Build Dependencies]
        B --> C[Resolve Python Dependencies]
        C --> D[Build Wheels or Virtual Environment]
    end

    subgraph RUNTIME["Stage 2 - Runtime"]
        E[Python Slim Image]
        F[Application Dependencies]
        G[Agent Source Code]

        E --> H[FastAPI Agent]
        F --> H
        G --> H
    end

    D -->|Copy Dependencies| F

    H --> I[Python MCP Client]
    H --> J[PDF Processing]
```

A single-stage Python build may be sufficient if no
compilation or unnecessary build tools are required.

### Proposed Base Images

| Service | Proposed Image |
|---|---|
| Java Build | Maven with Eclipse Temurin JDK 21 |
| Java Runtime | Eclipse Temurin JRE 21 |
| Python Agent | Python 3.12 Slim |
| PostgreSQL | Supported PostgreSQL Image |
| Grafana | Official Grafana Image |

These runtime versions are initial proposals.

Exact versions must be selected based on framework
compatibility and supported dependency versions.

Production builds should use pinned image versions.

### Dockerfile Requirements

- Use appropriate minimal base images.
- Use multi-stage builds where beneficial.
- Pin runtime and dependency versions.
- Run application processes as non-root users.
- Exclude unnecessary development files.
- Support environment-based configuration.
- Do not embed credentials.
- Support application health checks.
- Support graceful shutdown.
- Ensure persistent volume directories are writable.
- Write application logs to standard output and error.
- Scan container images for known vulnerabilities.

### Docker Ignore Requirements

Both application repositories must contain a `.dockerignore`.

Example exclusions:

```text
.git
.env
.env.*
!.env.example
*.log
data/
bank-statements/
*.pdf
```

Additional Java exclusions:

```text
target/
.idea/
```

Additional Python exclusions:

```text
.venv/
__pycache__/
.pytest_cache/
.mypy_cache/
```

Actual bank statements must never be included in the
Docker build context.

Sensitive documents and credentials must also be excluded
through `.gitignore`.

---

## 21. Local Development Architecture

Docker Compose will be used for local development.

Railway will independently manage the deployed services.

Docker Compose is not required as the production runtime
orchestrator.

### Local Development Architecture

```mermaid
flowchart TD
    U[Developer]

    subgraph LOCAL["Local Development Environment"]
        subgraph COMPOSE["Docker Compose"]
            A[Python Agent]
            M[Spring Boot MCP Server]
            P[(PostgreSQL)]
            G[Grafana]

            A <-->|MCP Streamable HTTP| M
            M <--> P
            G -->|Read Only| P

            A --> V1[PDF Volume]
            P --> V2[Database Volume]
            G --> V3[Grafana Volume]
        end
    end

    U --> A
    U --> G
```

### Docker Compose Ownership

The initial Docker Compose configuration will belong to:

`findoc-mcp-server/docker-compose.yml`

It will initially manage:

- PostgreSQL.
- Grafana when required.

The Spring Boot MCP Server can be executed either:

- Directly from the IDE.
- As a Docker container.

The Python Agent can also be executed either:

- Directly from the local Python environment.
- As a Docker container.

Once both repositories are implemented, a shared local
integration configuration can start all four services.

### Development Modes

| Component | Development Mode | Integration Mode |
|---|---|---|
| MCP Server | IDE / Maven | Docker |
| Python Agent | Local Python | Docker |
| PostgreSQL | Docker | Docker |
| Grafana | Docker | Docker |

### Local Development Ports

Proposed ports:

| Service | Port |
|---|---:|
| Python Agent | 8000 |
| Spring Boot MCP Server | 8080 |
| PostgreSQL | 5432 |
| Grafana | 3000 |

These ports are configurable.

Only required services should publish ports to the host.

### Local Networking

When running the MCP Server directly from the IDE:

```text
Spring Boot
    |
    | localhost:5432
    v
PostgreSQL Container
```

When running services inside the same Docker network:

```text
Python Agent Container
    |
    | mcp-server:8080
    v
MCP Server Container
    |
    | postgres:5432
    v
PostgreSQL Container
```

Containers should communicate using Docker service names.

A container's localhost refers to that container itself,
not another container or the host machine.

### Cross-Repository Integration

```mermaid
flowchart TD
    subgraph REPOS["Local Git Repositories"]
        A[findoc-agent]
        M[findoc-mcp-server]
    end

    A --> B[Agent Docker Build]
    M --> C[MCP Server Docker Build]

    B --> D[Agent Container]
    C --> E[MCP Server Container]

    subgraph NETWORK["Shared Docker Network"]
        D <-->|MCP| E
        E --> F[(PostgreSQL)]
        G[Grafana] -->|Read Only| F
    end
```

The integration configuration must not assume that the
Agent and MCP Server source code reside in the same
Git repository.

---

## 22. Environment Configuration

Configuration should be externalised from application code
and Docker images.

Environment variables will be used for environment-specific
configuration and secrets.

### Agent Environment Variables

| Variable | Responsibility |
|---|---|
| APP_ENV | Application environment |
| PORT | FastAPI listening port |
| MCP_SERVER_URL | MCP Server endpoint |
| MCP_AUTH_TOKEN | MCP authentication credential |
| STORAGE_ROOT | PDF storage location |
| LLM_PROVIDER | Selected LLM provider |
| LLM_MODEL | Selected model |
| LLM_API_KEY | LLM provider credential |
| LOG_LEVEL | Application logging level |

The Agent must not receive PostgreSQL credentials.

### MCP Server Environment Variables

| Variable | Responsibility |
|---|---|
| APP_ENV | Application environment |
| PORT | Application listening port |
| DB_URL | PostgreSQL JDBC URL |
| DB_USERNAME | Database username |
| DB_PASSWORD | Database password |
| MCP_AUTH_TOKEN | MCP authentication credential |
| LOG_LEVEL | Application logging level |

The exact authentication mechanism remains to be designed.

### Grafana Environment Variables

Grafana should receive its own database credentials.

These credentials must be different from the MCP Server's
database credentials.

Grafana database access must be read-only.

### Configuration Architecture

```mermaid
flowchart TD
    A[Environment Configuration]

    A --> B[Local Environment]
    A --> C[Railway Environment]

    B --> D[Local Environment Variables]
    C --> E[Railway Service Variables]

    D --> F[Application Container]
    E --> F

    F --> G[Runtime Configuration]
```

### Configuration Principles

- Never commit actual `.env` files.
- Maintain `.env.example` in both repositories.
- Never embed secrets inside Docker images.
- Never pass production secrets through Docker build arguments.
- Inject secrets at application runtime.
- Restrict credentials to the service that requires them.
- Validate required configuration during startup.
- Fail startup when mandatory configuration is missing.
- Avoid logging environment variable values.

Applications must bind to network interfaces and ports
appropriate for their Railway deployment configuration.

---

## 23. Railway Deployment Architecture

FinDoc will consist of four independently deployed services.

| Railway Service | Technology |
|---|---|
| findoc-agent | Python / FastAPI |
| findoc-mcp-server | Spring Boot / Spring AI |
| PostgreSQL | PostgreSQL |
| Grafana | Grafana |

### Deployment Architecture

```mermaid
flowchart TD
    subgraph GIT["Git Repositories"]
        A[findoc-agent]
        B[findoc-mcp-server]

        A --> C[Python Dockerfile]
        B --> D[Java Dockerfile]
    end

    subgraph RAILWAY["Railway Project - FinDoc"]

        subgraph ENTRY["Authenticated Entry Points"]
            E[Python Agent Container]
            H[Grafana Container]
        end

        subgraph PRIVATE["Private Services"]
            F[Spring Boot MCP Container]
            G[(PostgreSQL)]
        end

        E <-->|MCP Streamable HTTP| F
        F <--> G
        H -->|Read-only Connection| G

        E --> I[PDF Persistent Volume]
        G --> J[Database Persistent Volume]
        H --> K[Grafana Persistent Volume]
    end

    C -->|Build and Deploy| E
    D -->|Build and Deploy| F

    U[User] -->|Upload Statement| E
    U -->|View Dashboard| H

    E <-->|Redacted Data| L[External LLM Provider]
```

### Deployment Sources

| Railway Service | Deployment Source |
|---|---|
| findoc-agent | Agent repository Dockerfile |
| findoc-mcp-server | MCP Server repository Dockerfile |
| PostgreSQL | Railway PostgreSQL Service |
| Grafana | Grafana image with provisioned dashboards |

Railway will build the application images from their
respective Git repositories.

An external container registry is not required for the MVP.

Grafana provisioning files must be made available to the
Grafana runtime, for example through a small custom image
derived from the official Grafana image.

### Railway Deployment Lifecycle

```mermaid
flowchart TD
    A[Developer Git Push]
    A --> B[Railway Build Trigger]
    B --> C[Read Repository Dockerfile]
    C --> D[Build Docker Image]

    D --> E{Build Successful?}

    E -->|No| F[Deployment Fails]
    E -->|Yes| G[Start Application Container]

    G --> H[Inject Runtime Configuration]
    H --> I[Application Initialisation]
    I --> J[Health Check]

    J --> K{Application Ready?}

    K -->|No| L[Deployment Unhealthy]
    K -->|Yes| M[Application Available]
```

### Private Networking

- Agent communicates with MCP Server using private networking.
- MCP Server communicates with PostgreSQL using private networking.
- Grafana communicates with PostgreSQL using private networking.
- MCP Server should not be publicly exposed.
- PostgreSQL should not be publicly exposed.
- Public Agent endpoints must require authentication.
- Public Grafana endpoints must require authentication.

### Network Architecture

```mermaid
flowchart TD
    U[Authenticated User]

    U -->|HTTPS| A[Agent Public Endpoint]
    U -->|HTTPS| G[Grafana Public Endpoint]

    subgraph RAILWAY["Railway Private Network"]
        A -->|MCP HTTP| M[MCP Server]
        M -->|JDBC| P[(PostgreSQL)]
        G -->|Read-only SQL| P
    end

    A -->|HTTPS| L[External LLM Provider]
```

Private networking reduces exposure but does not replace
application-level authentication and authorisation.

### Docker Compose vs Railway

| Responsibility | Local | Railway |
|---|---|---|
| Application Builds | Docker | Docker |
| Service Orchestration | Docker Compose | Railway |
| Service Networking | Docker Network | Railway Private Network |
| Environment Variables | Local Configuration | Railway Variables |
| Persistent Storage | Docker Volumes | Railway Volumes |
| Application Logs | Docker Logs | Railway Logs |
| Deployment Trigger | Manual | Configured Git Deployment |

The four Railway services will be configured independently.

Docker Compose remains the local development and
integration testing mechanism.

### Health Checks

Each application should provide a health endpoint.

Proposed health endpoints:

| Service | Endpoint |
|---|---|
| Python Agent | /health |
| Spring Boot MCP Server | /actuator/health/readiness |
| Grafana | /api/health |

These endpoints must be configured and tested.

The MCP Server should not report readiness until:

- PostgreSQL connectivity is established.
- Liquibase migrations are complete.
- Hibernate schema validation succeeds.
- The MCP protocol handler is ready.

The Agent should verify that its storage configuration
and required internal components are ready.

Temporary external LLM failures should not necessarily
cause the Agent container to restart.

---

## 24. Persistent Storage and Container Lifecycle

Containers should be treated as replaceable application
runtime environments.

Durable data must exist outside ephemeral container
filesystems.

### Persistent Volume Allocation

| Service | Persistent Volume | Responsibility |
|---|---|---|
| Python Agent | Required | Original PDF documents |
| MCP Server | Not Required | Stateless application |
| PostgreSQL | Required | Financial database |
| Grafana | Recommended | Application state |

### Storage Architecture

```mermaid
flowchart TD
    subgraph APPLICATIONS["Application Containers"]
        A[Python Agent]
        M[MCP Server]
        P[PostgreSQL]
        G[Grafana]
    end

    A --> V1[PDF Persistent Volume]
    P --> V2[Database Persistent Volume]
    G --> V3[Grafana Persistent Volume]

    M --> P
```

### Container Redeployment

```mermaid
flowchart TD
    A[Existing Agent Container]
    A --> V[Persistent PDF Volume]

    B[New Application Deployment]
    B --> C[Replace Agent Container]

    C --> D[New Agent Container]
    D --> V

    V --> E[Existing Archived PDFs]
```

Application redeployments must not remove:

- Original bank statements.
- PostgreSQL records.
- Required Grafana application state.

### Backup Strategy

Both original PDFs and PostgreSQL records must be backed up.

Database records contain references to stored PDF files.

Restoring only PostgreSQL without restoring the associated
files may result in broken document references.

### Backup Responsibilities

| Component | Backup Requirement |
|---|---|
| PostgreSQL | Database backup |
| Agent Storage | PDF volume backup |
| Grafana | Dashboard configuration and state |
| Application Source | Git repositories |

### Recovery Requirements

- Test database restoration.
- Test PDF restoration.
- Verify file references after restoration.
- Recover incomplete processing attempts.
- Reconcile orphaned documents.
- Ensure restored services remain compatible.

### Scaling Considerations

The initial MVP will use a single Agent instance.

A local mounted volume introduces limitations when
multiple Agent instances require shared document access.

Before horizontally scaling the Agent, evaluate:

- Shared object storage.
- Distributed processing coordination.
- Duplicate processing prevention.
- Background processing infrastructure.

The MCP Server should remain stateless so that it can
be scaled independently when required.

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

Each agent should receive only the permissions required
for its responsibilities.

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

Future agents can be independently deployed and
containerised without changing the MCP Server's
underlying implementation.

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
- Maintain audit logs for financial modifications.
- Restrict destructive operations.
- Apply request limits and timeouts.

MCP itself is not a security boundary.

Authentication, authorisation and validation must be
implemented by the application.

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

Do not send unnecessary sensitive information to external
LLM providers.

Sensitive information includes:

- Full account numbers.
- Full credit card numbers.
- NRIC or FIN.
- Residential addresses.
- Authentication credentials.
- PDF passwords.
- Unnecessary personal identifiers.

Even redacted transaction histories may contain sensitive
personal information.

External LLM processing must therefore be configurable.

The Agent should be able to limit data sent externally
or use a suitable local model in the future.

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

The MCP Server remains the only application service
authorised to modify financial records.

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

Testcontainers may be evaluated for PostgreSQL
integration testing.

### Agent Testing

- Bank identification tests.
- PDF extraction tests.
- Transaction normalisation tests.
- Financial reconciliation tests.
- File storage tests.
- Duplicate statement tests.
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

Application logs should be written to standard output
and standard error for container-based logging.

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

Logs must not include full bank statements, credentials
or unnecessary personal financial information.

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

Financial dashboards and application monitoring dashboards
should be treated as separate concerns.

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

### Phase 2 — MCP Server Foundation

- [ ] Create AGENTS.md.
- [ ] Initialise Spring Boot project.
- [ ] Configure Maven Wrapper.
- [ ] Select compatible Spring Boot and Spring AI versions.
- [ ] Configure Spring AI MCP Server.
- [ ] Configure Streamable HTTP transport.
- [ ] Configure PostgreSQL.
- [ ] Configure local PostgreSQL Docker Compose service.
- [ ] Finalise database schema.
- [ ] Configure Liquibase.
- [ ] Implement Liquibase ChangeSets.
- [ ] Implement JPA entities.
- [ ] Implement repositories.
- [ ] Implement service layer.
- [ ] Define MCP tool contracts.
- [ ] Implement statement MCP tools.
- [ ] Implement transaction MCP tools.
- [ ] Implement category MCP tools.
- [ ] Implement recurring transaction MCP tools.
- [ ] Implement authentication and authorisation.
- [ ] Implement health endpoints.
- [ ] Implement structured logging.
- [ ] Implement unit tests.
- [ ] Implement integration tests.
- [ ] Create multi-stage Dockerfile.
- [ ] Create .dockerignore.
- [ ] Create .env.example.
- [ ] Verify Docker image build.
- [ ] Verify Liquibase execution at container startup.
- [ ] Document MCP tools.

### Phase 3 — MCP Integration Testing

- [ ] Start PostgreSQL locally.
- [ ] Start MCP Server locally.
- [ ] Verify Liquibase migrations.
- [ ] Verify Hibernate schema validation.
- [ ] Verify MCP initialisation.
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
- [ ] Implement OCBC parser.
- [ ] Implement DBS parser.
- [ ] Implement transaction normalisation.
- [ ] Implement financial reconciliation.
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

### Phase 5 — Financial Intelligence

- [ ] Implement LLM provider abstraction.
- [ ] Integrate initial LLM provider.
- [ ] Implement structured LLM responses.
- [ ] Implement merchant normalisation.
- [ ] Implement expense categorisation.
- [ ] Retrieve historical transactions via MCP.
- [ ] Implement recurring transaction detection.
- [ ] Implement classification confidence.
- [ ] Implement manual review workflow.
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

- [ ] Additional supported banks.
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

## 29. Architecture Decision Summary

| Decision | Selected Approach |
|---|---|
| Project Name | FinDoc |
| Repository Strategy | Multi-Repository |
| Agent Repository | findoc-agent |
| MCP Server Repository | findoc-mcp-server |
| Agent Language | Python |
| MCP Client | Python MCP SDK |
| Agent API | FastAPI |
| Agent Orchestration | Custom Workflows Initially |
| MCP Server Language | Java |
| MCP Server Framework | Spring Boot |
| MCP Integration | Spring AI |
| MCP Transport | Streamable HTTP |
| Database | PostgreSQL |
| Database Ownership | MCP Server |
| Database Migration | Liquibase |
| Migration Execution | Application Startup for MVP |
| ORM | Spring Data JPA / Hibernate |
| PDF Storage Ownership | Agent |
| PDF Storage | Railway Persistent Volume |
| PDF Storage Mount | /data |
| Dashboard | Grafana |
| Dashboard Access | Read-only Reporting Views |
| Containerisation | Docker |
| Dockerfile Strategy | One per Application Repository |
| Docker Build Strategy | Multi-stage where appropriate |
| Local Development | Docker Compose |
| Production Orchestration | Railway |
| Container Registry | Not required for MVP |
| Deployment Strategy | Independent Services |
| Network Strategy | Railway Private Networking |
| Configuration | Environment Variables |
| LLM Strategy | Bring Your Own LLM |
| Initial Agent Replicas | One |
| Multi-Agent Architecture | Future Enhancement |

### Outstanding Design Decisions

- Final PostgreSQL schema.
- Final indexes and unique constraints.
- MCP input and output schemas.
- MCP authentication mechanism.
- Compatible Java and Spring Boot versions.
- Compatible Spring AI version.
- Python version and dependency management.
- Initial LLM provider.
- PDF extraction libraries.
- Bank-specific statement formats.
- Handling password-protected statements.
- Recurring transaction confidence strategy.
- Statement and transaction reconciliation rules.
- Data retention policy.
- Retry and recovery strategy.
- File and database consistency strategy.
- Final Docker base image versions.
- Final Docker Compose configuration.
- Grafana provisioning deployment mechanism.
- Railway backup and recovery configuration.
- Railway resource allocation and hosting costs.

---

## 30. Key Takeaways

1. FinDoc separates financial intelligence from financial
   data management.

2. The Bank Statement Agent will be implemented in Python.

3. The MCP Client is embedded within the Python Agent
   and is not a standalone microservice.

4. The MCP Server will be implemented using Spring Boot
   and Spring AI.

5. Python and Java communicate through MCP without
   sharing implementation details.

6. PostgreSQL is an independent infrastructure service
   owned logically by the MCP Server.

7. Liquibase manages database schema changes.

8. Hibernate validates the database schema.

9. The Agent must never have direct database access.

10. All Agent-driven database operations must be performed
    through authorised MCP tools.

11. Original bank statements will be organised by bank,
    year and month within persistent file storage.

12. Financial calculations, validation and reconciliation
    should remain deterministic.

13. LLMs should be used for reasoning, categorisation
    and interpretation rather than unrestricted execution.

14. Recurring transaction detection is a core financial
    intelligence feature of FinDoc.

15. Grafana provides financial visualisation without
    requiring a custom frontend during the MVP.

16. The MCP Server must remain reusable by future agents.

17. The two repositories maintain independent development
    and deployment lifecycles.

18. Docker will be used from the beginning of development.

19. Each application repository will maintain its own
    Dockerfile.

20. Multi-stage Docker builds separate build dependencies
    from runtime dependencies where appropriate.

21. Docker Compose manages local development infrastructure.

22. Railway independently manages production deployments.

23. Liquibase migrations execute during application startup,
    not during Docker image builds.

24. The MCP Server remains stateless.

25. Original PDFs and PostgreSQL records must exist in
    persistent storage outside ephemeral container filesystems.

26. Secrets must be injected at runtime and must never
    be embedded in Docker images.

27. Application health checks must verify readiness.

28. Security, financial data integrity and privacy must
    be incorporated throughout the architecture.

29. Multi-agent architecture should only be introduced
    after the single-agent workflow is reliable.

30. The MCP Server is the first implementation priority.

---

## 31. Next Steps

The initial development will focus on:

`findoc-mcp-server`

Before implementing the application, the following
documents must be established:

1. AGENTS.md
2. Database Design
3. Liquibase Migration Strategy
4. MCP Tool Contracts
5. Docker and Local Development Strategy
6. README.md

### First Implementation Milestone

A fully functional, independently testable and
containerised Spring Boot MCP Server.

The MCP Server must allow an independent MCP Client to:

- Discover available financial tools.
- Register bank accounts.
- Register bank statements.
- Persist financial transactions.
- Retrieve historical transactions.
- Manage transaction categories.
- Persist recurring transaction classifications.

The application must also:

- Start PostgreSQL locally using Docker Compose.
- Build successfully using its Dockerfile.
- Execute Liquibase migrations during startup.
- Validate the database schema using Hibernate.
- Expose a configured health endpoint.
- Enforce authentication and authorisation.
- Prevent duplicate financial records.
- Operate without the Python Bank Statement Agent.

Once the MCP Server is independently tested, development
of the Python Bank Statement Agent can begin.