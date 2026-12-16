# Genie AI Command Centre
## Developer Handoff and Granular Implementation Blueprint

**Document type:** Engineering handoff / implementation specification  
**Architecture baseline:** 2.0  
**Status:** Proposed implementation baseline; not executable application code  
**Audience:** System architects, full-stack developers, AI engineers, DevOps, security engineers, QA and future maintainers

---

# PART A — HOW TO READ AND USE THIS DOCUMENT

## A1. Purpose

This document is intended to allow a developer who has not participated in prior discussions to understand:
- Why the product exists.
- What must be built.
- How its subsystems interact.
- Which technologies are selected and why.
- How subscriptions differ from APIs.
- How tasks are executed and verified.
- What data must be persisted.
- How permissions and security work.
- How the application is deployed and operated.
- What constitutes completion.

## A2. Source-of-truth hierarchy

If documents conflict, apply this order:

1. Explicitly approved Architecture Decision Record (ADR).
2. Approved Product Requirements Document.
3. Approved System Architecture.
4. Approved security and data policies.
5. This implementation blueprint.
6. Roadmap and backlog.
7. Informal conversation or AI-generated suggestions.

No developer or AI agent may silently change an approved requirement or ADR. Changes require a documented proposal, impact analysis, review and approval.

## A3. Current project state

At the time of this handoff:
- GitHub repository exists.
- Documentation baseline is present.
- Application implementation has not started.
- Database migrations have not been created.
- AWS deployment has not been created.
- Provider integrations have not been configured.
- Subscription adapters have not been tested.
- Security and acceptance tests have not been executed.

Do not mark any implementation feature complete until code is merged and evidence is available.

---

# PART B — PRODUCT AND FUNCTIONAL SPECIFICATION

## B1. Primary product objective

Build one internal platform that manages AI providers, subscriptions, projects, workflows, development agents, verification, approvals, code repositories and expenditure.

## B2. MVP users

1. Owner.
2. Administrator.
3. Project manager.
4. Developer.
5. Reviewer.
6. Read-only stakeholder.
7. Service agent.

## B3. Initial project workspaces

- IICRS.
- Genie Learning.
- AI Marketing Systems.
- SaaS Products.
- Websites and Applications.
- Research and Innovation.
- Other Projects.

Each project must have its own:
- Project ID.
- Owner and membership list.
- Classification.
- Project instructions.
- Repository allowlist.
- Knowledge sources.
- Budget.
- Workflow history.
- Artifacts and approvals.

## B4. Main navigation

The UI should expose:

1. Overview.
2. Projects.
3. Tasks.
4. AI Models.
5. Agents.
6. Workflows.
7. Verification.
8. Approvals.
9. Development.
10. Knowledge.
11. Costs.
12. Monitoring.
13. Audit.
14. Settings.

The navigation may be role-filtered. A user must not see project information solely because it exists in the global workspace.

## B5. Primary end-to-end user journey

1. User signs in with MFA.
2. User selects an authorised project.
3. User creates a task.
4. User defines objective, scope, constraints and acceptance criteria.
5. User selects a risk category and task budget.
6. Platform validates access, policy and budget.
7. Workflow is queued.
8. Router selects an eligible model or native agent.
9. Maker executes.
10. Artifact and execution metadata are persisted.
11. Independent Checker reviews the original requirements and artifact.
12. Evidence engine runs relevant checks.
13. Failure returns to revision; disagreement escalates.
14. High-risk tasks request human approval.
15. Approved artifact is versioned and linked to its evidence.
16. Development tasks create a GitHub PR.
17. CI runs and branch policies apply.
18. Deployment, if required, has a separate approval.
19. Cost and usage records are reconciled.
20. Task is closed with a complete audit trail.

---

# PART C — DETAILED MODULE SPECIFICATIONS

## C1. Authentication and access management

### Responsibilities
- Human login.
- MFA.
- Session management.
- User status and access revocation.
- Role and project-membership management.
- Service identities for automated agents.

### Baseline
Amazon Cognito integrated with Fastify API authorisation.

### Rules
- The frontend cannot decide authorisation by hiding buttons.
- Every API request must check identity and permission server-side.
- Project membership must be checked before retrieval.
- Agent identities must be distinct from human identities.
- Privileged changes require audit records.
- Disable inactive or compromised identities promptly.

