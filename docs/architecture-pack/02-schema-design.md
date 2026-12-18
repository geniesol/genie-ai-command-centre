# Database Entity Relationships and Physical Schema Design

**Project:** Genie AI Command Centre (GACC)  
**Status:** Draft — part of Phase 0 Architecture Pack (corrected v1.3)  
**Database:** PostgreSQL (RDS), accessed via Prisma ORM  
**System of record:** PostgreSQL per ADR-003; LangGraph checkpoints are an execution cache reconciled to PostgreSQL (resolves consistency review C1)

## Canonical schema file

The canonical, machine-validatable schema lives in `docs/architecture-pack/schema.prisma` (committed to this branch). That file includes its own `generator` and `datasource` declarations and is validated with `prisma validate`. The summary below documents the design principles, the principal identity model, and corrections; it is not a duplicate of the schema body.

## Principal identity model (first-class, referential integrity)

The schema replaces the previous `AuditEvent.actorId String?` optional reference to `User` with a **first-class principal registry** so every audit actor — human, machine service, or system — resolves to a registered principal with referential integrity:

- **Principal** — registry of all actors (`id`, `type` ∈ {HUMAN, SERVICE, SYSTEM}, `status`, `createdAt`, `updatedAt`). Principal.type is immutable after creation.
- **User** — linked to exactly one Principal via `principalId`; retains Cognito-specific fields (`cognitoSub`, `email`, `mfaEnabled`, etc.).
- **ServicePrincipal** — linked to exactly one Principal via `principalId`; represents a machine identity (`serviceName`, `identityProvider`, `externalSubject`/IAM role ARN, `environment`, `status`, `credentialRef`).
- **SystemPrincipal** — linked to exactly one Principal via `principalId`; represents a system identity (`systemName`, `purpose`).
- **AuditEvent** — mandatory `principalId` foreign key to `Principal` (not nullable), plus `principalType` as an immutable snapshot of `Principal.type` at event time. No anonymous privileged actions.
- **WorkflowEvent** — mandatory `principalId` foreign key to `Principal` plus immutable `principalType` snapshot for attributable actions.
- **AgentAssignment** — `servicePrincipalId` foreign key to `ServicePrincipal`; agents are machine identities, not human users.

### Subtype exclusivity (enforcement)

Subtype exclusivity cannot be expressed purely in Prisma schema language and must be enforced at the migration/database level:

1. **Exactly one subtype per principal:** a `Principal` row may reference exactly one of `User`, `ServicePrincipal`, or `SystemPrincipal`, determined by `Principal.type`. A `HUMAN` principal must have exactly one `User`; a `SERVICE` principal must have exactly one `ServicePrincipal`; a `SYSTEM` principal must have exactly one `SystemPrincipal`.
2. **No dual typing:** a `Principal` must not simultaneously reference both a `User` and a `ServicePrincipal`/`SystemPrincipal` record.
3. **Immutable type:** `Principal.type` must not be changed after creation, because changing it would invalidate the identity history of all attributable audit events.
4. **Authorisation before privileged operations:** the tool broker and API must check that the referencing principal's `status` is `ACTIVE` (and, for service principals, `ServicePrincipal.status` is `ACTIVE`) before allowing privileged operations. Revoked/suspended identities are rejected at authorisation time.
5. **Historical audit preservation:** audit events remain attributable to the original registered principal even if that principal is later revoked or suspended. Audit records are append-only and never deleted.

### Enforcement mechanism — deferred constraint triggers

Prisma schema language cannot express cross-table CHECK constraints (e.g. "if type = HUMAN then exactly one User row exists"). Subtype exclusivity is therefore enforced at the physical schema level with PostgreSQL deferred constraint triggers, validated at transaction commit time:

**Tables requiring triggers:**
- `principals` — type-to-subtype correspondence and immutability.
- `users`, `service_principals`, `system_principals` — exactly-one-subtype-per-principal and no dual subtype.

