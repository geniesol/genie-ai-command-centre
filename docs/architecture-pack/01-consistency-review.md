# Consistency and Implementation-Readiness Review

**Project:** Genie AI Command Centre (GACC)  
**Branch:** `phase-0/architecture-pack`  
**Status:** Draft findings

## Method

All 15 baseline design documents and three root documents were read. Each requirement, interface, data model statement, environment statement, workflow state and security control was cross-checked against every other document for missing specifications, conflicts, ambiguities and implementation blockers.

## 1. Missing technical specifications

The following items are referenced by the baseline but have no specification anywhere in the repository. Each must be authored (in this pack or a follow-up ADR) before implementation begins.

| # | Missing specification | Referenced by | Status | Why it blocks implementation |
|---|---|---|---|---|
| M1 | **Physical database schema / Prisma migrations** — table definitions, PK/FK/unique/check constraints, indexes, soft-delete strategy, project-isolation column strategy | `DATA_MODEL.md` §1–2; `SYSTEM_ARCHITECTURE.md` §3; blueprint Part E1 | PARTIAL | Schema designed and Prisma-validated in `02-schema-design.md`; migration SQL not yet created. Phase 1 can proceed using the validated schema. |
| M2 | **OpenAPI / detailed API contract** — request/response schemas, query parameters, pagination shape, error object schema, auth scheme, idempotency header, correlation ID header | blueprint Part D1–D2 | PARTIAL | Detailed contract in `03-api-specification.md`; machine-readable `openapi/openapi.yaml` not yet generated. Route handlers cannot be contract-tested against a machine-readable spec until generated. |
| M3 | **Agent/tool permission matrix** — roles × tools × allowlist × argument validation × data classification | `BACKLOG.md` P0; blueprint Part F2; `THREAT_MODEL.md` §4 | COMPLETE | Canonical matrix in `05-agent-tool-permission-model.md` (human roles × tools, agent roles × tools, broker checklist, negative tests). |
| M4 | **Data classification and retention policy** — classification levels, retention periods by classification, deletion behavior | `BACKLOG.md` P0; `DATA_MODEL.md` §2; `OPERATIONS.md` §3 | PARTIAL | Classification enum (`INTERNAL`/`CONFIDENTIAL`/`RESTRICTED`) in schema and API; retention periods and deletion behavior not yet detailed. |
| M5 | **Secret handling and credential rotation procedure** — where each secret lives, rotation trigger, revocation flow | `BACKLOG.md` P0; `THREAT_MODEL.md` §4; `OPERATIONS.md` §2 | PARTIAL | Schema holds only `credentialRef` (Secrets Manager reference); rotation trigger/revocation flow not detailed. |
| M6 | **Prompt-injection and privilege-escalation test plan** | `BACKLOG.md` P0; `THREAT_MODEL.md` §4; `ACCEPTANCE_CRITERIA.md` §3 | NOT ADDRESSED | Security test suite cannot be written; release blocker. |
| M7 | **Incident response procedure** (expanded beyond one paragraph) | `BACKLOG.md` P0; `THREAT_MODEL.md` §7; `OPERATIONS.md` §5 | NOT ADDRESSED | Operational runbook incomplete. |
| M8 | **Provider integration register** — provider terms check date, reviewer, supported interface, auth flow, rate limits, data classification | `PROVIDER_INTEGRATION.md` §4, §6; blueprint Part J1 | PARTIAL | `06-provider-integration-contracts.md` defines the register field template; not yet populated with provider terms check dates/reviewers. |
| M9 | **Model benchmark harness and dataset** — benchmark cases, scoring, reproducibility | blueprint Part C6 §7; `ROADMAP.md` Phase 3 | NOT ADDRESSED | Routing quality cannot be measured. |
| M10 | **Cost ledger schema and reconciliation procedure** — how estimates map to actuals, unknown-cost labelling | `PROVIDER_INTEGRATION.md` §5–6; blueprint Part C12 | PARTIAL | Five ledgers defined in `06-provider-integration-contracts.md`; reconciliation procedure not detailed. |
| M11 | **Workflow checkpoint / outbox schema** — durable state, idempotency key storage, side-effect ledger | `SYSTEM_ARCHITECTURE.md` §6; blueprint Part D1, E1 | PARTIAL | Schema includes `WorkflowRun`, `OutboxEvent`, `SideEffectLedger`; checkpoint reconcile and side-effect procedure not detailed. |
| M12 | **GitHub App configuration** — app permissions, repository allowlist, webhook secret handling, installation flow | blueprint Part C10; `BACKLOG.md` P1 | NOT ADDRESSED | Development Centre cannot be provisioned. |
| M13 | **Cognito configuration** — user pools, MFA enforcement, sign-in flow, attribute mapping | `SYSTEM_ARCHITECTURE.md` §7; `PRD.md` §2 | PARTIAL | `03-api-specification.md` specifies access-token validation (issuer, audience, token_use, expiry, JWKS); pool/MFA configuration not detailed. |
| M14 | **Observability instrumentation plan** — OpenTelemetry attributes, trace context propagation across LangGraph workers, CloudWatch metrics | `SYSTEM_ARCHITECTURE.md` §6; `OPERATIONS.md` §4 | NOT ADDRESSED | Monitoring targets cannot be verified. |
| M15 | **Deployment topology / IaC** — ECS service definitions, RDS config, S3 bucket policies, VPC/subnet layout | `SYSTEM_ARCHITECTURE.md` §7; `OPERATIONS.md` §1 | PARTIAL | Environment definition in `07-environment-definition.md`; IaC not written. |
| M16 | **Frontend folder structure and component/module boundaries** | `SYSTEM_ARCHITECTURE.md` §2; blueprint Part J2 | PARTIAL | Folder structure in `04-module-boundaries.md`; component/module boundaries not detailed. |
| M17 | **Backup/restore test procedure and RPO/RTO verification** | `OPERATIONS.md` §3; `ACCEPTANCE_CRITERIA.md` §4 | NOT ADDRESSED | Recovery targets unverifiable. |
| M18 | **n8n integration boundary** — which events flow to n8n, webhook signature verification, n8n privileges | `SYSTEM_ARCHITECTURE.md` §2; `PROVIDER_INTEGRATION.md` | PARTIAL | Boundary stated (read-only webhooks + outbound notifications only); webhook signature verification and privilege contract not detailed. |

