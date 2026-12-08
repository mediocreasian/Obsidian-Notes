# Transaction Classification

> [!info] FinDoc · Note 04/09
> Detailed classification, merchant rules, reporting treatment and recurring detection.
> Updated 8 December 2026: approved simplified MVP design; original business requirements retained.
>
> Original numbered sections retained where applicable.

Back to [[01 - Project Overview]].

---

## 14. Transaction Classification and Categorisation

The Agent will classify and categorise extracted financial transactions using deterministic business rules and LLM-based reasoning.

Transaction classification must occur before transaction categorisation.

### 14.1 Transaction Attributes

Each transaction consists of independent attributes (including the payment channel).

| Attribute | Responsibility |
|---|---|
| Transaction Direction | Debit or credit movement |
| Transaction Type | Nature of the financial activity |
| Transaction Category | Purpose of the financial activity |
| Payment Channel | Payment rail or method, e.g. PAYNOW, DEBIT_CARD, GIRO |
| Recurring Classification | Recurring financial behaviour |

These attributes must remain independent.

A transaction can be an expense, belong to the FITNESS category and also be associated with a recurring membership.

An internal transfer can be a debit or credit without being considered an expense or income.

---

### 14.2 Transaction Direction

Transaction direction represents the debit or credit movement recorded by the financial institution.

| Direction | Description |
|---|---|
| DEBIT | Debit entry recorded against an account |
| CREDIT | Credit entry recorded against an account |

Transaction direction must be determined from the original bank statement.

For deposit accounts:

- Withdrawals are represented as DEBIT.
- Deposits are represented as CREDIT.

For credit card accounts:

- Purchases and charges are represented as DEBIT.
- Repayments and refunds are represented as CREDIT.

The effect on the account balance depends on the account type.

A DEBIT is not necessarily an expense.

A CREDIT is not necessarily income.

---

### 14.3 Transaction Types

Transaction types represent the nature of the financial activity.

| Transaction Type | Description |
|---|---|
| EXPENSE | Merchant purchases and service payments |
| INCOME | Salary and other earned income |
| INTERNAL_TRANSFER | Transfer between owned accounts |
| EXTERNAL_TRANSFER | Transfer involving an external account |
| CREDIT_CARD_PAYMENT | Credit card repayment |
| PAYLAH_TRANSFER | PayLah wallet funding or transfer |
| PAYNOW_TRANSFER | PayNow transfer with unresolved financial purpose |
| REIMBURSEMENT | Verified repayment of an expense |
| REFUND | Refund of a previous transaction |
| CASHBACK | Cashback or financial rewards |
| INTEREST_INCOME | Interest received |
| INTEREST_CHARGE | Interest charged |
| BANK_FEE | Bank and account service charges |
| UNKNOWN | Transaction requiring further classification |

### Classification Principles

- Transaction types should be determined using
  deterministic rules wherever possible.
- Withdrawals must not automatically be classified
  as expenses.
- Deposits must not automatically be classified
  as income.
- Internal transfers must not contribute to
  consolidated income or expenses.
- Credit card repayments must not be counted
  as additional expenses.
- Unidentified transfers must not automatically
  be classified as internal transfers.
- Unknown transactions should be flagged for review.

---

### 14.4 Transaction Categories

Transaction categories describe the purpose of financial activities.

Categories are primarily used for spending and income analysis.

#### Expense Categories

| Category | Examples |
|---|---|
| FOOD_AND_BEVERAGE | Restaurants, cafes, food courts |
| GROCERIES | Sheng Siong, FairPrice, Cold Storage |
| TRANSPORT | Grab, TADA, MRT, buses |
| SHOPPING | Retail, clothing, e-commerce |
| ENTERTAINMENT | Cinema, YouTube, streaming services |
| UTILITIES | Electricity, water |
| TELECOMMUNICATIONS | GOMO, mobile, internet |
| INSURANCE | Insurance premiums |
| HEALTHCARE | Clinics, medication |
| FITNESS | Gym memberships |
| EDUCATION | Courses, books |
| SOFTWARE | ChatGPT, Obsidian, software services |
| TRAVEL | Flights, hotels |
| TAX | IRAS payments |
| BANKING_FEES | Bank service charges |
| CIGARETTES | User-defined cigarette purchases |
| OTHER | General fallback for unclassified transactions |

