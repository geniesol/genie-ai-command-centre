# Detailed API Specification

**Project:** Genie AI Command Centre (GACC)  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Base path:** `/api/v1`  
**Format:** JSON  
**Auth:** Bearer JWT (Cognito) + server-side role/project authorisation  
**Idempotency:** `Idempotency-Key` header on all state-changing operations  
**Correlation:** `X-Correlation-ID` header (generated server-side if absent)  
**Errors:** structured `Error` object (see below)

This specification resolves missing specification M2 in the consistency review. It is proposed as the OpenAPI source of truth; route handlers, contract tests and client code are generated from it.

## Conventions

All timestamps are ISO-8601 UTC. Decimal monetary values are strings to avoid floating-point loss. UUIDs are lowercase. Pagination uses `cursor` (opaque) or `page`/`pageSize`; default `pageSize` 20, max 100.

### Common headers

| Header | Required | Description |
|---|---|---|
| `Authorization: Bearer <jwt>` | Yes (all routes) | Cognito user pool **access token** (`token_use = "access"`), not the ID token. ID tokens are for authentication/session; access tokens authorise API calls. |
| `Idempotency-Key: <uuid>` | Yes (POST/PATCH/PUT/DELETE) | Client-generated idempotency key |
| `X-Correlation-ID: <uuid>` | No | Echoed in response and audit events |
| `X-Idempotency-Key` | alias for `Idempotency-Key` | supported for compatibility |

### Cognito token validation (server-side)

Every request validates the bearer access token against Amazon Cognito, per the official AWS documentation
(https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html
and
https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html):

1. **Signature:** verify the JWT signature using the Cognito user pool JWKS endpoint
   (`https://cognito-idp.{region}.amazonaws.com/{userPoolId}/.well-known/jwks.json`), matching the `kid`
   in the JWT header.
2. **Issuer (`iss`):** must equal `https://cognito-idp.{region}.amazonaws.com/{userPoolId}`.
3. **Token use (`token_use`):** must equal `access` for API authorisation. ID tokens (`token_use = "id"`)
   are rejected for API calls.
4. **Audience (`aud`):** required **only** when resource-server (custom scope) binding is configured. When a resource server is configured, `aud` (or the custom scope audience) must match the expected resource-server identifier. In the standard non-resource-bound configuration, `aud` may be absent.
5. **Client ID (`client_id`):** must exactly match the configured app client ID. Required for every user-pool access token.
6. **Expiry (`exp`):** token must not be expired.
7. **Subject (`sub`):** maps to `User.cognitoSub` and establishes the authenticated identity.
8. **Clock tolerance:** allow small skew for `exp`/`iat` validation.
9. **Token revocation and session invalidation:** a revoked Cognito token **can still pass ordinary offline JWT
   signature and expiry checks**. Offline validation alone does **not** detect revocation. The application must
   maintain an explicit session-revocation strategy:
   - **Session registry:** on successful login, the application records the token's `jti` (individual token
     identifier) and, where available, `origin_jti` (refresh-token family) in an application-side session store
     keyed by `sub`, with the token's `exp` as the expiry.
   - **Revocation events:** on sign-out, password change, account suspension, or suspected compromise, the
     application revokes the session via Cognito's session-revocation operation and marks the `jti`/`origin_jti`
     as revoked in the session store.
   - **Revocation check:** on every API request, after offline JWT validation passes, the application checks the
     session store. If the token's `jti` or its refresh-token family `origin_jti` is revoked, the request is
     rejected with 401.
   - **Cache invalidation:** the session store must invalidate entries no later than the token's `exp`. The
     maximum acceptable revocation delay is bounded by the cache TTL; configure the TTL so that revocation is
     enforced within the organisation's required window (recommended ≤ 5 minutes).
   - **Machine-to-machine tokens:** service-principal tokens that do not carry the same claims as user access
     tokens are validated against their own issuer/audience/expiry and matched against a separate
     service-principal registry; they are not subject to Cognito user-pool revocation but are subject to
     service-principal status (ACTIVE/REVOKED) in the `ServicePrincipal` table.
   No Cognito introspection endpoint is invented or relied upon; revocation is enforced through the
   application-side session registry combined with Cognito session-revocation operations.

Required scopes and authorisation claims: the access token's `scope` claim (when scopes are requested) is
checked against the scopes required by the route; missing required scope → 403. Role and project
authorisation are then enforced server-side from `UserRole`, `ProjectMember`, and the permission model
(`05-agent-tool-permission-model.md`). Frontend may not decide authorisation by hiding buttons.

Intended API authentication library: AWS's recommended **`aws-jwt-verify`** for Node.js Cognito JWT
validation. `fastify-jwt` alone is not a Cognito-specific verifier and must not be used as the sole token
validator. The library must verify the JWT signature against the JWKS endpoint and expose the claims
(`sub`, `token_use`, `exp`, `client_id`, `scope`) for the checks above.


### Common error object

