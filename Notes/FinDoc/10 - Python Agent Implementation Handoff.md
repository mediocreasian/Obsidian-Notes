# Python Agent Implementation Handoff

> FinDoc · Note 10/10 · 13 December 2026
>
> Transition from the completed five-table MCP Server foundation to `findoc-agent`.

## 1. Current baseline and precedence

The latest Foundation Implementation Checklist reports all 12 foundation MCP tools and four administrator REST operations implemented, 126 PostgreSQL-backed tests passing, independent Python MCP smoke verification and completed Podman Compose acceptance.

The MCP Server is the existing financial data management layer; do not rebuild or redesign it from the Agent repository.

Keycloak is deliberately deferred; static administrator and Agent credentials remain separate.

The accompanying Notes 01–09 are design snapshots, not proof of current implementation.

For implementation, use the actual server's canonical MCP v1 JSON Schema catalogue as the authoritative wire contract and the latest checklist for approved decisions and reported status.

Note 06 explains the contract; Notes 03 and 04 contain the business rules; Note 07 contains the Agent design; Note 08 describes deployment.

Where older notes contradict the checklist, the approved decisions below supersede them.

If actual server behaviour disagrees with the canonical contract or an approved decision, report the discrepancy instead of silently changing a contract, the server or financial semantics.

## 2. Required server references (not included in this documentation bundle)

Retrieve these from the verified baseline of `findoc-mcp-server`:

| Source | Purpose |
|---|---|
| `src/main/resources/contracts/mcp/v1/tools.json` | Canonical 12-tool catalogue, request and response schemas |
| `src/test/python/mcp_smoke.py` | Proven independent reference client and synthetic lifecycle examples |
| `README.md` and relevant dependency/configuration files | Authentication, transport, endpoint and local test environment instructions |

Record the server Git commit or release used for compatibility testing.

Prefer a read-only reference or a pinned copy of the catalogue with provenance and a drift check; do not maintain a second independently edited wire contract.

Inspect the smoke script before copying or executing it, use synthetic credentials and data, and keep any reference copies clearly separate from new Agent code.

The administrator OpenAPI contract is useful for understanding onboarding and user-only operations, but the Python Agent must not call those operations using the administrator credential.

## 3. Approved implementation boundaries

- Python, FastAPI, Pydantic, Python MCP SDK, bank-specific PDF parsers and a custom application workflow.
- Embedded MCP Client; no separate MCP Client microservice.
- Spring Boot MCP Server owns all financial persistence and database transactions.
- No direct PostgreSQL connection, SQL, database credentials or administrator token in the Agent.
- Supported banks: DBS/POSB consolidated statements and Citibank credit card statements; OCBC deferred.
- Accounts, statements and billed transaction currency are SGD only. Optional original FX values are informational and must not be converted or included in totals.
- Account identity is SHA-256 of digits-only account number, computed locally; this supersedes older HMAC references. Plain SHA-256 is pseudonymisation, not protection against guessing predictable identifiers; do not log the hash or raw number.
- Account mask on onboarding/lookup requests is four asterisks followed by four digits as required by the catalogue; account display labels are server-generated. Do not supply accountName or ownership assertions.
- `register_account` is lookup-only; unknown or ineligible accounts require administrator action, not automatic registration.
- Use the existing static `MCP_AUTH_TOKEN` and stateless Streamable HTTP `/mcp` endpoint; verify exact authentication headers and SDK compatibility from the server references.
- Preserve manual classifications, attempt fencing, first-write-wins finalisation and administrator-controlled recovery.
- Limits: 100 requests/sec, 10 MB request body, 5,000 transactions/document, 100 results/page, PDF 25 MB and 100 pages. Verify exact configured values and count bytes on the wire. Never split an atomic document finalisation into independent financial writes to bypass a limit.
- Preserve W3C `traceparent` across Agent-to-server calls; keep logs safe and correlate an ingestion run with its server requests.
- Keep original PDFs in private persistent storage; no actual statements, personal data, credentials or sensitive fixtures in source control or external model prompts.

## 4. Contract-first approach

The Agent consumes the existing MCP catalogue; it must not invent MCP tools, DTO fields, REST substitutes for tools or a generic CRUD interface.

Use typed Pydantic models or a documented schema-binding/validation approach, with automated tests against the canonical catalogue and runtime discovery. Avoid maintaining incompatible handwritten wire schemas.

Use decimal strings on the wire and Python `Decimal` for money; no float conversions or invented default amounts/dates.

Check MCP protocol errors, tool `isError` and the FinDoc success/error envelope before using data. Successful MCP envelopes require `error: null`.

When the Agent introduces its own FastAPI upload/status endpoints, review and agree its own OpenAPI contract first, then implement and test the API against that specification. Do not derive an authoritative contract from already-written route handlers.

Keep the Agent's own HTTP API contract distinct from both the MCP catalogue and the server's administrator OpenAPI contract.

## 5. Proposed development sequence (for review before implementation)

### Milestone 1 — Python foundation and embedded MCP Client

Propose a minimal `src/` package layout, dependency management and a reproducible test setup first.

Select compatible pinned Python/SDK dependencies using the server smoke test and runtime protocol as evidence; do not assume versions from old notes.

Configure endpoint and token via environment variables, with an example configuration containing no secrets.

Implement initialisation, discovery, schema compatibility checks, typed read calls (`find_categories`, `find_accounts`), safe error handling, bounded timeouts, session/resource cleanup and trace propagation.

Test both mocked transport/validation and a real local MCP connection to the verified server using disposable synthetic data.

Verify the 12-tool discovery catalogue, read pagination, invalid or missing credentials, safe errors and a trace ID visible in server logs.

