# Agent Execution and Tool Permission Model

**Project:** Genie AI Command Centre (GACC)  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** consistency review items M3 (agent/tool permission matrix), C7 (Checker independence), C9 (idempotency scope)

## Principles

1. **Agents are service identities, distinct from human users.** Every agent has its own identity (service agent in Cognito or a dedicated IAM role), scoped to one task at a time.
2. **Least privilege by default.** An agent may invoke only tools on its task-scoped allowlist, with arguments validated against typed schemas.
3. **Maker and Checker are separate execution identities.** The Checker runs in a separate LangGraph node, potentially a different model/prompt version than the Maker, and receives only the original requirements + artifact — never the Maker's conclusion as the source of truth.
4. **All tool calls pass through the tool broker.** No agent calls a tool directly; the broker validates identity, task, project, tool, arguments, data classification, action risk, budget, approval requirement, rate/step limits before forwarding.
5. **No unrestricted production access.** Agents never receive production credentials, never write to production databases, never bypass branch protection.
6. **Isolated, disposable execution.** Each coding task runs in an ephemeral environment; the environment is destroyed after completion.

## Agent roles

| Role | Purpose | Typical tools |
|---|---|---|
| planner | Decomposes task into steps, estimates | read-only project knowledge, task API |
| researcher | Gathers sources for research tasks | web search (restricted), document retrieval |
| maker | Produces the artifact | code edit, file write, model API (via LiteLLM) |
| checker | Independent review of requirements + artifact | read-only review, evidence query |
| tester | Runs deterministic tests | test runner, lint, type check |
| security-reviewer | Security scan | dependency scan, SAST, secret scan |
| arbitrator | Resolves maker/checker disagreement | review aggregation, escalation API |
| coding-agent | Executes GitHub PR changes | isolated runner (read/write scoped repo files) |
| release-assistant | Prepares release artifacts | PR creation (approval-gated), not deployment |

## Tool broker validation checklist

For every tool invocation the broker checks, in order:

1. Agent identity is valid and active.
2. Task identity exists and agent is assigned to it.
3. Project membership: agent's task belongs to a project the agent may access.
4. Tool is on the task's allowlist (`ToolDefinition` active, `permissionPolicy` permits the agent role).
5. Argument schema validates (`ToolDefinition.schemaVersion` + JSON Schema).
6. Data classification of inputs/outputs is permitted for this agent/task.
7. Action risk (low/medium/high/critical) is within the agent's authority; critical actions require prior human approval.
8. Budget: task/project/provider cap not exhausted (delegates to CostGuard).
9. Approval requirement: if the action needs approval, a valid unexpired approval record exists and is bound to the current artifact hash/action.
10. Rate and step limits: per-agent call count and workflow step count within bounds.

Denials are recorded as `ToolInvocation.status = denied` with an audit event.

## Tool allowlist (initial)

| Tool | Risk | Allowed roles | Approval required? |
|---|---|---|---|
| `project.read` | low | all project members | No |
| `task.read` | low | all project members | No |
| `task.update` | medium | project_manager, owner, administrator | No (own project) |
| `model.invoke` (LiteLLM) | medium | maker, researcher | No (within budget cap) |
| `artifact.create` | medium | maker | No |
| `artifact.version.create` | medium | maker | No |
| `review.create` | medium | checker, security-reviewer | No |
| `approval.request` | high | workflow (system) | Yes — human |
| `approval.decide` | critical | owner, administrator | Yes — the approver themself |
| `github.pr.create` | high | coding-agent, release-assistant | Yes — tied to task approval |
| `github.branch.create` | medium | coding-agent | No (task branch only) |
| `sandbox.execute` | high | coding-agent, tester | Yes — isolated env only |
| `secret.read` | critical | none (service identity only) | Yes — rotation-gated |
| `deployment.trigger` | critical | release-assistant | Yes — separate release approval |

## Sandbox execution model

For each coding task:

1. Create isolated, disposable environment (ECS Fargate task or equivalent).
2. Mount only approved repository paths (task's linked repository).
3. Use ephemeral credentials scoped to that repository.
4. Limit CPU, memory, execution time.
5. Restrict network destinations (approved provider APIs + GitHub only).
6. Disable privileged container mode; do not mount host Docker socket.
7. Prevent access to instance metadata credentials.
8. Capture logs and artifacts to S3.
9. Destroy environment after completion (success or failure).

For high-risk untrusted execution, use a separate build account/service rather than relying only on a container boundary.

## Checker independence (technical enforcement)

- The Checker node uses a **different model alias and/or prompt version** than the Maker node, recorded in `Review.reviewerModel` and `reviewerPromptVersion`.
- The Checker receives only: original task objective/scope/constraints, acceptance criteria, and the artifact. It does not receive the Maker's prompts, reasoning trace, or conclusion.
- Checker findings must reference evidence (requirement id, file:line, test case). Missing mandatory evidence ⇒ verdict `CONDITIONAL` or `FAIL`, never `PASS`.
- A changed artifact (new `contentHash`) invalidates the review; a new review is required.

## Side effects and idempotency

Side-effect operations (enumerated per consistency review C9):

- `github.pr.create`, `github.pr.update`, `github.branch.create`
- `deployment.trigger`, `deployment.rollback`
- `notification.send` (email/webhook/in-app)
- `approval.decide`
- `artifact.publish` (immutable S3 write)

Each side effect carries an `Idempotency-Key` recorded in `SideEffectLedger`. Retries look up the key; if `status = delivered`, the broker returns the cached result without re-executing. Duplicate SQS delivery is deduplicated by the same key.

## Permission matrix (role × tool)

| Tool | owner | administrator | project_manager | developer | reviewer | read_only | service_agent |
|---|---|---|---|---|---|---|---|
| project.read | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | own project |
| task.create | ✓ | ✓ | ✓ | ✓ | — | — | — |
| task.update | ✓ | ✓ | ✓ | own | — | — | assigned |
| task.execute | ✓ | ✓ | ✓ | ✓ | — | — | assigned |
| model.invoke | ✓ | ✓ | — | ✓ | — | — | assigned |
| artifact.create | ✓ | ✓ | — | ✓ | — | — | maker |
| review.create | ✓ | ✓ | — | — | ✓ | — | checker |
| approval.request | ✓ | ✓ | ✓ | — | — | — | workflow |
| approval.decide | ✓ | ✓ | — | — | — | — | — |
| github.pr.create | ✓ | ✓ | — | ✓ | — | — | coding-agent |
| sandbox.execute | ✓ | ✓ | — | ✓ | — | — | coding-agent/tester |
| secret.read | ✓ | — | — | — | — | — | service identity |
| deployment.trigger | ✓ | — | — | — | — | — | release-assistant |

✓ = permitted (subject to project scope and allowlist); — = not permitted.