```json
{
  "error": {
    "code": "validation_error | not_found | unauthenticated | unauthorized | conflict | rate_limited | budget_exceeded | provider_error | internal",
    "message": "human-readable description",
    "correlationId": "uuid",
    "details": [ { "field": "...", "issue": "..." } ]
  }
}
```

### HTTP status mapping

- 200 OK — successful GET/PATCH/PUT
- 201 Created — successful POST (resource created)
- 204 No Content — successful DELETE
- 400 Bad Request — validation error
- 401 Unauthenticated — missing/invalid token
- 403 Unauthorized — insufficient role/project membership
- 404 Not Found
- 409 Conflict — idempotency key reuse with different payload, state transition invalid
- 429 Rate Limited
- 502/503 Provider or dependency error
- 500 Internal

## Route index

| Area | Routes |
|---|---|
| Projects | `GET/POST /projects`, `GET/PATCH /projects/:id`, `POST /projects/:id/members`, `GET /projects/:id/repositories`, `GET /projects/:id/members` |
| Tasks | `GET/POST /projects/:id/tasks`, `GET/PATCH /tasks/:id`, `POST /tasks/:id/execute`, `POST /tasks/:id/cancel`, `POST /tasks/:id/revise`, `GET /tasks/:id/history` |
| Artifacts | `POST /tasks/:id/artifacts`, `GET /artifacts/:id`, `GET /artifacts/:id/versions`, `GET /artifacts/:id/versions/:versionId/content` (signed URL redirect) |
| Reviews | `GET/POST /tasks/:id/reviews`, `GET /reviews/:id` |
| Test runs | `GET /tasks/:id/test-runs`, `POST /tasks/:id/test-runs`, `GET /test-runs/:id` |
| Approvals | `GET /approvals/pending`, `POST /approvals/:id/decision`, `GET /approvals/:id` |
| Models/providers | `GET /models`, `GET /providers`, `GET /routing/candidates` |
| Workflow | `GET /workflows/:id`, `GET /workflows/:id/events`, `POST /workflows/:id/pause`, `POST /workflows/:id/resume`, `POST /workflows/:id/cancel` |
| Budgets/costs | `GET /budgets`, `POST /admin/budgets`, `GET /costs/summary`, `GET /costs/projects/:id`, `GET /costs/providers` |
| Admin | `POST /admin/providers`, `PATCH /admin/models/:id`, `POST /admin/models/:id/benchmark` |
| Health | `GET /health`, `GET /health/ready`, `GET /health/live` |

## Schemas and per-route contracts

### Common response envelopes

Single resource:

```json
{
  "data": { ... },
  "correlationId": "uuid"
}
```

List (paginated):

```json
{
  "data": [ ... ],
  "page": 1,
  "pageSize": 20,
  "total": 100,
  "hasMore": true,
  "correlationId": "uuid"
}
```

Error (structured):

```json
{
  "error": {
    "code": "validation_error | not_found | unauthenticated | unauthorized | conflict | rate_limited | budget_exceeded | provider_error | internal",
    "message": "human-readable description",
    "correlationId": "uuid",
    "details": [ { "field": "...", "issue": "..." } ]
  }
}
```

### Projects

#### GET /projects — list projects

- **Auth:** Bearer Cognito access token required.
- **Authorisation:** returns only projects where the caller is a member (or Owner/Administrator globally).
- **Query:** `page` (int, ≥1), `pageSize` (int, 1–100, default 20), `status` (optional), `classification` (optional).
- **Response (200):** paginated list of `Project` objects.
- **Idempotency:** not required (read-only).
- **Rate limit:** standard read rate limit.
- **Audit:** none (read-only).
- **Correlation ID:** echoed.

`Project` object:

```json
{
  "id": "uuid",
  "name": "string",
  "slug": "string",
  "description": "string | null",
  "ownerId": "uuid",
  "classification": "INTERNAL | CONFIDENTIAL | RESTRICTED",
  "status": "active | archived",
  "timeZone": "string",
  "repositoryAllowlist": ["string"],
  "dataRetentionPolicy": { "json" } | null,
  "budgetPolicy": { "json" } | null,
  "createdAt": "ISO-8601",
  "updatedAt": "ISO-8601",
  "archivedAt": "ISO-8601 | null"
}
```

#### POST /projects — create project

- **Auth:** Bearer Cognito access token required.
- **Authorisation:** Owner or Administrator.
- **Request:**

```json
{
  "name": "string (required, 1..200)",
  "slug": "string (required, unique, slug format)",
  "description": "string | null",
  "ownerId": "uuid (required; immutable after create)",
  "classification": "INTERNAL | CONFIDENTIAL | RESTRICTED (default INTERNAL)",
  "timeZone": "string (default UTC)",
  "repositoryAllowlist": ["string"] (default []),
  "dataRetentionPolicy": { "json" } | null,
  "budgetPolicy": { "json" } | null
}
```

- **Response (201):** `Project` object.
- **Validation:** `slug` unique; `ownerId` must reference an active `User` with `Owner` role; classification must be a valid `DataClassification`.
- **Idempotency:** `Idempotency-Key` required; reuse with same key returns the existing project (200), reuse with different payload returns 409.
- **Rate limit:** sensitive write — stricter limit.
- **Audit:** `project.created` with actor, project ID, correlation ID.
- **Correlation ID:** echoed and recorded in audit.

