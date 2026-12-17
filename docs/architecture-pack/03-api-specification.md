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
| `Authorization: Bearer <jwt>` | Yes (all routes) | Cognito ID token |
| `Idempotency-Key: <uuid>` | Yes (POST/PATCH/PUT/DELETE) | Client-generated idempotency key |
| `X-Correlation-ID: <uuid>` | No | Echoed in response and audit events |
| `X-Idempotency-Key` | alias for `Idempotency-Key` | supported for compatibility |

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

## Schemas

### Project

Request (`POST /projects`, `PATCH /projects/:id`):

```json
{
  "name": "string (required, 1..200)",
  "slug": "string (required, unique, slug format)",
  "description": "string (optional)",
  "ownerId": "uuid (required on create; immutable after)",
  "classification": "INTERNAL | CONFIDENTIAL | RESTRICTED (default INTERNAL)",
  "timeZone": "string (default UTC)",
  "repositoryAllowlist": ["string"] (default []),
  "dataRetentionPolicy": { ... } (optional),
  "budgetPolicy": { ... } (optional)
}
```

Response:

```json
{
  "id": "uuid",
  "name": "...",
  "slug": "...",
  "description": "...",
  "ownerId": "uuid",
  "classification": "...",
  "status": "active | archived",
  "timeZone": "...",
  "repositoryAllowlist": ["..."],
  "dataRetentionPolicy": {...},
  "budgetPolicy": {...},
  "createdAt": "...",
  "updatedAt": "...",
  "archivedAt": "..."
}
```

### ProjectMember

Request (`POST /projects/:id/members`):

```json
{
  "userId": "uuid (required)",
  "roleId": "uuid (required)"
}
```

### Task

Request (`POST /projects/:id/tasks`):

```json
{
  "title": "string (required, 1..300)",
  "objective": "string (required)",
  "description": "string (optional)",
  "scope": "string (optional)",
  "constraints": "string (optional)",
  "acceptanceCriteria": [
    { "requirement": "string", "verificationMethod": "test|review|evidence|manual", "mandatory": true }
  ],
  "riskClass": "LOW | MEDIUM | HIGH | CRITICAL (default MEDIUM)",
  "dataClassification": "INTERNAL | CONFIDENTIAL | RESTRICTED (default INTERNAL)",
  "preferredModelId": "uuid (optional)",
  "budget": "decimal string (optional)",
  "budgetCurrency": "string (default INR)",
  "deadline": "ISO-8601 (optional)",
  "linkedRepositoryId": "uuid (optional)",
  "idempotencyKey": "uuid (required)"
}
```

Task state machine (enforced server-side):

```
DRAFT -> READY -> QUEUED -> RUNNING -> REVIEW_PENDING -> EVIDENCE_PENDING -> DECISION_PENDING
DECISION_PENDING -> APPROVED | REJECTED | ESCALATED
APPROVED | REJECTED | ESCALATED -> IMPLEMENTATION_PENDING -> COMPLETE
FAILED | CANCELLED | TIMED_OUT | BUDGET_BLOCKED | PROVIDER_BLOCKED (terminal-ish; can return to DRAFT via revise)
```

No failure/timeout state transitions directly to APPROVED. `Idempotency-Key` prevents duplicate submissions.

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
