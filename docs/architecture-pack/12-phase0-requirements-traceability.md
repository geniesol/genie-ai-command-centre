# Phase 0 Requirements Traceability Matrix

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Branch:** `phase-0/architecture-pack`  
**Status:** Draft — pending independent review and owner approval  

This matrix is the source-of-truth for Phase 0 closure. Every requirement from the baseline documents, every missing specification (M1–M18), every conflict (C1–C10), and every owner decision (D1–D18, D3b) is tracked here with its implementation status.

Status categories:
- **COMPLETE** — Specification or deliverable exists and its defined checks passed.
- **PARTIAL** — Some requirements covered but evidence or detail missing.
- **NOT ADDRESSED** — Required material is absent.
- **OWNER DECISION PENDING** — Business or architecture choice requires explicit owner approval.
- **EXTERNAL VERIFICATION PENDING** — Official provider, legal, or external evidence unavailable.
- **IMPLEMENTATION PENDING** — Design complete but actual software implementation belongs to a later phase.
- **TEST EXECUTION PENDING** — Test design exists but execution requires a real environment or credentials.
- **BLOCKED** — A specific unresolved dependency prevents completion.
- **DEFERRED** — Explicitly assigned to a later phase with rationale and dependency.

Never mark implementation complete when only a design document exists. Never mark a specification incomplete solely because later-phase application code has not been written. Distinguish specification readiness, implementation readiness and production readiness.

---

## M1–M18 Missing Specifications

