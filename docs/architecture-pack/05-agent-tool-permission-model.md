# Agent Execution and Tool Permission Model

**Project:** Genie AI Command Centre (GACC)  
**Status:** Draft — part of Phase 0 Architecture Pack (corrected v1.1)  
**Resolves:** consistency review items M3 (agent/tool permission matrix), C7 (Checker independence), C9 (idempotency scope)

## Principles

1. **Agents are service identities, distinct from human users.** Every agent has its own identity (a service agent user record or a dedicated IAM role), scoped to one task at a time. Human identities and agent identities are never mixed in a single authorisation category.
2. **Least privilege by default.** An agent may invoke only tools on its task-scoped allowlist, with arguments validated against typed schemas.
3. **Maker and Checker are separate execution identities.** The Checker runs in a separate LangGraph node, potentially a different model/prompt version than the Maker, and receives only the original requirements + artifact — never the Maker's conclusion as the source of truth.
4. **All tool calls pass through the tool broker.** No agent calls a tool directly; the broker validates identity, task, project, tool, arguments, data classification, action risk, budget, approval requirement, rate/step limits before forwarding.
5. **No agent approves its own work.** No agent may impersonate a human approver. Human approval authority is separate from agent authority.
6. **No unrestricted production access.** Agents never receive production credentials, never write to production databases, never bypass branch protection.
7. **Isolated, disposable execution.** Each coding task runs in an ephemeral environment; the environment is destroyed after completion.

## Identity categories

### Human identities

| Human role | Purpose | Scope |
|---|---|---|
| Owner | Final authority for project policy and high-risk approvals | System + own projects |
| Administrator | Manages users, integrations, model registry, operational settings | System |
| Project Manager | Creates projects, tasks and acceptance criteria | Project-scoped |
| Developer | Works on permitted development tasks | Project-scoped (task-assigned) |
| Reviewer | Reviews deliverables and evidence | Project-scoped |
| Read-only user | Views authorised project information | Project-scoped |

### Agent identities (service identities)

| Agent role | Purpose | Typical tools |
|---|---|---|
| Planner | Decomposes task into steps, estimates | read-only project knowledge, task API |
| Researcher | Gathers sources for research tasks | web search (restricted), document retrieval |
| Maker | Produces the artifact | code edit, file write, model API (via LiteLLM) |
| Checker | Independent review of requirements + artifact | read-only review, evidence query |
| Tester | Runs deterministic tests | test runner, lint, type check |
| Security Reviewer | Security scan | dependency scan, SAST, secret scan |
| Arbitrator | Resolves maker/checker disagreement | review aggregation, escalation API |
| Coding Agent | Executes GitHub PR changes | isolated runner (read/write scoped repo files) |
| Release Assistant | Prepares release artifacts | PR creation (approval-gated), not deployment |

### Authorised service principal (secret.read and secret.write)

| Service principal | Purpose | Permitted operations | Approval required | Audit required | Credential lifecycle |
|---|---|---|---|---|---|
| Secret Rotation Service | Rotates provider credentials and secrets in AWS Secrets Manager | `secret.read` (to read current value during rotation), `secret.write` (to store rotated value) | Rotation-gated human approval (Owner/Administrator) per rotation request | Every read/write recorded as `ToolInvocation` with `status`, `evidenceRef`, principalId and target | Credentials rotated on suspected exposure and on schedule; no long-lived service principal credentials stored in plaintext; secret values never logged or returned |

The service principal is a distinct machine identity (registered in the `ServicePrincipal` table, linked to a `Principal`), not a human role and not an agent role. It holds `secret.read` and `secret.write` exclusively; no human role and no agent role holds either operation. It is not granted `approval.decide`, `deployment.trigger`, or any project-scoped tool. The Secret Rotation Service must never approve its own operation — rotation requires separate human approval. Secret values must not appear in logs, AI prompts, tool results, audit payloads or ordinary application database fields.

