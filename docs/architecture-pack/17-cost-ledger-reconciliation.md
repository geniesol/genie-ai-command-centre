# Cost Ledger and Reconciliation Specification

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** M10 (Cost ledger schema and reconciliation procedure), C10 (Cost categories vs ledgers), D18 (Cost ledger model)

This specification defines a canonical cost model that reconciles the inconsistent cost categories across:
- `PROJECT_PROPOSAL_AND_CONCEPT_NOTE.md` §14 (8 cost categories)
- `PROVIDER_INTEGRATION.md` §5 (5 ledgers)
- Blueprint Part C12 (6 ledgers)

## 1. Cost Ledger Model

Five separate ledgers, **never conflated**:

| # | Ledger | Description | Source | Type |
|---|---|---|---|
| 1 | Fixed Subscription Ledger | Claude Pro ₹1,999/mo, Antigravity ₹1,999/mo — owner-stated, updated against invoices | Owner-provided records, updated against invoices | Fixed cost |
| 2 | Native-Client Telemetry Ledger | Quota/usage indicators where available; unknown labelled `unknown` | Native client usage data | Estimated/Unknown |
| 3 | Metered API Usage Ledger | Provider-reported input/output tokens and cost per call | Provider API responses | Metered cost |
| 4 | Actual Provider Invoices | Invoice reference, amount, currency, billing period, reconciliation status | Provider invoices | Actual cost |
| 5 | Task-Level Allocation Ledger | Estimated cost allocated to tasks/projects/workflows | Estimated cost allocations | Estimated cost |

**Rule:** Estimates are never labelled as actual billing. Unknown amounts are labelled `unknown`, never `0` or `actual`.

## 2. Cost Categories Reconciliation

The concept note §14 lists 8 cost categories. These are reconciled into the 5 ledgers above:

| Concept Note Category | Mapped Ledger | Notes |
|---|---|---|
| Fixed subscriptions | Fixed Subscription Ledger | Direct mapping |
| Additional subscriptions | Fixed Subscription Ledger | Added as new fixed subscription |
| Metered API use | Metered API Usage Ledger | Direct mapping |
| AWS compute | Task-Level Allocation Ledger | Allocated to tasks/projects |
| RDS | Task-Level Allocation Ledger | Allocated to tasks/projects |
| Storage and backup | Task-Level Allocation Ledger | Allocated to tasks/projects |
| Network/data transfer | Task-Level Allocation Ledger | Allocated to tasks/projects |
| Automation licensing | Fixed Subscription Ledger | Treated as fixed subscription |
| Observability tools | Task-Level Allocation Ledger | Allocated to tasks/projects |
| Security tools | Task-Level Allocation Ledger | Allocated to tasks/projects |
| Taxes and other charges | Task-Level Allocation Ledger | Allocated to tasks/projects |

## 3. Cost Categories vs Ledgers Reconciliation

The three source documents (concept note §14, provider integration policy §5, blueprint Part C12) had inconsistent counts and naming. This specification reconciles them into a single cost model:

| Source | Count | Naming | Reconciled To |
|---|---|---|---|
| Concept note §14 | 8 categories | Various names | 5 ledgers |
| Provider integration policy §5 | 5 ledgers | Various names | 5 ledgers |
| Blueprint Part C12 | 6 ledgers | Various names | 5 ledgers |

## 4. Cost Components

| Component | Type | Source | Usage |
|---|---|---|---|
| Fixed subscriptions | Fixed | Owner-provided records | Budget baseline |
| Native-client usage | Estimated | Native client APIs | Cost estimation |
| Metered API usage | Metered | Provider API responses | Cost calculation |
| Provider invoices | Actual | Provider invoices | Reconciliation |
| AWS compute | Estimated | AWS billing | Cost allocation |
| RDS | Estimated | AWS billing | Cost allocation |
| Storage and backup | Estimated | AWS billing | Cost allocation |
| Network/data transfer | Estimated | AWS billing | Cost allocation |
| Automation licensing | Fixed | Vendor invoices | Cost baseline |
| Observability tools | Fixed | Vendor invoices | Cost baseline |
| Security tools | Fixed | Vendor invoices | Cost baseline |
| Taxes | Fixed | Tax authorities | Cost baseline |

