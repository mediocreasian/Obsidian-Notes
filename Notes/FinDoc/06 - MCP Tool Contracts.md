# MCP Tool Contracts

> [!info] FinDoc · Note 06/09
> Protocol architecture and proposed foundation v1 request/response contracts.
>
> The versioned [Foundation v1 catalogue](../src/main/resources/contracts/mcp/v1/tools.json)
> defines the wire schemas. Runtime discovery is limited to implemented and tested handlers.
> Updated 8 December 2026: concrete v1 contracts for the approved five-table foundation; extension contracts deferred.

Back to [[01 - Project Overview]].

---

## 8. MCP Architecture

### What is MCP?

Model Context Protocol is a standardised protocol that allows AI applications to discover and invoke tools exposed by external systems.

In FinDoc, MCP provides a controlled interface between the Bank Statement Agent and the financial data layer.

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

The Python MCP Client communicates with the Spring Boot MCP Server using Streamable HTTP.

The Client and Server do not need to use the same programming language.

Both components communicate through standardised MCP messages.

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

The Agent can discover available tools dynamically without knowing the internal implementation of the MCP Server.

Tool discovery does not automatically grant permission to invoke every discovered tool.

---

## 10. MCP Tool Contracts — Foundation v1

> [!note] Design status
> Proposed v1 contracts for the approved five-table foundation.
>
> The tool names, DTO fields and validation rules below are the implementation baseline for review, not deployed APIs.
>
> The wire protocol revision and Spring AI/Python SDK versions must be selected and tested together.
>
> No additional domain tables are introduced.

### 10.1 Scope and boundaries

The server exposes financial operations, not generic database CRUD.

The Agent parses documents, normalises merchants, evaluates local JSON rules and performs financial reasoning.

The server validates inputs, authorises callers, enforces data integrity and owns all database transactions.

See [[05 - PostgreSQL Database Design]] and [[04 - Transaction Classification]].

- Supported bank codes: `DBS` (including POSB), `CITIBANK`.

  No banks table.
- No merchant, alias or classification-rule management tools.

  Use `merchantName` and bounded historical searches instead.
- Recurring patterns and explicit transaction links belong to the two-table MVP extension, not the initial contract.
- No arbitrary SQL, generic record updates, PDF content, storage operations, filesystem access or deletion tools.
- User approvals and manual corrections use a separately authenticated user-only API in the MVP.

  Do not expose them to the Agent's credential or allow an LLM to assert user approval.

### 10.2 Tool catalogue

Implement the core operations first.

Convenience reads are optional until required; they use the same DTOs and services.

This avoids implementing CRUD for every table just because it exists.

| Tool | Principal | Stage | Purpose |
|---|---|---|---|
| `find_accounts` | Agent | Core | Retrieve owned, registered accounts |
| `register_account` | Agent | Core | Return a matching previously verified active owned account; never create |
| `check_document_exists` | Agent | Core | Check PDF hash and processing state |
| `register_statement_document` | Agent | Core | Register archived PDF metadata |
| `claim_statement_document` | Agent | Core | Claim one processing attempt |
| `update_document_status` | Agent | Core | Record failure or review for current attempt |
| `finalise_statement_document` | Agent | Core | Atomically store reconciled sections and transactions |
| `get_statement_document` | Agent | Core | Retrieve result or recover after uncertain response |
| `find_transactions` | Agent | Core | Bounded historical lookup and review filtering |
| `find_categories` | Agent | Core | Retrieve active categories |
| `propose_category` | Agent | Core | Persist category proposal, never activate it |
| `update_transaction_category` | Agent | Core | Reclassify eligible non-confirmed transactions |
| `find_banks` | Agent | Convenience | Return supported bank enum values |
| `get_account` | Agent | Convenience | Retrieve safe account detail |
| `find_statement_documents` | Agent | Convenience | List archived documents |
| `get_statement` | Agent | Convenience | Retrieve one account statement |
| `find_statements` | Agent | Convenience | List account statements |
| `get_transaction` | Agent | Convenience | Retrieve a single transaction |

The initial implementation has 12 core tools.

`register_account` is not a free-form ownership assertion: it is a lookup of a previously administrator-verified active owned account and never registers ownership.

Until trusted onboarding is configured and verified, deny registration; the separate administrator operation is the only onboarding path.

Do not seed private identifiers into Liquibase.

### 10.3 Shared contract conventions

| Concern | Convention |
|---|---|
| Tool names | snake_case |
| JSON DTO properties | camelCase |
| UUID | String in standard UUID format; server generates persistent IDs |
| Date | ISO `YYYY-MM-DD` |
| Audit timestamp | ISO 8601 UTC timestamp |
| Money | Decimal string, e.g. `"17.00"`; at most 15 integer and 4 fractional digits; no floating-point conversion |
| Currency | Three uppercase letters; validate supported currency |
| Enums | Uppercase strings, matching Note 04/05 |
| Optional inputs | Omit or use null for nullable fields; required fields cannot be null |
| Text | Respect DB field limits; reject oversized inputs rather than truncate silently |
| Unknown fields | Reject unexpected write fields; no direct entity binding |
| Pagination | `page` zero-based (default 0), `size` default 50, maximum 100 |
| Version | Contract v1; version breaking changes explicitly |

`amount` is nonnegative, with debit/credit expressed separately.

Balance values can be signed.

Parse monetary strings into Java `BigDecimal` and Python `Decimal`.

Reject overprecision rather than silently rounding.

Never populate missing dates or amounts with fabricated defaults.

Agent-facing projections omit raw account numbers, card numbers, HMAC secrets, raw PDF content and internal error traces.

Redact source descriptions and references consistently; retain sufficient safe reference information for matching.