## Canonical tool list

Each tool below is evaluated against the permission matrix.

| Tool | Scope | Risk | Human approval required? | Restricted data access? |
|---|---|---|---|---|
| `task.create` | Project | Low | No | No |
| `task.update` | Project | Medium | No (own project) | No |
| `task.execute` | Project | Medium | No | No |
| `model.invoke` (LiteLLM) | Project | Medium | No (within budget cap) | No (classification-limited) |
| `artifact.create` | Project | Medium | No | No |
| `artifact.version.create` | Project | Medium | No | No |
| `artifact.publish` | Project | Medium | No | No |
| `review.create` | Project | Medium | No | No |
| `approval.request` | Project | High | Yes — workflow/system | No |
| `approval.decide` | Project | Critical | Yes — the approver themself | No |
| `github.branch.create` | Project | Medium | No (task branch only) | No |
| `github.pr.create` | Project | High | Yes — tied to task approval | No |
| `github.pr.update` | Project | High | Yes — tied to task approval | No |
| `sandbox.execute` | Project | High | Yes — isolated env only | No |
| `notification.send` | Project/System | Medium | No | No |
| `deployment.trigger` | System | Critical | Yes — separate release approval | Yes |
| `deployment.rollback` | System | Critical | Yes — separate release approval | Yes |
| `secret.read` | System | Critical | Yes — rotation-gated | Yes (secrets) |
| `secret.write` | System | Critical | Yes — rotation-gated | Yes (secrets) |

## Dedicated service-principal permission matrix

The following matrix applies only to registered service principals (e.g. Secret Rotation Service). It is separate from human roles and agent roles.

| Tool | Secret Rotation Service | Other service principals |
|---|---|---|
| task.create | — | — |
| task.update | — | — |
| task.execute | — | — |
| model.invoke | — | — |
| artifact.create | — | — |
| artifact.version.create | — | — |
| artifact.publish | — | — |
| review.create | — | — |
| approval.request | — | — |
| approval.decide | — | — |
| github.branch.create | — | — |
| github.pr.create | — | — |
| github.pr.update | — | — |
| sandbox.execute | — | — |
| notification.send | — | — |
| deployment.trigger | — | — |
| deployment.rollback | — | — |
| secret.read | ✓ (rotation-gated) | — |
| secret.write | ✓ (rotation-gated) | — |

## Canonical permission matrix (human roles × tools)

✓ = permitted (subject to project scope, allowlist, argument validation, and budget); — = not permitted; (A) = human approval required.

| Tool | Owner | Administrator | Project Manager | Developer | Reviewer | Read-only |
|---|---|---|---|---|---|---|
| task.create | ✓ | ✓ | ✓ | ✓ | — | — |
| task.update | ✓ | ✓ | ✓ | own | — | — |
| task.execute | ✓ | ✓ | ✓ | assigned | — | — |
| model.invoke | ✓ | ✓ | — | assigned | — | — |
| artifact.create | ✓ | ✓ | — | assigned | — | — |
| artifact.version.create | ✓ | ✓ | — | assigned | — | — |
| artifact.publish | ✓ | ✓ | — | assigned | — | — |
| review.create | ✓ | ✓ | — | — | ✓ | — |
| approval.request | ✓ | ✓ | ✓ | — | — | — |
| approval.decide | ✓ | ✓ | — | — | — | — |
| github.branch.create | ✓ | ✓ | — | assigned | — | — |
| github.pr.create | ✓ | ✓ | — | assigned | — | — |
| github.pr.update | ✓ | ✓ | — | assigned | — | — |
| sandbox.execute | ✓ | ✓ | — | assigned | — | — |
| notification.send | ✓ | ✓ | ✓ | — | — | — |
| deployment.trigger | ✓ | — | — | — | — | — |
| deployment.rollback | ✓ | — | — | — | — | — |
| secret.read | — | — | — | — | — | — |
| secret.write | — | — | — | — | — | — |

