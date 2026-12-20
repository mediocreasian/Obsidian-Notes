# PostgreSQL Database Design

> [!info] FinDoc · Note 05/09
> Approved seven-table MVP scope; five-table foundation first.
>
> The five foundation tables, category seeds and indexes are implemented in
> `src/main/resources/db/changelog/` and tested against PostgreSQL 17.12.
> The two extension tables remain design proposals.
> Updated 8 December 2026: approved simplified MVP design; original business requirements retained.
>
> Original numbered sections retained where applicable.

Back to [[01 - Project Overview]].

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

### Approved MVP Tables

| Table | Responsibility | Stage |
|---|---|---|
| bank_accounts | Registered accounts; bank code stored directly | Foundation |
| statement_documents | Original PDF metadata and processing status | Foundation |
| bank_statements | Account/currency sections and reconciliation | Foundation |
| categories | Approved categories and pending proposals | Foundation |
| transactions | Extracted financial records and classification | Foundation |
| transaction_links | Explicit links between financial records | MVP extension |
| recurring_transactions | Historical recurring patterns | MVP extension |

No `banks`, `merchants`, `merchant_aliases` or `classification_rules` table is needed for the MVP.

Bank codes are validated enum values (`DBS`, `CITIBANK`); merchant names are strings.

Contextual rules and merchant normalisation belong to the Agent configuration.

A separate category proposal table remains unnecessary.

### Entity Relationship Diagram — foundation

```mermaid
erDiagram
    BANK_ACCOUNTS ||--o{ BANK_STATEMENTS : owns
    STATEMENT_DOCUMENTS ||--o{ BANK_STATEMENTS : contains
    BANK_STATEMENTS ||--o{ TRANSACTIONS : contains
    CATEGORIES o|--o{ TRANSACTIONS : categorises
```

### Entity Relationship Diagram — complete MVP

```mermaid
erDiagram
    BANK_ACCOUNTS {
        uuid account_id PK
        string bank_code
        string account_identifier_hash
        string account_name
        string account_type
        string currency
        boolean is_owned
    }
    STATEMENT_DOCUMENTS {
        uuid document_id PK
        string bank_code
        date statement_date
        string storage_key UK
        string file_hash UK
        string processing_status
    }
    BANK_STATEMENTS {
        uuid statement_id PK
        uuid document_id FK
        uuid account_id FK
        date period_start
        date period_end
        decimal opening_balance
        decimal closing_balance
        decimal total_debit
        decimal total_credit
        string reconciliation_status
    }
    TRANSACTIONS {
        uuid transaction_id PK
        uuid statement_id FK
        uuid category_id FK
        uuid recurring_id FK
        string merchant_name
        date transaction_date
        date posting_date
        decimal amount
        string currency
        string direction
        string transaction_type
        string payment_channel
        string classification_status
    }
    CATEGORIES {
        uuid category_id PK
        string category_code UK
        string category_name
        string status
    }
    TRANSACTION_LINKS {
        uuid link_id PK
        uuid source_transaction_id FK
        uuid target_transaction_id FK
        string relationship_type
        decimal matched_amount
        string match_status
    }
    RECURRING_TRANSACTIONS {
        uuid recurring_id PK
        string merchant_name
        string recurring_name
        string frequency
        decimal expected_amount
        string status
    }
    BANK_ACCOUNTS ||--o{ BANK_STATEMENTS : owns
    STATEMENT_DOCUMENTS ||--o{ BANK_STATEMENTS : contains
    BANK_STATEMENTS ||--o{ TRANSACTIONS : contains
    CATEGORIES o|--o{ TRANSACTIONS : categorises
    RECURRING_TRANSACTIONS o|--o{ TRANSACTIONS : groups
    TRANSACTIONS ||--o{ TRANSACTION_LINKS : source
    TRANSACTIONS ||--o{ TRANSACTION_LINKS : target
```

The recurring_id column and FK are added only in the extension migration.

