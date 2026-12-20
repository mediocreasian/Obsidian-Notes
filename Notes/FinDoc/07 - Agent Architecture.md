# Agent Architecture

> [!info] FinDoc · Note 07/09
> Python Agent, ingestion, storage, actual sample layout findings, processing and LLM integration.
> Updated 8 December 2026: approved simplified MVP design; original business requirements retained.
>
> Original numbered sections retained where applicable.

Back to [[01 - Project Overview]].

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
- Identifying all account sections and their account types within the document.
- Extracting financial transactions.
- Normalising financial data.
- Archiving original PDF documents.
- Identifying merchants.
- Categorising transactions.
- Detecting recurring transactions.
- Retrieving historical financial records.
- Invoking MCP tools.
- Generating processing summaries.

### Lightweight classification configuration

The approved MVP removes database-backed merchant catalogues, aliases and classification rules.

The Python Agent normalises merchant names using simple code/configuration, stores the normalised string in each transaction through MCP, and reads historical confirmed classifications through `find_transactions`.

Local rules run before historical and LLM categorisation.

The MCP Server validates category/type, permissions and persistence, not the Agent's merchant inference algorithm.

- Keep a safe example at `config/classification-rules.json.example`.
- Configure the actual file path via `CLASSIFICATION_RULES_PATH` (e.g. `/data/config/classification-rules.json` on Railway); keep it outside Git and image layers if personal.
- Only an authenticated user/operator may change the file; no LLM or autonomous Agent write access to rules.

  Use controlled operator updates and validate at startup or before a new processing run; reject invalid/ambiguous configurations.
- Use exact decimal comparisons for the Sheng Siong rule; preserve old effective-date ranges and manual corrections.

  Validate category codes via MCP.

  See [[04 - Transaction Classification]].
- Back up the rule file alongside archived PDFs.

  Database-backed rules, aliases and merchant records are deferred.

### Implementation stages

Foundation: parse Citibank/DBS, reconcile, archive, classify deterministic transfers and persist all records through the five-table MCP foundation.

Complete MVP: add explicit transaction linking, evidence-based recurring detection, LLM categorisation and category review, then Grafana and deployment.

No link or recurring tools are required for the initial ingestion proof; after adding them, backfill eligible historical records without duplicating transactions.

Internal transfers must be excluded from spending even before explicit links are available.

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
├── config/
│   └── classification-rules.json.example
│
├── src/
│   ├── api/
│   ├── agents/
│   │   └── statement_agent.py
│   │
│   ├── mcp_client/
│   │   └── client.py
│   │
│   ├── parsers/
│   │   ├── base_parser.py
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

Use a namespaced Python package such as `findoc_agent` under `src/` during implementation.

The directory structure is an initial proposal and should evolve according to actual implementation requirements.

---

## 6. Bank Statement Processing Workflow

```mermaid
flowchart TD
    A[Receive PDF] --> B[Validate Document]
    B --> C[Calculate SHA-256 Hash]
    C --> D[Check Existing Document via MCP]

    D --> E{Existing Document?}

    E -->|Completed| F[Return Existing Result]
    E -->|Failed or Incomplete| Y[Resume Existing Processing]
    E -->|No| G[Identify Bank]

    G --> H[Identify Account Sections and Statement Period]
    H --> I[Archive PDF]
    I --> J[Register and Claim Pending Document via MCP]

    J --> K[Select Bank-Specific Parser]
    Y --> K

    K --> L[Extract Transactions]
    L --> M[Normalise Transactions]
    M --> N[Validate and Reconcile Transactions]

    N --> O{Validation Successful?}

    O -->|No| P[Mark Statement for Review]
    O -->|Yes| Q[Apply Transfer Rules and Identify Merchants]

    Q --> R[Categorise Transactions]
    R --> S[Retrieve Historical Transactions via MCP]
    S --> T[Detect Recurring Transactions if Extension Enabled]
    T --> U[Validate Proposed Classifications]
    U --> V[Atomically Finalise Document via MCP]
    V --> W[Document Completed]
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
9. Register the document and claim processing through MCP.
10. Select the appropriate bank-specific parser.
11. Extract financial transactions.
12. Normalise transactions into a common format.
13. Validate transaction amounts and statement totals.
14. Identify internal transfers and other deterministic transaction types; normalise merchants.
15. Categorise transactions.
16. Retrieve relevant historical transactions.
17. Detect recurring transaction patterns when the MVP extension is enabled; otherwise defer.
18. Finalise validated account sections and transactions atomically through MCP, including related links only when the extension is enabled.
19. Generate a processing summary.

### Document Processing Statuses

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
| REQUIRES_REVIEW | Extraction or reconciliation review required (transaction categorisation review alone does not block completion) |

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
    ├── DBS/
    │   └── 2026/
    │       └── 10/
    │           └── consolidated-{document_id}.pdf
    └── CITIBANK/
        └── 2026/
            └── 11/
                └── credit-card-{document_id}.pdf
```

### File Naming Convention