| # | Missing Specification | Source | Status | Deliverable | Files Modified/Created | Validation Method | Evidence Location | Outstanding External Dependency | Responsible Party |
|---|---|---|---|---|---|---|---|---|---|
| M1 | Physical database schema / Prisma migrations — table definitions, PK/FK/unique/check constraints, indexes, soft-delete strategy, project-isolation column strategy | DATA_MODEL.md §1–2; SYSTEM_ARCHITECTURE.md §3; blueprint Part E1 | PARTIAL | Canonical Prisma schema with Principal/ServicePrincipal/SystemPrincipal identity registry; subtype-exclusivity trigger design; migration design | `docs/architecture-pack/schema.prisma`, `docs/architecture-pack/02-schema-design.md` | `prisma validate` PASS (Prisma 5.22.0); consistency checks against ADR-010 | `docs/architecture-pack/schema.prisma`, `docs/architecture-pack/02-schema-design.md` | None | Architect |
| M2 | OpenAPI / detailed API contract — request/response schemas, query parameters, pagination shape, error object schema, auth scheme, idempotency header, correlation ID header | blueprint Part D1–D2 | PARTIAL | Machine-readable `openapi/openapi.yaml` covering all documented routes | `docs/architecture-pack/03-api-specification.md` (design source); `openapi/openapi.yaml` (to be created) | OpenAPI 3.1 validation; route coverage audit against 03-api-specification.md route index | `openapi/openapi.yaml` (to be created) | None | Architect |
| M3 | Agent/tool permission matrix — roles × tools × allowlist × argument validation × data classification | BACKLOG.md P0; blueprint Part F2; THREAT_MODEL.md §4 | COMPLETE | Canonical permission matrix (human roles, agent roles, service principals) with secret.read/write restricted to Secret Rotation Service | `docs/architecture-pack/05-agent-tool-permission-model.md` | Consistency check: all three matrices agree; negative tests enumerated | `docs/architecture-pack/05-agent-tool-permission-model.md` | None | Architect |
| M4 | Data classification and retention policy — classification levels, retention periods by classification, deletion behavior | BACKLOG.md P0; DATA_MODEL.md §2; OPERATIONS.md §3 | PARTIAL | Complete data classification and retention specification with retention matrix | To be created: `docs/architecture-pack/13-data-classification-retention.md` | Consistency check with Prisma `DataClassification` enum; legal review | To be created | Legal review (external) | Architect + Legal |
| M5 | Secret handling and credential rotation procedure — where each secret lives, rotation trigger, revocation flow | BACKLOG.md P0; THREAT_MODEL.md §4; OPERATIONS.md §2 | PARTIAL | Complete credential lifecycle specification with Secret Rotation Service rotation flow | To be created: `docs/architecture-pack/14-secret-handling-rotation.md` | Consistency check: secret.read/write restricted to Secret Rotation Service; no general-agent access | To be created | None | Architect |
| M6 | Prompt-injection and privilege-escalation test plan | BACKLOG.md P0; THREAT_MODEL.md §4; ACCEPTANCE_CRITERIA.md §3 | NOT ADDRESSED | Detailed adversarial security test plan with threat scenarios, attack preconditions, test procedures, expected denial behavior | To be created: `docs/architecture-pack/15-prompt-injection-test-plan.md` | Test procedure reproducibility; expected denial criteria | To be created | None | Security Engineer |
| M7 | Incident response procedure (expanded beyond one paragraph) | BACKLOG.md P0; THREAT_MODEL.md §7; OPERATIONS.md §5 | NOT ADDRESSED | Incident response runbook with credential compromise, AI gateway compromise, malicious agent, GitHub compromise, data exposure, cross-project leakage, provider breach, database corruption, workflow poisoning, unexpected expenditure | To be created: `docs/operations/INCIDENT_RESPONSE.md` | Procedure completeness; responsibility matrix (Owner, Administrator, Security Reviewer, Operations) | To be created | None | Operations Administrator |
| M8 | Provider integration register — provider terms check date, reviewer, supported interface, auth flow, rate limits, data classification | PROVIDER_INTEGRATION.md §4, §6; blueprint Part J1 | PARTIAL | Completed provider integration register with official documentation URLs, verification dates, reviewers, UNVERIFIED status for unconfirmed providers | `docs/architecture-pack/06-provider-integration-contracts.md` | Provider terms revalidation against official documentation; date and reviewer recorded | `docs/architecture-pack/06-provider-integration-contracts.md` | Provider documentation verification (external) | Architect + Administrator |
| M9 | Model benchmark harness and dataset — benchmark cases, scoring, reproducibility | blueprint Part C6 §7; ROADMAP.md Phase 3 | NOT ADDRESSED | Reproducible benchmark specification with test cases for architecture, coding, debugging, security review, research, documentation, structured data extraction; weighted scoring; correctness thresholds; hallucination measurement; model/prompt version tracking; benchmark history; regression rules | To be created: `docs/architecture-pack/16-model-benchmark-harness.md` | Result reproducibility; dated benchmark results | To be created | None | AI Engineer |
| M10 | Cost ledger schema and reconciliation procedure — how estimates map to actuals, unknown-cost labelling | PROVIDER_INTEGRATION.md §5–6; blueprint Part C12 | PARTIAL | Canonical cost taxonomy distinguishing fixed subscriptions, native-client telemetry, metered API usage, actual provider invoices, AWS/infrastructure billing, task-level allocations; reconciliation procedure | To be created: `docs/architecture-pack/17-cost-ledger-reconciliation.md` | Reconciliation procedure reproducibility; unknown-cost labelling rule | To be created | None | Cost Analyst |
| M11 | Workflow checkpoint, transactional outbox, and idempotency side-effect handling | SYSTEM_ARCHITECTURE.md §6; blueprint Part D1, E1 | PARTIAL | Complete workflow reliability model with PostgreSQL as business-state source of truth, LangGraph checkpoint state, SQS dispatch, DLQ, transactional outbox, idempotency key storage, side-effect ledger, worker retry, timeout, cancellation, recovery, duplicate queue delivery, partial external side effects, approval wait/resume, provider outage, cost hard stop, state reconciliation | To be created: `docs/architecture-pack/18-workflow-orchestration.md` | Exactly-once side-effect semantics; duplicate message deduplication; approval expiry handling | To be created | None | Architect |
| M12 | GitHub App configuration — app permissions, repository allowlist, webhook secret handling, installation flow | blueprint Part C10; BACKLOG.md P1 | NOT ADDRESSED | Complete GitHub App specification with application identity, installation model, repository allowlist, minimum required permissions, token generation and expiry, webhook events and signature verification, replay protection, webhook secret storage, branch creation, PR creation, status checks, protected branch restrictions, review policy, merge authority, deployment separation, audit events | To be created: `docs/architecture-pack/19-github-app-config.md` | Webhook signature verification; replay protection; branch protection enforcement | To be created | GitHub App registration (external) | Developer |
| M13 | Cognito configuration — user pools, MFA enforcement, sign-in flow, attribute mapping | SYSTEM_ARCHITECTURE.md §7; PRD.md §2 | PARTIAL | Detailed Amazon Cognito configuration specification with user pool, app client, hosted sign-in or supported sign-in flow, MFA, password policy, email verification, attribute mapping, subject mapping, access-token validation, refresh-token handling, logout, token revocation, application session registry, user suspension and recovery, role mapping, test cases | To be created: `docs/architecture-pack/20-cognito-config.md` | Access-token-only API authorisation design; issuer, client_id, token_use, conditional audience checks | To be created | None | Administrator |
| M14 | Observability instrumentation plan — OpenTelemetry attributes, trace context propagation across LangGraph workers, CloudWatch metrics | SYSTEM_ARCHITECTURE.md §6; OPERATIONS.md §4 | NOT ADDRESSED | Complete OpenTelemetry and CloudWatch instrumentation plan covering frontend/API boundary, model gateway, workflow workers, LangGraph, SQS, database, GitHub integration, external providers; trace propagation, correlation IDs, span names, required attributes, metrics, structured logs, secret redaction, dashboards, alerts, retention, sampling, error classification, cost attribution | To be created: `docs/architecture-pack/21-observability-instrumentation.md` | Metric collection and operational decision support; high-cardinality attribute avoidance | To be created | None | DevOps Engineer |
| M15 | Deployment topology / IaC — ECS service definitions, RDS config, S3 bucket policies, VPC/subnet layout | SYSTEM_ARCHITECTURE.md §7; OPERATIONS.md §1 | PARTIAL | Infrastructure topology and deployment design covering development, staging, production; VPC, public/private subnets, ALB, WAF, ECS Fargate, RDS PostgreSQL, S3, SQS, DLQ, Cognito, Secrets Manager, KMS, ECR, CloudWatch, OpenTelemetry, LiteLLM; IAM roles; network egress; backup; recovery; environment isolation; Terraform module structure | `docs/architecture-pack/07-environment-definition.md` (partial); To be expanded: `docs/architecture-pack/22-environment-topology.md` | IaC review; drift detection; environment isolation | To be created | None | DevOps Engineer |
| M16 | Frontend folder structure and component/module boundaries | SYSTEM_ARCHITECTURE.md §2; blueprint Part J2 | PARTIAL | Frontend application structure, shared UI components, feature boundaries, backend modular monolith boundaries, service interfaces, database access boundaries, API ownership, queue and worker contracts, shared types, error handling, authentication boundary, project isolation, testing boundaries | `docs/architecture-pack/04-module-boundaries.md` | Component/module boundary consistency; dependency map | `docs/architecture-pack/04-module-boundaries.md` | None | Architect |
| M17 | Backup/restore test procedure and RPO/RTO verification | OPERATIONS.md §3; ACCEPTANCE_CRITERIA.md §4 | NOT ADDRESSED | Backup, restoration, and disaster-recovery runbook with RDS automated backups, point-in-time recovery, backup retention, KMS encryption, S3 versioning, artifact recovery, secrets recovery, infrastructure recreation, recovery prioritisation, RPO ≤15 min and RTO ≤4 hr targets (proposed, not achieved), repeatable test procedure, acceptance checklist | To be created: `docs/operations/BACKUP_RECOVERY.md` | Restore verification evidence; RPO/RTO measurement procedure | To be created | None | Operations Administrator |
| M18 | n8n integration boundary — which events flow to n8n, webhook signature verification, n8n privileges | SYSTEM_ARCHITECTURE.md §2; PROVIDER_INTEGRATION.md | PARTIAL | Explicit n8n integration contract with permitted event types, read-only payloads, webhook signing, HMAC verification, timestamp and replay protection, authentication, allowed destinations, rate limits, retry behaviour, failure handling, audit, data classification; n8n must not become the system of record or gain implicit write authority over PostgreSQL, approvals, S3 artifacts or protected GitHub branches | To be created: `docs/architecture-pack/23-n8n-integration.md` | Webhook signature verification; replay protection; no write authority to core systems | To be created | None | Architect |