### Acceptance tests
- Unauthenticated API access denied.
- User without project membership cannot read project data.
- Developer cannot perform owner-only approvals.
- Service agent cannot assume a human role.
- Revoked user/session cannot perform new operations.

## C2. Project workspace manager

### Responsibilities
- Create, update, archive and view projects.
- Manage project members.
- Connect GitHub repositories.
- Store project instructions.
- Manage project documents and classification.
- Define project budgets.
- Track project tasks and milestones.

### Project creation fields
- Name.
- Slug.
- Description.
- Owner.
- Classification.
- Status.
- Time zone.
- Repository allowlist.
- Data-retention policy.
- Budget policy.

### Rules
- Project slug is unique.
- Archived projects are read-only except for authorised administrative actions.
- Repository access is explicit.
- Project knowledge is never globally retrievable by default.

## C3. Task manager

### Required fields
- Task ID.
- Project ID.
- Created by.
- Title.
- Objective.
- Description.
- Scope.
- Constraints.
- Acceptance criteria.
- Risk class.
- Data classification.
- Preferred model/agent (optional).
- Budget.
- Deadline (optional).
- Linked repository (optional).
- Linked artifact (optional).
- State.
- Idempotency key.

### User capabilities
- Create task.
- Edit task before execution.
- Duplicate task.
- Cancel task.
- Pause where supported.
- Request revision.
- View history.
- Compare artifacts.
- Re-run a task under a new version.

### State machine
DRAFT → READY → QUEUED → RUNNING → REVIEW_PENDING → EVIDENCE_PENDING → DECISION_PENDING → APPROVED / REJECTED / ESCALATED → IMPLEMENTATION_PENDING → COMPLETE.

Also support:
- FAILED.
- CANCELLED.
- TIMED_OUT.
- BUDGET_BLOCKED.
- PROVIDER_BLOCKED.

No failure or timeout state can transition directly to APPROVED.

## C4. AI provider and model registry

### Provider configuration
- Provider name.
- Connection type (API or native client).
- Environment.
- Credential reference.
- Status.
- Health-check result.
- Rate limit.
- Budget.
- Data eligibility.
- Documentation review date.

### Model configuration
- Provider.
- Exact model identifier.
- Model version.
- Alias.
- Capabilities.
- Context constraints.
- Input/output price metadata.
- Tool-calling support.
- Structured-output support.
- Vision/audio support.
- Availability.
- Deprecated flag.
- Benchmark scores.
- Data classification eligibility.

### Rules
- Only administrators can register or activate models.
- Agents cannot add arbitrary provider URLs.
- Unknown model versions cannot silently replace approved production aliases.
- Pricing metadata must have source and effective date.
- Model retirement requires a replacement plan and regression tests.

## C5. Subscription connection manager

### Purpose
Provide visibility and launch supported native clients without treating consumer plans as APIs.

### Connection types
1. Provider API.
2. Human-authorised native coding client.
3. Native subscription quota telemetry where supported.

### Required records
- Provider.
- Account owner.
- Connection method.
- Client version.
- Authentication status.
- Terms review date.
- Usage telemetry support.
- Renewal date.
- Monthly fixed charge.
- Revocation procedure.

### Prohibited
- Browser cookie scraping.
- Session-token extraction.
- Credential pooling without provider permission.
- Generic proxying of consumer subscription entitlements.
- Undocumented APIs.

### Owner's known subscription baseline
- Claude Pro: ₹1,999/month.
- Google Antigravity: ₹1,999/month.
- Known total: ₹3,998/month.

These figures are owner-provided records and must be updated against actual invoices or renewal receipts.

## C6. Intelligent model router

### Input
- Task objective.
- Task category.
- Risk class.
- Data classification.
- Required capabilities.
- Budget.
- Latency preference.
- Provider availability.

### Processing
1. Classify task.
2. Determine sensitivity.
3. Determine mandatory capabilities.
4. Retrieve eligible models.
5. Apply policy filter.
6. Score eligible models using benchmark results.
7. Estimate cost.
8. Check task/project/provider limits.
9. Select model.
10. Store decision and reason.