#### GET /projects/:id — get project

- **Auth:** required.
- **Authorisation:** caller must be a project member (or Owner/Administrator).
- **Response (200):** `Project` object. (404 if not found or not authorised — no existence leakage.)
- **Idempotency:** not required.
- **Audit:** none.

#### PATCH /projects/:id — update project

- **Auth:** required.
- **Authorisation:** Owner or Administrator (or project Owner for own project fields).
- **Request:** subset of create fields; `ownerId` and `slug` immutable after create.
- **Response (200):** updated `Project` object. (404 if not found or not authorised.)
- **Idempotency:** `Idempotency-Key` required.
- **Audit:** `project.updated` with changed fields.

#### POST /projects/:id/members — add project member

- **Auth:** required.
- **Authorisation:** Owner or Administrator; Project Manager may add members to own project.
- **Request:**

```json
{
  "userId": "uuid (required)",
  "roleId": "uuid (required)"
}
```

- **Response (201):** `ProjectMember` object.
- **Validation:** `userId` references active `User`; `roleId` references active `Role`; membership unique per (`projectId`, `userId`).
- **Idempotency:** `Idempotency-Key` required.
- **Audit:** `project.member.added`.

#### GET /projects/:id/members — list project members

- **Auth:** required.
- **Authorisation:** project member.
- **Response (200):** paginated list of `ProjectMember` objects (with user and role details).

#### POST /projects/:id/repositories — link authorised repository

- **Auth:** required.
- **Authorisation:** Owner or Administrator.
- **Request:**

```json
{
  "externalId": "string (required, GitHub repository id)",
  "fullName": "string (required, owner/repo)",
  "provider": "string (default github)",
  "allowlistedOps": ["string"] (default ["read", "pull_request"])
}
```

- **Response (201):** `Repository` object.
- **Validation:** (`projectId`, `externalId`) unique; `webhookSecretRef` stored as Secrets Manager reference only.
- **Idempotency:** `Idempotency-Key` required.
- **Audit:** `project.repository.linked`.

### Tasks

#### GET /projects/:id/tasks — list project tasks

- **Auth:** required.
- **Authorisation:** project member.
- **Query:** `page`, `pageSize`, `state` (optional), `riskClass` (optional), `creatorId` (optional).
- **Response (200):** paginated list of `Task` objects.
- **Audit:** none.

#### POST /projects/:id/tasks — create task

- **Auth:** required.
- **Authorisation:** Owner, Administrator, Project Manager, Developer (project-scoped).
- **Request:**

```json
{
  "title": "string (required, 1..300)",
  "objective": "string (required)",
  "description": "string | null",
  "scope": "string | null",
  "constraints": "string | null",
  "acceptanceCriteria": [
    { "requirement": "string", "verificationMethod": "test|review|evidence|manual", "mandatory": true }
  ],
  "riskClass": "LOW | MEDIUM | HIGH | CRITICAL (default MEDIUM)",
  "dataClassification": "INTERNAL | CONFIDENTIAL | RESTRICTED (default INTERNAL)",
  "preferredModelId": "uuid | null",
  "budget": "decimal string | null",
  "budgetCurrency": "string (default INR)",
  "deadline": "ISO-8601 | null",
  "linkedRepositoryId": "uuid | null",
  "idempotencyKey": "uuid (required)"
}
```

- **Response (201):** `Task` object with `state: DRAFT`.
- **Validation:** idempotency key unique; budget within project cap if set; risk class valid; acceptance criteria non-empty for HIGH/CRITICAL risk.
- **Idempotency:** `Idempotency-Key` required; duplicate key with same payload returns existing task (200).
- **Rate limit:** sensitive write.
- **Audit:** `task.created`.
- **Correlation ID:** echoed and recorded.

#### GET /tasks/:id — get task

- **Auth:** required.
- **Authorisation:** caller must be member of the task's project.
- **Response (200):** `Task` object including acceptance criteria, linked artifact, linked repository.
- **Audit:** none.

#### PATCH /tasks/:id — update task

- **Auth:** required.
- **Authorisation:** Owner/Administrator; Project Manager may update own project tasks; Developer may update assigned tasks before execution (state DRAFT/READY only).
- **Request:** subset of create fields; `idempotencyKey` not updatable.
- **Response (200):** updated `Task` object.
- **Validation:** cannot update after `RUNNING`; `state` transitions only via execute/cancel/revise endpoints.
- **Idempotency:** `Idempotency-Key` required.
- **Audit:** `task.updated`.

#### POST /tasks/:id/execute — queue task for execution

- **Auth:** required.
- **Authorisation:** Owner/Administrator/Project Manager/Developer (assigned task).
- **Validation:** task must be in `READY`; membership, policy, budget preflight (CostGuard); idempotency key uniqueness.
- **Response (202):** `{ "workflowRunId": "uuid", "state": "QUEUED" }`.
- **Transition:** `READY → QUEUED`.
- **Idempotency:** `Idempotency-Key` required.
- **Rate limit:** sensitive write.
- **Audit:** `task.executing` / `workflow.run.created`.