Implemented server-side safety net (applied before storage to `originalDescription`, `sourceReference`, `merchantName`, review reasons and notes, whatever the Agent already redacted): card numbers (13–19 grouped digits) become `****-****-****-1234`; other standalone numbers of 9+ digits (including account numbers such as `123-456789-0`) keep the last 4 digits (`****7890`); Singapore mobile numbers become `****4567`; NRIC/FIN-style identifiers become `[ID]`. Letter-prefixed bank references (`TF…`, `FT…`, `PLPE…`, `MT…`) are kept for matching. Counterparty names are kept (needed for classification); confirmed by the user on 13 December 2026.

The account HMAC itself is a protected pseudonymous identifier, not a password; avoid logging it and only expose it in scoped account lookups if needed.

Input `accountIdentifierHash` is the locally computed SHA-256 hex string of the digits-only account number, not a plain account number (user decision, 11 December 2026; previously keyed HMAC-SHA256).

### 10.4 Response envelope and error handling

User-approved REST-specific exception: the administrator OpenAPI v1
`RegistrationResponse` may omit `error` on success; if supplied it must be
JSON null. Administrator failure responses still require `error`. This differs
from the original common envelope requirement and does not change MCP:
successful MCP envelopes continue to require `error: null`.

All examples in this document represent FinDoc application payloads unless explicitly marked as MCP protocol examples.

The common successful payload is:

```json
{
  "success": true,
  "data": {},
  "error": null
}
```

For a failed operation:

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "RECONCILIATION_FAILED",
    "message": "The extracted debit total does not match the reported total.",
    "retryable": false,
    "requestId": "example-request-id"
  }
}
```

Successful MCP tool results use `structuredContent` when supported by the selected negotiated SDK/protocol revision, with the equivalent JSON text in `content` for compatible clients.

Advertise input schemas and output schemas where supported.

Set MCP `isError: true` for domain tool failures; return the safe error payload in text content (and structured content only if compatible).

Protocol-level malformed requests and transport/authentication failures remain MCP/HTTP failures, not fabricated successful FinDoc results.

The client checks both MCP errors and the application envelope before consuming data.

Do not confuse MCP's tool-discovery pagination with FinDoc's data pagination.

Example protocol call (illustrative JSON-RPC request body; session/transport headers omitted):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "find_categories",
    "arguments": {"page": 0, "size": 50}
  }
}
```

| Error code | Meaning | Recovery |
|---|---|---|
| INVALID_ARGUMENT | Missing/invalid input, enum, decimal or date | Correct payload |
| UNAUTHENTICATED | Missing or invalid credentials | Authenticate; no blind retry |
| FORBIDDEN | Caller lacks permission | User/admin action |
| NOT_FOUND | Requested ID does not exist | Correct identifier |
| UNSUPPORTED_BANK | Bank outside MVP | Reject upload gracefully |
| ACCOUNT_NOT_VERIFIED | Account not registered/ownership not verified | User onboarding |
| DOCUMENT_CONFLICT | Same hash with conflicting immutable metadata | Review |
| DOCUMENT_BUSY | Already being processed | Poll result; do not start second attempt |
| STALE_ATTEMPT | Attempt no longer owns processing | Stop and retrieve status |
| INVALID_STATUS_TRANSITION | Requested state change not allowed | Retrieve current state |
| OVERLAPPING_STATEMENT | Potential corrected/duplicate account period | Manual review |
| RECONCILIATION_FAILED | Totals or running balances do not reconcile | Fix parser or review |
| CATEGORY_NOT_ACTIVE | Category invalid or unavailable for assignment | Refresh catalogue |
| MANUAL_CLASSIFICATION_PROTECTED | User-confirmed record cannot be changed by Agent | Preserve correction |
| VERSION_CONFLICT | Optimistic lock conflict | Reread; reconsider change |
| PAYLOAD_TOO_LARGE | Limits exceeded | Review supported limits; no partial inserts |
| TEMPORARY_FAILURE | Transient service/database failure | Bounded retry of safe operations |
| INTERNAL_ERROR | Unexpected server failure | Check request ID; avoid blind write retry |

These names are FinDoc proposals, not standard MCP error codes.

`retryable` is operation-specific; it does not authorise a retry of an unsafe operation.

On timeout or lost response, reconcile the server state first.

### 10.5 Shared read DTOs

Every named DTO below is an application object in `data`; a list returns `Page<T>` with `items: T[]`, `page: integer`, `size: integer`, `hasNext: boolean`.

Use stable ordering with an ID tie-breaker; page queries are not snapshot guarantees across concurrent writes.

No unbounded list calls.

| DTO | Fields |
|---|---|
| Account | accountId, bankCode, maskedAccountNumber, accountName, accountType, currency, isOwned, isActive |
| Document | documentId, bankCode, documentType, statementDate, storageKey, fileHash, pageCount, processingStatus, processingAttempts, parserVersion?, lastErrorCode?, processedAt?, createdAt, updatedAt |
| Statement | statementId, documentId, accountId, periodStart?, periodEnd, currency, openingBalance, closingBalance, totalDebit, totalCredit, creditLimit?, minimumPayment?, paymentDueDate?, reconciliationStatus |
| Transaction | transactionId, statementId, sourceReference?, sourcePage, sourceRow, transactionDate?, postingDate?, originalDescription, amount, currency, originalAmount?, originalCurrency?, direction, runningBalance?, transactionType, paymentChannel, merchantName?, categoryId?, classificationSource, classificationStatus, reviewReason?, version |
| Category | categoryId, categoryCode, categoryName, categoryType, description?, status, source, proposalReason?, approvedAt? |
| FinalisationResult | documentId, processingStatus, statementCount, transactionCount, reviewCount, processedAt, alreadyCompleted |

`?` means optional/nullable.

DTO types follow the schema in Note 05.

Derived counts are queried, not new stored columns.

When a category is needed in a transaction response, return its ID; code/name can be obtained from the category catalogue.

Do not expose JPA entities directly.

`Document` may include `result: FinalisationResult?` when completed, through `get_statement_document`.

Do not return entire transaction lists in a finalisation response.

### 10.6 Account tools

#### `find_accounts`

Input (all optional): `bankCode`, `currency`, `accountIdentifierHash` (exact match), `isOwned` (default true), `isActive` (default true), `page`, `size`.