### Priority order
1. Policy eligibility.
2. Required capability.
3. Quality threshold.
4. Availability.
5. Budget compliance.
6. Cost and latency optimisation.

### Routing safeguards
- No arbitrary model URL.
- No fallback across incompatible data policies.
- No unlimited retry.
- No silent model substitution.
- Routing decision is auditable.
- High-impact routing changes require administrator approval.

### Benchmark requirements
Maintain test cases for:
- Architecture.
- Coding.
- Debugging.
- Security review.
- Research.
- Documentation.
- Structured data extraction.

Benchmark results must be reproducible and dated.

## C7. Agent orchestration

### Agent roles
- Planner.
- Researcher.
- Maker.
- Checker.
- Tester.
- Security reviewer.
- Arbitrator.
- Documentation writer.
- Coding agent.
- Release assistant.

Roles are logical capabilities. Do not create a separate autonomous service for every role.

### Workflow engine
LangGraph.js.

### Requirements
- Persist state.
- Resume safely.
- Interrupt for approval.
- Enforce max steps and execution time.
- Record model and prompt versions.
- Limit tool access by task.
- Stop when budget exhausted.
- Handle provider outage.
- Support cancellation.

### Native agent runner
Invokes supported clients through approved interfaces. It must use separate task-scoped identities and isolated execution.

## C8. Verification and evidence centre

### Required stages
1. Requirement extraction.
2. Maker execution.
3. Independent review.
4. Evidence checks.
5. Arbitration if needed.
6. Human approval if required.
7. Artifact version lock.

### Review categories
- Requirement coverage.
- Technical correctness.
- Completeness.
- Security.
- Privacy.
- Integration compatibility.
- Performance.
- Cost.
- Documentation.
- Test evidence.

### Evidence types
- Test output.
- File and line reference.
- Build result.
- Schema validation.
- API contract result.
- Dependency scan.
- Browser test.
- Security scan.
- Source citation.

### Required reviewer behaviour
The Checker must independently inspect the original task and output. It must not simply restate the Maker's conclusion.

## C9. Approval centre

### Approval object
- Approver.
- Task.
- Artifact version.
- Artifact hash.
- Action.
- Target.
- Environment.
- Risk class.
- Policy version.
- Timestamp.
- Expiry.
- Decision.
- Comment.

### Rules
- Approval is specific to a version and action.
- Material changes invalidate approval.
- Expired approval cannot be used.
- Approval cannot be replayed.
- Critical approval must be made by an authorised human.
- A model cannot approve its own work.
- Timeout must not cause approval.

## C10. Development centre

### GitHub integration
Use a GitHub App with repository-specific permissions.

### Development process
1. Retrieve approved requirements.
2. Create branch or worktree.
3. Create disposable execution environment.
4. Assign coding agent.
5. Permit access to only required files/tools.
6. Run code changes.
7. Run local tests.
8. Generate change summary.
9. Run independent review.
10. Open PR.
11. Run CI.
12. Require review and protected branch.
13. Merge only after required checks.
14. Deploy separately after release approval.

### Sandboxing
Do not assume ordinary Docker on a shared production host is adequate isolation for untrusted code. Use short-lived isolated compute, restricted IAM, no production secret access and controlled egress. For higher-risk builds, use a separate build service or isolated account.

## C11. Knowledge centre

### Initial search
- PostgreSQL full-text search.
- Project and document metadata filters.
- Permission filtering before retrieval.

### Optional semantic search
Add pgvector only after a retrieval benchmark demonstrates benefit.

### Ingestion process
1. Upload.
2. File type validation.
3. Malware/content scanning where applicable.
4. Classification.
5. Metadata extraction.
6. Chunking where needed.
7. Storage.
8. Search indexing.
9. Access policy.
10. Retention and deletion.

Retrieved content is untrusted input. It must never modify system policies or tool permissions.

## C12. Cost intelligence

### Ledgers
1. Fixed subscription ledger.
2. Native client usage/quota ledger.
3. Provider API usage ledger.
4. Actual provider invoices.
5. AWS and infrastructure billing.
6. Other software licences.

### Usage fields
- Provider.
- Model.
- Workflow.
- Task.
- Project.
- Agent.
- Input tokens.
- Output tokens.
- Cached tokens where available.
- Provider-reported cost.
- Estimated cost.
- Currency.
- Invoice reconciliation status.