#### POST /tasks/:id/cancel — cancel task

- **Auth:** required.
- **Authorisation:** Owner/Administrator/Project Manager; cancellation allowed in pre-COMPLETE states.
- **Response (200):** `{ "id": "uuid", "state": "CANCELLED" }`.
- **Transition:** any pre-COMPLETE → `CANCELLED`.
- **Idempotency:** `Idempotency-Key` required.
- **Audit:** `task.cancelled`.

#### POST /tasks/:id/revise — revise task (return to DRAFT)

- **Auth:** required.
- **Authorisation:** task creator / Owner/Administrator.
- **Validation:** allowed from REJECTED, FAILED, TIMED_OUT, BUDGET_BLOCKED.
- **Response (200):** `{ "id": "uuid", "state": "DRAFT" }`.
- **Idempotency:** `Idempotency-Key` required (new key for new revision).
- **Audit:** `task.revised`.

#### GET /tasks/:id/history — task history

- **Auth:** required.
- **Authorisation:** project member.
- **Response (200):** ordered list of state transitions with actor, timestamp, correlation ID.
- **Audit:** none.

### Artifacts

#### POST /tasks/:id/artifacts — create artifact

- **Auth:** required.
- **Authorisation:** Maker (agent) or project member with create permission.
- **Request:**

```json
{
  "type": "CODE | DOCUMENT | ARCHITECTURE | REPORT | CONFIG",
  "classification": "INTERNAL | CONFIDENTIAL | RESTRICTED",
  "contentHash": "string (sha256)",
  "objectKey": "string (S3 key)",
  "sizeBytes": "int | null",
  "contentType": "string | null"
}
```

- **Response (201):** `Artifact` object with `version: 1`.
- **Validation:** `contentHash` matches stored content; classification permitted for project; file-type and malware-scan gates passed before storage.
- **Idempotency:** `Idempotency-Key` required.
- **Audit:** `artifact.created`.

#### GET /artifacts/:id — get artifact metadata

- **Auth:** required.
- **Authorisation:** project member of the artifact's task.
- **Response (200):** `Artifact` object (metadata only, no content).
- **Audit:** none.

#### GET /artifacts/:id/versions — list artifact versions

- **Auth:** required.
- **Authorisation:** project member.
- **Response (200):** paginated list of `ArtifactVersion` objects.

#### GET /artifacts/:id/versions/:versionId/content — get artifact content

- **Auth:** required.
- **Authorisation:** project member.
- **Response (302):** short-lived signed S3 URL (30-second expiry), or JSON `{ "url": "...", "expiresAt": "ISO-8601" }`.
- **Authorisation:** project-level authorisation checked before URL issuance; no permanent public links.
- **Audit:** `artifact.content.accessed`.

### Reviews

#### GET /tasks/:id/reviews — list reviews

- **Auth:** required.
- **Authorisation:** project member.
- **Response (200):** paginated list of `Review` objects.

#### POST /tasks/:id/reviews — create review

- **Auth:** required.
- **Authorisation:** Reviewer or Checker (agent) role.
- **Request:**

```json
{
  "artifactId": "uuid (required)",
  "artifactVersionId": "uuid (required)",
  "verdict": "PASS | FAIL | CONDITIONAL | ESCALATE",
  "findingsRef": "string (required)",
  "policyVersion": "string (required)",
  "evidenceAdequate": "boolean (required)"
}
```

- **Response (201):** `Review` object.
- **Validation:** reviewer must be independent of the Maker (different identity); findings must cite evidence; missing mandatory evidence ⇒ CONDITIONAL or FAIL, never PASS.
- **Idempotency:** `Idempotency-Key` required.
- **Audit:** `review.created`.
- **Agreement:** a changed `contentHash` invalidates prior reviews; new review required.

#### GET /reviews/:id — get review

- **Auth:** required.
- **Authorisation:** project member.
- **Response (200):** `Review` object.

### Test runs

#### GET /tasks/:id/test-runs — list test runs

- **Auth:** required.
- **Authorisation:** project member.
- **Response (200):** paginated list of `TestRun` objects.

#### POST /tasks/:id/test-runs — create test run

- **Auth:** required.
- **Authorisation:** Tester (agent) or project member.
- **Request:**

```json
{
  "artifactId": "uuid (required)",
  "artifactVersionId": "uuid (required)",
  "suite": "unit | integration | security | browser | dependency",
  "result": "pass | fail | skipped",
  "evidenceRef": "string (required)"
}
```

- **Response (201):** `TestRun` object.
- **Audit:** `test.run.created`.

#### GET /test-runs/:id — get test run

- **Auth:** required.
- **Authorisation:** project member.
- **Response (200):** `TestRun` object.

### Approvals

#### GET /approvals/pending — list pending approvals

