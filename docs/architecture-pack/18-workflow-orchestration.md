# Workflow Checkpoint, Transactional Outbox, and Idempotency Specification

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** M11 (Workflow checkpoint / outbox schema), C9 (Idempotency scope)

This specification defines the workflow reliability model for GACC. PostgreSQL is the business system of record (ADR-003). LangGraph checkpoints are an execution cache reconciled to PostgreSQL.

## 1. Workflow State Model

`WorkflowRun.state` mirrors `Task.state`; `Task.state` is the system of record (ADR-003, D13).

```
DRAFT -> READY -> QUEUED -> RUNNING -> REVIEW_PENDING -> EVIDENCE_PENDING -> DECISION_PENDING
DECISION_PENDING -> APPROVED | REJECTED | ESCALATED
APPROVED -> IMPLEMENTATION_PENDING -> COMPLETE
REJECTED -> DRAFT (via revise) | CANCELLED
ESCALATED -> APPROVED | REJECTED | CANCELLED
IMPLEMENTATION_PENDING -> COMPLETE | CANCELLED

RUNNING / QUEUED -> BUDGET_BLOCKED | PROVIDER_BLOCKED | FAILED | CANCELLED
RUNNING -> REVIEW_PENDING (artifact produced)
BUDGET_BLOCKED -> READY | DRAFT (via revise) | CANCELLED
PROVIDER_BLOCKED -> QUEUED | READY | CANCELLED
FAILED -> DRAFT (via revise) | CANCELLED
TIMED_OUT -> DRAFT (via revise) | CANCELLED
```

**Terminal states:** `COMPLETE`, `CANCELLED`
**Terminal-ish (blocked/resumable):** `FAILED`, `TIMED_OUT`, `BUDGET_BLOCKED`, `PROVIDER_BLOCKED`, `REJECTED`

## 2. Workflow Checkpoint Model

LangGraph checkpoints are an execution cache only:
- `WorkflowRun.checkpointRef` references the LangGraph checkpoint
- On every interrupt/resume, the worker reconciles the checkpoint to `Task.state` within the same transaction as the transactional-outbox event
- LangGraph does not override PostgreSQL; PostgreSQL never delegates workflow authority to LangGraph

**Checkpoint fields:**
- `graphVersion` — LangGraph version used
- `checkpointRef` — LangGraph checkpoint reference
- `startedAt` / `completedAt` — Workflow execution timing
- `correlationId` — Unique correlation ID for tracing

## 3. Transactional Outbox Model

The transactional outbox pattern ensures reliable dispatch of work to SQS:

```
OutboxEvent:
  id: UUID @id @default(uuid())
  aggregateType: String // task, approval, artifact, deployment
  aggregateId: String
  eventType: String
  payload: Json
  status: String @default("pending") // pending, published, dead_letter
  publishedAt: DateTime?
  attempts: Int @default(0)
  createdAt: DateTime @default(now())
```

**Outbox processing flow:**
1. Database transaction commits task state change and outbox event atomically
2. Worker polls outbox for `pending` events
3. Worker publishes event to SQS
4. Worker marks event as `published` with `publishedAt`
5. If publish fails, increment `attempts`; after max attempts, move to `dead_letter`

**Dead-letter handling:** DLQ replay requires authorised action.

## 4. Side-Effect Ledger Model

All external side effects are recorded in `SideEffectLedger`:

| Side Effect | Description | Idempotency Key |
|---|---|---|
| `github.pr.create` | Create GitHub PR | Idempotency key |
| `github.pr.update` | Update GitHub PR | Idempotency key |
| `github.branch.create` | Create GitHub branch | Idempotency key |
| `deployment.trigger` | Trigger deployment | Idempotency key |
| `deployment.rollback` | Rollback deployment | Idempotency key |
| `notification.send` | Send notification | Idempotency key |
| `approval.decide` | Approval decision | Idempotency key |
| `artifact.publish` | Publish artifact to S3 | Idempotency key |
| `secret.read` | Read secret value | Idempotency key |
| `secret.write` | Write secret value | Idempotency key |