#### Income Categories

| Category | Examples |
|---|---|
| SALARY | Employment income |
| BONUS | Employment bonuses |
| FREELANCE | Freelance earnings |
| INVESTMENT_INCOME | Dividends and investment distributions |
| OTHER_INCOME | Other verified sources of income |

These categories represent the initial proposed category catalogue.

Additional categories may be introduced later.

#### Category Assignment Rules

- Not every transaction requires a category.
- Internal transfers do not require an expense category.
- Credit card repayments do not require an expense category.
- Wallet top-ups do not automatically represent expenses.
- Unclassified transactions must use OTHER and REQUIRES_REVIEW.

  Known non-categorisable transfers may have no category.
- Transaction types and categories must not be conflated.

For example:

    Transaction Type: EXPENSE
    Transaction Category: FITNESS
    Recurring Type: MEMBERSHIP

---

### 14.5 Transaction Classification Workflow

```mermaid
flowchart TD
    A[Extracted Transaction]
    A --> B[Determine Transaction Direction]
    B --> C[Apply Deterministic Classification Rules]

    C --> D{Transaction Type Identified?}

    D -->|Yes| E[Assign Transaction Type]
    D -->|No| F[Evaluate Transaction Context]

    F --> G[LLM Classification if Required]

    G --> H{Valid Classification?}

    H -->|Yes| E
    H -->|No| I[Assign UNKNOWN and OTHER; flag review]

    E --> J{Requires Category?}

    J -->|Yes| K[Transaction Categorisation]
    J -->|No| L[Skip Categorisation]

    K --> M[Continue Processing]
    L --> M
    I --> M
```

Deterministic classification must take precedence over LLM-based classification.

---

### 14.6 Transaction Categorisation Workflow

```mermaid
flowchart TD
    A[Classified Transaction]
    A --> B{Eligible for Categorisation?}

    B -->|No| C[Skip Categorisation]
    B -->|Yes| D[Merchant Normalisation]

    D --> R[Load Effective Custom Rules from Agent Configuration]
    R --> S{Matching Rule?}
    S -->|Yes| K
    S -->|No| E[Retrieve Historical Classifications via MCP]
    E --> F{Known Classification?}

    F -->|Yes| G[Reuse Confirmed Category]
    F -->|No| H[LLM Categorisation]

    H --> I[Validate Category]
    I --> J{Sufficient Confidence?}

    J -->|Yes| K[Assign Category]
    J -->|No| L[Assign OTHER and Flag for Review]

    G --> M[Recurring Detection if Eligible]
    K --> M

    C --> N[Persist via MCP]
    L --> N
    M --> N
```

### Categorisation Principles

- Reuse previously confirmed classifications.
- Avoid unnecessary LLM calls.
- Maintain a standard category catalogue.
- Allow manual corrections.
- Do not overwrite user-confirmed classifications.
- Use review status and classification source; defer persistent numeric confidence scoring.
- Preserve original transaction descriptions.
- Maintain normalised merchant names separately.
- Keep recurring classifications separate from categories.
- Validate LLM-generated categories against supported categories.
- The Agent may propose new categories, but only the user can approve them; pending proposals are not assignable.

---

### 14.7 Classification Sources

Transaction classifications should record how the classification was determined.

| Source | Description |
|---|---|
| DETERMINISTIC | Application-defined business rules |
| RULE | User-defined contextual classification rule |
| HISTORICAL | Previously confirmed classification |
| NONE | Not yet classified |
| LLM | AI-generated classification |
| MANUAL | User-confirmed or corrected classification |

### Classification Priority

```mermaid
flowchart TD
    A[Transaction]
    A --> B{Existing Manual Classification?}

    B -->|Yes| C[Preserve Manual Classification]
    B -->|No| D{Deterministic Rule Available?}

    D -->|Yes| E[Apply Deterministic Rule]
    D -->|No| R{Effective User Rule?}
    R -->|Yes| S[Apply User Rule]
    R -->|No| F{Confirmed Historical Classification?}

    F -->|Yes| G[Reuse Historical Classification]
    F -->|No| H[LLM Classification]

    H --> I[Validate Result]

    C --> J[Final Classification]
    E --> J
    S --> J
    G --> J
    I --> J
```

