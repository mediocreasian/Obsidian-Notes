# Business Requirements

> [!info] FinDoc · Note 03/09
> Confirmed business rules and acceptance examples.
> Updated 8 December 2026: approved simplified MVP design; original business requirements retained.
>
> Original numbered sections retained where applicable.

Back to [[01 - Project Overview]].

---

## Confirmed MVP scope

FinDoc is a single-user personal financial processing MVP (single-user scope is a proposed implementation assumption).

It supports Citibank credit card statements and DBS/POSB consolidated statements.

OCBC is deferred.

Both repositories have been created.

A physical PDF may contain several account statement sections.

Archive the original PDF once.

Extract and reconcile all financial entries before completion; categorisation uncertainty is not an extraction failure.

## Confirmed business decisions

| ID | Decision | Required behaviour |
|---|---|---|
| BR-01 | PayLah transfers | TOP-UP TO PAYLAH! → PAYLAH_TRANSFER. Preserve and report separately; do not infer merchant spending. |
| BR-02 | PayNow transfers | PAYNOW_TRANSFER for unresolved purpose. Preserve incoming/outgoing; establish purpose where possible; retain PAYNOW payment channel when reclassified. Do not automatically count incoming as earned income or outgoing as expense. |
| BR-03 | Cashback and refunds | Both offset expenses. Preserve separate transaction types; gross and net spending available. |
| BR-04 | Recurring payments | Historical evidence required before confirmation; a known subscription merchant alone is insufficient. |
| BR-05 | Category management | Agent may propose; only user can approve/activate. |
| BR-06 | Contextual classification | Sheng Siong SGD 17.00 debit → CIGARETTES; other amounts → GROCERIES. Amount configurable as price changes; support manual corrections. |
| BR-07 | Unclassified transactions | Persist as OTHER and highlight REQUIRES_REVIEW. Do not fail a reconciled statement for categorisation uncertainty. |
| BR-08 | Transaction links | Preserve explicit relationships between original financial records; support unmatched and partial matches. |
| BR-09 | Reporting periods | Both statement month and transaction month; default transaction month, posting date fallback. |
| BR-10 | DBS internal transfers | Advice Funds Transfer from Checking to registered owned Debit Card Account or POSB Everyday Savings: persist both entries, exclude from income, expenses, LLM categorisation and recurring detection. Match counterpart even if labelled Funds Transfer. |
| BR-11 | Credit card repayments | Preserve for reconciliation; never count card repayment as income or duplicate purchase expense. |

## Financial rules and acceptance examples

| Scenario | Expected result |
|---|---|
| One DBS consolidated PDF with three accounts | One document, three account statement sections; transactions belong to correct account. |
| Same PDF uploaded again | Idempotent lookup; no duplicate archive/financial records. |
| Identical same-day merchant/amount purchases | Preserve both if separate source rows. |
| Checking withdrawal and matching owned-account deposit | Both INTERNAL_TRANSFER; linked; zero consolidated income and expense effect. |
| Advice Funds Transfer to an unverified destination | Do not assume ownership; review unresolved purpose. |
| Known internal destination but counterpart missing | Keep internal classification if independently verified; flag unmatched relationship. |
| Citibank PAYMENT - THANK YOU | CREDIT_CARD_PAYMENT, credit direction, excluded from income. |
| PayLah top-up | PAYLAH_TRANSFER, separate reporting, not merchant-level expense. |
| Incoming PayNow of unknown purpose | PAYNOW_TRANSFER, not earned income, review. |
| Verified PayNow insurance payment | EXPENSE / INSURANCE / PAYNOW channel. |
| Sheng Siong SGD 17.00 purchase in rule effective period | CIGARETTES; manual correction possible. |
| Sheng Siong other amount | GROCERIES unless a specific user rule or correction applies. |
| Unknown category for a verified purchase | EXPENSE / OTHER / REQUIRES_REVIEW. |
| Unknown financial purpose | UNKNOWN / OTHER / REQUIRES_REVIEW. |
| Proposed category awaiting approval | Not assignable; affected transaction remains OTHER with review flag. |
| One recognisable subscription transaction | Not confirmed recurring. |
| Gross expenses 100, refund 10, cashback 5 | Net expenses 85 in same currency/reporting period. |
| October purchase in November statement | October default spending report; November statement report and archive. |
| Reconciliation fails | Document not completed; review/failure with no partial financial finalisation. |

## Requirements boundaries

- Python Agent must never have database credentials or issue SQL.

  All Agent-driven financial operations use authorised MCP tools.
- MCP Server validates business rules and owns transactional persistence and Liquibase migrations.
- Grafana consumes read-only reporting views.

  User corrections and category approval use authenticated application operations, not Grafana SQL writes.
- Financial calculations, source extraction where possible, transfer matching and configured rules are deterministic.

  LLMs assist unresolved classification only; no raw statements, full account numbers, credentials or unrelated personal information sent to external providers.
- Financial extraction and classification review are separate.

  A completed, reconciled document can contain OTHER transactions requiring review.
- Category, merchant default and rule changes do not silently overwrite historical manual decisions.
- Approved MVP implementation: five foundational tables, then transaction links and recurring patterns (seven tables total).

  Bank codes are enum values; normalised merchant names are stored as strings.

  Merchant aliases and contextual rules live in validated Agent configuration, not database tables.

  See [[05 - PostgreSQL Database Design]] and [[07 - Agent Architecture]].
- Preserve original source files in private storage; do not include real statements in source control or test fixtures.

## Still open (not additional confirmed business decisions)

Exact recurrence thresholds, refund/reimbursement allocation and period attribution, audit-history depth, corrected/overlapping statements, recovery of stale processing claims, identity key lifecycle, review UI/authentication, specific stack versions, and MCP JSON contracts.

These are tracked in [[05 - PostgreSQL Database Design]], [[06 - MCP Tool Contracts]] and [[09 - Development Roadmap]].

For detailed transaction classification flows, categories, rule precedence and recurring detection, see [[04 - Transaction Classification]].

This note is the concise source of truth for approved business requirements.

---

## Related notes

- [[01 - Project Overview]]
- [[02 - System Architecture]]
- [[04 - Transaction Classification]]
- [[05 - PostgreSQL Database Design]]
- [[06 - MCP Tool Contracts]]
- [[07 - Agent Architecture]]
- [[08 - Docker and Railway Deployment]]
- [[09 - Development Roadmap]]