The document/account distinction remains necessary for consolidated DBS PDFs.

The complete MVP has seven domain tables; Liquibase bookkeeping tables and reporting views are not counted.

### Database Design Considerations

- Use PostgreSQL NUMERIC for monetary values.
- Use Java BigDecimal for monetary calculations.
- Use Python Decimal for financial processing.
- Use UUIDs for record identifiers.
- Maintain created_at and updated_at timestamps.
- Enforce foreign key relationships.
- Enforce unique constraints for statement hashes.
- Preserve source descriptions with sensitive identifiers redacted; original PDFs remain in restricted storage.
- Maintain normalised merchant names separately.
- Support multiple accounts belonging to the same bank.
- Support multiple currencies.
- Support statement reprocessing.
- Do not assume masked account numbers are unique.
- Define consistent debit and credit semantics.

### Transaction Types

The authoritative transaction type catalogue and reporting semantics are in [[04 - Transaction Classification]].

Internal transfers and credit card repayments are retained but excluded from consolidated expense and income totals.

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

Identical dates, descriptions and amounts do not necessarily indicate duplicate transactions.

Legitimate repeated purchases must not be removed.

Overlapping statements and corrected statements require additional reconciliation rules.

## Detailed relational schema (design proposal)

The seven-table MVP and phased implementation are approved, superseding the previous 11-table proposal.

Business rules are confirmed in [[03 - Business Requirements]].

The column definitions below retain the necessary financial source fields and reconciliation metadata; optional enhancements are explicitly marked.

Physical definitions remain subject to implementation and testing.

Single-user scope.

No SQL migrations have been executed.

### Shared conventions

| Concern | Proposed convention |
|---|---|
| Primary keys | UUID, generated by the application |
| Monetary amounts | NUMERIC(19,4); Java BigDecimal; Python Decimal |
| Financial dates | DATE / Java LocalDate / Python date |
| Audit timestamps | TIMESTAMPTZ / Java Instant or OffsetDateTime / timezone-aware Python datetime |
| Strings | VARCHAR or TEXT; Java String / Python str |
| Integer / BIGINT | Java Integer / Long; Python int |
| Enumerations | VARCHAR with CHECK constraints; Java `@Enumerated(EnumType.STRING)`; Python enums |
| Naming | Plural table names, lowercase snake_case |
| Defaults | `created_at` and `updated_at` default to current timestamp on insert; service maintains updated_at on modifications |
| Foreign keys | Restrict deletion unless a deliberate retention workflow is designed |
| Database ownership | MCP Server only; Grafana read-only views; Agent has no DB credentials |

Amounts are positive (or zero if a valid source entry); direction is separate.

Balances can be negative.

Currency codes are three-letter uppercase codes.

Nullable information is never fabricated or replaced by a misleading zero.

For all tables, PKs and required FKs are NOT NULL.

`?` means nullable in the dictionaries below.

All seven tables have `created_at` and `updated_at` (TIMESTAMPTZ NOT NULL).

Primary-key and unique constraints already provide indexes; avoid redundant copies.

### Bank codes (no separate table)

`DBS` (including POSB) and `CITIBANK` are supported bank codes in Java/Python enums and a database CHECK constraint.

OCBC is deferred.

Use safe display names from application configuration.

`find_banks` may expose supported codes without a database query.

### 1. `bank_accounts` — foundation

| Column | Type | Nullable | Purpose |
|---|---|---|---|
| account_id | UUID | No | PK |
| bank_code | VARCHAR(30) | No | DBS or CITIBANK; validated enum |
| account_identifier_hash | VARCHAR(64) | No | Keyed HMAC-SHA256 of normalised identifier |
| masked_account_number | VARCHAR(30) | No | Safe display identifier |
| account_name | VARCHAR(100) | No | User-friendly name |
| account_type | VARCHAR(30) | No | SAVINGS, CHECKING, CREDIT_CARD, WALLET, OTHER |
| currency | CHAR(3) | No | Account currency |
| is_owned | BOOLEAN | No | Ownership, verified before transfer exclusion |
| is_active | BOOLEAN | No | Default true |