---

## C1–C10 Conflicts and Ambiguities Resolution

| # | Conflict / Ambiguity | Documents Involved | Status | Resolution | Files Modified | Verification Method | Owner Decision Required |
|---|---|---|---|---|---|---|---|
| C1 | LangGraph state vs PostgreSQL authority — which store wins on discrepancy | SYSTEM_ARCHITECTURE.md §2, §4; DATA_MODEL.md §1; APPROVAL_WORKFLOW.md §1 | RESOLVED | PostgreSQL `tasks.state` is the system of record; LangGraph checkpoints are an execution cache reconciled to PostgreSQL on every interrupt/resume | ADR-010; `schema.prisma`; `03-api-specification.md` | State machine consistency check; reconciliation test design | Yes (D13) |
| C2 | Native client placement — local workstation vs controlled remote workstation vs ECS worker | PROVIDER_INTEGRATION.md §3; SYSTEM_ARCHITECTURE.md §12; blueprint Part M #6 | OWNER DECISION PENDING | Default recommendation recorded; owner must decide | `09-owner-decisions.md` (D6, D12) | Owner decision recorded | Yes (D6, D12) |
| C3 | n8n scope — which events may flow to n8n; what privileges n8n has | SYSTEM_ARCHITECTURE.md §2; THREAT_MODEL.md §3 | PARTIAL | Boundary contract specified in M18 spec; n8n receives only read-only webhook events and outbound notification triggers; may not write to PostgreSQL, S3 artifacts, approvals, or GitHub protected branches | `docs/architecture-pack/23-n8n-integration.md` (to be created) | Webhook signature verification; write-access denial tests | No |
| C4 | Approval expiry — what happens when approver never acts; what happens to IMPLEMENTATION_PENDING | APPROVAL_WORKFLOW.md §1, §6; PRD.md §6 | RESOLVED | Case A (request expires before decision): request → revoked/invalid; task stays DECISION_PENDING; no implicit approval. Case B (granted approval expires before execution): approval → revoked/invalid; task → REVIEW_PENDING; fresh review + human approval required before IMPLEMENTATION_PENDING | `03-api-specification.md`; ADR-010 | State machine consistency check; Mermaid diagram agreement | Yes (D15) |
| C5 | Budget enforcement point — where enforcement lives; what happens mid-execution when cap is hit | PRD.md §4, §5; blueprint Part C12; THREAT_MODEL.md §4 | RESOLVED | CostGuard service enforces caps at router (preflight) and tool broker (per-call); hard stop transitions workflow to BUDGET_BLOCKED | ADR-010; `03-api-specification.md` | Budget enforcement test design | Yes (D14) |
| C6 | Artifact ingestion — multipart upload, signed-URL issuance, content-type restrictions, virus/malware scanning before indexing | DATA_MODEL.md §1–2; blueprint Part E2; THREAT_MODEL.md §4 | PARTIAL | Artifact ingestion gates specified in API spec: file-type validation, malware scan, classification, metadata extraction, signed short-expiry URLs, project-level authorisation | `03-api-specification.md` | Artifact ingestion gate tests | No |
| C7 | Checker independence — separate model invocation, separate agent, or human; how enforced technically | APPROVAL_WORKFLOW.md §4; blueprint Part C8; PRD.md §5 | RESOLVED | Checker runs as separate LangGraph node using different model alias and/or prompt version than Maker; receives only original requirements + artifact; missing mandatory evidence → CONDITIONAL or FAIL, never PASS | ADR-010; `03-api-specification.md`; `05-agent-tool-permission-model.md` | Checker independence tests | Yes (D16) |
| C8 | Deployment approval separation — who can trigger deployment; what release approval record contains; how rollback authorised | PRD.md §4; blueprint Part C10; ROADMAP.md Phase 5 gate | PARTIAL | Release approval record specified (target environment, artifact hash, approver, timestamp); separate deployment execution step with rollback path | `03-api-specification.md` (partial); to be expanded in M12/M15 | Deployment approval tests | No |
| C9 | Idempotency scope — which operations are side effects; where keys stored/checked | APPROVAL_WORKFLOW.md §8; blueprint Part D1 §1 | RESOLVED | Side-effect operations enumerated: github.pr.create/update, github.branch.create, deployment.trigger/rollback, notification.send, approval.decide, artifact.publish, secret.read, secret.write; idempotency keys in SideEffectLedger | `05-agent-tool-permission-model.md`; `03-api-specification.md` | Idempotency test suite; duplicate side-effect tests | No |
| C10 | Cost categories vs ledgers — inconsistent count and naming across concept note §14, provider integration policy §5, blueprint Part C12 | concept note §14; PROVIDER_INTEGRATION.md §5; blueprint Part C12 | RESOLVED | Five ledgers reconciled: fixed subscriptions, native-client telemetry, metered API usage, actual provider invoices, task-level allocations | ADR-010; `06-provider-integration-contracts.md` | Cost ledger reconciliation tests | Yes (D18) |