Output: `Page<Account>`.

Sort by accountId.

Scope to caller's permitted accounts.

Exact HMAC lookup supports mapping each parsed account section and counterparty to a registered account.

Never identify ownership solely by a masked number or text label.

#### `register_account`

The user authorised revising the pre-release v1 directly. The revised v1
`register_account` accepts `bankCode`, `accountIdentifierHash`,
`maskedAccountNumber`, `accountType`, `currency`; it rejects accountName and
ownership assertions. It only returns an existing active owned account
verified through the separate administrator operation, with `created=false`;
it never creates, reactivates or upgrades ownership. Until onboarding is
implemented and independently verified, deny requests that cannot be verified.
The runtime advertises these v1 definitions directly from the catalogue.

Approved deviation from the original v1 draft: the pre-release v1
`register_account` request no longer accepts `accountName`; the user expressly
authorised server-generated generic labels instead. The same decision applies
to administrator onboarding. Recorded in `Foundation Implementation
Checklist.md`, "Approved decisions".

Initial account onboarding and account reads support SGD only; this is not a
claim that every statement or original FX currency is SGD. Unsupported account
currencies must be rejected, not converted or silently assumed. A new or
legacy non-SGD account cannot be onboarded, returned by account lookup, or
used for new finalisation in this initial account scope. Preserve its existing
rows without conversion, deletion, or mutation. Historical transaction reads
are not redefined by the account restriction: the existing transaction schemas
allow non-SGD `currency`, and any already-authorised historical records must
retain their actual currency without conversion. Whether such reads should be
restricted pending a verified legacy authorisation policy is a material open
decision; no implementation is authorised on this unresolved point.
Superseded on 11 December 2026: the user's statements are all SGD, so the
scope is SGD only for accounts, statements and transaction `currency`; any
other transaction currency is rejected. A foreign amount shown on a row (e.g. `USD 20.00` on an SGD-billed card purchase) is kept only as informational `originalAmount`/`originalCurrency`; it is never used for totals, reconciliation or reporting, and nothing is converted.

Input masks are exactly four asterisks followed by four digits; they are display
only, not identity or ownership evidence. Labels are generated as
`BANK TYPE CURRENCY` with underscores in the type replaced by spaces, using
that exact account's bank, type and currency; conditional schemas enforce the
relationship and service/output validation must independently enforce it. Stored
legacy names are never projected. For lookup, unsafe legacy masks are projected
only as `****`, never reconstructed; unsupported-currency legacy accounts
must not be returned through this SGD-only contract. Registration cannot
match an unsafe legacy mask and must fail closed without repair. Audit and
remediation require separate approval. HMAC hex inputs accept either case;
normalize to lowercase before matching or inserting. Never log the hash.
Identifier normalization: digits only (spaces and hyphens removed), then SHA-256.

Output: `{account: Account, created: boolean}`.

Ownership is assigned by the server from trusted onboarding approval; `isOwned` is not an Agent-controlled input.

Validate bank/type/currency and HMAC format.

The unique key `(bank_code, normalized account_identifier_hash, currency)` makes compatible administrator registrations idempotent, including concurrent requests. Existing type or mask mismatch, inactive or unverified ownership is a conflict; never overwrite or upgrade. Agent registration returns ACCOUNT_NOT_VERIFIED when there is no eligible owned active account and INVALID_ARGUMENT for conflicting metadata, without revealing protected values.

A conflicting account identity/type must be reviewed, not overwritten.

Initial trusted account mapping is a user setup task; the Agent does not invent accounts from transfer descriptions. Existing names and unsafe masked values are not changed in storage. A future remediation must be separately confirmed by the user and must not copy sensitive values into logs, tickets or new tables.

Proposed remediation, pending explicit user confirmation: first inventory only
aggregate counts in a restricted environment without exporting raw values;
agree a backup/restore and retention plan; then review a dry-run of replacing
legacy display names with generated labels and quarantining unsafe masks.
Apply any approved change transactionally, verify projections and row counts,
and retain a tested rollback path. Do not inspect, transform, erase, log or
export existing personal data as part of this milestone. A mask that cannot be
verified must not be reconstructed or guessed.

Example (synthetic HMAC):

```json
{
  "bankCode": "DBS",
  "accountIdentifierHash": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "maskedAccountNumber": "****1234",
  "accountType": "CHECKING",
  "currency": "SGD"
}
```

Supported account types: `SAVINGS`, `CHECKING`, `CREDIT_CARD`, `WALLET`, `OTHER`.

Wallet ingestion is deferred.

Unknown account types must not bypass reconciliation.

### 10.7 Document lifecycle tools

#### `check_document_exists`

Input: required `fileHash` (64 lowercase SHA-256 hex characters).

Output: `{exists: boolean, document: Document|null}`.

A missing document is a successful lookup, not an error.

A completed document is returned without repeating the import.

The existence check is an optimisation; the unique hash constraint is the actual concurrency protection.

#### `register_statement_document`

Required fields: `bankCode`, `documentType`, `statementDate`, `originalFilename`, `storageKey`, `fileHash`, `fileSizeBytes`, `pageCount`.

Optional: `parserVersion`.

Output: `{document: Document, created: boolean}`.

Document types: `CREDIT_CARD_STATEMENT`, `ACCOUNT_STATEMENT`, `CONSOLIDATED_STATEMENT`.

Validate safe relative archive key (no absolute paths, traversal or unsafe segments), expected bank/year/month prefix, file metadata and supported bank.

Server creates a `PENDING` record with attempt count 0.

It cannot verify the Agent's mounted PDF directly; the Agent verifies the archive, size and hash locally before processing.

Archive only once; concurrent registration must resolve to the winning record without overwriting files.

Identical hash and compatible metadata return the existing canonical document/storage key.

Conflicting immutable metadata return `DOCUMENT_CONFLICT`; an orphan file is handled by the Agent's recovery workflow.