Proposed convention:

```text
{document_type}-{document_id}.pdf
```

Example:

```text
credit-card-550e8400-e29b-41d4-a716-446655440000.pdf
```

### Storage Rules

- Organise statements according to their statement period.
- Use the statement ending month as the initial directory convention.
- Do not organise statements according to their upload date.
- Do not overwrite existing statements.
- Use unique document identifiers and archive a consolidated PDF only once.
- Store only a relative storage key in statement_documents.

  Use the document statement date for archival month.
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

The Agent should use a storage abstraction instead of directly coupling its business logic to Railway storage.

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

    D --> F[DBS]
    D --> G[CITIBANK]
```

The container filesystem should be treated as ephemeral.

Application redeployments must not delete archived PDFs.

The Agent must verify that the configured storage location is writable before accepting documents.

### Storage Consistency

File storage and PostgreSQL are separate systems.

A database transaction cannot automatically roll back a file operation.

The workflow must support:

- Retrying failed registrations.
- Detecting orphaned files.
- Recovering incomplete processing attempts.
- Preventing duplicate archived documents.
- Reconciling missing file references.
- Recovering from container restarts.

---

## 13. PDF Processing Architecture

Different banks may use different statement layouts.

The Agent should support bank-specific parsers through a common parser interface.

```mermaid
flowchart TD
    A[Uploaded PDF] --> B[Bank Identification]
    B --> C[Parser Factory]

    C --> E[DBS Parser]
    C --> F[Citibank Parser]

    E --> G[Normalised Document]
    F --> G

    G --> S[Account Statement Sections]
    S --> H[Transaction Validation and Reconciliation]
    H --> I[Deterministic Classification then Categorisation]
    I --> J[MCP Client]
```

### Sample statement findings (reviewed 8 December 2026)

The two supplied PDFs contain extractable transaction text; OCR is not necessary for these samples.

The findings below are layout observations and arithmetic checks of reported summaries, not validated parser output.

No actual bank/card numbers or raw statements are included in these notes.

| Attribute | Citibank sample | DBS / POSB sample |
|---|---|---|
| Statement | 19 November 2026, credit card | 31 October 2026, consolidated |
| Pages | 8 total; transaction pages 2–4 | 20 total; transaction pages 2–18 |
| Accounts | One card account in sample | Three account sections |
| Date format | DD MMM; resolve year using statement context | DD/MM/YYYY; debit-card purchase date may appear in description |
| Amounts | One SGD column; parentheses represent credits | Separate withdrawal and deposit columns |
| Running balances | Not per transaction | Available per transaction |
| Other material | Bill summary, payment slip, rewards, notices | Account summary, repeated headers, carried-forward totals, notices |

Citibank page 1 contains metadata; pages 2–4 contain financial rows; pages 5–8 are non-transaction material.

Exclude previous balance, subtotals, grand total, rewards points and payment slip from transaction rows.

Card payments and credits reduce liability; purchases increase it.

Do not interpret supplementary masked card references as new financial transactions.

A November statement contains October and November transactions; report by actual transaction date, not archive month.

DBS page 1 lists POSB Everyday Savings, Checking and Debit Card Account.

Pages 11 and 12 contain transitions between account sections on the same page, so page-level assignment alone is insufficient.

Preserve multi-line descriptions and bank transaction references; repeated headers and carried-forward balances are not transactions.

Use positional columns when plain text loses withdrawal/deposit alignment.

A date-only balance line without a financial movement is not a transaction.

Capture original FX amounts and currency where explicitly provided; the account-currency amount remains the reconciled amount.

Do not invent transaction or posting dates when their meaning is unknown.

```mermaid
flowchart TD
    D[DBS Consolidated PDF] --> S[POSB Everyday Savings]
    D --> C[Checking Account]
    D --> A[Debit Card Account]
    P[Citibank PDF] --> B[Credit Card Account]
    S --> T[Account-specific transactions]
    C --> T
    A --> T
    B --> T
```

Reconcile each account separately.

Deposit account formula: opening + deposits − withdrawals = closing.

Credit card formula: previous balance + purchases/charges − payments/credits = current balance.

Check row-by-row DBS running balances and page carry-forwards; then compare account totals and consolidated summary.

The reviewed statements' reported summary figures reconcile, but every extracted row has not yet been independently checked.

Real PDFs must not be committed; use synthetic or irreversibly anonymised layout fixtures.

### Normalised document structure

```mermaid
flowchart TD
    A[StatementDocument] --> B[BankStatement section 1]
    A --> C[BankStatement section N]
    B --> D[Transaction rows]
    C --> E[Transaction rows]