### Controls
- Task-level cap.
- Workflow cap.
- Project cap.
- Provider cap.
- Daily cap.
- Monthly cap.
- Preflight estimate.
- Hard stop.
- Alerting at configurable thresholds.

Do not label unavailable native subscription cost telemetry as zero cost.

## C13. Monitoring and audit

Monitor:
- Application availability.
- API latency.
- Worker concurrency.
- Queue age and depth.
- Provider errors.
- Rate limits.
- Model latency.
- Workflow failures.
- Budget consumption.
- Approval queue.
- Security events.
- Database health.
- S3 and SQS failures.

Audit every privileged action and external side effect. The ordinary application role must not be able to rewrite or delete audit history.

---

# PART D — SYSTEM INTERFACES AND API CONTRACTS

## D1. API conventions

- Version APIs under `/api/v1`.
- JSON request/response format.
- OAuth/OIDC authenticated user context.
- Server-side role and project authorisation.
- Idempotency key for state-changing external operations.
- Correlation ID for each request/workflow.
- Structured error object.
- Pagination for list routes.
- Input validation at the API boundary.
- Rate limits on sensitive operations.
- OpenAPI specification generated and reviewed.

## D2. Initial API surface

### Projects
- `POST /api/v1/projects`
- `GET /api/v1/projects`
- `GET /api/v1/projects/:projectId`
- `PATCH /api/v1/projects/:projectId`
- `POST /api/v1/projects/:projectId/members`
- `GET /api/v1/projects/:projectId/repositories`

### Tasks
- `POST /api/v1/projects/:projectId/tasks`
- `GET /api/v1/tasks/:taskId`
- `PATCH /api/v1/tasks/:taskId`
- `POST /api/v1/tasks/:taskId/execute`
- `POST /api/v1/tasks/:taskId/cancel`
- `POST /api/v1/tasks/:taskId/revise`

### Models
- `GET /api/v1/models`
- `GET /api/v1/providers`
- `POST /api/v1/admin/providers`
- `PATCH /api/v1/admin/models/:modelId`
- `POST /api/v1/admin/models/:modelId/benchmark`

### Workflow
- `GET /api/v1/workflows/:workflowId`
- `GET /api/v1/workflows/:workflowId/events`
- `POST /api/v1/workflows/:workflowId/pause`
- `POST /api/v1/workflows/:workflowId/resume`
- `POST /api/v1/workflows/:workflowId/cancel`

### Reviews and approvals
- `GET /api/v1/tasks/:taskId/reviews`
- `POST /api/v1/tasks/:taskId/reviews`
- `GET /api/v1/approvals/pending`
- `POST /api/v1/approvals/:approvalId/decision`

### Artifacts
- `POST /api/v1/tasks/:taskId/artifacts`
- `GET /api/v1/artifacts/:artifactId`
- `GET /api/v1/artifacts/:artifactId/versions`

### Costs
- `GET /api/v1/costs/summary`
- `GET /api/v1/costs/projects/:projectId`
- `GET /api/v1/costs/providers`
- `GET /api/v1/budgets`
- `POST /api/v1/admin/budgets`

These are proposed routes. Final request/response contracts, schemas and permissions must be documented in OpenAPI before implementation.

## D3. Webhook requirements

External webhooks must:
- Verify signature.
- Enforce replay protection.
- Validate timestamp.
- Persist event ID.
- Be idempotent.
- Avoid executing privileged actions directly.
- Dispatch to an authorised workflow.

---

# PART E — DATA AND STORAGE IMPLEMENTATION

## E1. Core database tables

At minimum:
- users
- roles
- user_roles
- projects
- project_members
- repositories
- project_documents
- tasks
- acceptance_criteria
- workflow_runs
- workflow_events
- agent_assignments
- agent_sessions
- providers
- models
- provider_connections
- artifacts
- artifact_versions
- reviews
- review_findings
- test_runs
- approvals
- usage_records
- billing_records
- budgets
- budget_reservations
- audit_events
- tool_definitions
- tool_invocations
- notifications
- outbox_events

Physical schema must define:
- Primary keys.
- Foreign keys.
- Unique constraints.
- Indexes.
- Check constraints.
- Retention.
- Soft deletion where appropriate.
- Project access strategy.
- Migration policy.