## 5. Cost Estimation Formula

Monthly platform cost should be computed as:

```
Monthly Platform Cost = Fixed Subscriptions
+ Provider API Charges
+ AWS Compute and Managed Services
+ Storage and Data Transfer
+ Additional Software Licences
+ Taxes and Applicable Fees
```

API cost estimation must use actual model mix, input/output tokens, cache usage, retry rate, and task count. Actual invoices are the final billing source where available.

## 6. Usage Fields

| Field | Description | Source |
|---|---|---|
| Provider | Provider name | Provider registry |
| Model | Model identifier | Model registry |
| Workflow | Workflow run ID | Workflow system |
| Task | Task ID | Task system |
| Project | Project ID | Project system |
| Agent | Agent identity | Agent system |
| Input Tokens | Input token count | Provider API response |
| Output Tokens | Output token count | Provider API response |
| Cached Tokens | Cached token count (where available) | Provider API response |
| Provider-Reported Cost | Provider-reported cost | Provider API response |
| Estimated Cost | Estimated cost | Cost estimation formula |
| Currency | Currency code | Provider invoice |
| Invoice Reconciliation Status | Reconciliation status | Reconciliation process |

## 7. Controls

| Control | Description | Enforcement |
|---|---|---|
| Preflight estimate | Cost estimate before execution | Router preflight |
| Task cap | Maximum task cost | Task budget |
| Project cap | Maximum project cost | Project budget |
| Provider cap | Maximum provider cost | Provider budget |
| Daily cap | Maximum daily cost | Daily budget |
| Monthly cap | Maximum monthly cost | Monthly budget |
| Preflight estimate | Cost estimate before execution | CostGuard |
| Hard stop | Stop when cap is reached | CostGuard hard stop |
| Alerting at configurable thresholds | Alerts at configurable cost thresholds | Alerting system |

**No arbitrary API budget should be embedded as a permanent default. Initial limits must be explicitly approved by the owner and adjusted using measured usage.**

## 8. Reconciliation Procedure

1. **Collect metered usage:** Collect provider-reported usage data.
2. **Collect invoices:** Collect provider invoices.
3. **Match usage to invoices:** Match metered usage to invoices.
4. **Allocate costs:** Allocate costs to tasks/projects/workflows.
5. **Identify discrepancies:** Identify discrepancies between metered usage and invoices.
6. **Create reconciliation events:** Create reconciliation events for discrepancies.
7. **Resolve discrepancies:** Resolve discrepancies through investigation.

## 9. Reconciliation Status Values

| Status | Description |
|---|---|
| unreconciled | Usage record not yet reconciled |
| reconciled | Usage record matched to invoice |
| disputed | Usage record disputed with provider |

## 10. Cost Allocation Formula

```
Task-Level Allocation = (Task Tokens / Project Tokens) × Project Cost
```

Where:
- Task Tokens = Input tokens + Output tokens for the task
- Project Tokens = Total input/output tokens for the project
- Project Cost = Total cost allocated to the project

## 11. Consistency with Data Model

The cost model is consistent with the Prisma schema:
- `UsageRecord` table stores usage data with `providerId`, `modelId`, `inputTokens`, `outputTokens`, `providerReportedCost`, `estimatedCost`, `currency`, `reconciliationStatus`
- `BillingRecord` table stores billing data with `provider`, `invoiceReference`, `amount`, `currency`, `billingPeriodStart`, `billingPeriodEnd`, `status`
- `Budget` table stores budget data with `projectId`, `providerId`, `scope`, `limit`, `currency`, `period`, `status`
- `BudgetReservation` table stores budget reservations with `budgetId`, `taskId`, `reserved`, `currency`

## 11. Consistency with Threat Model

The cost model addresses the "Uncontrolled spending" threat from `THREAT_MODEL.md` §4:
- Preflight estimate: Task/project/provider caps checked before execution
- Task/project/provider caps: Maximum cost per task/project/provider
- Step/token limits: Maximum tokens per task
- Hard stop: Workflow transitions to `BUDGET_BLOCKED` when cap is hit
- Circuit breaker: Provider circuit breaker after consecutive failures
- Alerting: Alerting at configurable thresholds
- Reconciliation: Metered usage matched to invoices