Unique: `(bank_code, account_identifier_hash, currency)`.

Ownership should be established by trusted user/account configuration, not inferred from every counterparty reference.

Previous proposal defaulted is_owned to true for registered accounts; safer implementation explicitly verifies ownership before registration or defaults false for unverified accounts.

Key normalisation and secure HMAC key rotation/recovery remain design tasks.

The Agent computes account identifiers locally so full account/card numbers need not reach the MCP Server; the HMAC key is a runtime secret and must be backed up securely.

Masked last digits are not unique identifiers.

MVP accounts: DBS/POSB Everyday Savings, Checking, Debit Card Account (underlying deposit account, proposed SAVINGS; verify actual account type), and Citibank credit card.

Do not seed actual account numbers into Git or Liquibase.

### 2. `statement_documents` — foundation

One row per physical PDF, not per account.

| Column | Type | Nullable | Purpose |
|---|---|---|---|
| document_id | UUID | No | PK |
| bank_code | VARCHAR(30) | No | DBS or CITIBANK; validated enum |
| document_type | VARCHAR(30) | No | CREDIT_CARD_STATEMENT, ACCOUNT_STATEMENT, CONSOLIDATED_STATEMENT |
| statement_date | DATE | No | Statement generation/as-of date |
| original_filename | VARCHAR(255) | No | Sanitised filename |
| storage_key | VARCHAR(500) | No | Relative archive path |
| file_hash | VARCHAR(64) | No | SHA-256 of original PDF bytes |
| file_size_bytes | BIGINT | No | Positive file size |
| page_count | INTEGER | No | Positive number of pages |
| processing_status | VARCHAR(30) | No | PENDING, PROCESSING, COMPLETED, FAILED, REQUIRES_REVIEW |
| processing_attempts | INTEGER | No | Default 0, nonnegative |
| parser_version | VARCHAR(50) | Yes | Parser version |
| last_error_code | VARCHAR(100) | Yes | Sanitised error code; never empty (changeset 008); cleared on completion |
| processed_at | TIMESTAMPTZ | Yes | Successful finalisation time |

Unique: `file_hash`, `storage_key`.

Indexes: `(bank_code, statement_date)`, `(processing_status, created_at)`.

Processing claim must be atomic; a timeout/lease or explicit recovery mechanism is needed to recover a stale PROCESSING claim after a crash (not yet designed).

A duplicate completed document returns its existing result; pending or failed documents can resume without duplicating transactions.

### 3. `bank_statements` — foundation

One row per account/currency section inside a document.

A DBS PDF can have three sections; a Citibank PDF has one in the reviewed sample.

| Column | Type | Nullable | Purpose |
|---|---|---|---|
| statement_id | UUID | No | PK |
| document_id | UUID | No | FK statement_documents |
| account_id | UUID | No | FK bank_accounts |
| period_start | DATE | Yes | Start if known |
| period_end | DATE | No | End/as-of date |
| currency | CHAR(3) | No | Statement currency |
| opening_balance | NUMERIC(19,4) | No | Statement opening balance |
| closing_balance | NUMERIC(19,4) | No | Statement closing balance |
| total_debit | NUMERIC(19,4) | No | Verified debit total |
| total_credit | NUMERIC(19,4) | No | Verified credit total |
| credit_limit | NUMERIC(19,4) | Yes | Credit card metadata |
| minimum_payment | NUMERIC(19,4) | Yes | Credit card metadata |
| payment_due_date | DATE | Yes | Credit card metadata |
| reconciliation_status | VARCHAR(30) | No | PENDING, PASSED, FAILED, REQUIRES_REVIEW |
| reconciled_at | TIMESTAMPTZ | Yes | Validation timestamp |

Unique: `(document_id, account_id, currency)`.

Index: `(account_id, period_end)`.

Check nonnegative totals, valid period order.