Do not implement PDF parsing, LLM integration, administrator operations, recurring detection or Grafana in this milestone.

FastAPI application bootstrap and health endpoints may be included if their minimal API contract is agreed; do not build an upload endpoint prematurely.

### Milestone 2 — Document ingestion and storage

Agree the Agent upload contract and authentication before implementing it.

Validate PDF type, size and page count; calculate SHA-256 of the PDF bytes; check for existing document before archival and registration.

Use the bank/statement-year/statement-month relative storage key and avoid account numbers in filenames.

Resolve the old naming proposal (server-generated document ID is unavailable before registration); propose a stable collision-safe filename based on a local file hash or another documented strategy, consistent with the canonical server contract.

Never overwrite an existing archive; handle a file stored before database registration and a lost server response safely. Test duplicate uploads and restart recovery.

### Milestone 3 — First complete ingestion: Citibank

Use a synthetic credit-card fixture matching the layout described in Note 07.

Parse all applicable transaction rows, ignore summaries and payment slips, resolve dates from statement context, preserve stable source page/row identifiers and reconcile the credit-card liability.

Resolve account identity through trusted server records; unverified accounts must stop for user action.

Classify deterministic transaction types and assign active categories or OTHER/REQUIRES_REVIEW as appropriate; no external LLM is needed to prove the pipeline.

Submit one atomic `finalise_statement_document` for the complete claimed document; verify persisted records through MCP and verify the archive locally.

Test duplicate replay, failed reconciliation, unverified account, stale attempt and lost response recovery.

### Milestone 4 — DBS/POSB consolidated ingestion

Support multiple account sections in one PDF, including transitions within a page and multiline descriptions.

Reconcile each section, verify running balances where available, classify verified internal transfers and preserve both sides of financial movements.

Reuse the same storage, account resolution, document lifecycle and atomic finalisation workflow.

### Milestone 5 — Financial intelligence and deployment

Implement operator-owned contextual rules, confirmed historical classification reuse and LLM fallback for unresolved redacted transactions.

Defer explicit transaction links and recurring persistence until the initial ingestion pipeline is proven; they require separate server contract and schema extensions.

Complete containerisation, cross-repository integration, reporting and Railway deployment in the appropriate later milestones.

## 6. Document processing and recovery

Use Note 06 and the canonical catalogue for the exact lifecycle.

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PROCESSING: claim
    PROCESSING --> COMPLETED: atomic finalisation
    PROCESSING --> FAILED: fenced failure
    PROCESSING --> REQUIRES_REVIEW: review required
    PROCESSING --> FAILED: authorised recovery
    REQUIRES_REVIEW --> FAILED: administrator authorises retry
    FAILED --> PROCESSING: new claim
    COMPLETED --> [*]
```

Do not attempt to reclaim a PROCESSING record automatically or bypass administrator recovery.

Never retry financial writes blindly after a timeout; retrieve current document state and use the matching processing attempt where safe.

A completed document may still have transactions needing classification review; a previous completed document can also have zero surviving statement sections after an authorised-by-policy overlapping replacement.

The server's reported overlap policy replaces earlier fully covered sections unless manual corrections exist; partial or uncertain overlaps go to review. The manual-correction exception is a documented assumed default, not a separate explicit user decision.

## 7. Engineering workflow

Use one primary coding session and deterministic automated tests. No mandatory multi-agent orchestration or dedicated QA subagent.

Read the project instructions and canonical contracts before coding. Preserve approved architecture and stop for material decisions that would change it.

Use small reviewed milestones, maintain a persistent Agent-specific implementation checklist, and report actual commands, executed tests, failures and blocked checks. Do not claim verification for a test that was skipped.

Keep `AGENTS.md` as the shared project instructions; a minimal `CLAUDE.md` importing it is a proposed way to avoid duplication if supported by the installed tool. Verify instruction loading in the actual coding session.

Keep business logic deterministic wherever possible, use standard Python patterns and avoid speculative abstractions or new frameworks.

## 8. Decisions to confirm before the relevant milestone

- Python version, dependency manager, SDK versions and exact test commands.
- Contract distribution/provenance and runtime schema comparison strategy.
- Agent upload API/authentication, storage key naming and orphan-file recovery.
- Whether counterparty names may be persisted or passed to an LLM; until confirmed, minimise or redact names before external model calls.
- Initial LLM provider, historical classification matching details and recurring evidence thresholds (later milestones).
- Retention, backup and restore policy; privacy review before real financial data is processed.

## 9. First session acceptance

Read the supplied documents and actual server references before proposing the repository structure and Milestone 1.

Present the minimal architecture, dependency choices, configuration, contract-validation strategy and test acceptance criteria for user review before application implementation.

If server reference files are not accessible, identify exactly which are missing; do not manufacture their contents from the notes.

This handoff proposes an implementation order and acceptance criteria, not a claim that any Python Agent code has been written or tested.

## Implementation status (13 December 2026)

- **Order changed by the user:** one bank end to end first, DBS before Citibank. Completed: Milestone 1
  (embedded MCP client), 2 (upload, archive, register), 3 (DBS consolidated end to end), 5 (categorisation
  with rules, history and an LLM) and C (Agent container). Next: B (the user's real DBS statement, after
  the privacy review), then Railway deployment, then Citibank.
- Decisions from section 8 now settled: Python 3.13 with pip/venv and exact pins; pinned catalogue with
  provenance and drift checks; upload API, its token, archive naming and orphan handling; counterparty
  names may be stored; Gemini as the first LLM provider through an OpenAI-compatible adapter.
- Still open: whether names may be sent to an external LLM; LLM tier for real data; retention, backup and
  restore; recurring evidence thresholds.
- Details: `findoc-agent/docs/Agent Implementation Checklist.md`.