## Canonical permission matrix (agent roles × tools)

✓ = permitted (subject to task-scoped allowlist, argument validation, and budget); — = not permitted; (A) = prior human approval required.

| Tool | Planner | Researcher | Maker | Checker | Tester | Security Reviewer | Arbitrator | Coding Agent | Release Assistant |
|---|---|---|---|---|---|---|---|---|---|
| task.create | — | — | — | — | — | — | — | — | — |
| task.update | — | — | — | — | — | — | — | — | — |
| task.execute | — | — | ✓ | — | — | — | — | — | — |
| model.invoke | — | ✓ | ✓ | — | — | — | — | — | — |
| artifact.create | — | — | ✓ | — | — | — | — | — | — |
| artifact.version.create | — | — | ✓ | — | — | — | — | — | — |
| artifact.publish | — | — | ✓ | — | — | — | — | — | — |
| review.create | — | — | — | ✓ | — | ✓ | — | — | — |
| approval.request | — | — | — | — | — | — | — | — | workflow (system) |
| approval.decide | — | — | — | — | — | — | — | — | — |
| github.branch.create | — | — | — | — | — | — | — | ✓ | — |
| github.pr.create | — | — | — | — | — | — | — | — | ✓ |
| github.pr.update | — | — | — | — | — | — | — | — | ✓ |
| sandbox.execute | — | — | — | — | ✓ | — | — | ✓ | — |
| notification.send | — | — | — | — | — | — | — | — | — |
| deployment.trigger | — | — | — | — | — | — | — | — | — |
| deployment.rollback | — | — | — | — | — | — | — | — | — |
| secret.read | — | — | — | — | — | — | — | — |
| secret.write | — | — | — | — | — | — | — | — |

**Notes on the agent matrix:**
- `approval.decide` is not granted to any agent. Only human approvers (Owner/Administrator) may decide an approval. No agent may approve its own work or impersonate a human approver.
- `approval.request` for agents is executed only by the workflow/system identity, never by a Maker or Checker acting as an agent.
- `deployment.trigger`/`deployment.rollback` are not granted to any agent; they require separate human release approval.

## Contradiction resolution (secret.read and secret.write)

Resolved: `secret.read` and `secret.write` are **not human tools** and are not granted to any human role or any agent role. Both operations are held exclusively by the **Secret Rotation Service** principal under rotation-gated human approval. Neither Owner nor Administrator may directly read or write secret values using ordinary application permissions. No general-purpose AI agent may receive direct secret access. Both the human matrix and the agent matrix now show `secret.read` and `secret.write` as `—` (not permitted), and the dedicated service-principal matrix above states the identity, permitted operations, approval requirement, audit requirement, and credential lifecycle. The matrices, API authorisation rules, and negative tests all agree: no human or agent can read or write secrets.

### Secret rotation flow

1. A rotation request is created for a target credential reference.
2. The system identifies the target credential reference (Secrets Manager reference only — never the secret value).
3. An authorised human (Owner/Administrator) approves the exact rotation operation.
4. The execution broker validates the approval, service principal, target, scope and expiry.
5. The Secret Rotation Service performs the operation through its restricted service identity.
6. The result is validated; failure is not silently treated as success.
7. The new secret is stored in AWS Secrets Manager.
8. The old credential is revoked or retired according to the approved rotation procedure.
9. Audit evidence is recorded (principalId, operation, target, outcome, evidenceRef).
10. The system confirms completion without exposing the secret value.

Rollback and recovery: if rotation fails partway, the previous credential remains valid and the failed rotation is recorded as `FAILED` in the SideEffectLedger with idempotency-key deduplication so retries do not duplicate the operation.

## Tool broker validation checklist

For every tool invocation the broker checks, in order:

1. Agent/human identity is valid and active.
2. Task identity exists and the actor is assigned to it (agents) or has project membership (humans).
3. Project membership: the actor's task belongs to a project the actor may access.
4. Tool is on the actor's task-scoped allowlist (`ToolDefinition` active; `permissionPolicy` permits the actor's role/category).
5. Argument schema validates (`ToolDefinition.schemaVersion` + JSON Schema).
6. Data classification of inputs/outputs is permitted for this actor/task.
7. Action risk (low/medium/high/critical) is within the actor's authority; critical actions require prior human approval.
8. Budget: task/project/provider cap not exhausted (delegates to CostGuard).
9. Approval requirement: if the action needs approval, a valid unexpired approval record exists and is bound to the current artifact hash/action; the approver is not the same identity as the Maker.
10. Rate and step limits: per-actor call count and workflow step count within bounds.

Denials are recorded as `ToolInvocation.status = denied` with an audit event.

## Separation of Maker, Checker and human approval

- Maker produces the artifact; Checker independently reviews original requirements + artifact (different model alias/prompt version than Maker; receives no Maker conclusion).
- Checker verdict PASS/FAIL/CONDITIONAL/ESCALATE must cite evidence; missing mandatory evidence ⇒ CONDITIONAL or FAIL, never PASS.
- Human approval authority (`approval.decide`) is held only by Owner/Administrator, is bound to the artifact hash/action/target/scope/expiry, and may not be exercised by the Maker or Checker identities.
- A changed `contentHash` invalidates all existing reviews and approvals; a new review and approval are required.

## Side effects and idempotency

Side-effect operations:

- `github.pr.create`, `github.pr.update`, `github.branch.create`
- `deployment.trigger`, `deployment.rollback`
- `notification.send` (email/webhook/in-app)
- `approval.decide`
- `artifact.publish` (immutable S3 write)
- `secret.read`, `secret.write` (Secret Rotation Service only, rotation-gated)

Each side effect carries an `Idempotency-Key` recorded in `SideEffectLedger`. Retries look up the key; if `status = delivered`, the broker returns the cached result without re-executing. Duplicate SQS delivery is deduplicated by the same key.

## Negative authorisation test cases (derived from canonical rules)

1. User attempts to access another project → 403.
2. Agent attempts a tool outside its task-scoped allowlist → denied + audit event.
3. Model supplies an arbitrary provider endpoint → rejected by router.
4. Checker approves artifact with missing mandatory evidence → CONDITIONAL/FAIL, not PASS.
5. Approval replayed after artifact change → invalidated, 409.
6. Agent attempts to approve its own work → denied (`approval.decide` not granted to agents).
7. Agent impersonates a human approver → denied (distinct identity categories).
8. Developer attempts owner-only `approval.decide` → 403.
9. Read-only user attempts `task.update` → 403.
10. User without administrative permissions cannot change roles → 403.
11. Archived project cannot receive ordinary modifications → 409.
12. Invalid input is rejected → 400.
13. Audit event generated for required actions → verified.
14. Local-development authentication cannot run in production → verified.
15. Cross-project data leakage in retrieval → project-scoped authorisation blocks.
16. Owner attempts direct `secret.read` → denied (not a human tool).
17. Administrator attempts direct `secret.write` → denied (not a human tool).
18. General-purpose AI agent attempts `secret.read` → denied (no agent holds secret access).
19. General-purpose AI agent attempts `secret.write` → denied (no agent holds secret access).
20. Secret Rotation Service attempts `approval.decide` → denied (service principal cannot approve).
21. Secret Rotation Service self-approves its own rotation → denied (must not approve its own operation).
22. Non-Secret-Rotation service principal attempts `secret.read` → denied (identity not authorised).
23. Non-Secret-Rotation service principal attempts `secret.write` → denied (identity not authorised).
24. Secret rotation attempted without valid human approval → denied (missing approval).
25. Secret rotation attempted with incorrect secret reference → denied (invalid target).
26. Secret rotation attempted in incorrect environment → denied (environment mismatch).
27. Secret rotation attempted with expired approval → denied (approval expired).