Validate that account and document bank match, and account/currency scope is consistent.

Do not enforce a unique account/month because corrected or overlapping documents may exist.

If required balances/totals cannot be established, keep document in review rather than inserting invented values.

Verify per-row running balances when available.

- Deposit accounts: closing = opening + credits − debits.
- Credit card liability: closing = opening + debits − credits.

### 4. `transactions` — foundation

| Column | Type | Nullable | Purpose |
|---|---|---|---|
| transaction_id | UUID | No | PK |
| statement_id | UUID | No | FK bank_statements |
| source_reference | VARCHAR(150) | Yes | Bank transaction reference; redact sensitive identifiers |
| source_page | INTEGER | No | 1-based original page |
| source_row | INTEGER | No | Stable 1-based logical row within page |
| transaction_date | DATE | Yes | Actual transaction date, if known |
| posting_date | DATE | Yes | Bank posting date, if known |
| original_description | TEXT | No | Redacted source description, not entire PDF |
| amount | NUMERIC(19,4) | No | Positive billed amount (zero if source legitimately reports zero) |
| currency | CHAR(3) | No | Billed currency |
| original_amount | NUMERIC(19,4) | Yes | Original FX amount |
| original_currency | CHAR(3) | Yes | Original FX currency |
| direction | VARCHAR(10) | No | DEBIT or CREDIT |
| running_balance | NUMERIC(19,4) | Yes | Source running balance |
| transaction_type | VARCHAR(40) | No | Financial nature; see [[04 - Transaction Classification]] |
| payment_channel | VARCHAR(30) | No | CREDIT_CARD, DEBIT_CARD, PAYNOW, PAYLAH, FAST, GIRO, BANK_TRANSFER, NETS, TELEGRAPHIC_TRANSFER, UNKNOWN |
| merchant_name | VARCHAR(150) | Yes | Normalised merchant name; no FK |
| category_id | UUID | Yes | FK categories |
| recurring_id | UUID | Yes | Added only in MVP extension; FK recurring_transactions |
| classification_source | VARCHAR(30) | No | NONE, DETERMINISTIC, RULE, HISTORICAL, LLM, MANUAL |
| classification_status | VARCHAR(30) | No | PENDING, CLASSIFIED, REQUIRES_REVIEW, CONFIRMED |
| review_reason | VARCHAR(500) | Yes | Sanitised explanation |
| version | BIGINT | No | Hibernate @Version; default 0 |

Unique: `(statement_id, source_page, source_row)`.

Check amount >= 0, source_page/source_row > 0, at least one of transaction_date/posting_date exists, and original currency/amount either both present or both absent.

Validate account currency and page bounds in service.

Start with the unique source-row index, transaction_date, `(merchant_name, transaction_date)`, and source_reference for matching.

Add other indexes (including recurring_id in the extension) only when real query patterns justify them.

Source row must remain stable across retries.

Do not make date/amount/merchant a unique fingerprint: legitimate repeated purchases can be identical.

Reprocessing must preserve manual corrections or require explicit reviewed replacement.

A known expense with unknown category remains EXPENSE / OTHER / REQUIRES_REVIEW; unknown financial purpose remains UNKNOWN / OTHER / REQUIRES_REVIEW.

Non-categorisable known transfers may have null category.

PayNow with verified purpose can change type to EXPENSE, REIMBURSEMENT, etc.

while retaining PAYNOW channel.

### 5. `categories` — foundation

| Column | Type | Nullable | Purpose |
|---|---|---|---|
| category_id | UUID | No | PK |
| category_code | VARCHAR(50) | No | Unique normalised code |
| category_name | VARCHAR(100) | No | Display name |
| category_type | VARCHAR(20) | No | EXPENSE, INCOME, GENERAL |
| description | VARCHAR(500) | Yes | Description |
| status | VARCHAR(20) | No | PROPOSED, ACTIVE, REJECTED, INACTIVE |
| source | VARCHAR(20) | No | SYSTEM, AGENT, MANUAL |
| proposal_reason | TEXT | Yes | Reason for proposal |
| approved_at | TIMESTAMPTZ | Yes | User approval time |