Manual classifications should not be silently overwritten.

Historical classifications should only be reused when the transaction context is sufficiently similar.

LLM confidence must not be treated as proof of correctness.

---

### 14.8 DBS Internal Transfer Classification

The initial implementation must support internal transfer detection between registered DBS/POSB accounts.

#### Known Account Relationships

- DBS Checking Account → DBS Debit Card Account
- DBS Checking Account → POSB Everyday Savings Account

```mermaid
flowchart TD
    A[DBS Checking Account]

    A -->|Advice Funds Transfer| B[DBS Debit Card Account]
    A -->|Advice Funds Transfer| C[POSB Everyday Savings Account]

    B --> D[INTERNAL_TRANSFER]
    C --> D

    D --> E[Persist Transaction]
    D --> F[Exclude from Income]
    D --> G[Exclude from Expenses]
    D --> H[Exclude from Recurring Detection]
```

#### Classification Rules

When processing a DBS statement:

1. Identify outgoing transactions labelled
   Advice Funds Transfer.
2. Verify that the source is the Checking Account.
3. Verify that the destination is a registered
   internal DBS/POSB account.
4. Retrieve potential corresponding deposit entries.
5. Match entries using transaction references,
   amounts, account identifiers and transaction dates.
6. Classify both entries as INTERNAL_TRANSFER.
7. Persist both transactions through MCP.
8. Exclude both transactions from consolidated
   income and expense calculations.

The corresponding deposit may be labelled:

- Advice Funds Transfer
- Funds Transfer

The transaction description alone must not determine whether a transfer is internal.

#### Internal Transfer Matching Workflow

```mermaid
flowchart TD
    A[DBS Transaction]
    A --> B{Outgoing Advice Funds Transfer?}

    B -->|No| C[Normal Classification]
    B -->|Yes| D{Source is Checking Account?}

    D -->|No| C
    D -->|Yes| E[Retrieve Registered Accounts via MCP]

    E --> F{Destination is an Owned Account?}

    F -->|No| C
    F -->|Yes| G[Find Corresponding Deposit]

    G --> H{Matching Entry Found?}

    H -->|Yes| I[Label Both Entries INTERNAL_TRANSFER]
    H -->|No| J[Flag Unmatched Transfer for Review]

    I --> K[Persist Both Entries via MCP]

    K --> L[Exclude from Income and Expenses]
    K --> M[Retain for Balance Reconciliation]
    K --> N[Exclude from Recurring Detection]
```

When ownership of the destination is independently verified, a missing counterpart does not necessarily mean the transfer is external.

The classification and matching status should be tracked separately where required.

#### Exclusion Rules

INTERNAL_TRANSFER transactions must be excluded from:

- Total income.
- Total expenses.
- Expense categorisation.
- Recurring payment detection.
- LLM-based classification.
- Consolidated spending reports.

Internal transfers must still be included in:

- Account balance reconciliation.
- Transaction history.
- Account-level fund movement reports.
- Financial audit records.

#### Architectural Principles

- Internal transfer detection must be deterministic.
- Account numbers must not be hardcoded.
- Registered accounts must be retrieved through MCP.
- Not every Advice Funds Transfer is an internal transfer.
- Both sides of a matched transfer must be classified
  consistently.
- Unmatched or ambiguous transfers must be flagged
  for review.
- Internal transfers must not be physically discarded.

---

### 14.9 Credit Card Repayment Classification

Citibank credit card statements may contain transactions representing credit card repayments.

Example transaction description:

    PAYMENT - THANK YOU

These transactions should be classified as:

    CREDIT_CARD_PAYMENT

Credit card repayments must not be categorised as income.

Similarly, corresponding repayments from a savings account must not be categorised as additional expenses.

The original credit card purchases already represent the financial expenses.

```mermaid
flowchart LR
    A[Bank Account Withdrawal]
    A --> B[Credit Card Repayment]
    B --> C[Credit Card Account Credit]

    A --> D[CREDIT_CARD_PAYMENT]
    C --> D

    D --> E[Exclude from Consolidated Spending]
    D --> F[Retain for Reconciliation]
```