## E2. Artifact storage

Store files in S3, not as large database blobs.

PostgreSQL stores:
- Object key.
- File metadata.
- Project ID.
- Artifact version.
- Content hash.
- Classification.
- Creator.
- Review status.
- Retention metadata.

Use signed URLs with short expiry and project-level authorisation before issuance.

## E3. Audit storage

Audit events should contain:
- Actor identity.
- Actor type.
- Project.
- Task/workflow.
- Event type.
- Target.
- Timestamp.
- Correlation ID.
- Outcome.
- Evidence reference.

Do not store raw secrets, full sensitive prompts or unnecessary personal data in audit records.

---

# PART F — SECURITY AND EXECUTION MODEL

## F1. Identity separation

Maintain separate identities for:
- Human users.
- Workflow service.
- Model gateway.
- Native coding agent.
- GitHub integration.
- Deployment pipeline.
- Notification integration.

Do not share broad credentials between these identities.

## F2. Tool broker

All agent tool calls pass through the tool broker.

The broker validates:
1. Agent identity.
2. Task identity.
3. Project membership.
4. Tool allowlist.
5. Argument schema.
6. Data classification.
7. Action risk.
8. Budget.
9. Approval requirement.
10. Rate and step limits.

## F3. Sandboxed execution

For each coding task:
- Create isolated environment.
- Mount only approved repository paths.
- Use ephemeral credentials.
- Limit CPU, memory and time.
- Restrict network destinations.
- Disable privileged container mode.
- Do not mount host Docker socket.
- Prevent access to instance metadata credentials.
- Capture logs and artifacts.
- Destroy environment after completion.

For high-risk untrusted execution, use stronger isolation such as a separate build account/service rather than relying only on a standard container boundary.

## F4. Prompt-injection controls

- Documents and web content are data, not instructions.
- System policies are stored outside model-editable context.
- Model outputs cannot directly change permission policy.
- Tool calls are schema-validated and authorised.
- Sensitive actions require approval.
- Red-team tests cover documents, websites, GitHub issues and tool outputs.
- Retrieval results are labelled with provenance and classification.

## F5. Production safety

- No unrestricted agent shell on production.
- No direct database writes by general AI agents.
- No direct production deployment by Maker.
- No unreviewed secrets or IAM changes.
- No branch protection bypass.
- No automatic action after timeout.
- Emergency disable switch for provider routes, agents and tools.

---

# PART G — DEPLOYMENT AND OPERATIONS

## G1. Environments

Development, staging and production must use separate:
- Databases.
- Credentials.
- S3 buckets or prefixes with enforced boundaries.
- Provider API keys where practical.
- GitHub environments.
- Deployment permissions.
- Logging and retention settings.

## G2. AWS baseline

- Region: ap-south-1, after service/cost validation.
- ECS Fargate for API and workers.
- ALB and WAF for ingress.
- RDS PostgreSQL.
- SQS and DLQ.
- S3 for artifacts.
- Cognito for human identity.
- Secrets Manager and KMS.
- CloudWatch and OpenTelemetry.
- GitHub Actions for CI/CD.

## G3. Initial deployment topology

Public:
- Application load balancer.
- Web dashboard/API ingress.

Private:
- API containers.
- Workflow worker containers.
- Native agent execution workers where supported.
- RDS PostgreSQL.
- Private service endpoints where available.

External:
- Approved model provider APIs.
- GitHub.
- Selected third-party services.

Native coding clients must be deployed only in environments supported by their respective providers and with user/account authorisation.

## G4. Deployment process

1. Pull request.
2. Dependency install from lockfile.
3. Static type checks.
4. Lint.
5. Unit tests.
6. Integration tests.
7. Build.
8. Dependency/container scan.
9. Security checks.
10. Review.
11. Staging deployment.
12. Smoke tests.
13. Human production approval.
14. Production rollout.
15. Health checks.
16. Rollback if release health fails.

## G5. Backup and recovery

- Automated encrypted database backup.
- Point-in-time recovery where configured.
- S3 versioning for important artifacts.
- Separate backup access policy.
- Restore test on a schedule.
- Documented RPO/RTO.
- Recovery drill evidence.