Unique category_code.

Seed the catalogue in [[04 - Transaction Classification]], including CIGARETTES and general OTHER.

Only ACTIVE categories can be newly assigned; keep historical references when deactivated.

Agent can propose but cannot activate or approve.

User-approved categories transition PROPOSED → ACTIVE; rejected proposals are retained.

Separate proposal table is unnecessary for MVP.

### 6. `transaction_links` — MVP extension

| Column | Type | Nullable | Purpose |
|---|---|---|---|
| link_id | UUID | No | PK |
| source_transaction_id | UUID | No | FK transactions |
| target_transaction_id | UUID | No | FK transactions |
| relationship_type | VARCHAR(40) | No | INTERNAL_TRANSFER, CREDIT_CARD_PAYMENT, REFUND, REVERSAL, REIMBURSEMENT |
| matched_amount | NUMERIC(19,4) | Yes | Matched allocation |
| currency | CHAR(3) | Yes | Allocation currency |
| match_source | VARCHAR(30) | No | DETERMINISTIC, HISTORICAL, LLM, MANUAL (proposed) |
| match_status | VARCHAR(30) | No | CANDIDATE, CONFIRMED, REJECTED (proposed) |

Unique `(source_transaction_id, target_transaction_id, relationship_type)`; source != target; positive matched amount if present; amount/currency both present or both absent.

Index target_transaction_id and `(relationship_type, match_status)`.

The unique index covers source prefix.

Canonical source/target semantics prevent reverse duplicates: withdrawal → deposit; bank repayment → card credit; original expense → refund/reimbursement/reversal.

Enforce compatible directions/currencies/amounts and prevent excessive allocations under concurrency in service.

Partial refunds allowed.

Both entries remain stored.

Matching status is independent of classification status.

### Merchant knowledge and rules (no database tables)

Persist `merchant_name` as a nullable normalised string in transactions.

Normalise bank-specific descriptions in Python; simple aliases, defaults and amount-based overrides can be stored in the Agent JSON configuration.

Historical confirmed classifications are retrieved through bounded `find_transactions` calls and reused only when context matches.

For example, a configured Sheng Siong SGD 17.00 debit is `CIGARETTES`; other amounts are `GROCERIES`.

Validate target categories through MCP, preserve manual corrections, and apply decimal comparisons and effective dates.

See [[04 - Transaction Classification]].

A merchant catalogue, alias tables and database-driven rules can be introduced with later Liquibase changes only if needed.

### 7. `recurring_transactions` — MVP extension

| Column | Type | Nullable | Purpose |
|---|---|---|---|
| recurring_id | UUID | No | PK |
| merchant_name | VARCHAR(150) | Yes | Normalised merchant name; no FK |
| recurring_name | VARCHAR(150) | No | Pattern name |
| recurring_type | VARCHAR(30) | No | SUBSCRIPTION, MEMBERSHIP, UTILITY_BILL, TELECOMMUNICATIONS, INSURANCE, LOAN_REPAYMENT, SALARY, TAX_PAYMENT, RECURRING_TRANSFER, OTHER |
| frequency | VARCHAR(20) | No | WEEKLY, BIWEEKLY, MONTHLY, QUARTERLY, ANNUALLY, UNKNOWN |
| amount_pattern | VARCHAR(20) | No | FIXED or VARIABLE |
| expected_amount | NUMERIC(19,4) | Yes | Estimate |
| currency | CHAR(3) | No | Payment currency |
| direction | VARCHAR(10) | No | DEBIT or CREDIT |
| status | VARCHAR(30) | No | OBSERVING, CONFIRMED, INACTIVE, REJECTED |
| first_occurrence | DATE | Yes | Earliest observed payment |
| last_occurrence | DATE | Yes | Latest observed payment |
| expected_next_occurrence | DATE | Yes | Estimate |