- **Auth:** required.
- **Authorisation:** Owner/Administrator; project-scoped for project roles.
- **Query:** `page`, `pageSize`, `riskClass`, `projectId`.
- **Response (200):** paginated list of `Approval` objects with `decision: PENDING`.
- **Audit:** none.

#### POST /approvals/:id/decision — decide approval

- **Auth:** required.
- **Authorisation:** Owner or Administrator only (human approver); not the Maker or Checker identity.
- **Request:**

```json
{
  "decision": "APPROVED | REVOKED",
  "comment": "string | null"
}
```

- **Response (200):** updated `Approval` object.
- **Validation:** approval must be `PENDING`, not expired (`expiresAt` in future), bound to current `artifactHash`/`action`/`target`; material artifact change → 409; expired → 409.
- **Idempotency:** `Idempotency-Key` required; replaying a decision on an already-decided approval returns the existing decision (200).
- **Audit:** `approval.decided` with approver, decision, artifact hash, expiresAt.

#### GET /approvals/:id — get approval

- **Auth:** required.
- **Authorisation:** project member.
- **Response (200):** `Approval` object.

### Models / providers

#### GET /models — list models

- **Auth:** required.
- **Authorisation:** authenticated user.
- **Response (200):** paginated list of `Model` objects (approved models only).

#### GET /providers — list providers

- **Auth:** required.
- **Authorisation:** authenticated user.
- **Response (200):** paginated list of `Provider` objects (no credentials).

#### GET /routing/candidates — candidate models for a task

- **Auth:** required.
- **Authorisation:** project member.
- **Query:** `taskId`, `riskClass`, `dataClassification`, `capabilities`.
- **Response (200):** list of eligible models with routing reason and estimated cost.
- **Audit:** `model.selected` recorded when a selection is made.

### Workflow

#### GET /workflows/:id — get workflow run

- **Auth:** required.
- **Authorisation:** project member of the workflow's task.
- **Response (200):** `WorkflowRun` object.

#### GET /workflows/:id/events — list workflow events

- **Auth:** required.
- **Authorisation:** project member.
- **Response (200):** paginated list of `WorkflowEvent` objects.

#### POST /workflows/:id/pause — pause workflow

- **Auth:** required.
- **Authorisation:** Owner/Administrator/Project Manager.
- **Response (200):** `{ "id": "uuid", "state": "PAUSED" }`.
- **Audit:** `workflow.paused`.

#### POST /workflows/:id/resume — resume workflow

- **Auth:** required.
- **Authorisation:** Owner/Administrator/Project Manager.
- **Response (200):** `{ "id": "uuid", "state": "RESUMED" }`.
- **Audit:** `workflow.resumed`.

#### POST /workflows/:id/cancel — cancel workflow

- **Auth:** required.
- **Authorisation:** Owner/Administrator/Project Manager.
- **Response (200):** `{ "id": "uuid", "state": "CANCELLED" }`.
- **Audit:** `workflow.cancelled`.

### Budgets / costs

#### GET /budgets — list budgets

- **Auth:** required.
- **Authorisation:** Owner/Administrator (system); Project Manager (project-scoped).
- **Response (200):** paginated list of `Budget` objects.

#### POST /admin/budgets — create budget

- **Auth:** required.
- **Authorisation:** Administrator.
- **Request:**

```json
{
  "projectId": "uuid | null",
  "providerId": "uuid | null",
  "scope": "task | project | provider | daily | monthly",
  "limit": "decimal string",
  "currency": "string (default INR)",
  "period": "task_lifetime | daily | monthly"
}
```

- **Response (201):** `Budget` object.
- **Audit:** `budget.created`.

#### GET /costs/summary — cost summary

- **Auth:** required.
- **Authorisation:** Owner/Administrator (system); project-scoped for project roles.
- **Response (200):** aggregated cost by ledger (fixed subscription, native-client telemetry, metered API, invoices, task-level allocations).
- **Note:** estimates are never labelled as actual; unknown amounts labelled `unknown`.

#### GET /costs/projects/:id — project costs

- **Auth:** required.
- **Authorisation:** project member.
- **Response (200):** project-level cost breakdown.

#### GET /costs/providers — provider costs

- **Auth:** required.
- **Authorisation:** Owner/Administrator.
- **Response (200):** provider-level cost breakdown.

### Admin

#### POST /admin/providers — register provider

- **Auth:** required.
- **Authorisation:** Administrator.
- **Request:** provider configuration per `06-provider-integration-contracts.md` register fields.
- **Audit:** `provider.registered`.

#### PATCH /admin/models/:id — update model

- **Auth:** required.
- **Authorisation:** Administrator.
- **Audit:** `model.updated`.

#### POST /admin/models/:id/benchmark — record benchmark

- **Auth:** required.
- **Authorisation:** Administrator.
- **Audit:** `model.benchmark.recorded`.

### Health

#### GET /health — overall health

- **Auth:** none.
- **Response (200):** `{ "status": "ok" }`.

#### GET /health/ready — readiness

- **Auth:** none.
- **Response (200):** dependency checks (database, S3, SQS, LiteLLM).

#### GET /health/live — liveness