Cross-bank repayment matching may be introduced when corresponding account statements are available.

---

### 14.10 Digital Wallet Top-ups

DBS statements may contain transaction descriptions such as:

    TOP-UP TO PAYLAH!

These transactions should initially be classified as:

    PAYLAH_TRANSFER

A wallet top-up represents the funding of a digital wallet.

It does not necessarily identify the final merchant or purpose of the expense.

### Wallet Top-up Rules

- Preserve wallet funding transactions.
- Do not invent merchant information.
- Do not automatically assign an expense category.
- Report wallet funding separately.
- Support future reconciliation against wallet history.
- Prevent double-counting when wallet transactions
  are imported in the future.

Without wallet transaction history, consolidated merchant-level spending may be incomplete.

---

### 14.11 Financial Reporting Rules

Grafana reporting views must use transaction types rather than relying solely on debit and credit directions.

| Transaction Type | Reporting Treatment |
|---|---|
| EXPENSE | Include in expenses |
| INCOME | Include in income |
| INTERNAL_TRANSFER | Exclude from income and expenses |
| EXTERNAL_TRANSFER | Separate or review |
| CREDIT_CARD_PAYMENT | Exclude from income and expenses |
| PAYLAH_TRANSFER | Report separately |
| PAYNOW_TRANSFER | Report separately until purpose verified |
| REIMBURSEMENT | Offset verified expense reimbursements (allocation policy proposed) |
| REFUND | Offset relevant expenses |
| CASHBACK | Offset expenses; retain separate cashback amount |
| INTEREST_INCOME | Include in income |
| INTEREST_CHARGE | Include in expenses |
| BANK_FEE | Include in expenses |
| UNKNOWN | Report as unclassified |

Both refunds and cashback offset gross expenses (confirmed).

External and PayNow transfers are separate until their purpose is verified.

The refund/reimbursement attribution period and allocation policy remain to be finalised.

All transactions must still be available for financial reconciliation.

---

### 14.12 Complete Classification Architecture

```mermaid
flowchart TD
    A[Bank Statement PDF]
    A --> B[Bank-Specific Parser]

    B --> C[Normalised Transactions]
    C --> D[Financial Reconciliation]
    D --> E[Determine Transaction Direction]

    E --> F[Deterministic Classification Engine]

    F --> G[Internal Transfer Detection]
    F --> H[Credit Card Repayment Detection]
    F --> I[Wallet Top-up Detection]
    F --> J[Other Transaction Classification]

    G --> K[Classified Transactions]
    H --> K
    I --> K
    J --> K

    K --> L{Requires Category?}

    L -->|Yes| M[Merchant Normalisation]
    M --> N[Custom Rules then Historical Classification via MCP]
    N --> O[LLM Categorisation if Required]
    O --> P[Validate Category]

    P --> Q[Recurring Transaction Detection]

    L -->|No| R[Skip Categorisation]

    Q --> S[Validated Financial Records]
    R --> S

    S --> T[Python MCP Client]
    T --> U[Spring Boot MCP Server]
    U --> V[(PostgreSQL)]

    V --> W[Financial Reporting Views]
    W --> X[Grafana]
```

---

### 14.13 Key Takeaways

1. Transaction direction, type, category and recurring
   classification are independent attributes.

2. A debit is not necessarily an expense.

3. A credit is not necessarily income.

4. Deterministic classification must take precedence
   over LLM-based classification.

5. Internal transfers must be persisted but excluded
   from consolidated income and expense calculations.

6. Credit card repayments must not result in
   double-counted expenses.

7. Wallet top-ups must be reported separately until
   their underlying spending can be determined.

8. Historical classifications should be reused
   where appropriate.

9. User-confirmed classifications must be preserved.

10. Recurring classifications must remain separate
    from financial categories.

11. All financial records must be persisted through
    authorised MCP tools.

12. Grafana reporting views must respect transaction
    classification rules.

13. Extract everything, classify accurately and
    exclude selectively from financial analysis.
---
### 14.14 Finalised Business Rules

#### Decision 1 — PayLah Transfers

Transactions containing TOP-UP TO PAYLAH! will be classified as PAYLAH_TRANSFER.