---

## D1–D18 Owner Decisions

| # | Decision | Question | Classification | Latest Phase | Status | Options | Default Recommendation | Consequences of Other Options |
|---|---|---|---|---|---|---|---|---|
| D1 | Final authorised user count | Number of initial human users + service agents | Must be decided before Phase 1 | Phase 1 | Pending | Number of users | One owner + small number of collaborators | Affects licensing, seating, access control |
| D2 | Initial deployment scope | Single-user vs small-team | Must be decided before Phase 1 | Phase 1 | Pending | Single-user / small-team | Small team | Affects infrastructure scale, cost |
| D3 | Data classification and handling rules | Approval of data classification (INTERNAL/CONFIDENTIAL/RESTRICTED) and handling rules before real project data is stored | Must be decided before real data is stored | Phase 1 | Pending | Classification levels + handling rules | Classification enum defined; handling rules per `02-schema-design.md` and `06-provider-integration-contracts.md` | Affects data handling, encryption, retention |
| D3b | Legally applicable retention periods | Verification of legally applicable retention periods by classification before production use | Requires external/legal verification | Phase 2 (before production use) | Pending | Retention days per classification | INTERNAL 1 yr, CONFIDENTIAL 3 yrs, RESTRICTED 7 yrs (subject to legal review) | Legal compliance risk |
| D4 | Exact API provider budget | Monthly cap per provider/project/task | Must be decided before Phase 1 | Phase 1 | Pending | Monthly caps | No permanent default; owner-approved initial limits adjusted from measured usage | Affects cost control, provider selection |
| D5 | Maximum concurrent agent tasks | Concurrency limit per project/workflow | Can defer to later phase | Phase 2 | Pending | Concurrency limits | 5 per project, 20 system-wide | Affects throughput, cost |
| D6 | Native coding client placement | Local workstation vs controlled remote workstation | Requires provider verification | Phase 2 | Pending | Local workstation / controlled remote | Claude Code/Codex: user-account-authorised local/remote; Antigravity ACP: controlled remote worker where terms permit | Affects security, deployment complexity |
| D7 | First pilot GitHub repositories | Which repositories in pilot | Can defer to later phase | Phase 2 | Pending | Repository selection | IICRS website repo + one isolated code-change repo | Affects pilot scope, GitHub App allowlist |
| D8 | AWS cost ceiling and availability level | Monthly spend ceiling, multi-AZ, RPO/RTO | Can defer to later phase | Phase 2 | Pending | Spend ceiling, availability level | RPO ≤15 min, RTO ≤4 hr; cost ceiling owner-set after Phase 2 measurements | Affects infrastructure cost, availability |
| D9 | External collaborator access | Whether any external collaborator accesses the system | Must be decided before Phase 1 | Phase 1 | Pending | Yes/No | No external collaborators for initial release | Affects access control, project isolation |
| D10 | Commercial multi-tenancy | Whether commercial SaaS is a future objective | Can defer to later phase | Phase 2 | Pending | Yes/No | No — internal-only initial release | Affects architecture, billing |
| D11 | n8n event boundary | Which events n8n may receive; n8n write privileges | Can defer to later phase | Phase 2 | Pending | Read-only webhooks + outbound notification triggers | Read-only webhooks + outbound notification triggers; no writes to PostgreSQL/S3/approvals/GitHub protected branches | Affects integration scope |
| D12 | Native client deployment environments | Which environments support Claude Code, Antigravity, Codex | Requires provider verification | Phase 2 | Pending | Local workstation / controlled remote | Per D6 | Affects deployment architecture |
| D13 | LangGraph vs PostgreSQL authority | Which store wins on state discrepancy | Must be decided before Phase 1 | Phase 1 | Pending | PostgreSQL `Task.state` as system of record / LangGraph checkpoint as reconcilable cache | PostgreSQL `Task.state` as system of record | Affects workflow state management |
| D14 | Budget enforcement point | Router preflight vs tool broker per-call vs both | Must be decided before Phase 1 | Phase 1 | Pending | Both: router preflight estimate + tool broker per-call hard stop → BUDGET_BLOCKED | Both points | Affects cost control, workflow behavior |
| D15 | Approval expiry handling | What happens when approver never acts | Must be decided before Phase 1 | Phase 1 | Pending | Expired approval returns task to REVIEW_PENDING/DECISION_PENDING; invalidates approval record | Expired approval invalidates; no implicit approval | Affects approval workflow |
| D16 | Checker model independence | Different model vs same model different prompt | Must be decided before Phase 1 | Phase 1 | Pending | Different model alias and/or prompt version than Maker | Different model alias and/or prompt version than Maker | Affects review quality, independence |
| D17 | Artifact immutability enforcement | S3 versioning + WORM + content hash vs application policy only | Must be decided before Phase 1 | Phase 1 | Pending | S3 versioning + content hash + signed short-expiry URLs | S3 versioning + content hash + signed short-expiry URLs | Affects artifact integrity, review validity |
| D18 | Cost ledger model | Number and naming of ledgers | Must be decided before Phase 1 | Phase 1 | Pending | Five ledgers per `06-provider-integration-contracts.md` | Five ledgers | Affects cost reporting, reconciliation |