- **Auth:** none.
- **Response (200):** `{ "status": "alive" }`.

## OpenAPI specification

This document is the design source for the machine-readable OpenAPI contract. The file `openapi/openapi.yaml` must be generated from this specification and reviewed before any route handler is implemented (blueprint Part D1). Until `openapi/openapi.yaml` exists and is reviewed, this document remains the authoritative contract.

## Agreement checks

- Cognito access token (`token_use = "access"`) used for API authorisation; ID tokens rejected.
- All state-changing routes require `Idempotency-Key`.
- All mutation routes record audit events with actor, project, correlation ID.
- Rate limits flagged on sensitive writes (project/task creation, approval decisions, deployments).
- Pagination (`page`/`pageSize`, max 100) on all list routes.
- 404 used for both not-found and not-authorised to avoid existence leakage.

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

No failure or timeout state transitions directly to APPROVED. Only an explicitly APPROVED task may advance to IMPLEMENTATION_PENDING. A REJECTED or ESCALATED task must never proceed to IMPLEMENTATION_PENDING. `Idempotency-Key` prevents duplicate submissions.

**Arbitrator authority:** An AI Arbitrator may analyse disagreements, compare evidence, recommend a resolution, explain why Maker and Checker disagree, or escalate to a human. It may NOT approve, reject, exercise `approval.decide`, impersonate an approver, or bypass a required approval. Only authorised human Owner/Administrator identities may execute `approval.decide`.

## State definitions

| State | Meaning | Terminal? | Resumable? |
|---|---|---|---|
| DRAFT | Task being defined; not yet submitted | No | Yes |
| READY | Accepted criteria, budget and risk class set; queued for execution | No | Yes |
| QUEUED | Accepted into workflow queue; awaiting worker | No | Yes |
| RUNNING | Maker executing; artifact being produced | No | Yes |
| REVIEW_PENDING | Artifact submitted; awaiting independent Checker review | No | Yes |
| EVIDENCE_PENDING | Checker verdict PASS; deterministic evidence checks running | No | Yes |
| DECISION_PENDING | Evidence complete; awaiting human approval/rejection/escalation | No | Yes |
| APPROVED | Human approval (Owner/Administrator) bound to artifact hash/action; eligible for implementation | No | Yes → IMPLEMENTATION_PENDING or CANCELLED |
| REJECTED | Checker or human rejected; artifact must be revised or cancelled | No | Yes → DRAFT (revise) or CANCELLED |
| ESCALATED | Material disagreement; awaiting human decision. Arbitrator may recommend but NOT approve/reject | No | Yes → APPROVED (human only) or REJECTED (human only) or CANCELLED |
| IMPLEMENTATION_PENDING | Approved task awaiting GitHub PR / implementation | No | Yes → COMPLETE or CANCELLED |
| REVIEW_PENDING | Artifact submitted; awaiting independent Checker review. If returned from expired approval (Case B), prior checker evidence is historical only and a fresh review + human approval are required before implementation. | No | Yes |
| DECISION_PENDING | Evidence complete; awaiting human approval/rejection/escalation. If returned from expired approval request (Case A), task remains pending awaiting a new approval request. | No | Yes |
| COMPLETE | Implementation finished and closed | Yes | No |
| FAILED | Execution or worker failed | No | Yes → DRAFT (revise) or CANCELLED |
| CANCELLED | Task cancelled by authorised actor | Yes | No |
| TIMED_OUT | Workflow or approval expired without decision | No | Yes → DRAFT (revise) or CANCELLED |
| BUDGET_BLOCKED | Budget cap exhausted mid-execution | No | Yes → READY (budget adjusted) or DRAFT (revise) |
| PROVIDER_BLOCKED | Provider outage during execution | No | Yes → QUEUED (provider recovered) or READY |

## Permitted transitions, actor and required validation