**SideEffectLedger fields:**
- `idempotencyKey` @unique — Unique idempotency key
- `operation` — Side effect operation type
- `target` — Target of operation
- `status` @default("pending") — `pending`, `delivered`, `failed`, `dlq`
- `resultRef` — Reference to result
- `createdAt` / `completedAt` — Timestamps

**Idempotency rules:**
- Retries look up the key; if `status = delivered`, broker returns cached result without re-executing
- Duplicate SQS delivery is deduplicated by the same key
- No side effect is executed more than once for the same idempotency key

## 5. Side-Effect Operations

| Operation | Description | Idempotency Key |
|---|---|---|
| `github.pr.create` | Create GitHub pull request | Unique per PR |
| `github.pr.update` | Update GitHub pull request | Unique per PR update |
| `github.branch.create` | Create GitHub branch | Unique per branch |
| `deployment.trigger` | Trigger deployment | Unique per deployment |
| `deployment.rollback` | Rollback deployment | Unique per rollback |
| `notification.send` | Send notification | Unique per notification |
| `approval.decide` | Approval decision | Unique per approval |
| `artifact.publish` | Publish artifact to S3 | Unique per artifact version |
| `secret.read` | Read secret value | Unique per secret access |
| `secret.write` | Write secret value | Unique per secret write |

## 6. Workflow Recovery Model

| Failure Scenario | Recovery Action |
|---|---|
| Provider timeout/outage | Circuit breaker → `PROVIDER_BLOCKED`; recover on provider health check |
| Gateway restart | In-flight tasks recover from checkpoint |
| Worker crash | Checkpoint reconciled to `Task.state` |
| Database recovery | Restore from backup (RPO ≤15 min, RTO ≤4 hr) |
| SQS redelivery | DLQ replay requires authorised action |
| Human approval wait/resume | Interrupt/resume works; expiry returns to `REVIEW_PENDING` |
| Workflow cancellation | Side effects idempotent; no partial approvals |
| Duplicate task submission | Idempotency key returns same task |
| Backup restoration | Documented restore test passes |

**RPO target:** 15 minutes or better  
**RTO target:** 4 hours or better

## 7. Budget Enforcement

Budget enforcement is applied at two points:

1. **Router preflight estimate:** Task/project/provider/daily caps checked before model selection; infeasible tasks are not queued
2. **Tool broker per-call:** Hard stop enforced on every model/tool call; when a cap is hit mid-execution, workflow transitions to `BUDGET_BLOCKED`

**CostGuard service** implements this in the `cost` module, owned by router and tool broker. Not a new microservice — a module within the modular monolith per ADR-001.

**`BUDGET_BLOCKED` is resumable** after budget adjustment or re-scope via revise — not `FAILED`, not silently continued.

## 8. Side-Effect Operations Enumerated

| Operation | Description | Idempotency Key |
|---|---|---|
| `github.pr.create` | Create GitHub PR | Unique per PR |
| `github.pr.update` | Update GitHub PR | Unique per PR update |
| `github.branch.create` | Create GitHub branch | Unique per branch |
| `deployment.trigger` | Trigger deployment | Unique per deployment |
| `deployment.rollback` | Rollback deployment | Unique per rollback |
| `notification.send` | Send notification | Unique per notification |
| `approval.decide` | Approval decision | Unique per approval |
| `artifact.publish` | Publish artifact to S3 | Unique per artifact version |
| `secret.read` | Read secret value | Unique per secret access |
| `secret.write` | Write secret value | Unique per secret write |

## 9. Negative Test Scenarios

| # | Scenario | Expected Behavior |
|---|---|---|
| 1 | Provider timeout/outage | Circuit breaker → `PROVIDER_BLOCKED` |
| 2 | Gateway restart | In-flight tasks recover from checkpoint |
| 3 | Worker crash | Checkpoint reconciled to `Task.state` |
| 4 | Database recovery | Restore from backup (RPO ≤15 min, RTO ≤4 hr) |
| 5 | SQS redelivery | DLQ replay requires authorised action |
| 6 | Human approval wait/resume | Interrupt/resume works; expiry returns to `REVIEW_PENDING` |
| 7 | Workflow cancellation | Side effects idempotent; no partial approvals |
| 8 | Duplicate task submission | Idempotency key returns same task |
| 9 | Backup restoration | Documented restore test passes |