## 2. Conflicting and ambiguous requirements

| # | Conflict / ambiguity | Documents involved | Recommended resolution |
|---|---|---|---|
| C1 | **LangGraph state vs PostgreSQL authority.** `SYSTEM_ARCHITECTURE.md` §2 says LangGraph manages workflow state but PostgreSQL "remains authoritative for business records and approvals." `DATA_MODEL.md` lists `WorkflowRun` with a "checkpoint reference" but does not say which store wins on a discrepancy, or how checkpointing reconciles with the task state machine (`DRAFT → ... → COMPLETE`). | `SYSTEM_ARCHITECTURE.md` §2, §4; `DATA_MODEL.md` §1; `APPROVAL_WORKFLOW.md` §1 | Record an ADR: PostgreSQL `tasks.state` is the system of record; LangGraph checkpoints are an execution cache that must be reconcilable to PostgreSQL after every interrupt/resume. |
| C2 | **Native client placement.** `PROVIDER_INTEGRATION.md` §3 says use "official Claude Code sign-in" for Claude Pro and "supported Antigravity CLI/headless or ACP interface." `SYSTEM_ARCHITECTURE.md` §12 says native coding clients "must be deployed only in environments supported by their respective providers and with user/account authorisation." It is ambiguous whether native clients run on the user's local machine, a controlled remote workstation, or an ECS worker. This is listed as an open decision in blueprint Part M #6 but never resolved. | `PROVIDER_INTEGRATION.md` §3; `SYSTEM_ARCHITECTURE.md` §12; blueprint Part M #6; `THREAT_MODEL.md` §4 (excessive agency) | Record as an open owner decision (see `09-owner-decisions.md` D12). Default recommendation: user-account-authorised local/remote workstation for Claude Code and Codex; controlled remote worker for Antigravity ACP where provider terms permit. |
| C3 | **n8n scope.** `SYSTEM_ARCHITECTURE.md` §2 says n8n "is not the system of record or core approval engine" but gives no boundary for which events may flow to n8n or what privileges n8n has. Risk: n8n could acquire implicit write access to approvals or tasks. | `SYSTEM_ARCHITECTURE.md` §2; `THREAT_MODEL.md` §3 (trust boundary 9) | Add an explicit n8n boundary contract: n8n receives only read-only webhook events and outbound notification triggers; it may not write to PostgreSQL, S3 artifacts, approvals, or GitHub protected branches. |
| C4 | **Approval and state machine coupling.** `APPROVAL_WORKFLOW.md` §1 state machine moves `APPROVED → IMPLEMENTATION_PENDING → COMPLETE`, but `PRD.md` §6 (approval) says "Timeouts leave the workflow pending or cancelled, never implicitly approved." It is unspecified what happens to `IMPLEMENTATION_PENDING` if the human approver never acts (no expiry enforcement in the state machine). | `APPROVAL_WORKFLOW.md` §1, §6; `PRD.md` §6 | Add explicit expiry handling: expired approval returns task to `REVIEW_PENDING`/`DECISION_PENDING` and invalidates the approval record. |
| C5 | **Budget enforcement point.** `PRD.md` §4 (routing) says "Enforce provider, project, workflow and task budgets" and §5 (cost) says "Enforce pre-execution spend ceilings and stop conditions," but no document says *where* enforcement lives (router? tool broker? workflow worker?) or what happens mid-execution when a cap is hit (hard stop vs graceful finish). | `PRD.md` §4, §5; blueprint Part C12; `THREAT_MODEL.md` §4 (uncontrolled spending) | Record an ADR: a CostGuard service enforces caps at the router (preflight) and tool broker (per-call), with a hard stop that transitions the workflow to `BUDGET_BLOCKED`. |
| C6 | **Artifact storage vs database.** `DATA_MODEL.md` §2 says "Every artifact is immutable by version and content hash" and blueprint Part E2 says store files in S3 with PostgreSQL storing metadata, but no document defines multipart upload, signed-URL issuance, content-type restrictions, virus/malware scanning, or virus-scan gate before indexing. | `DATA_MODEL.md` §1–2; blueprint Part E2; `THREAT_MODEL.md` §4 (prompt injection via uploaded documents) | Add artifact ingestion gates: file-type validation, malware scan, classification, metadata extraction, then storage with signed short-expiry URLs and project-level authorisation. |
| C7 | **Reviewer identity.** `APPROVAL_WORKFLOW.md` §4 says "Maker and Checker must be separate execution identities" and blueprint Part C8 says Checker must "independently inspect." It is unspecified whether the Checker is a separate model invocation, a separate agent, or a human, and how "independence" is enforced technically (different model? different prompt version? no shared context?). | `APPROVAL_WORKFLOW.md` §4; blueprint Part C8; `PRD.md` §5 | Define Checker as a separate LangGraph node using a different model/prompt version than the Maker, receiving only original requirements + artifact, with its own audit trail. |
| C8 | **Deployment approval separation.** `PRD.md` §4 (development execution) says protected branch and CI rules are mandatory; blueprint Part C10 step 14 says "Deploy separately after release approval," but no document defines who can trigger deployment, what the release approval record contains, or how rollback is authorised. | `PRD.md` §4; blueprint Part C10; `ROADMAP.md` Phase 5 gate | Add a release approval record (target environment, artifact hash, approver, timestamp) and a separate deployment execution step with rollback path. |
| C9 | **Idempotency scope.** `APPROVAL_WORKFLOW.md` §8 says "Every external side effect must have an idempotency key," but no document enumerates which operations are side effects (GitHub PR, deployment, notification, approval decision?) or where keys are stored/checked. | `APPROVAL_WORKFLOW.md` §8; blueprint Part D1 §1 | Enumerate side-effect operations and require idempotency keys in the outbox ledger. |
| C10 | **Cost categories vs ledgers.** `PROJECT_PROPOSAL_AND_CONCEPT_NOTE.md` §14 lists 8 cost categories; `PROVIDER_INTEGRATION.md` §5 lists 5 ledgers; blueprint Part C12 lists 6 ledgers. They are inconsistent in count and naming, and none maps to a physical schema. | concept note §14; `PROVIDER_INTEGRATION.md` §5; blueprint Part C12 | Reconcile into a single cost model with ledgers: fixed subscriptions, native-client telemetry, metered API usage, provider invoices, AWS/infrastructure, task-level allocations. |