**Minimum Phase 1 decision set:** D1, D2, D4, D9, D13–D18. Decision D3 must be decided before real data is stored; D3b requires external/legal verification before production use. D7 (pilot repositories) and D11 (n8n event boundary) may be deferred to Phase 2 since they are not needed for the Phase 1 foundation scope (identity, projects, tasks, audit).

All owner decisions remain **Pending** until the owner explicitly approves them. A recommended default is not an approved decision.

---

## C1–C10 Architectural Ambiguities — Resolution Details

### C1: LangGraph vs PostgreSQL Authority
**Resolution:** PostgreSQL `tasks.state` is the system of record for task lifecycle state. LangGraph `checkpointRef` is an execution cache only. On every interrupt/resume, the worker reconciles the checkpoint to `Task.state` within the same transaction as the transactional-outbox event. LangGraph does not override PostgreSQL; PostgreSQL never delegates workflow authority to LangGraph.
**ADR:** ADR-010 (D13)

### C2: Native Client Placement
**Resolution:** Owner decision required. Default recommendation: user-account-authorised local/remote workstation for Claude Code and Codex; controlled remote worker for Antigravity ACP where provider terms permit.
**Status:** Owner decision D6/D12 pending.

### C3: n8n Scope
**Resolution:** n8n receives only read-only webhook events and outbound notification triggers. n8n may not write to PostgreSQL, S3 artifacts, approvals, or GitHub protected branches. n8n is not the system of record or core approval engine.
**Status:** To be specified in M18 (docs/architecture-pack/23-n8n-integration.md)

