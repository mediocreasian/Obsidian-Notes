# Foundation implementation checklist

Status of the five-table foundation described in `AGENTS.md` and Note 06.

## Definition of done

A milestone is done when:

1. Its contract (MCP `tools.json` or administrator `openapi.yaml`) is updated first.
2. `./mvnw clean verify` passes with `TEST_DB_URL` pointing at a disposable
   PostgreSQL database, so the integration tests actually run (see README).
3. The diff has been reviewed by the user.

Use synthetic data only.

## Status

Last full verification: 13 December 2026, `mvnw clean verify` against
PostgreSQL 17 (Podman), 126 tests, 0 failures, plus the independent Python
MCP smoke test against a local server. See the README for the JDK 25 and
database setup needed before every run. All 12 foundation MCP tools and
the four administrator operations are implemented.

### Done

- [x] Schema: five tables, Liquibase changesets 001–007, seed categories.
- [x] Authenticated stateless MCP at `/mcp`; separate Agent and administrator
      credentials.
- [x] Accounts: administrator onboarding (`POST /admin/v1/accounts`),
      `find_accounts`, `register_account` (lookup only). Covers idempotent and
      concurrent onboarding, conflicts, legacy rows and safe projections.
- [x] Categories: `find_categories`, `propose_category`, administrator review
      (`POST /admin/v1/categories/{categoryId}/review`).
- [x] Document lifecycle: `check_document_exists`, `register_statement_document`,
      `claim_statement_document`, `update_document_status`,
      `get_statement_document`, administrator recovery
      (`POST /admin/v1/documents/{documentId}/recover`). Covers concurrent
      registration and claims, and attempt fencing.
- [x] Finalisation: `finalise_statement_document` with reconciliation
      (deposit and credit card), first-write-wins retries, overlap policy and
      failure recording. Covers DBS consolidated and Citibank synthetic
      statements, identical purchases, informational USD amounts.
- [x] Transactions: `find_transactions`, `update_transaction_category`,
      administrator review (`POST /admin/v1/transactions/{transactionId}/review`).
      Covers scoped search, paging, version conflicts, manual protection and
      purpose/direction checks.
- [x] Limits: 100 requests per second (HTTP 429 with `Retry-After`) and 10 MB
      request bodies (HTTP 413), enforced before authentication; readiness
      exempt. Configurable via `RATE_LIMIT_PER_SECOND` / `MAX_REQUEST_BYTES`.
- [x] Redaction before storage: card numbers, account and long numbers, Singapore
      mobile numbers and NRIC/FIN-style identifiers masked in descriptions,
      references, merchant names and review notes. Counterparty names stay
      unmasked (confirmed by the user, 13 December 2026).
- [x] Independent Python MCP smoke test (`src/test/python/mcp_smoke.py`):
      discovery of all 12 tools and the full flow against a local server,
      verified 13 December 2026 (MCP protocol 2025-11-25).
- [x] End-to-end trace correlation: W3C `traceparent` from the MCP client is
      continued by the server; the trace ID is the request ID in logs and error
      envelopes; tool logs include safe identifiers. No trace backend (export
      off). Verified by `TracingIntegrationTest` and the smoke test, 13 December
      2026.
- [x] Container verification with all foundation tools, 13 December 2026:
      Podman image build, Compose `server` profile healthy, full Python smoke
      test against the container with the trace ID in the container logs, data
      kept across `--force-recreate`, graceful shutdown. Non-root user and
      unchanged Liquibase history confirmed with `whoami` and
      `databasechangelog`.

### To do

In priority order (user decision, 13 December 2026):

- [ ] Administrator authentication via Keycloak — lowest priority, deferred
      until the MCP client and Agent exist; until then the static
      `ADMIN_AUTH_TOKEN` stays. Update the OpenAPI security scheme first.

## Next task

The foundation is complete (Keycloak deliberately deferred). Next: the
`findoc-agent` repository (Python Agent with the embedded MCP client), using
`tools.json` as the shared contract and `mcp_smoke.py` as a reference client.

## Approved decisions

- Contracts are pre-release: v1 is revised directly; no v2.
- Callers never supply account names; labels are generated as
  `BANK TYPE CURRENCY`. Recorded in Note 06.
- SGD only for accounts, statements and transaction `currency`. A foreign
  amount shown on a row (e.g. `USD 20.00`) is kept only as informational
  `originalAmount`/`originalCurrency`; never used in totals, never converted.
- Account identifier: SHA-256 of the digits-only account number, computed by
  the Agent. The server only sees 64-character hex.
- Authentication: the Agent keeps the static `MCP_AUTH_TOKEN`; administrator
  operations move to Keycloak later.
- Overlaps: a statement with a start date that fully covers an earlier one for
  the same account replaces it. If the earlier rows have manual corrections the
  document is held for review instead (assumed default; the user did not
  choose). Any uncertain overlap, including a missing start date, is held for
  review.
- Limits: 100 requests per second; 10 MB per request; 5,000 transactions per
  document; 100 results per page; PDFs up to 25 MB and 100 pages.
- Administrator REST success envelopes may omit `error` (if present it is
  null). MCP envelopes always include `error: null`.
- Existing legacy personal data is not migrated or deleted without a separately
  confirmed remediation plan (Note 06).

## Open decisions

- Retention, backup/restore and classification audit-history depth.
- Refund/reimbursement category attribution and recurring-transaction evidence
  (extension work, after the foundation).