Check expected_amount > 0 if present; first occurrence <= last when both present.

Initial index `(merchant_name, status)`; add other indexes only as needed.

Multiple commitments can share a merchant, so do not impose merchant uniqueness.

Occurrence count comes from linked transactions.

Only evidence-confirmed patterns contribute to confirmed recurring estimates.

Exact grouping identity and minimum observation/interval tolerances remain open; see [[04 - Transaction Classification]].

## Atomic finalisation and idempotency

```mermaid
sequenceDiagram
    participant A as Python Agent
    participant M as MCP Server
    participant S as Transactional Service
    participant D as PostgreSQL
    A->>M: Register document and claim processing
    M->>D: Commit document and claim
    A->>M: finalise_statement_document
    M->>S: Validate complete payload
    S->>D: Persist account sections and transactions
    S->>D: Persist validated links and recurring updates if extension enabled
    S->>D: Recheck reconciliation and status
    alt Success
        S->>D: Commit atomically
        S-->>A: Completed result via MCP
    else Failure
        S->>D: Rollback
        M->>D: Record failure separately
        M-->>A: Retry or review
    end
```

Domain tool name is provisional.

One Spring-managed `@Transactional` finalisation method must own related financial writes; do not keep database transactions open across MCP calls.

Document registration/claim can commit earlier.

Concurrent duplicate registrations are guarded by DB constraints, not merely a preceding existence check.

A lost success response must be safely retryable.

Separate file/database consistency recovery is described in [[07 - Agent Architecture]].

## Reporting views

| View | Responsibility |
|---|---|
| vw_financial_transactions | Safe, normalised reporting projection |
| vw_monthly_spending | Transaction-date gross/net expenses and income |
| vw_statement_month_spending | Statement-month perspective |
| vw_category_spending | Category totals |
| vw_bank_spending | Bank/account totals |
| vw_recurring_payments | Confirmed recurring commitments (extension) |
| vw_paylah_transfers | PayLah transfers separately |
| vw_paynow_transfers | PayNow channel and purpose |
| vw_transactions_requiring_review | Classification review queue |
| vw_pending_category_proposals | Proposed categories |
| vw_statement_reconciliation | Processing and reconciliation status |

Default reporting date: `COALESCE(transaction_date, posting_date)`.

Statement month derives from document statement_date.

Include only completed, reconciled, non-duplicated financial records in spending views.

Group by currency, do not sum different currencies without a conversion strategy.

Gross = expenses + interest charges + bank fees; net = gross − refunds − cashback (verified reimbursements may also offset expenses, allocation policy pending).

Show unallocated offsets separately so category subtotals reconcile.

Use links for attribution once the extension exists, not joins that multiply transaction amounts.

Initial reporting may show unallocated offsets separately.

Internal transfers, card repayments, PayLah transfers and unresolved external/PayNow transfers excluded from gross/net spending, with separate reporting where appropriate.

Unknown-purpose transactions appear in review, not assumed income/expense.

Actual transaction period and statement period both supported.

## Database roles

| Role | Access |
|---|---|
| findoc_migration | Schema changes and seed data |
| findoc_application | Bounded application read/write; no unrestricted DDL |
| findoc_reporting | SELECT on approved views only |

For MVP startup migrations, configure Liquibase's credentials independently if using distinct roles.

Eventually run migrations as a dedicated deployment step.

Revoke unnecessary PUBLIC privileges and grant access only to required schemas/views.

Never store production passwords in migrations or images.

Agent has no DB credentials.

PostgreSQL backups and HMAC key backups must be recoverable.

## Implementation order and remaining design questions

1. Foundation: `bank_accounts`, `statement_documents`, `bank_statements`, `categories`, `transactions`.

   Build and independently test the MCP Server, then prove one real-format anonymised PDF can be extracted, reconciled and stored.

   Deterministic internal transfer classification works without a link table: retain both entries and exclude them correctly.
