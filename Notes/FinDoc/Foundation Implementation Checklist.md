# Foundation implementation checklist

Status of the five-table foundation described in Notes 05 and 06. The "Approved
decisions" and "Open decisions" sections below are the stable reference for
decisions that bind both repositories.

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

- [x] Schema: five tables, Liquibase changesets 001–008, seed categories.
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

- [x] Administrator authentication via Keycloak (18 December 2026; verified locally: 133 tests, 0 failures;
      the smoke test with a real token from Compose Keycloak; the Agent's live and container tests with
      both services in containers, signing keys fetched over the Compose network):
      OpenAPI security scheme changed to OAuth 2.0 client credentials first; `/admin/**` on its own
      filter chain accepting only Keycloak JWTs (signature via JWKS, issuer, audience
      `findoc-mcp-server`, expiry, realm role `findoc-admin`); `ADMIN_AUTH_TOKEN` removed; realm import
      `keycloak/realm-findoc.json`, image `keycloak/Dockerfile` (26.8.3), Compose services `keycloak` and
      `keycloak-postgres`; tests sign synthetic tokens. Railway staging still to verify.
- [x] Railway Infrastructure as Code: `.railway/railway.ts` (partial `server`), applied to staging and
      verified end to end with the Agent (19 December 2026).
- [x] Completion clears `lastErrorCode` (user decision, 19 December 2026; Note 06 updated first) and
      changeset 008 forbids an empty one, after a hand-edited `""` on staging made the document unreadable.

## Improvements requested (19 December 2026, user; not started)

- [x] ~~Structured JSON logs~~ — not needed (user decision, 19 December 2026): Spring's log lines already
      name their level. Railway still files all stdout lines as info, so filter by text (`ERROR`) there.
- [x] `test-scripts/`: `verify.sh`, `run-server.sh`, `smoke.sh`, `containers.sh` (19 December 2026).
- [ ] **CI**: keep `verify.yml` (`mvnw clean verify` with PostgreSQL); add Docker builds of the server
      image and `keycloak/Dockerfile` (no push). No live, container or staging test jobs.
- [ ] The Agent's one-command staging check uses `railway ssh` into this service for onboarding; the
      administrator API stays private (Agent checklist).

## Next task

The foundation is complete. Keycloak and Railway Infrastructure as Code were brought forward on
18 December 2026 (user decision) and are in progress (To do above). The server has needed no changes for the
Agent so far: `findoc-agent` uses the v1 catalogue unchanged (pinned from commit `72a65ff`) and has
processed synthetic DBS statements end to end against this server, locally and with both services in
containers (13 December 2026).

Next, tracked in `findoc-agent/docs/Agent Implementation Checklist.md`: the user's real DBS statement,
then Railway deployment (Note 08, implementation status), then Citibank.

## Approved decisions

- Contracts are pre-release: v1 is revised directly; no v2.
- Callers never supply account names; labels are generated as
  `BANK TYPE CURRENCY`. Recorded in Note 06.
- SGD only for accounts, statements and transaction `currency`. A foreign
  amount shown on a row (e.g. `USD 20.00`) is kept only as informational
  `originalAmount`/`originalCurrency`; never used in totals, never converted.
- Account identifier: SHA-256 of the digits-only account number, computed by
  the Agent. The server only sees 64-character hex.
- Authentication: the Agent keeps the static `MCP_AUTH_TOKEN` for `/mcp`. The
  administrator API and the Agent's upload API accept only Keycloak access
  tokens from the `findoc` realm, obtained with the client credentials grant
  (no user login flow; 18 December 2026): client `findoc-admin` (audience
  `findoc-mcp-server`, role `findoc-admin`) and client `findoc-uploader`
  (audience `findoc-agent`, role `findoc-upload`). Separate clients, so the
  upload credential can never act as administrator.
- Keycloak has its own PostgreSQL instance, separate from FinDoc's (18 December
  2026), locally and on Railway.
- Railway: Infrastructure as Code in TypeScript, `.railway/railway.ts` in each
  repository as named partials (`server`: both databases, Keycloak, MCP Server;
  `agent`: Agent and volume) for the `staging` and `production` environments.
  Tokens and client secrets are generated per environment by Railway and not
  sealed; the LLM key is set once per environment and kept with `preserve()`.
  No secret in Git (18 December 2026).
- Overlaps: a statement with a start date that fully covers an earlier one for
  the same account replaces it. If the earlier rows have manual corrections the
  document is held for review instead (assumed default; the user did not
  choose). Any uncertain overlap, including a missing start date, is held for
  review. Retries of the same document remain first-write-wins; replacement
  applies only to statements from other documents.
- Redaction before storage: card numbers keep the last 4 digits; other
  standalone numbers of 9+ digits keep the last 4; Singapore mobile numbers keep
  the last 4; NRIC/FIN-style identifiers become `[ID]`. Letter-prefixed bank
  references (`TF…`, `FT…`, `PLPE…`, `MT…`) and counterparty names are kept
  (13 December 2026). Whether names may go to an external LLM is decided in the
  Agent checklist.
- Tracing: the request ID is the W3C trace ID shared with the client; no trace
  backend; span export off by default (13 December 2026).
- Limits: 100 requests per second; 10 MB per request; 5,000 transactions per
  document; 100 results per page; PDFs up to 25 MB and 100 pages.
- Administrator REST success envelopes may omit `error` (if present it is
  null). MCP envelopes always include `error: null`.
- Existing legacy personal data is not migrated or deleted without a separately
  confirmed remediation plan (Note 06).
- Real bank statements only after authentication, trusted account onboarding
  and administrator review/recovery are verified, and after the privacy review
  in the Agent checklist.

## Open decisions

- Retention, backup/restore and classification audit-history depth.
- Refund/reimbursement category attribution and recurring-transaction evidence
  (extension work, after the foundation).