**Trigger logic (deferred, evaluated at COMMIT):**
1. On INSERT/UPDATE of `principals.type`: reject if the new type does not match the existing subtype row (if any); reject if type is immutable (OLD.type IS NOT NULL AND OLD.type <> NEW.type).
2. On INSERT/UPDATE/DELETE of `users`, `service_principals`, `system_principals`:
   - Verify the referenced `principals.id` exists and its `type` matches the subtype table (users→HUMAN, service_principals→SERVICE, system_principals→SYSTEM).
   - Verify exactly one row per principal id across the three subtype tables combined (no principal referenced by two subtype tables).
   - On DELETE of a subtype row, allow only if no `AuditEvent` or `WorkflowEvent` references the principal (historical audit preservation), OR cascade-protect via RESTRICT.
3. On INSERT/UPDATE of `audit_events` and `workflow_events`: verify `principal_id` references an existing `principals.id` and `principal_type` equals `principals.type` at event time.
4. On UPDATE of `principals.type`: reject the update (immutable identity type).
5. All checks run as DEFERRABLE INITIALLY DEFERRED triggers so multi-row transactions within a single unit of work are validated at COMMIT, not per-row.

**Transaction validation:** A transaction is validated at COMMIT time. If any trigger raises an exception, the entire transaction is rolled back. This guarantees that a principal never exists without exactly one matching subtype, never has a dual subtype, never has a mismatched type, and never has its type changed after creation.

Historical audit preservation: `audit_events` and `workflow_events` retain `principal_id` and `principal_type` forever (append-only, never deleted, never updated). Revocation or suspension of a `principals.status`, `users.status`, or `service_principals.status` does not delete or modify historical audit events; it only affects future authorisation decisions at the tool-broker/API layer.

Referential integrity is enforced by Prisma relations (foreign keys). A human actor resolves to `Principal.type = HUMAN` → `User`; a machine actor resolves to `Principal.type = SERVICE` → `ServicePrincipal`; a system event resolves to `Principal.type = SYSTEM` → `SystemPrincipal`.

## Design principles

- Every project-owned record carries `project_id` (or a justified global scope) and row-level project isolation is enforced in the service layer.
- Records that inherit project scope through a parent relationship (e.g. `AcceptanceCriterion` via `Task`, `ArtifactVersion` via `Artifact`) are project-scoped transitively and must be filtered by the parent's `project_id` at query time.
- Every artifact is immutable by version and content hash; new versions create new rows, never overwrites.
- Approval references the exact artifact hash, action, target, scope, risk, approver and expiry.
- Provider secrets are stored outside the database (AWS Secrets Manager); the database holds only secret references.
- Usage records and audit events are append-only; corrections create new records, never updates.
- Soft deletion (`deleted_at`) where appropriate; audit events are never deleted.
- Check constraints enforce valid state transitions and risk classes.
- Idempotency keys are unique per state-changing operation and indexed for lookup.

## Entity relationship diagram (textual)

```
principals 1:N users (human)
principals 1:N service_principals (machine)
principals 1:N system_principals (system)
principals 1:N audit_events (actor)

users 1:N user_roles N:1 roles
users 1:N project_members N:1 projects
users 1:N tasks (creator)
users 1:N approvals (approver)
users 1:N owned_projects (owner)

service_principals 1:N agent_assignments

roles 1:N user_roles
roles 1:N project_members

projects 1:N project_members
projects 1:N repositories
projects 1:N project_documents
projects 1:N tasks
projects 1:N budgets
projects 1:N audit_events

tasks 1:N acceptance_criteria
tasks 1:N workflow_runs
tasks 1:N artifacts
tasks 1:N reviews
tasks 1:N test_runs
tasks 1:N approvals
tasks 1:N usage_records

artifacts 1:N artifact_versions
artifacts 1:N reviews
artifacts 1:N test_runs
artifacts 1:N approvals

artifact_versions 1:N reviews
artifact_versions 1:N test_runs
artifact_versions 1:N approvals

reviews 1:N review_findings

workflow_runs 1:N workflow_events
workflow_runs 1:N agent_assignments

agent_assignments 1:N agent_sessions
agent_sessions 1:N tool_invocations

providers 1:N models
providers 1:N provider_connections
providers 1:N usage_records
providers 1:N budgets

models 1:N usage_records

budgets 1:N budget_reservations

tool_definitions 1:N tool_invocations
```

## Schema corrections (v1.3)

