# Product Requirements Document

## 1. Purpose

Genie AI Command Centre (GACC) is an internal control and orchestration platform for managing multiple AI providers, projects, workflows, development tools, verification gates and costs.

## 2. Users and roles

- Owner: final authority for project policy and high-risk approvals.
- Administrator: manages users, integrations, model registry and operational settings.
- Project manager: creates projects, tasks and acceptance criteria.
- Developer: works on permitted development tasks.
- Reviewer: reviews deliverables and evidence.
- Read-only user: views authorised project information.
- Service agent: non-human identity with narrowly scoped permissions.

## 3. Primary use cases

1. Create and manage isolated project workspaces.
2. Submit a task with explicit requirements and acceptance criteria.
3. Route the task to a suitable approved model or native coding agent.
4. Review the output independently.
5. Run deterministic tests and evidence collection.
6. Escalate disagreement or high-risk results.
7. Obtain human approval.
8. Version and record accepted artifacts.
9. Control repository changes and deployments.
10. Reconcile provider usage and actual expenditure.

## 4. Functional requirements

### Project management
- Projects have stable IDs, owners, members, data classification and repository allowlists.
- Project instructions and approved artifacts are versioned.
- Retrieval must enforce project and document permissions.

### Task management
- Every task has objective, scope, constraints, acceptance criteria, risk level, project ID and budget.
- Tasks have immutable execution history and explicit state transitions.
- Duplicate submissions and side effects are controlled using idempotency keys.

### Provider and model management
- Maintain an administrator-managed provider/model registry.
- Support API connectors through LiteLLM where officially supported.
- Support native subscription tools through their official client interfaces only.
- Record model identity, version, provider, capabilities, data eligibility, pricing metadata and status.
- Disable or replace deprecated/unavailable models through controlled configuration.

### Routing
- Classify task and data sensitivity.
- Filter models by capability and policy before cost optimisation.
- Record why each model was selected.
- Enforce provider, project, workflow and task budgets.
- Fallback only to approved models with compatible data policy and capabilities.

### Verification
- Maker and Checker must be distinct execution identities.
- Checker receives source requirements and artifact, not just the Maker's summary.
- Findings must reference requirements, files, test cases or evidence.
- Missing evidence cannot be treated as PASS.
- Changed artifacts invalidate the earlier approval.

### Approval
- Critical and high-risk actions require explicit human approval.
- Approval is bound to artifact hash, task, scope and expiry.
- Approval cannot be reused for a changed artifact or materially changed action.
- Timeouts leave the workflow pending or cancelled, never implicitly approved.

### Development execution
- Agents operate in isolated tasks/containers.
- No unrestricted production shell or credentials.
- Changes are submitted through GitHub pull requests.
- Protected branch and CI rules are mandatory for production repositories.

### Cost intelligence
- Separate fixed subscriptions, API estimates, provider-reported usage, actual invoices and cloud costs.
- Never show estimates as actual billing.
- Enforce pre-execution spend ceilings and stop conditions.

## 5. Non-functional requirements

- Strong project-level isolation.
- Least-privilege identity and tool permissions.
- Durable workflow state and idempotent external actions.
- Auditable security-sensitive operations.
- Encrypted transport and storage.
- Backup and restoration capability.
- Observability for workflow, provider, queue and infrastructure failures.
- Maintainable modular architecture.
- Cost-efficient operation with measurable scale triggers.

## 6. Out of scope for MVP

- Public multi-tenant SaaS offering.
- Customer subscription billing.
- Autonomous production deployment.
- Arbitrary marketplace tool installation.
- Unrestricted browser or shell agents.
- Self-hosted vector database without demonstrated need.
- Self-hosted Langfuse stack.

## 7. MVP success

The MVP is successful when one complete task can be created, executed, independently checked, deterministically tested, rejected and revised, human-approved, recorded with an immutable artifact hash, and reconciled against model usage.