Implementation notes: the storage key must start with `BANK/YYYY/MM/` for the request's bank and statement month, with no empty, `.` or `..` segments, backslashes or control characters. Immutable metadata compared on retry: bank, type, statement date, storage key, file size and page count; `originalFilename` and `parserVersion` are descriptive and not compared. A storage key already used by a different hash is `DOCUMENT_CONFLICT`. Files over 25 MB or 100 pages return `PAYLOAD_TOO_LARGE`.

Example (synthetic PDF):

```json
{
  "bankCode": "DBS",
  "documentType": "CONSOLIDATED_STATEMENT",
  "statementDate": "2026-10-31",
  "originalFilename": "example.pdf",
  "storageKey": "DBS/2026/10/consolidated-example.pdf",
  "fileHash": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
  "fileSizeBytes": 200000,
  "pageCount": 20,
  "parserVersion": "0.1.0"
}
```

#### `claim_statement_document`

Input: required `documentId`; optional `parserVersion`.

Output: `{documentId, processingStatus, processingAttempt, claimed: boolean}`; attempt is the incremented `processing_attempts` value.

Atomically update only `PENDING` or `FAILED` documents to `PROCESSING`, increment attempt and update timestamp.

An already processing document returns `DOCUMENT_BUSY`; a completed document returns `claimed: false` and its current status.

A review document requires an explicit user-authorised retry first.

Commit the claim before extraction; never hold a DB transaction across tool calls.

#### `update_document_status`

Input: required `documentId`, `processingAttempt`, `status` (`FAILED` or `REQUIRES_REVIEW` only), `errorCode`.

Output: `Document`.

Update only if current status is `PROCESSING` and attempt matches.

The same previously applied failure/review update may return the existing state; never mutate a new attempt or completed document.

No free-form stack traces or raw financial content in error codes. The server enforces uppercase codes (`[A-Z][A-Z0-9_]*`, max 100), e.g. `PARSE_FAILED`.

No `COMPLETED` through this tool.

#### `get_statement_document`

Input: required `documentId`.

Output: `Document`, including derived `result` when completed.

Use this on uncertain timeouts and to check current status before retrying.

`NOT_FOUND` for unknown ID.

### 10.8 Atomic processing and recovery

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PROCESSING: Claim attempt
    PROCESSING --> COMPLETED: Atomic finalisation
    PROCESSING --> FAILED: Failure or authorised recovery
    PROCESSING --> REQUIRES_REVIEW: Extraction or overlap issue
    FAILED --> PROCESSING: New claim
    REQUIRES_REVIEW --> FAILED: User authorises retry
    COMPLETED --> [*]
