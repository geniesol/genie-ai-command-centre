# Logical Data Model

This is the initial logical model. Physical schema and migrations must be created and reviewed before implementation.

## 1. Core entities

| Entity | Purpose / key fields |
|---|---|
| User | identity subject, status |
| Role / UserRole | role and scoped permissions |
| Project | name, owner, classification, status |
| ProjectMember | project/user/role |
| Repository | project, provider, external ID, allowlisted operations |
| ProjectDocument | project, object key, version, classification, content hash |
| Task | project, creator, objective, scope, risk, budget, idempotency key, state |
| AcceptanceCriterion | task, requirement, verification method |
| WorkflowRun | task, graph version, state, checkpoint reference |
| AgentAssignment | workflow, agent identity, role, adapter, permissions |
| Model | provider, model identifier/version, capabilities, data policy |
| ProviderConnection | provider, secret reference, connection type, status |
| Artifact | task, version, object key, content hash |
| Review | artifact, reviewer identity, verdict, findings reference, policy version |
| TestRun | artifact, suite, result, evidence reference |
| Approval | artifact hash, action, target, approver, decision, expiry |
| UsageRecord | workflow, provider/model, tokens, estimated cost, reconciliation status |
| BillingRecord | provider, invoice reference, amount, currency, billing period |
| Budget | scope, limit, currency, period, status |
| AuditEvent | actor, project, event, target, timestamp, correlation ID |
| ToolDefinition | name, schema version, risk, permission policy |
| ToolInvocation | workflow, agent, tool, request hash, result reference, status |

## 2. Data rules

- Every project-owned record carries project scope or a justified global scope.
- Every artifact is immutable by version and content hash.
- Approval references the exact artifact hash and action.
- Provider secrets are stored outside the database.
- Usage records are append-only; corrections create reconciliation events.
- Audit records are append-only and protected from ordinary application modification.
- Retention and deletion are governed by data classification.
- Referential integrity and project isolation are enforced by service policy and database controls.

## 3. Search

Start with PostgreSQL full-text search and metadata filtering. Add pgvector only when benchmarked semantic retrieval materially improves retrieval quality.