Rules:

- Preserve all PayLah transfer records.
- Report PayLah transfers separately.
- Do not infer the underlying merchant.
- Do not automatically categorise them as expenses.
- Retain them for account balance reconciliation.
- Support future wallet transaction reconciliation.

#### Decision 2 — PayNow Transfers

External PayNow transactions will be identified using the classification PAYNOW_TRANSFER.

Rules:

- Preserve incoming and outgoing PayNow transfers.
- Determine the transaction purpose where possible.
- Do not automatically treat incoming PayNow
  transfers as earned income.
- Do not automatically treat outgoing PayNow
  transfers as expenses.
- Classify verified reimbursements, gifts,
  allowances and other payment purposes separately.
- Flag ambiguous transfers for review.
- Verified internal transfers take precedence over
  the generic PayNow classification.

PayNow represents a payment channel and must remain distinguishable from the underlying financial purpose.

Use PAYNOW_TRANSFER for unresolved purpose; once verified, use the financial type (e.g. EXPENSE or REIMBURSEMENT) and retain payment_channel = PAYNOW.

Transfers verified as internal take precedence.

#### Decision 3 — Cashback and Refunds

Both cashback and refunds will offset expenses.

Net Expenses = Gross Expenses - Refunds - Cashback

Rules:

- Preserve cashback and refunds as distinct
  transaction types.
- Do not classify cashback as salary or earned income.
- Link refunds to original transactions where possible.
- Support gross and net expense reporting.
- Retain original financial records for reconciliation.

#### Decision 4 — Recurring Transactions

Recurring transactions must be confirmed through historical transaction evidence.

Rules:

- Do not confirm recurrence based solely on
  merchant identity.
- Analyse historical transaction dates.
- Analyse payment intervals.
- Analyse transaction amounts.
- Evaluate transaction context.
- Require sufficient historical observations.
- Do not confuse frequent purchases with recurring
  financial commitments.
- Exclude internal transfers from recurring detection.

The minimum historical evidence thresholds will be finalised during implementation.

#### Decision 5 — Category Management

The Agent may propose new financial categories.

However, the Agent must not independently activate new categories.

Category approval must be performed by the user.

```mermaid
flowchart TD
    A[Unclassified Transaction]
    A --> B[LLM Evaluates Existing Categories]
    B --> C{Suitable Category Exists?}

    C -->|Yes| D[Assign Existing Category]
    C -->|No| E[Propose New Category]

    E --> F[Assign OTHER]
    E --> G[Pending Category Approval]

    G --> H{User Decision}

    H -->|Approve| I[Activate Category]
    H -->|Reject| J[Reject Proposal]

    I --> K[Review Affected Transactions]
```

Rules:

- Retrieve active categories through MCP.
- Prevent duplicate category proposals.
- Store category lifecycle in categories (PROPOSED, ACTIVE, REJECTED, INACTIVE); no separate proposal table in the proposed schema.
- Require user approval for new categories.
- Preserve rejected category proposals.
- Do not expose unrestricted category creation
  to the Agent.

#### Decision 6 — Contextual Merchant Classification

Merchant identity alone is insufficient to determine the purpose of every transaction.

The Agent must support user-defined contextual classification rules.

Example:

| Merchant | Amount | Currency | Category |
|---|---:|---|---|
| Sheng Siong | 17.00 | SGD | CIGARETTES |
| Sheng Siong | Other amounts | SGD | GROCERIES |

The cigarette purchase amount may change over time.

The SGD 17.00 rule is a user-defined heuristic, not proof of purchase contents; a same-priced grocery purchase can be manually corrected.

The price and effective date are configurable; do not assume the price change date.

Classification rules must therefore be configurable without requiring application code changes.

##### Classification Rule Conditions

Proposed supported conditions:

- Merchant name.
- Transaction description (future extension beyond alias matching).
- Transaction amount.
- Currency.
- Bank.
- Account.
- Transaction direction.
- Effective start date.
- Effective end date.

The MVP supports exact normalised merchant and decimal amount matching, currency, debit direction and optional effective dates.

Effective_from is inclusive and effective_to exclusive.

Keep old price rules when adding a new effective period; do not invent historical start dates.