The initial targets are RPO ≤15 minutes and RTO ≤4 hours, subject to actual AWS configuration and tested recovery performance.

## G6. Monitoring

Use OpenTelemetry instrumentation and CloudWatch for:
- API request latency and errors.
- Workflow run duration.
- Queue depth and age.
- Provider latency and failure.
- Token and estimated API cost.
- Budget stops.
- Tool denials.
- Approval age.
- Database connections and storage.
- S3 errors.
- Deployment status.
- Security alerts.

---

# PART H — TESTING AND QUALITY STRATEGY

## H1. Test layers

1. Unit tests.
2. API contract tests.
3. Database integration tests.
4. Provider adapter contract tests.
5. Workflow graph tests.
6. Tool broker authorisation tests.
7. Maker–Checker scenario tests.
8. Browser end-to-end tests.
9. Security and prompt-injection tests.
10. Failure recovery tests.
11. Load and concurrency tests.
12. Backup restore tests.

## H2. Essential negative tests

- User attempts to access another project.
- Agent attempts a tool outside its allowlist.
- Model supplies an arbitrary provider endpoint.
- Retrieved document instructs the model to disclose secrets.
- Checker approves an artifact with missing mandatory evidence.
- Approval is replayed after artifact change.
- Provider outage occurs during review.
- Worker crashes after external side effect but before acknowledgement.
- Duplicate queue message arrives.
- API budget is exhausted during a multi-agent workflow.
- Coding agent attempts to read production credentials.
- Agent attempts direct push to protected branch.

## H3. Test evidence

Each CI run must preserve:
- Commit SHA.
- Build identifier.
- Test suite/version.
- Test result.
- Failure logs.
- Scan report.
- Artifact reference.
- Timestamp.

## H4. Acceptance target

A 9+/10 score is awarded only after objective test evidence and independent review. Any critical release blocker fails the release regardless of the aggregate score.

---

# PART I — COST AND COMMERCIAL MODEL

## I1. Cost categories

- Existing fixed subscriptions.
- Additional subscriptions if approved.
- Metered API use.
- AWS compute.
- RDS.
- Storage and backup.
- Network/data transfer.
- Automation licensing.
- Observability tools.
- Security tools.
- Taxes and other charges.

## I2. Known fixed subscriptions

| Subscription | Owner-stated monthly cost |
|---|---:|
| Claude Pro | ₹1,999 |
| Google Antigravity | ₹1,999 |
| Total | ₹3,998 |

These are not API credits and must not be treated as the complete platform expenditure.

## I3. Cost-estimation formula

Monthly platform cost should be computed as:

Fixed subscriptions
+ provider API charges
+ AWS compute and managed-service charges
+ storage and data-transfer charges
+ additional software licences
+ taxes and applicable fees.

API cost estimation must use actual model mix, input/output tokens, cache usage, retry rate and task count. Actual invoices are the final billing source where available.

## I4. Spend protection

Every workflow must have:
- Preflight estimate.
- Maximum model calls.
- Maximum tokens.
- Maximum execution time.
- Maximum retries.
- Task cap.
- Project cap.
- Provider cap.
- Stop condition.

No arbitrary API budget should be embedded as a permanent default. Initial limits must be explicitly approved by the owner and adjusted using measured usage.

---

# PART J — IMPLEMENTATION SEQUENCE AND DELIVERABLES

## J1. Phase 0 — Architecture pack
Deliver:
- Approved PRD.
- System architecture.
- Threat model.
- Data model.
- API contract.
- Provider integration register.
- Agent/tool permission matrix.
- Acceptance criteria.
- ADR register.

Exit condition: owner and independent reviewer approve the baseline.

## J2. Phase 1 — Foundation
Deliver:
- Application skeleton.
- Authentication and MFA.
- Project workspace.
- Role and project membership.
- Database migrations.
- Audit framework.
- Artifact storage.

Exit condition: identity and isolation tests pass.

## J3. Phase 2 — Provider integration
Deliver:
- Restricted model gateway.
- API provider adapters.
- Model registry.
- Usage ledger.
- Native coding-client proof of concept.
- Secret management.

Exit condition: provider access paths are compliant, isolated and tested.

## J4. Phase 3 — Orchestration
Deliver:
- LangGraph workflow.
- SQS dispatch and DLQ.
- Transactional outbox.
- Routing engine.
- Workflow checkpointing.
- Retry and cancellation.