| # | Defect | Correction |
|---|---|---|
| S1 | `Project` had `@@index([deletedAt])` but no `deletedAt` field | Added `deletedAt DateTime?` to `Project` |
| S2 | `Project.owner` relation lacked a name and inverse on `User` | Added named relation `ProjectOwner`; added `ownedProjects Project[] @relation("ProjectOwner")` to `User` |
| S3 | `UserRole.role` → `Role.userRoles` inverse present | Verified consistent via explicit `UserRoles`/`RoleUserRoles` relation names |
| S4 | `User.agentAssignments` inverse present but `AgentAssignment.agent` relation missing | Removed `User.agentAssignments`; agents are now `ServicePrincipal` → `AgentAssignment.servicePrincipalId` → `ServicePrincipal` |
| S5 | `Project.budgets` / `Provider.budgets` inverses missing on `Budget` | Added `project` and `provider` optional relations to `Budget` |
| S6 | `AuditEvent.actorId` required a `User` but `actorType` allowed service_agent/model/system | Replaced with mandatory `AuditEvent.principalId` → `Principal`; `actorType` ∈ {HUMAN, SERVICE, SYSTEM} |
| S7 | `UsageRecord` missing `task`/`provider`/`model` relations | Added `task`, `provider`, `model` optional relations to `UsageRecord`; added indexes |
| S8 | `WorkflowEvent` missing index on `actorId` | `WorkflowEvent.principalId` is a mandatory FK to `Principal`; indexed |
| S9 | `BudgetReservation` missing index on `taskId` | Added `@@index([taskId])` |
| S10 | `UserRole` missing index on `roleId` | Added `@@index([roleId])` |
| S11 | `ProjectMember.role` missing explicit inverse on `Role` | Added `projectMembers ProjectMember[] @relation("ProjectMemberRoles")` to `Role` |
| S12 | `enum Role` name collided with `model Role` | Removed `enum Role`; role values stored in `Role.name` |
| S13 | `WorkflowRun.state` free-form `String`; workflow `PAUSED`/`RESUMED` states do not belong in `TaskState` enum | Kept `TaskState` enum as task lifecycle states only; workflow states in `WorkflowRun.state` |
| S14 | No first-class principal registry; nullable polymorphic `actorId` | Added `Principal`, `ServicePrincipal`, `SystemPrincipal` models with mandatory FK references from `AuditEvent`, `WorkflowEvent`, `AgentAssignment` |

## Validation result

| Item | Result |
|---|---|
| Validation command | `DATABASE_URL="postgresql://user:pass@localhost:5432/db?schema=public" npx --yes prisma@5 validate --schema docs/architecture-pack/schema.prisma` |
| Prisma version | 5.22.0 |
| Exact file validated | `docs/architecture-pack/schema.prisma` (committed to this branch) |
| Result | **PASS** — "The schema is valid 🚀" |
| Limitations | Validation is against schema syntax/relations only, not a live database, so runtime cardinality and RLS policies are not exercised. `prisma format` requires the schema in the default `prisma/` location and was not run against this docs-located file. |

## Migration and indexing notes

- Initial migration `20260101000000_initial_schema` creates all tables above, including `principals`, `users`, `service_principals`, and `system_principals`.
- Subsequent migrations are additive only; no destructive column drops without an ADR.
- Row-level security (RLS) policies on PostgreSQL are recommended as a defense-in-depth layer for `project_id` isolation; service-layer enforcement is required.
- Soft-delete filter: every read query must add `deletedAt IS NULL` (applied via Prisma middleware or repository layer).
- `AuditEvent`, `WorkflowEvent`, `UsageRecord`, `BillingRecord`, `SideEffectLedger` have no `updatedAt` and are never updated after insert.
- Logical pointers (`Artifact.currentVersionId`, `ArtifactVersion.supersededById`) are intentionally not Prisma relations to avoid self-referential complexity; they are maintained by application logic and validated by content hash.
- A migration-level CHECK constraint should require `AuditEvent.principalId` to reference an existing `Principal` row and `AuditEvent.principalType` to match `Principal.type`; Prisma schema language does not express cross-table CHECK constraints directly.

## Resolved consistency items

- **C1 (LangGraph vs PostgreSQL authority):** `WorkflowRun.state` mirrors `Task.state`; `Task.state` is the system of record. LangGraph `checkpointRef` is an execution cache. On every interrupt/resume, the worker reconciles the checkpoint to `Task.state` within the same transaction as the outbox event.
