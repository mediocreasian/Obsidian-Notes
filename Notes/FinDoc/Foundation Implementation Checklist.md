# Foundation implementation checklist

The existing schema, contracts, authenticated MCP bootstrap and category lookup
are in place. A fail-closed `register_account` is advertised but does not yet
perform registration.

- [x] Account lookup with bounded pagination and safe projections.
- [ ] Trusted administrator onboarding and authorised registration.
- [ ] Category proposal and separately authorised approval or rejection.
- [ ] Document registration, lookup, claims and fenced failure transitions.
- [ ] Atomic finalisation, reconciliation, conservative overlap checks and retries.
- [ ] Bounded transaction search and optimistic-lock classification updates.
- [ ] Administrator manual review and document recovery.
- [ ] Contract, PostgreSQL concurrency, permission and independent MCP client tests.
- [x] Podman image build, Compose startup, network and persistence verification
      for the currently implemented subset.
- [ ] Repeat container verification after completing all foundation operations.

The next unfinished task is implementation and integration testing of
administrator authentication and trusted account onboarding against the draft
contract at `src/main/resources/contracts/openapi/v1/openapi.yaml`.

Define the administrator OpenAPI contract before implementing its endpoints.

Do not mark a task complete without its integration and security tests.

### Onboarding review status

Independent review returned FAIL for an unapproved breaking v1 contract change,
insufficient protection against personal names in account labels, and the
absence of a verified legacy-data remediation path.

The user subsequently authorised a versioned contract change, server-generated
generic labels and SGD as the initial supported currency.

The implementation agent reports implementing those decisions and adding MCP
and OpenAPI v2 contracts; a fresh independent review is in progress.

Independent QA returned FAIL because its environment used JDK 17 and no MCP
test server was available; it executed no tests.

The implementation agent reports 48 passing PostgreSQL-backed tests and a
passing Python MCP smoke test after the latest changes, but those results are
not independent verification.

It also added `scripts/qa-onboarding.sh` for the isolated test database.

QA's command allowlist does not include that script, and the orchestrator was
denied permission to edit QA's agent configuration; independent execution of
the script remains blocked.

The next unfinished task is the agreed contract-first reset below; independent
review and authorised QA remain required after the resulting implementation.

### Agreed contract-first reset

The user confirmed that the foundation contracts are pre-release and approved
revising v1 directly rather than retaining a separate v2 for this draft change.

Before revising implementation, review and agree the MCP v1 JSON Schema
catalogue and administrator REST OpenAPI v1 contract, including account
masking, server-generated generic labels, SGD scope and legacy-data handling.

After reviewing what must be preserved, remove the proposed v2 contracts and
adapters and implement against the agreed v1 contracts.

Verify and pin a compatible OpenAPI Generator version, then generate the
administrator REST API interfaces and DTOs into a separate generated-code
location. MCP remains governed by its JSON catalogue, not invented REST paths.

Run contract, security and PostgreSQL integration tests, followed by independent
review and QA. Do not mark onboarding complete without both passing.