### C4: Approval Expiry
**Resolution:**
- **Case A (request expires before decision):** Approval request transitions to revoked/invalid; task remains in DECISION_PENDING awaiting a new request; no implicit approval. WorkflowEvent and AuditEvent recorded.
- **Case B (granted approval expires before execution):** Approval transitions to revoked/invalid; task returns to REVIEW_PENDING; existing checker evidence is retained for historical reference only and is NOT accepted as current approval evidence; a new review and a new human approval are required before IMPLEMENTATION_PENDING. WorkflowEvent and AuditEvent recorded.
**ADR:** ADR-010 (D15)

### C5: Budget Enforcement Point
**Resolution:** Budget enforcement applied at two points: (1) Router preflight estimate — task/project/provider/daily caps checked before model selection; infeasible tasks not queued. (2) Tool broker per-call — hard stop enforced on every model/tool call; when a cap is hit mid-execution, workflow transitions to BUDGET_BLOCKED. CostGuard service implements this.
**ADR:** ADR-010 (D14)

### C6: Artifact Ingestion and Immutability
**Resolution:** Artifact immutability enforced by S3 object versioning + content hash (sha256) + signed short-expiry URLs, with application policy as additional gate. New versions create new ArtifactVersion rows; previous versions never overwritten. A changed contentHash invalidates all existing reviews and approvals for that artifact version. Ingestion gates: file-type validation, malware scan, classification, metadata extraction, then storage with signed short-expiry URLs and project-level authorisation.
**ADR:** ADR-010 (D17)