Bank/account or description conditions can be added later only if needed.

Additional conditions may be introduced later.

##### Classification Priority

1. Existing manual transaction classification.
2. Deterministic financial transaction rules.
3. User-defined contextual classification rules.
4. Confirmed merchant default category.
5. LLM-based categorisation.
6. OTHER with review flag.

##### Rule Management Principles

- Rules must be configurable.
- Rules must live in a validated Agent-owned JSON configuration file for the MVP.
- Only the user/operator may edit the rule file; the Agent and LLM must not autonomously change it.
- The Agent retrieves approved category codes and historical transactions via MCP, not rule records.
- Normalised merchant names are stored directly in transactions; no merchant or alias tables are needed.
- Rules must not be hardcoded into Python.
- Rules must support priority.
- Rules must support activation and deactivation.
- Rules should support effective dates.
- Rule modifications must not silently overwrite
  historical or manually confirmed classifications.

Example Agent configuration (illustrative; actual effective dates must be verified):

```json
{
  "rules": [
    {
      "merchant": "SHENG SIONG",
      "defaultCategory": "GROCERIES",
      "overrides": [
        {
          "amount": "17.00",
          "currency": "SGD",
          "direction": "DEBIT",
          "category": "CIGARETTES"
        }
      ]
    }
  ]
}
```

Load the file from `CLASSIFICATION_RULES_PATH`, validate category codes against active categories returned by MCP, and reject ambiguous rules.

Use a read-only application view of the configuration where practical.

Operator updates may take effect on the next processing run; do not retroactively reclassify completed transactions without explicit review.

See [[07 - Agent Architecture]] for storage and configuration.

```mermaid
flowchart TD
    A[Sheng Siong Transaction]
    A --> B[Load Merchant Rules from Agent Configuration]

    B --> C{Amount equals configured cigarette price?}

    C -->|Yes| D[CIGARETTES]
    C -->|No| E[GROCERIES]

    D --> F[Persist Classification]
    E --> F
```

#### Decision 7 — Unclassified Transactions

Transactions that cannot be confidently categorised must still be persisted.

Default category:

    OTHER

Review status:

    REQUIRES_REVIEW

Rules:

- Do not reject a financially valid statement due
  to classification uncertainty.
- Preserve the original transaction description.
- Preserve the extracted transaction amount.
- Highlight transactions requiring review.
- Allow manual category corrections.
- Preserve user-confirmed classifications.
- Keep classification status independent of
  statement reconciliation status.

A successfully reconciled statement may contain transactions that require classification review.

#### Decision 8 — Transaction Linking

FinDoc must support explicit relationships between financial transactions.

Proposed relationship types:

| Relationship | Responsibility |
|---|---|
| INTERNAL_TRANSFER | Link withdrawal and corresponding deposit |
| CREDIT_CARD_PAYMENT | Link repayment and corresponding card credit |
| REFUND | Link refund to original purchase |
| REVERSAL | Link reversed financial transactions |
| REIMBURSEMENT | Link reimbursement to original expense |

```mermaid
flowchart TD
    A[Checking Account Withdrawal]
    B[Savings Account Deposit]

    A <-->|INTERNAL_TRANSFER| B

    C[Original Purchase]
    D[Merchant Refund]

    C <-->|REFUND| D

    E[Bank Account Repayment]
    F[Credit Card Account Credit]

    E <-->|CREDIT_CARD_PAYMENT| F
```

Rules:

- Preserve both original transactions.
- Do not merge or discard financial records.
- Use transaction references where available.
- Use account identifiers, currency, amounts
  and dates to identify potential relationships.
- Support unmatched transactions.
- Prevent duplicate transaction relationships.
- Preserve relationship traceability.
- Support partial refunds and reimbursements.

#### Decision 9 — Financial Reporting Periods

FinDoc must support both statement-month reporting and transaction-month reporting.

| Date Attribute | Responsibility |
|---|---|
| statement_date | Bank statement generation or as-of date |
| statement_month | Document archival and statement reporting |
| transaction_date | Default financial spending analysis |
| posting_date | Bank transaction posting date |
| created_at | FinDoc record creation timestamp |