```

For the single-Agent MVP, do not introduce distributed locks or a lease table.

Use the existing attempt counter as a fencing value, checked under the document row lock on every finalisation/status change.

Recovery of a stale `PROCESSING` record is an explicit authenticated user operation: verify the worker stopped, supply current attempt, transition to `FAILED`, then claim a new attempt.

No automatic timeout reclamation in v1.

A late worker with the old attempt cannot complete or fail a newer attempt.

This is a proposed resolution of Note 05's stale-processing question using existing columns; authentication and integration testing are required.

A lost claim response may require manual recovery rather than unsafe double processing.

### 10.9 `finalise_statement_document`

This is the only foundation operation that inserts account statement sections and transaction rows.

It performs all related financial writes inside one Spring-managed `@Transactional` service method.

Document registration and claim are earlier committed operations.

#### Request schema — FinaliseDocumentRequest

| Field | Required | Type / purpose |
|---|---|---|
| documentId | Yes | UUID of registered document |
| processingAttempt | Yes | Positive integer returned by claim |
| statements | Yes | Non-empty array of StatementInput; all sections in PDF |

#### StatementInput

| Field | Required | Type / purpose |
|---|---|---|
| accountId | Yes | UUID of registered account |
| periodStart | No | Date; null if unknown |
| periodEnd | Yes | Date |
| currency | Yes | Currency |
| openingBalance | Yes | Decimal string, signed allowed |
| closingBalance | Yes | Decimal string, signed allowed |
| totalDebit | Yes | Nonnegative decimal string; independently reported total where available |
| totalCredit | Yes | Nonnegative decimal string; independently reported total where available |
| creditLimit | No | Nonnegative decimal string |
| minimumPayment | No | Nonnegative decimal string |
| paymentDueDate | No | Date |
| transactions | Yes | Array of TransactionInput; empty only for verified no-activity section |

#### TransactionInput

| Field | Required | Type / purpose |
|---|---|---|
| sourceReference | No | Safe bank reference, max 150 chars |
| sourcePage | Yes | Positive integer, within PDF pageCount |
| sourceRow | Yes | Stable positive logical row number within page |
| transactionDate | Conditional | Date; at least one transaction/posting date required |
| postingDate | Conditional | Date; at least one transaction/posting date required |
| originalDescription | Yes | Redacted source description |
| amount | Yes | Nonnegative decimal string |
| currency | Yes | Account statement currency |
| originalAmount | No | Nonnegative original FX amount; paired with originalCurrency |
| originalCurrency | No | Original FX currency; paired with originalAmount |
| direction | Yes | DEBIT or CREDIT |
| runningBalance | No | Signed decimal string |
| transactionType | Yes | Financial nature, enum below |
| paymentChannel | Yes | Payment method, enum below |
| merchantName | No | Normalised string, max 150 chars |
| categoryId | Conditional | Active category UUID; null for known non-categorisable transfers etc. |
| classificationSource | Yes | NONE, DETERMINISTIC, RULE, HISTORICAL, LLM (MANUAL is user-only) |
| classificationStatus | Yes | CLASSIFIED or REQUIRES_REVIEW for finalised ingestion |
| reviewReason | Conditional | Safe reason required for REQUIRES_REVIEW, max 500 chars |

No `transactionId`, `statementId`, `recurringId`, `version`, `isOwned` or audit fields supplied by Agent in this request.

The server generates IDs and sets version and timestamps.

`CONFIRMED` is reserved for authenticated manual classification; it is not an LLM confidence label.

Transaction types: `EXPENSE`, `INCOME`, `INTERNAL_TRANSFER`, `EXTERNAL_TRANSFER`, `PAYLAH_TRANSFER`, `PAYNOW_TRANSFER`, `REIMBURSEMENT`, `CREDIT_CARD_PAYMENT`, `REFUND`, `CASHBACK`, `INTEREST_INCOME`, `INTEREST_CHARGE`, `BANK_FEE`, `UNKNOWN`.

Payment channels: `CREDIT_CARD`, `DEBIT_CARD`, `PAYNOW`, `PAYLAH`, `FAST`, `GIRO`, `BANK_TRANSFER`, `NETS`, `TELEGRAPHIC_TRANSFER`, `UNKNOWN`.

Example — synthetic single-section deposit statement.

All UUIDs are illustrative; use IDs returned by account/category tools in real calls.

```json
{
  "documentId": "00000000-0000-4000-8000-000000000001",
  "processingAttempt": 1,
  "statements": [
    {
      "accountId": "00000000-0000-4000-8000-000000000002",
      "periodStart": "2026-10-01",
      "periodEnd": "2026-10-31",
      "currency": "SGD",
      "openingBalance": "100.00",
      "closingBalance": "83.00",
      "totalDebit": "17.00",
      "totalCredit": "0.00",
      "transactions": [
        {
          "sourcePage": 2,
          "sourceRow": 1,
          "postingDate": "2026-10-05",
          "originalDescription": "EXAMPLE MERCHANT SG",
          "amount": "17.00",
          "currency": "SGD",
          "direction": "DEBIT",
          "runningBalance": "83.00",
          "transactionType": "EXPENSE",
          "paymentChannel": "DEBIT_CARD",
          "merchantName": "Example Merchant",
          "categoryId": "00000000-0000-4000-8000-000000000003",
          "classificationSource": "RULE",
          "classificationStatus": "CLASSIFIED"
        }
      ]
    }
  ]
}
```

Response `data`:

```json
{
  "documentId": "00000000-0000-4000-8000-000000000001",
  "processingStatus": "COMPLETED",
  "statementCount": 1,
  "transactionCount": 1,
  "reviewCount": 0,
  "processedAt": "2026-12-08T12:00:00Z",
  "alreadyCompleted": false
}
```

#### Server validation

1. Authenticate the Agent and lock the document row; verify status and matching attempt.
2. Verify all accounts exist, are authorised, and match document bank and section currency.

   Reject duplicate account/currency sections.

   The Agent must submit all parsed sections; the server cannot independently inspect the PDF to establish completeness.
3. Detect potential overlapping or corrected statement coverage before publishing.

   Compare account/currency and statement periods, using available posting/transaction evidence if periodStart is missing.

   Same-period or uncertain overlap goes to review; do not automatically merge or discard matching merchant/date/amount rows.

   Serialize competing finalisations for the same account by locking account rows in consistent (ascending UUID) order, after the document row lock, so concurrent finalisations cannot deadlock.

   Overlap policy (user decision, 11 December 2026): a section's coverage is its period, or without
   `periodStart` from its earliest posting/transaction date to `periodEnd`. No overlap with the account's
   statements from other documents: insert. A section with `periodStart` that fully covers every overlapping
   statement replaces them (their transactions and statement rows are deleted, never merged), unless any of
   their rows has a MANUAL/CONFIRMED classification. Any overlap without `periodStart`, a partial overlap,
   an overlapping statement of unknown start, or manual corrections returns `OVERLAPPING_STATEMENT` and the
   document is held as `REQUIRES_REVIEW`. A replaced document stays COMPLETED with fewer (possibly zero)
   statements, so `get_statement_document` allows `statementCount: 0`.
4. Validate unique source rows within each section, bounds, dates, positive/zero amounts, optional FX pairs and safe descriptions.

   Do not restrict actual purchase dates to statement month; late postings may be valid.

   Preserve all real entries, including transfers and repayments; exclude balance carry-forwards, subtotals, repeated headers and closing-balance-only lines from transaction rows.
5. Verify debit and credit sums equal supplied totals.

   Recalculate closing balance using deposit or credit card liability semantics.

   Check running balances in original source order wherever present; do not calculate balances across account sections.

   If required totals are unavailable or cannot be independently reconciled, send for review rather than invent totals.

   Zero activity requires opening = closing and zero totals.
6. Validate category exists and is active for new assignments; category type compatible with financial purpose.

   Known expenses with unclear category use OTHER and REQUIRES_REVIEW; unknown purpose uses UNKNOWN / OTHER / REQUIRES_REVIEW.

   Known non-categorisable transfers may have null category.

   Confirmed internal transfers and card repayments do not contribute to expense/income.

   PayLah transfers remain separate; unresolved PayNow transfers retain PAYNOW_TRANSFER and review where ambiguous.

   Validate that credit offsets and charge directions are consistent; do not assume every debit is an expense.
7. Insert account sections and transactions in bulk, set reconciliation status PASSED, mark document COMPLETED and commit.

   Return summary after commit.

A financially reconciled document can be COMPLETED with classification review items.

A failed reconciliation rolls back the financial writes and records failure/review in a separate committed transaction, conditional on the same processing attempt.

Implemented outcome mapping: `OVERLAPPING_STATEMENT` sets REQUIRES_REVIEW; `RECONCILIATION_FAILED`, `INVALID_ARGUMENT`, `CATEGORY_NOT_ACTIVE`, `ACCOUNT_NOT_VERIFIED` and `PAYLOAD_TOO_LARGE` set FAILED (stored as `lastErrorCode`); `STALE_ATTEMPT`, `NOT_FOUND` and `INVALID_STATUS_TRANSITION` change nothing. A successful finalisation clears `lastErrorCode`, so a COMPLETED document never reports an earlier attempt's error (user decision, 19 December 2026). A stored error code is never empty (database constraint, changeset 008). Statement and transaction `currency` must be SGD. An `EXPENSE` row cannot use an INCOME category, nor an `INCOME` row an EXPENSE category.

Unexpected transient failures may leave the document PROCESSING until recovery; never claim success before commit.

A repeated finalisation of a completed document with the matching attempt returns the existing summary (`alreadyCompleted: true`) and never overwrites the committed records.

The request is not a replacement operation; a changed payload submitted after completion is not applied.

A different or stale attempt must be rejected.

Client should recover by reading the completed document.

No extra idempotency table or payload digest is required for this first-write-wins design.

This limitation must be documented to callers; reviewed reprocessing/replacement is a future workflow.

### 10.10 Transaction read and update tools

#### `find_transactions`

All filters optional individually: `accountId`, `documentId`, `statementId`, `bankCode`, `dateFrom`, `dateTo`, `merchantName` (normalised exact match), `categoryId`, `transactionType`, `paymentChannel`, `direction`, `classificationStatus`, `sourceReference` (exact safe reference), `currency`, `page`, `size`.

Require at least an account/document/statement scope, exact reference, or bounded date interval; merchant searches require dates or account scope.

Date range is inclusive and uses `COALESCE(transaction_date, posting_date)`; default sort reporting date DESC then transactionId DESC.

Proposed maximum date span 366 days per request when a date range is supplied; page through longer history explicitly.

Implemented: the span is inclusive (a full leap year is allowed), `dateFrom` must not be after `dateTo`, `currency` may only be `SGD`, and money is returned as plain decimal strings (e.g. `"17.0000"`).

Only return committed, authorised records from completed documents by default.

Output: `Page<Transaction>`.

Historical confirmed category reuse must filter CONFIRMED and compare context, not blindly reuse a merchant's most recent category.

The caller can use exact amount comparisons locally; no merchant catalogue needed.

#### `update_transaction_category`

Input: required `transactionId`, `expectedVersion`, `categoryId` (active UUID), `classificationSource` (`DETERMINISTIC`, `RULE`, `HISTORICAL`, `LLM`), `classificationStatus` (`CLASSIFIED` or `REQUIRES_REVIEW`); optional `merchantName`, `reviewReason` (required if review).

Output: updated `Transaction` with new version.

Only updates classification/merchant fields, never financial source facts, account identity, direction, amount or transaction dates.

Reject updates of MANUAL or CONFIRMED classification, invalid category/financial type combination and stale version.

Do not clear a review reason except when review is resolved.

Implemented: the row is locked and `expectedVersion` checked (`VERSION_CONFLICT` otherwise); the response carries the incremented version. A row of `UNKNOWN` purpose must stay `REQUIRES_REVIEW` until the user resolves its type. `merchantName` null keeps the existing value.

Retrying after an uncertain response requires `get_transaction` or a scoped read to verify the result; no blind overwrites.

Transaction type/purpose correction (including PayNow) is user-only in foundation; a dedicated scoped Agent reclassification operation can be introduced later if necessary.

### 10.11 Category tools

#### `find_categories`

Input: optional `categoryType` (`EXPENSE`, `INCOME`, `GENERAL`), `categoryCode` (exact), `page`, `size`.

Output: `Page<Category>` containing ACTIVE categories only.

Sort categoryCode ASC then categoryId ASC.

User approval queue is accessed through the user interface, not an unrestricted Agent category administration tool.

The Agent must retrieve and validate categories before applying rules or LLM classification.

#### `propose_category`

Input: required `categoryCode`, `categoryName`, `categoryType`, `proposalReason`; optional `description`.

Output: `{category: Category, created: boolean}`.

Category codes are normalised uppercase snake_case (max 50).

Names max 100, description max 500; reason bounded to a proposed 1000 chars.

Server sets `source=AGENT`, `status=PROPOSED`, `approvedAt=null`.

Existing same-code compatible proposal or category returns existing record; conflicts return INVALID_ARGUMENT. Compatible means the same `categoryType` and the same `categoryName` ignoring case and surrounding whitespace; description and reason are not compared. The existing record is returned whatever its status (a rejected proposal stays REJECTED). Concurrent identical proposals resolve through the `category_code` unique constraint.

Rejected/inactive categories are not silently reactivated.

Only ACTIVE categories can be assigned.

Until approval, use OTHER and flag the transaction for review.

```mermaid
flowchart LR
    A[Agent identifies new category] --> B[propose_category]
    B --> C[PROPOSED]
    C --> D{Authenticated user decision}
    D -->|Approve| E[ACTIVE]
    D -->|Reject| F[REJECTED]
    E --> G[Review affected transactions]