| From → To | Authorised actor | Required validation / evidence |
|---|---|---|
| DRAFT → READY | Task creator / project manager | Objective, acceptance criteria, budget, risk class, data classification, idempotency key present; project membership checked |
| READY → QUEUED | System (execute endpoint) | Membership, policy, budget preflight (CostGuard); idempotency key uniqueness |
| QUEUED → RUNNING | Workflow worker | Agent assigned; router model selected; budget reserved |
| RUNNING → REVIEW_PENDING | Maker | Immutable artifact created with content hash; version recorded |
| REVIEW_PENDING → EVIDENCE_PENDING | Checker | Review verdict PASS or CONDITIONAL with evidence adequate; findings reference requirements/files/tests |
| REVIEW_PENDING → REJECTED | Checker | Review verdict FAIL; rejection reason recorded; artifact not approved |
| REVIEW_PENDING → ESCALATED | Checker | Review verdict ESCALATE (material disagreement); escalation reason recorded |
| EVIDENCE_PENDING → DECISION_PENDING | Evidence engine | All mandatory deterministic checks passed; evidence references recorded |
| DECISION_PENDING → APPROVED | Authorised human approver (Owner/Administrator) only | Approval bound to artifact hash, action, target, scope, risk, expiry; policy version recorded. Arbitrator may recommend but may not exercise `approval.decide`. |
| DECISION_PENDING → ESCALATED | Authorised human approver or agent Arbitrator | Escalation reason recorded. Arbitrator recommendation is not a decision. |
| APPROVAL expiry (Case A — request expires before decision) → DECISION_PENDING | System | Approval request not decided before `expiresAt`; request transitions to revoked/invalid; task remains in DECISION_PENDING awaiting a new request; `WorkflowEvent` and `AuditEvent` recorded; no implicit approval. |
| APPROVAL expiry (Case B — granted approval expires before execution) → REVIEW_PENDING | System | Granted approval expires before the approved action executes; approval transitions to revoked/invalid; task returns to REVIEW_PENDING; existing checker evidence remains valid but stale; a new review and a new human approval are required before IMPLEMENTATION_PENDING; `WorkflowEvent` and `AuditEvent` recorded. |
| APPROVED → IMPLEMENTATION_PENDING | System / release assistant | Valid unexpired approval exists; artifact hash unchanged. |
| IMPLEMENTATION_PENDING → COMPLETE | Release assistant / system | GitHub PR merged; CI checks pass; artifact marked implemented. |
| REJECTED → DRAFT | Task creator (revise) | New artifact version required; previous rejection findings addressed. |
| ESCALATED → APPROVED | Authorised human approver (Owner/Administrator) only | Arbitrator recommendation recorded but NOT a decision; human Owner/Administrator executes approval; approval bound to artifact. |
| ESCALATED → REJECTED | Authorised human approver (Owner/Administrator) only | Arbitrator recommendation recorded but NOT a decision; human Owner/Administrator executes rejection; rejection reason recorded. |
| BUDGET_BLOCKED → READY | Administrator (budget adjusted) | Budget cap raised; reservation re-checked |
| BUDGET_BLOCKED → DRAFT | Task creator (revise) | Task re-scoped within lower budget |
| PROVIDER_BLOCKED → QUEUED | System (provider recovered) | Provider health check passes; route re-enabled |
| PROVIDER_BLOCKED → READY | System | Provider recovered; task re-queued |
| FAILED → DRAFT | Task creator (revise) | Failure cause recorded; new execution attempt |
| TIMED_OUT → DRAFT | Task creator (revise) | Timeout cause recorded; re-submitted |
| Any pre-COMPLETE → CANCELLED | Owner / administrator / project manager | Cancellation reason recorded; side effects idempotent |

## Terminal states

- `COMPLETE` — implementation finished and closed. Irreversible.
- `CANCELLED` — cancelled by authorised actor. Irreversible.

## Terminal-ish (blocked / resumable) states

`FAILED`, `TIMED_OUT`, `BUDGET_BLOCKED`, `PROVIDER_BLOCKED` are not terminal: they can return to `DRAFT` (via revise), `READY`, or `QUEUED` once the blocking condition is resolved. `REJECTED` can return to `DRAFT` via revision or go to `CANCELLED`.

## Rejection, escalation and expiry

- **Rejection:** a REJECTED task must not advance to IMPLEMENTATION_PENDING. It must be revised (new artifact version, new review) or cancelled.
- **Escalation:** an ESCALATED task awaits human decision. The arbitrator may recommend but NOT approve or reject. Only an authorised human Owner/Administrator may execute `approval.decide` to approve (→ APPROVED) or reject (→ REJECTED). An agent may not escalate its own work to bypass the Checker.
- **Approval expiry (Case A):** if the human approver does not decide an approval request before `expiresAt`, the request transitions to revoked/invalid and the task remains in DECISION_PENDING awaiting a new request. No implicit approval on timeout. A `WorkflowEvent` and `AuditEvent` are recorded.
- **Approval expiry (Case B):** if a granted approval expires before the approved action executes, the approval transitions to revoked/invalid and the task returns to REVIEW_PENDING. Existing checker evidence is retained for historical reference only and is NOT accepted as current approval evidence; a new review and a new human approval are required before IMPLEMENTATION_PENDING. A `WorkflowEvent` and `AuditEvent` are recorded.
- **Artifact change after approval:** a changed `contentHash` invalidates all existing reviews and approvals for that artifact version; a new review and approval are required before IMPLEMENTATION_PENDING.

## Provider and budget failure

- **Budget exhausted mid-execution:** workflow transitions to `BUDGET_BLOCKED` (hard stop, not `FAILED`, not silently continued). Resumable after budget adjustment or re-scope via revise.
- **Provider outage:** workflow transitions to `PROVIDER_BLOCKED`. Resumable after provider recovery and health check.

## Revision and re-execution

`POST /tasks/:id/revise` creates a new task version (or returns the rejected/failed task to `DRAFT`) with a new idempotency key. The new version requires a fresh review and approval before advancing to implementation. Previous artifact versions remain immutable and linked.