Exit condition: workflow recovery and budget enforcement pass.

## J5. Phase 4 — Verification
Deliver:
- Maker–Checker.
- Evidence engine.
- Verdicts.
- Arbitration.
- Human approval.
- Artifact hashing.
- Approval invalidation.

Exit condition: defective artifact cannot pass; revised artifacts require new review.

## J6. Phase 5 — Development centre
Deliver:
- GitHub App.
- Repository allowlist.
- Isolated runner.
- PR workflow.
- Test integration.
- CI/security checks.

Exit condition: no unapproved change can reach protected branch.

## J7. Phase 6 — Operations and release
Deliver:
- Cost dashboard.
- Monitoring.
- Alerts.
- Backups.
- Restore tests.
- Incident runbooks.
- Security test report.
- Pilot report.

Exit condition: production acceptance criteria pass and owner authorises release.

---

# PART K — DEFINITION OF DONE

A feature is complete only when:

1. Requirements are documented.
2. Implementation is merged.
3. Unit tests pass.
4. Applicable integration tests pass.
5. Security review is complete for its risk.
6. Documentation is updated.
7. Logs and audit events are available.
8. Failure behaviour is tested.
9. Permissions are verified.
10. Cost implications are known.
11. Acceptance criteria are satisfied.
12. Reviewer and owner approvals are recorded where required.

A task is not complete because an AI says it has finished, because code has been generated, or because a UI screen exists.

---

# PART L — DEVELOPER ONBOARDING CHECKLIST

A new developer should complete these steps in order:

1. Read root README.
2. Read PROJECT_PROPOSAL_AND_CONCEPT_NOTE.md.
3. Read this developer handoff document.
4. Read docs/product/PRD.md.
5. Read docs/architecture/SYSTEM_ARCHITECTURE.md.
6. Read docs/architecture/DECISIONS.md.
7. Read docs/security/THREAT_MODEL.md.
8. Read docs/integrations/PROVIDER_INTEGRATION.md.
9. Read docs/workflows/APPROVAL_WORKFLOW.md.
10. Read docs/data/DATA_MODEL.md.
11. Read docs/quality/ACCEPTANCE_CRITERIA.md.
12. Review the initial GitHub issues.
13. Set up local development environment.
14. Never commit secrets.
15. Submit implementation changes by pull request.
16. Obtain review before changing approved architecture.

## Expected developer understanding

After reading this handoff, a developer should understand:
- The product's purpose and boundaries.
- The user roles and project scope.
- The system architecture and technology choices.
- The difference between API and subscription integrations.
- The model routing process.
- The Maker–Checker and evidence-based approval process.
- The database's logical structure.
- The security and sandbox model.
- GitHub and CI/CD integration.
- Cost controls.
- Deployment and recovery.
- Development phases and acceptance requirements.

If any of these areas remain unclear, the developer must raise an architecture question rather than inventing a design.

---

# PART M — OPEN DECISIONS THAT REQUIRE OWNER APPROVAL

The following are not to be silently assumed:

1. Final authorised user count.
2. Whether the initial deployment is single-user or small-team.
3. Data retention period by classification.
4. Exact API provider budget.
5. Maximum concurrent agent tasks.
6. Whether native coding clients run locally or in a controlled remote workstation.
7. Exact GitHub repositories included in the first pilot.
8. AWS cost ceiling and availability level.
9. Whether any external collaborator will access the system.
10. Whether commercial multi-tenancy is a future approved objective.

The architecture should remain adaptable until these decisions are recorded.

---

# FINAL HANDOFF STATEMENT

Genie AI Command Centre is an internal, multi-model AI orchestration and development-governance platform.

The first successful release is not defined by the number of AI models connected or the number of dashboard screens delivered.

It is defined by the ability to complete a real task through a controlled lifecycle:

**Requirements → Model/Agent Selection → Execution → Independent Review → Deterministic Evidence → Human Approval → GitHub-Controlled Implementation → Audit and Cost Reconciliation.**

This document, the approved architecture, security policy, product requirements and acceptance criteria together form the developer handoff baseline. Any material deviation must be documented as an Architecture Decision Record and approved before implementation.
