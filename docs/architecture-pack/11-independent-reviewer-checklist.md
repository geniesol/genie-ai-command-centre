# Independent Reviewer Checklist

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Branch:** `phase-0/architecture-pack`  
**PR:** #8  
**Reviewer:** _(must be a person other than the author; submit their own review)_  
**Status:** To be completed by independent reviewer

## Purpose

The independent reviewer must verify the Architecture Pack is technically consistent, internally coherent, verifiable, and ready for owner approval before Phase 1 implementation begins. The reviewer's own review must be submitted as a separate review on PR #8. The author's self-review does not count.

## Checklist

### 1. Architecture and module boundaries

- [ ] Modular monolith control plane + isolated workers (ADR-001) is preserved; no microservices introduced without justification.
- [ ] Each module in `04-module-boundaries.md` has a single bounded domain and documented dependencies.
- [ ] No cross-module direct database imports are proposed; modules communicate via exported service functions or control-plane API.
- [ ] Auth module is the gate for all module entrypoints.
- [ ] S3 access is via artifacts module only; workers have no HTTP inbound; no direct production writes by workers.
- [ ] Project folder structure (`04-module-boundaries.md`) is coherent with the module list.

### 2. Schema validity

- [ ] `docs/architecture-pack/schema.prisma` validated with `prisma validate` (PASS, Prisma 5.22.0) against the committed file. Command and result recorded.
- [ ] All relation/inverse-relation defects (S1–S14) corrected and verified.
- [ ] `Project.owner` → `User.ownedProjects` named relation `ProjectOwner` present both sides.
- [ ] Agents are `ServicePrincipal` → `AgentAssignment.servicePrincipalId` → `ServicePrincipal` (not `User`).
- [ ] `Budget` has `project` and `provider` relations back to `Project`/`Provider`.
- [ ] `AuditEvent.principalId` is a mandatory foreign key to `Principal` (not nullable, no anonymous actors).
- [ ] `AuditEvent.principalType` uses `PrincipalType` enum (immutable snapshot matching `Principal.type`).
- [ ] `WorkflowEvent.principalId` is a mandatory foreign key to `Principal`; `WorkflowEvent.principalType` uses `PrincipalType` enum (immutable snapshot matching `Principal.type`).
- [ ] Both `AuditEvent.principalType` and `WorkflowEvent.principalType` are populated from the registered `Principal.type` at event creation and validated to match.
- [ ] Principal subtype exclusivity enforced at migration/database level: exactly one matching subtype row per Principal across User, ServicePrincipal, SystemPrincipal determined by Principal.type; zero subtype rows rejected; more than one rejected.
- [ ] Principal.type is immutable after creation; changing it would invalidate audit identity history.
- [ ] Service-principal status AND principal status both checked before authorising machine operations (revoked/suspended rejected).
- [ ] Historical audit events remain valid and attributable even after the referenced principal is revoked or suspended.
- [ ] Append-only enforcement for AuditEvent and WorkflowEvent: INSERT validated against principal reference and principalType snapshot; UPDATE and DELETE rejected; TRUNCATE prevented for normal application role.
- [ ] Foreign-key enforcement on `principalId` plus trigger-based validation of `principalType` match; cross-table CHECK constraints not used.
- [ ] `UsageRecord` has `task`, `provider`, `model` optional relations.
- [ ] Every project-owned record carries `project_id` or inherits scope through a parent; project-isolation strategy is defensible.
- [ ] Audit/usage/outbox/side-effect ledger models are append-only (no `updatedAt`).
- [ ] Enum `TaskState` matches the corrected state machine exactly.

### 3. API contract consistency

- [ ] Cognito **access token** (`token_use = "access"`) specified for API authorisation; ID tokens explicitly rejected.
- [ ] Token validation covers JWKS signature, issuer, `client_id` (exact match to app client ID), `aud` when resource-server binding is used, expiry, required scopes, subject → `User.cognitoSub`.
- [ ] Revocation handling specified: application-side session registry (`jti`/`origin_jti`), Cognito session-revocation operations, cache TTL and max revocation delay; offline JWT validation alone does NOT detect revocation.
- [ ] Authentication library specified as AWS `aws-jwt-verify`; `fastify-jwt` not used as sole Cognito verifier.
- [ ] All state-changing routes require `Idempotency-Key`.
- [ ] All mutation routes record audit events (principal, project, correlation ID).
- [ ] Rate limits flagged on sensitive writes.
- [ ] Pagination (`page`/`pageSize`, max 100) on all list routes.
- [ ] 404 used for both not-found and not-authorised (no existence leakage).
- [ ] OpenAPI `openapi/openapi.yaml` must be generated and reviewed before route handlers (noted as pending — M2 PARTIAL).
- [ ] Per-route request/response, auth, authorisation, validation, pagination, errors, idempotency, rate limits, audit, correlation ID documented.

### 4. Permission and identity boundaries