### C7: Checker Independence
**Resolution:** Checker runs as separate LangGraph node using different model alias and/or prompt version than Maker. Reviewer prompts and model versions are versioned. Checker receives only original task requirements, acceptance criteria, and artifact — never the Maker's conclusion as source of truth. Missing mandatory evidence → CONDITIONAL or FAIL, never PASS.
**ADR:** ADR-010 (D16)

### C8: Deployment Approval Separation
**Resolution:** Release approval record specifies target environment, artifact hash, approver, timestamp. Separate deployment execution step with rollback path. Protected branch and CI rules mandatory for production repositories.
**Status:** Partially specified in `03-api-specification.md`; to be expanded in M12 (GitHub App config) and M15 (deployment topology)

### C9: Idempotency Scope
**Resolution:** Side-effect operations enumerated: github.pr.create/update, github.branch.create, deployment.trigger/rollback, notification.send, approval.decide, artifact.publish, secret.read, secret.write. Each carries Idempotency-Key recorded in SideEffectLedger. Retries look up the key; if `status = delivered`, broker returns cached result without re-executing. Duplicate SQS delivery deduplicated by the same key.
**Status:** RESOLVED in `05-agent-tool-permission-model.md` and `03-api-specification.md`

### C10: Cost Model and Ledger Reconciliation
**Resolution:** Five separate ledgers, never conflated: (1) Fixed subscription ledger (Claude Pro ₹1,999/mo, Antigravity ₹1,999/mo — owner-stated, updated against invoices). (2) Native-client telemetry ledger (quota indicators where available; unknown labelled `unknown`). (3) Metered API usage ledger (provider-reported tokens/cost per call). (4) Actual provider invoices (invoice reference, amount, currency, period, reconciliation status). (5) Task-level allocation ledger (estimated cost allocated to tasks/projects/workflows).
**ADR:** ADR-010 (D18)

---

## Phase 0 Deliverables Status

| Deliverable (Roadmap Phase 0) | Status | Files | Notes |
|---|---|---|---|
| Approved PRD | COMPLETE | `docs/product/PRD.md` | Approved baseline |
| Approved System Architecture | COMPLETE | `docs/architecture/SYSTEM_ARCHITECTURE.md` | Approved baseline |
| Approved Threat Model | COMPLETE | `docs/security/THREAT_MODEL.md` | Approved baseline |
| Data Classification | PARTIAL | Classification enum defined; retention/deletion behavior not detailed | M4 PARTIAL |
| Logical Data Model | COMPLETE | `docs/data/DATA_MODEL.md` | Approved baseline |
| API Contracts | PARTIAL | `03-api-specification.md`; OpenAPI spec not yet generated | M2 PARTIAL |
| Agent/Tool Permission Matrix | COMPLETE | `05-agent-tool-permission-model.md` | COMPLETE |
| Architecture Decisions | COMPLETE | `docs/architecture/DECISIONS.md` (ADR-001 to ADR-009); `docs/architecture/ADR-010.md` (proposed) | ADR-010 pending approval |
| Acceptance Criteria | COMPLETE | `docs/quality/ACCEPTANCE_CRITERIA.md` | Approved baseline |

---

## External Dependencies

| # | Dependency | Type | Owner | Status |
|---|---|---|---|---|
| D3b | Legally applicable retention periods | Legal/external verification | Legal | PENDING |
| M8 | Provider terms verification | Official provider documentation | Architect + Administrator | PARTIAL |
| M17 | Backup/restore test | Actual restore test in authorised environment | Operations Administrator | NOT ADDRESSED |
| D6/D12 | Native client placement | Provider terms verification | Architect | OWNER DECISION PENDING |

---

## Phase 0 Exit Criteria Assessment

| Criterion | Status | Evidence |
|---|---|---|
| Independent architecture review | NOT DONE | PR #8 has no reviewers, no reviews |
| Owner approval | NOT DONE | PR #8 not approved; issue #1 still open |
| Explicit go-ahead for Phase 1 | NOT GIVEN | None recorded |

**Overall Phase 0 Status: NOT READY — Technical specification pack is substantially complete but independent review and owner approval are outstanding.**