## Mermaid state diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> READY : submit (creator/PM)
    READY --> QUEUED : execute (system)
    QUEUED --> RUNNING : dequeue (worker)
    RUNNING --> REVIEW_PENDING : artifact ready (maker)
    RUNNING --> BUDGET_BLOCKED : budget exhausted
    RUNNING --> PROVIDER_BLOCKED : provider outage
    RUNNING --> FAILED : execution failure
    RUNNING --> CANCELLED : cancel
    REVIEW_PENDING --> EVIDENCE_PENDING : verdict PASS (checker)
    REVIEW_PENDING --> ESCALATED : verdict ESCALATE (checker)
    REVIEW_PENDING --> REJECTED : verdict FAIL (checker)
    EVIDENCE_PENDING --> DECISION_PENDING : checks passed (evidence)
    DECISION_PENDING --> APPROVED : human approval
    DECISION_PENDING --> REJECTED : human rejection
    DECISION_PENDING --> ESCALATED : escalate (arbitrator recommends)
    DECISION_PENDING --> CANCELLED : cancel
    DECISION_PENDING --> DECISION_PENDING : approval expired (Case A)
    APPROVED --> REVIEW_PENDING : approval expired (Case B)
    APPROVED --> IMPLEMENTATION_PENDING : approval valid
    IMPLEMENTATION_PENDING --> COMPLETE : PR merged + CI pass
    IMPLEMENTATION_PENDING --> CANCELLED : cancel
    REJECTED --> DRAFT : revise
    REJECTED --> CANCELLED : cancel
    ESCALATED --> APPROVED : human approver decides
    ESCALATED --> REJECTED : human approver decides
    ESCALATED --> CANCELLED : cancel
    BUDGET_BLOCKED --> READY : budget adjusted
    BUDGET_BLOCKED --> DRAFT : revise
    BUDGET_BLOCKED --> CANCELLED : cancel
    PROVIDER_BLOCKED --> QUEUED : provider recovered
    PROVIDER_BLOCKED --> READY : provider recovered
    PROVIDER_BLOCKED --> CANCELLED : cancel
    FAILED --> DRAFT : revise
    FAILED --> CANCELLED : cancel
    TIMED_OUT --> DRAFT : revise
    TIMED_OUT --> CANCELLED : cancel
    DRAFT --> CANCELLED : cancel
    READY --> CANCELLED : cancel
    QUEUED --> CANCELLED : cancel
    EVIDENCE_PENDING --> CANCELLED : cancel
    APPROVED --> CANCELLED : cancel
    REVIEW_PENDING --> CANCELLED : cancel
    COMPLETE --> [*]
    CANCELLED --> [*]
```

## Agreement checks

- Schema enum `TaskState` matches every state above.
- Approval workflow: only `APPROVED` → `IMPLEMENTATION_PENDING`; `REJECTED` and `ESCALATED` never lead to implementation.
- `ACCEPTANCE_CRITERIA.md` release blockers: bypassable approval, unbounded spend and unapproved production changes are prevented by this machine.
- ADR-010 D14/D15/D16/D17 are reflected (budget hard stop → BUDGET_BLOCKED, expiry → REVIEW_PENDING/DECISION_PENDING, Checker independence, artifact immutability).

### Execute

`POST /tasks/:id/execute` — validates membership, policy, budget; transitions `READY -> QUEUED`; enqueues to SQS via transactional outbox. Returns `workflowRunId`.

### Artifact content

`GET /artifacts/:id/versions/:versionId/content` returns a short-lived signed S3 URL (302 redirect or JSON `url` + `expiresAt`). Project-level authorisation checked before issuance.

### Approval decision

`POST /approvals/:id/decision`:

```json
{
  "decision": "APPROVED | REVOKED",
  "comment": "string (optional)"
}
```

Bound to `artifactHash`, `action`, `target`, `scope`, `riskClass`, `approver`, `expiresAt`. Material change to artifact invalidates existing approval; decision on expired approval returns 409.

## Example: create task (request/response)

Request:

```
POST /api/v1/projects/550e8400-e29b-41d4-a716-446655440000/tasks
Idempotency-Key: 6ba7b810-9dad-11d1-80b4-00c04fd430c8
X-Correlation-ID: 6ba7b811-9dad-11d1-80b4-00c04fd430c8
Authorization: Bearer <jwt>

{
  "title": "IICRS website architecture review",
  "objective": "Produce a reviewed architecture baseline for the IICRS website migration.",
  "riskClass": "HIGH",
  "dataClassification": "CONFIDENTIAL",
  "budget": "50.00",
  "budgetCurrency": "INR",
  "acceptanceCriteria": [
    { "requirement": "Multi-model routing documented", "verificationMethod": "review", "mandatory": true },
    { "requirement": "Security controls verified", "verificationMethod": "evidence", "mandatory": true }
  ]
}
```

Response (201):

```json
{
  "id": "a1b2c3d4-...",
  "projectId": "550e8400-...",
  "state": "DRAFT",
  "riskClass": "HIGH",
  "createdAt": "2026-12-17T10:00:00Z"
}
```

## OpenAPI note

This document is the design source; the machine-readable OpenAPI document (`openapi/openapi.yaml`) must be generated and reviewed before any route handler is implemented (blueprint Part D1).