```mermaid
flowchart TD
    A[November Bank Statement]
    A --> B[October Transactions]
    A --> C[November Transactions]

    A --> D[November Document Archive]

    B --> E[October Spending Report]
    C --> F[November Spending Report]
```

Rules:

- Default financial reporting uses transaction date.
- Statement month is used for document archival.
- Support filtering by statement month.
- Support filtering by transaction month.
- Use posting date as a fallback when the actual
  transaction date is unavailable.
- Do not assign every transaction to its
  statement month automatically.

---

### 14.15 Finalised Business Decision Summary

| Decision | Selected Approach |
|---|---|
| PayLah | PAYLAH_TRANSFER |
| PayNow | PAYNOW_TRANSFER with purpose classification |
| Cashback | Offset expenses |
| Refunds | Offset expenses |
| Recurring Detection | Historical evidence required |
| Category Management | Agent proposes, user approves |
| Merchant Classification | Contextual and configurable rules |
| Unknown Categories | OTHER with review flag |
| Transaction Relationships | Explicit transaction linking |
| Reporting Periods | Statement and transaction months |
| Default Reporting | Transaction month |
| Internal Transfers | Persist but exclude from financial analysis |
--- 
### 14.16 Additional Architectural Requirements

The Agent must support configurable rules, merchant defaults and contextual classifications using its local configuration.

The financial data layer stores the resulting merchant name, category, classification source and review state.

It must also support:

- User-defined transaction classification overrides.
- Category approval workflows.
- Transaction review statuses.
- Transaction relationships.
- Historical recurring transaction detection.
- Gross and net expense reporting.
- Separate statement and transaction reporting periods.

All Agent-driven database operations must continue to go through authorised MCP tools.

---

## 15. Recurring Transaction Detection

This feature is implemented in the seven-table MVP extension after the initial ingestion pipeline works.

One of the core intelligence features is recurring transaction detection across multiple banks.

The Agent will retrieve historical transactions using MCP and identify potential recurring financial patterns.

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

Amazon should not automatically be classified as recurring merely because transactions occur at the same merchant.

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
- TELECOMMUNICATIONS
- TAX_PAYMENT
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

    H -->|No| I[Non-recurring or OBSERVING]
    H -->|Yes| J[Determine Frequency]

    J --> K[Determine Recurring Type]
    K --> L[Check Historical Evidence]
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
  "status": "CONFIRMED",
  "lastOccurrence": "2026-11-15",
  "expectedNextOccurrence": "2026-12-15"
}
```

This illustrative result assumes sufficient historical evidence.

Numeric confidence scoring is deferred; evidence thresholds still need testing.

### Recurring Transaction Statuses

| Status | Description |
|---|---|
| OBSERVING | Potential recurring pattern; insufficient evidence to confirm |
| CONFIRMED | Verified recurring pattern |
| INACTIVE | Previously recurring but no longer observed |
| REJECTED | Incorrect or invalid recurring classification |

### Historical evidence (confirmed requirement)

No pattern is confirmed merely because the LLM recognises a subscription merchant.

OBSERVING is not confirmed recurring spending.

A user may correct a classification, but confirmation still requires historical evidence under the selected decision.

| Frequency | Proposed minimum observations | Proposed minimum observed span |
|---|---:|---|
| WEEKLY | 3 | 2 weeks |
| BIWEEKLY | 3 | 4 weeks |
| MONTHLY | 3 | 2 months |
| QUARTERLY | 3 | 6 months |
| ANNUALLY | 2 | 1 year |

These thresholds are proposals, not validated against historical statements.

Date tolerances, missed cycles, separate commitments from one merchant and fixed/variable amount matching remain implementation decisions.

Internal transfers and card repayments are excluded from recurring expense detection; exclude wallet funding and unresolved transfers until their purpose is established.

Missing statements are not evidence that a recurring payment has stopped.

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

## Related notes

- [[01 - Project Overview]]
- [[02 - System Architecture]]
- [[03 - Business Requirements]]
- [[05 - PostgreSQL Database Design]]
- [[06 - MCP Tool Contracts]]
- [[07 - Agent Architecture]]
- [[08 - Docker and Railway Deployment]]
- [[09 - Development Roadmap]]