```

- StatementDocument: bank code, document type, statement date, SHA-256, page count, storage key, list of account statements.
- BankStatement: protected account identity, account type, currency, period start (nullable), period end, opening/closing balances, debit/credit totals, credit-card metadata when available, transactions.
- Transaction: stable page/row, date(s), redacted source description, protected references as needed, amount/currency, direction, optional running balance and original FX amount/currency.
- Use Pydantic models and Decimal.

  Resolve account identifiers locally, never expose full identifiers to the LLM or logs.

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

This is an illustrative data structure and not a final MCP tool contract.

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

## 16. LLM Integration

The Agent should support a Bring Your Own LLM architecture.

The application must not be tightly coupled to a single LLM provider.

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

Complex agent frameworks will not be introduced until there is a clear requirement.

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

The Agent should combine deterministic application logic with LLM-based reasoning.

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

    A->>C: Check existing document
    C->>M: tools/call
    M->>D: Find existing statement
    D-->>M: Result
    M-->>C: Result
    C-->>A: Result

    A->>P: Extract statement metadata
    P-->>A: Bank and statement period

    A->>F: Archive original PDF
    F-->>A: Storage key

    A->>C: Register and claim pending document
    C->>M: tools/call
    M->>D: Insert document metadata and claim
    D-->>M: Success
    M-->>C: Document ID
    C-->>A: Document ID

    A->>P: Extract transactions
    P-->>A: Structured transactions

    A->>A: Reconcile accounts and classify deterministic transfers

    A->>A: Load local validated merchant rules
    A->>C: Retrieve active categories and historical classifications
    C-->>A: Validated categories and matching historical transactions
    A->>A: Apply user rules and trusted defaults
    A->>L: Categorise unresolved redacted transactions
    L-->>A: Proposed categories

    A->>C: Retrieve historical transactions
    C->>M: tools/call
    M->>D: Retrieve financial history
    D-->>M: Historical transactions
    M-->>C: Tool result
    C-->>A: Historical transactions

    A->>A: Analyse recurring candidates (MVP extension)
    A->>L: Evaluate ambiguous patterns (extension, if necessary)
    L-->>A: Proposed recurring classifications

    A->>A: Validate proposed classifications

    A->>C: Finalise reconciled document
    C->>M: tools/call
    M->>D: Atomic persist sections, transactions and status (links in extension)
    D-->>M: Commit successful
    M-->>C: Completed result
    C-->>A: Completed result

    A-->>U: Processing summary
```

This diagram represents the successful processing path.

The actual workflow must account for duplicate statements, timeouts, validation failures and partial processing failures.

The proposed finalise_statement_document tool performs related financial writes atomically; exact contract remains open.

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

The ingestion layer should remain independent of the underlying statement-processing workflow.

Future ingestion methods should reuse the same workflow.

---

## Implementation status (13 December 2026)

What `findoc-agent` actually implements; where it differs from the proposals above, this section wins.
Progress and decisions in detail: `findoc-agent/docs/Agent Implementation Checklist.md`.

- **Banks:** DBS/POSB consolidated statements end to end (user decision: one bank first). Citibank later.
- **Archive naming** (supersedes `{document_type}-{document_id}.pdf`): `{BANK}/{YYYY}/{MM}/{type}-{sha256}.pdf`,
  e.g. `DBS/2026/10/consolidated-<sha256>.pdf`. The server assigns the document ID only after registration,
  so the file hash names the archive: known in advance, identical on retries, collision-safe. Files are
  created exclusively and never overwritten; orphans are listed, never deleted automatically.
- **Upload API:** contract-first OpenAPI (`contracts/openapi/v1/openapi.yaml`); static `AGENT_API_TOKEN`
  until Keycloak; an upload is processed in the same request; `POST /api/v1/documents/{id}/process` retries.
- **DBS parsing:** column positions decide withdrawal or deposit; every running balance, carry-forward,
  section total and the page 1 summary are reconciled before anything is sent. `periodStart` is null
  (not printed on the statement).
- **Masking:** the Agent applies the server's redaction rules before sending (real DBS statements print
  full card numbers). Counterparty names are kept (user confirmed).
- **Merchants and categories (Note 04 order):** deterministic merchant clean-up stored as `merchantName`;
  operator rules file (`CLASSIFICATION_RULES_PATH`) with exact-amount overrides and effective dates;
  confirmed history reused only when all confirmed purchases at a merchant agree; then the LLM.
- **LLM:** one adapter for any OpenAI-compatible Chat Completions endpoint over plain HTTP (no SDK).
  Gemini by default (`gemini-3.5-flash-lite`; `gemini-3.8-flash` was too slow), via Google's
  OpenAI-compatible endpoint. Only card/NETS purchases are sent, as cleaned merchant names and amounts;
  answers are validated against active expense categories; failures leave rows for review. LLM results
  are `CLASSIFIED` with source `LLM`. No new-category proposals yet.
- **Free tier:** testing uses Gemini's free tier with synthetic merchants only; before real statements,
  enable billing or use a local model (open decision).

---

## Related notes

- [[01 - Project Overview]]
- [[02 - System Architecture]]
- [[03 - Business Requirements]]
- [[04 - Transaction Classification]]
- [[05 - PostgreSQL Database Design]]
- [[06 - MCP Tool Contracts]]
- [[08 - Docker and Railway Deployment]]
- [[09 - Development Roadmap]]