- [ ] Human identities (Owner, Administrator, Project Manager, Developer, Reviewer, Read-only) and agent identities (Planner, Researcher, Maker, Checker, Tester, Security Reviewer, Arbitrator, Coding Agent, Release Assistant) are in separate matrices — not mixed.
- [ ] `approval.decide` is not granted to any agent; only Owner/Administrator may decide.
- [ ] No agent may approve its own work or impersonate a human approver.
- [ ] `secret.read` and `secret.write` are not human or agent tools; held exclusively by the Secret Rotation Service principal under rotation-gated human approval.
- [ ] Dedicated service-principal permission matrix present (Secret Rotation Service vs other service principals).
- [ ] Neither Owner nor Administrator may directly read or write secret values using ordinary application permissions.
- [ ] No general-purpose AI agent may receive direct secret access.
- [ ] Maker, Checker, and human approval authority are separated.
- [ ] Tool broker validation checklist (10 steps) is complete.
- [ ] Negative authorisation test cases derived from the canonical rules (including secret.read/write denial tests).
- [ ] Side effects enumerated with idempotency keys in `SideEffectLedger` (including secret.read/secret.write).

### 5. Provider integration compliance

- [ ] All provider rows marked UNVERIFIED where official documentation not confirmed.
- [ ] No integration enabled on assumption; UNVERIFIED integrations kept disabled.
- [ ] Non-negotiable restrictions listed (no cookie scraping, no token reuse, no credential pooling, no subscription→API conversion, no unsupported headless interfaces, supported native clients only, API keys for server-side API).
- [ ] Register fields populated per provider; documentation URLs recorded; "Not yet located" flagged for Antigravity.
- [ ] Provider revalidation before each release requirement stated.

### 6. Data classification and retention

- [ ] Classification enum (`INTERNAL`/`CONFIDENTIAL`/`RESTRICTED`) present in schema and API.
- [ ] Retention periods and deletion behavior NOT yet detailed (M4 PARTIAL) — flagged as outstanding.
- [ ] S3 artifact immutability via versioning + content hash + signed short-expiry URLs (D17).
- [ ] Provider secrets stored as references only (Secrets Manager); no secrets in database.

### 7. Maker–Checker and human approval

- [ ] Checker is a separate LangGraph node with different model alias/prompt version than Maker (D16).
- [ ] Checker receives only original requirements + artifact, not Maker conclusion.
- [ ] Missing mandatory evidence ⇒ CONDITIONAL or FAIL, never PASS.
- [ ] Changed `contentHash` invalidates reviews and approvals; new review required (D17).
- [ ] Human approval (Owner/Administrator only) bound to artifact hash/action/target/scope/risk/approver/expiry (D15).
- [ ] Arbitrator may recommend/escalate but NOT approve, reject, or exercise `approval.decide`.
- [ ] Expiry Case A (request expires before decision): request → revoked/invalid; task stays DECISION_PENDING; no implicit approval.
- [ ] Expiry Case B (granted approval expires before execution): approval → revoked/invalid; task → REVIEW_PENDING; new review + new human approval required.
- [ ] REJECTED/ESCALATED never lead to IMPLEMENTATION_PENDING.
- [ ] Cancellation paths exist for all 15 non-terminal states (DRAFT, READY, QUEUED, RUNNING, REVIEW_PENDING, EVIDENCE_PENDING, DECISION_PENDING, APPROVED, REJECTED, ESCALATED, IMPLEMENTATION_PENDING, FAILED, TIMED_OUT, BUDGET_BLOCKED, PROVIDER_BLOCKED) in the Mermaid diagram.
- [ ] No cancellation path exists from COMPLETE or CANCELLED.

### 8. Reliability and recovery

- [ ] Budget hard stop → BUDGET_BLOCKED (resumable), not FAILED (D14).
- [ ] Provider outage → PROVIDER_BLOCKED (resumable).
- [ ] Transactional outbox + idempotency keys for side effects.
- [ ] SQS + DLQ durable dispatch (ADR-006).
- [ ] RPO ≤15 min, RTO ≤4 hr targets stated (M17 procedure not yet written — NOT ADDRESSED).

### 9. Cost controls

- [ ] Five ledgers defined and never conflated (D18).
- [ ] Estimates never labelled as actual; unknown amounts labelled `unknown`.
- [ ] Reconciliation procedure not yet detailed (M10 PARTIAL).

### 10. Repository security

- [ ] Repository visibility confirmed PUBLIC — must be set to PRIVATE before confidential architecture/cost/security material is committed (owner action; reviewer must not change it themselves).
- [ ] No credentials, real secrets, private customer information, or confidential operational data in the pack.
- [ ] README visibility warning noted.

## Reviewer sign-off (to be completed by the independent reviewer)

| Item | Result |
|---|---|
| Reviewer name / identity | |
| Review date | |
| Review conclusion | APPROVED / APPROVED WITH COMMENTS / REJECTED |
| Comments / required changes | |
| PR #8 review submitted (yes/no) | |

**Decision:** The pack may proceed to owner approval only after this independent review is recorded on PR #8. The author must not self-approve.