2. Complete MVP: add `transaction_links` and `recurring_transactions`, plus the nullable recurring_id column/FK in transactions.

   Backfill confirmed links and historical recurring observations through authorised operations, without duplicating financial records.

   Complete the review/approval workflow and reporting views.

   Do not make ingestion depend on optional intelligence tables.
3. Future only if justified: merchant catalogue, merchant aliases, database-driven rule management.

   Avoid a generic rules engine, partitioning, Redis, event sourcing, vector databases and materialised views for now.

The seven-table scope is approved; exact column defaults and indexes are implementation proposals.

Open items: corrected/overlapping statement handling (hold uncertain imports for review before reporting); stable account identity and HMAC key lifecycle; stale-processing recovery; exact recurring evidence thresholds and grouping; classification audit-history depth; review/approval authentication; refund/reimbursement attribution; exact PostgreSQL version.

No migrations have been executed.

Optional credit card and foreign currency fields are retained from the sample-driven design to prevent losing source information.

Confidence scoring is deferred; review status and classification source suffice for MVP.

---

## 12. Liquibase Database Migrations

Liquibase will manage database schema changes.

All database migrations belong to the MCP Server repository.

### Proposed Changelog Structure

```text
src/main/resources/db/changelog/
├── db.changelog-master.yaml
└── changes/
    ├── 001-create-bank-accounts.yaml
    ├── 002-create-statement-documents.yaml
    ├── 003-create-bank-statements.yaml
    ├── 004-create-categories.yaml
    ├── 005-create-transactions.yaml
    ├── 006-seed-categories.yaml
    ├── 007-create-foundation-indexes.yaml
    ├── 008-last-error-code-not-blank.yaml
    ├── 009-create-transaction-links.yaml
    ├── 010-create-recurring-transactions.yaml
    ├── 011-add-transaction-recurring-reference.yaml
    └── 012-create-reporting-views.yaml
```

001–008 are the foundation (008, added 19 December 2026, forbids empty `last_error_code`).

009–012 are introduced when the MVP extension is implemented; they are not required for the first ingestion milestone.

No bank seeding or merchant/rule migrations.

Only seed approved categories, never private account identifiers.

If an initial reporting view is required earlier, add a separate ChangeSet without editing an applied migration.

### Master changelog example — foundation only

```yaml
databaseChangeLog:
  - include:
      file: changes/001-create-bank-accounts.yaml
      relativeToChangelogFile: true
  - include:
      file: changes/002-create-statement-documents.yaml
      relativeToChangelogFile: true
  - include:
      file: changes/003-create-bank-statements.yaml
      relativeToChangelogFile: true
  - include:
      file: changes/004-create-categories.yaml
      relativeToChangelogFile: true
  - include:
      file: changes/005-create-transactions.yaml
      relativeToChangelogFile: true
  - include:
      file: changes/006-seed-categories.yaml
      relativeToChangelogFile: true
  - include:
      file: changes/007-create-foundation-indexes.yaml
      relativeToChangelogFile: true
```

This is an illustrative master changelog; the actual ChangeSets have not been written or tested.

Append extension includes after implementation.

The extension must create recurring_transactions before adding the recurring FK.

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

For the MVP, Liquibase will execute automatically during Spring Boot application startup.

For production, a dedicated migration role or deployment migration step may be introduced to restrict the runtime application's database permissions.

### Important Considerations

- Do not execute migrations during Docker builds.
- Do not include production database credentials in images.
- Database migration failures must prevent application readiness.
- Database changes should remain compatible with existing
  application versions during rolling deployments.
- Database backups should be available before destructive changes.

---

## Related notes

- [[01 - Project Overview]]
- [[02 - System Architecture]]
- [[03 - Business Requirements]]
- [[04 - Transaction Classification]]
- [[06 - MCP Tool Contracts]]
- [[07 - Agent Architecture]]
- [[08 - Docker and Railway Deployment]]
- [[09 - Development Roadmap]]