```

### 10.12 Convenience read contracts

| Tool | Inputs | Output / ordering |
|---|---|---|
| find_banks | none | `{items: [{bankCode, bankName}]}` from enum/config |
| get_account | accountId required | Account |
| find_statement_documents | bankCode?, statementDateFrom?, statementDateTo?, processingStatus?, page?, size? | Page<Document>; statementDate DESC, documentId DESC |
| get_statement | statementId required | Statement |
| find_statements | accountId? or documentId? (at least one), periodEndFrom?, periodEndTo?, page?, size? | Page<Statement>; periodEnd DESC, statementId DESC |
| get_transaction | transactionId required | Transaction |

All ID lookups are scoped, with NOT_FOUND when an ID is absent or not visible.

Implement convenience reads only as needed.

Do not duplicate write paths for register_statement, save_transactions or update_statement_status.

### 10.13 User-only operations (not Agent MCP tools)

Use an authenticated review interface calling server-side user-authorised operations; exact REST routing/authentication remains a later design task.

Grafana is read-only and can show pending review items.

Do not rely on an Agent-supplied `approved=true` field.

| Operation | Required arguments | Behaviour |
|---|---|---|
| review_category_proposal | categoryId, decision APPROVE/REJECT | Atomic PROPOSED → ACTIVE/REJECTED; set approval timestamp on approval; retain proposal. Implemented as `POST /admin/v1/categories/{categoryId}/review` (OpenAPI `reviewCategoryProposal`). Repeating the applied decision returns 200 unchanged; other transitions and SYSTEM/MANUAL categories return 409 `INVALID_STATUS_TRANSITION`; unknown ID returns 404. |
| review_transaction | transactionId, expectedVersion, transactionType, categoryId (nullable for excluded types), optional merchantName/review note | Validate purpose/direction/category, set MANUAL and CONFIRMED, preserve source data. Implemented as `POST /admin/v1/transactions/{transactionId}/review` (OpenAPI `reviewTransaction`): EXPENSE/BANK_FEE/INTEREST_CHARGE must be debits and INCOME/REFUND/CASHBACK/INTEREST_INCOME credits (400); EXPENSE/UNKNOWN need a category; stale version or inactive category is 409. The review note is stored as `reviewReason`. |
| recover_document | documentId, expectedProcessingAttempt | Explicitly authorise retry of REQUIRES_REVIEW or recover a stopped PROCESSING attempt to FAILED. Implemented as `POST /admin/v1/documents/{documentId}/recover` (OpenAPI `recoverDocument`); attempt mismatch is 409 `STALE_ATTEMPT`, PENDING/COMPLETED are 409 `INVALID_STATUS_TRANSITION`, repeating on an already FAILED attempt returns 200. |
| register_verified_account | Account registration data and user-verified ownership | Set ownership from authenticated onboarding, not model inference |

User review of financially reconciled transactions does not change statement balances.

Category approval does not automatically overwrite historical classifications.

Record safe audit identifiers/timestamps; full classification change history is deferred as in Note 05.

Authentication model and approval interface must be implemented before permitting real financial uploads with user-only functionality.

### 10.14 End-to-end MCP interaction

```mermaid
sequenceDiagram
    participant A as Python Agent
    participant M as Spring MCP Server
    participant D as PostgreSQL
    A->>M: find_accounts and find_categories
    M-->>A: Registered accounts and active categories
    A->>A: Validate PDF, hash and identify document
    A->>M: check_document_exists
    M-->>A: Existing document or not found
    A->>A: Archive once if necessary
    A->>M: register_statement_document
    M->>D: Idempotent registration
    M-->>A: Canonical document ID
    A->>M: claim_statement_document
    M->>D: Atomic claim and increment attempt
    M-->>A: Processing attempt
    A->>A: Parse all sections, reconcile and classify
    A->>M: find_transactions (bounded history)
    M-->>A: Relevant history
    A->>A: Apply local rules and LLM only when needed
    A->>M: finalise_statement_document
    M->>D: Lock, validate, insert and commit
    alt Successful reconciliation and commit
        M-->>A: COMPLETED and review counts
    else Failure
        M->>D: Roll back financial writes; record failure separately
        M-->>A: Safe error and recovery path
    end