## 3. Ambiguous terms needing definition

| Term | Documents | Ambiguity |
|---|---|---|
| "Approved model" | many | Is approval per model alias, per version, or per provider+model+data-classification combo? |
| "High-risk" / risk class thresholds | `APPROVAL_WORKFLOW.md` §2; `PRD.md` §4 | No mapping from task attributes (data classification, dollar budget, production target) to risk class LOW/MEDIUM/HIGH/CRITICAL |
| "Independent" Checker | `APPROVAL_WORKFLOW.md` §4; blueprint Part C8 | Technical mechanism for independence not defined |
| "Immutable artifact" | `DATA_MODEL.md` §2; blueprint Part E2 | Immutability enforced by S3 versioning + content hash + WORM, or by application policy only? |
| "Official supported interface" | `PROVIDER_INTEGRATION.md` §3–4 | Not enumerated per provider; terms must be rechecked before each release (§7) but no owner is assigned |

## 4. Implementation-readiness assessment

The repository is **not implementation-ready**. Phase 0 exit criteria (owner + independent reviewer approve baseline) cannot be met until:

1. The missing specifications M1–M18 are authored (this pack addresses M2, M3, M4 partially via schema, M5–M18 remain as follow-up documents or ADRs).
2. Conflicts C1–C10 are resolved, primarily C1 (LangGraph vs PostgreSQL authority), C2 (native client placement), C5 (budget enforcement point).
3. `docs/architecture/ADR-010.md` records any proposed changes to accepted ADRs/baseline.
4. The pack is independently reviewed and owner-approved per the roadmap Phase 0 gate.

No application code, migration, or infrastructure should be created until these are resolved.