```

If the first lookup returns COMPLETED, skip registration/claim/finalisation and return its existing result.

If another attempt is PROCESSING, stop and retrieve status.

Do not send entire PDF or account identifiers to an LLM.

Deterministic workflow controls all financial writes even when LLM assists classification.

### 10.15 Authentication, limits and implementation

- Streamable HTTP on private network; configure an authenticated endpoint (proposed `/mcp`).

  Transport revision and exact Spring AI configuration are selected at implementation time.
- Agent service credential grants only the Agent operations above; independent authenticated user role grants approval and recovery.

  No public MCP or database port on Railway.
- Use Java request/response DTOs, Bean Validation, service-level business checks and JPA repositories.

  Thin MCP adapters delegate to services.

  Python validates DTOs with Pydantic and handles protocol/application errors separately.
- Proposed initial limits: 25 MB source PDF, 100 pages, 5,000 transaction rows per document, 10 MB JSON request, 100 items per read page.

  These are configurable starting points, not measured capacity.

  Validate at server and Agent; larger documents require review or an intentional later design, never partial finalisation.
- Bounded timeout/retry policies; retry read calls and idempotent registration safely.

  Recover ambiguous finalisation by reading canonical state.

  Do not retry forbidden/invalid/reconciliation errors unchanged.
- No Agent database credentials.

  Audit tool name, request ID, document ID, attempt, outcome and duration; avoid logging tool arguments containing financial data, token or HMAC values.
- Use protocol tool annotations only as hints when supported; authorisation and integrity checks remain server-side.

### 10.16 Complete MVP extension (deferred)

After the foundation ingestion path works, add the remaining two tables with Liquibase.

Preserve the v1 foundation behaviour and avoid mandatory new fields for existing clients.

| Proposed tool | Purpose |
|---|---|
| find_transaction_links | Retrieve bounded relationships by transaction ID/status |
| register_transaction_link | Link verified internal transfers, refunds, repayments, reversals and reimbursements |
| find_recurring_transactions | Retrieve patterns and historical evidence |
| register_recurring_transaction | Register OBSERVING pattern, not immediate confirmation |
| update_recurring_transaction | Confirm only after sufficient historical evidence |
| link_recurring_transaction | Associate validated occurrence with existing recurring pattern |

Full extension schemas remain deferred.

Match references, currencies, directions and amounts; prevent duplicate/reverse links and excessive refund allocations.

Internal transfers are already classified and excluded correctly in foundation, even without link rows.

Recurrence confirmation requires historical evidence, not just merchant identity.

An extension finalisation payload may add optional relationship/recurring references, or enrich previously completed records via controlled tools.

Do not couple extraction to these features.

### 10.17 Acceptance tests before Python integration

| Scenario | Expected result |
|---|---|
| MCP initialise and tools/list | Compatible protocol, authorised core tools and schemas discoverable |
| Invalid or missing authentication | No access to financial data |
| Agent attempts category approval | Denied |
| Concurrent same-hash registration | One canonical document |
| Concurrent claim | One winning attempt |
| Stale worker after recovery | STALE_ATTEMPT; no mutations |
| Valid synthetic Citibank statement | Reconciled credit card liability, card repayments retained |
| Valid synthetic DBS consolidated statement | All account sections saved in one commit |
| Incorrect totals/running balance | No partial statement or transaction records |
| Same legitimate amount/date repeated | Both source rows retained |
| Duplicate source row | Rejected; no partial writes |
| Finalisation timeout after commit | Existing result recovered without duplicate writes |
| Corrected/overlapping period | Held for review; no double-counted published data |
| Internal transfers | Both entries retained, excluded from income/expenses |
| Unclassified known expense | OTHER + REQUIRES_REVIEW; document still COMPLETED |
| Agent proposes category | PROPOSED, not assignable until approved |
| Stale category update/manual classification | VERSION_CONFLICT or MANUAL_CLASSIFICATION_PROTECTED |
| Decimal and foreign currency fields | Exact values preserved; no float rounding |
| Large/unbounded search | Limits enforced; deterministic pagination |
| Sensitive descriptions | Sanitised before persistence/output/logging |
| Contract files and examples | Valid JSON Schema 2020-12, unique tool names, every example validates |
| Discovered tools/list vs catalogue | Implemented definitions match `tools.json`; no duplicate or unexpected tools |
| tools/call contract | Malformed or unknown write fields rejected before any write; structured output conforms to the output schema |
| Administrator REST | Requests, responses, status codes and security conform to `openapi.yaml` |
| Empty database startup and restart | Liquibase succeeds, Hibernate validates, seeds not duplicated |
| Zero-activity section | Accepted only with zero totals and opening = closing |
| Invalid enum, precision, currency or missing date | Rejected safely; no fabricated data |
| Container startup | Image builds, process runs non-root, health check passes, database data persists |

Use synthetic/anonymised fixtures only, and integration-test with PostgreSQL and real MCP transport.

No production statements in the repository.

### 10.18 Open decisions and next milestone

The five-table scope is approved; this note proposes concrete v1 contracts for it.

New decisions made here: 12 core operations plus optional convenience reads, camelCase DTOs, decimal strings, explicit manual recovery using the existing attempt counter, first-write-wins finalisation, user-only review operations, and initial configurable request limits.

No new tables or mandatory merchant intelligence dependencies.

The exact SDK versions, authentication implementation, trusted account onboarding, overlap policy, and production limits remain to be validated.

The version-controlled JSON Schema catalogue exists and the revised v1 account
contracts passed independent review. `find_categories`, `propose_category`, `find_accounts`, `register_account`,
the five document lifecycle tools, `finalise_statement_document`,
`find_transactions`, `update_transaction_category`, administrator onboarding,
category review, document recovery and transaction review are implemented
against v1 (all 12 foundation tools). Convenience reads (§10.12) remain deferred.

Next: see `Foundation Implementation Checklist.md` for the remaining milestones.

Build only the five-table foundation, Liquibase and core tool operations; use an independent MCP client to verify them before developing the Python Agent.

Do not mark the roadmap's contract approval or implementation items complete until actually approved or tested.

### 10.19 Contract authoring rules

Detailed contract-first rules (summarised in `AGENTS.md`):

- `tools.json` is a FinDoc-owned catalogue, not an MCP standard. Each entry holds the tool name, description,
  input schema and successful structured-output schema; it covers the 12 foundation tools only.
- State required/optional fields, nullability, enums, date and UUID formats, decimal-string constraints,
  pagination limits and envelopes explicitly. Reject unknown write fields in the schema.
- Schemas use JSON Schema 2020-12, are self-contained per tool (no remote references at runtime) and
  describe the real envelope (`success`, `data`, `error`), not a bare DTO. Domain error envelopes and the
  `isError` versus protocol/transport error distinction are documented and tested separately.
- Validate arguments against the input schema before mapping to DTOs, and successful results against the
  output schema. Business invariants, authentication and authorisation are enforced in Java; schemas
  cannot check reconciliation, ownership or database state.
- Register tools programmatically from the catalogue. `@McpTool`, `@Tool`, Swagger annotations and
  reflection-generated schemas are never the source of truth; generated code must not redefine a
  contract. Use the SDK's MCP transport, not a custom JSON-RPC implementation.
- Fail fast on malformed entries, duplicate names or missing handlers; advertise only implemented and
  tested tools.
- If the pinned SDK cannot support a required contract feature, raise the incompatibility rather than
  switching to code-first generation or weakening the schema.
- Administrator REST: `openapi.yaml` (OpenAPI 3.1) defines paths, operation IDs, schemas, status codes,
  errors and security before controllers change. No springdoc annotation scanning as the contract source;
  MCP tools never appear as REST paths, and no financial write or user-only endpoint is available to the
  Agent credential. Add no endpoints, Swagger UI or generator unless a milestone needs them.
- Compatibility: preserve tool names and field semantics; breaking changes need explicit approval and a
  coordinated change with `findoc-agent`, which keeps a pinned copy of `tools.json` and checks discovery
  at runtime. The FinDoc contract version is distinct from the negotiated MCP protocol revision. Contract
  validation runs in Maven verification and CI. No separate contract repository, registry or gateway.

### Protocol references

- [Spring AI — Streamable HTTP MCP server](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-streamable-http-server-boot-starter-docs.html)
- [Spring AI — MCP server annotations](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-annotations-server.html) — reference only; FinDoc does not use annotation registration.
- [MCP Python SDK — protocol types](https://py.sdk.modelcontextprotocol.io/api/mcp_types/)
- [MCP Java SDK server documentation](https://java.sdk.modelcontextprotocol.io/v2.2.0/server/) — schema validation and tool error conventions; reference only, not a selected dependency version.
- [MCP TypeScript SDK client tool calls](https://ts.sdk.modelcontextprotocol.io/v2/clients/calling) — checking tool errors and structured results; reference for protocol behaviour, not a FinDoc runtime dependency.

---

## Related notes

- [[01 - Project Overview]]
- [[02 - System Architecture]]
- [[03 - Business Requirements]]
- [[04 - Transaction Classification]]
- [[05 - PostgreSQL Database Design]]
- [[07 - Agent Architecture]]
- [[08 - Docker and Railway Deployment]]
- [[09 - Development Roadmap]]
