# Security Threat Model

## 1. Security objective

Protect project data, provider credentials, source code, approvals, infrastructure and spending from accidental or malicious use by humans, AI agents, external documents, tools and dependencies.

## 2. Assets

Provider API credentials; subscription accounts; GitHub credentials and repositories; AWS IAM roles and secrets; project documents and code; workflow state and approvals; budgets and billing; user identities; build artifacts and deployment credentials.

## 3. Trust boundaries

1. Browser to public application.
2. Public application to private API.
3. Control plane to workflow workers.
4. Agent to tool broker.
5. Agent to sandbox.
6. Gateway to external model providers.
7. Project A data to Project B retrieval.
8. CI runner to deployment environment.
9. n8n to connected third-party systems.

## 4. Threats and controls

### Prompt injection
Threat: instructions in documents, websites, code comments, issues or model responses cause unauthorised tool use.  
Controls: treat retrieved content as untrusted; separate instructions from data; typed tool schemas; enforce policy outside the model; human approval for high-impact operations; adversarial tests.

### Credential theft
Threat: secrets exposed through prompts, files, logs, environment dumps or compromised gateway.  
Controls: Secrets Manager/KMS, IAM task roles, no frontend secrets, log redaction, rotation, private gateway and outbound restrictions.

### Excessive agency
Threat: agent obtains broad repository, shell, cloud or deployment permissions.  
Controls: task-scoped identities, least privilege, allowlisted tools and arguments, ephemeral credentials, isolated runner and explicit approvals.

### Cross-project data leakage
Threat: retrieval or agent context crosses project boundary.  
Controls: project-scoped authorisation before retrieval, database row-level policy where appropriate, project-specific artifact access and negative access tests.

### Supply-chain compromise
Threat: malicious package, container or compromised gateway dependency.  
Controls: lockfiles, pinned versions/digests, provenance verification, vulnerability scanning, patch SLA, SBOM and dependency review.

### Uncontrolled spending
Threat: loops, retries or malicious tasks consume API budget.  
Controls: preflight estimate, task/project/provider caps, step/token limits, hard stop, circuit breaker, alerting and reconciliation.

### Duplicate side effects
Threat: retries repeat external actions.  
Controls: idempotency keys, transactional outbox, unique operation IDs, side-effect ledger and reconciliation.

### Approval replay or drift
Threat: approval reused after artifact or scope changes.  
Controls: bind approval to artifact hash, action, target, environment, scope, expiry and approver; invalidate on material change.

### Data retention and provider handling
Threat: confidential data is transmitted or retained contrary to policy.  
Controls: classification, minimisation, redaction, approved provider list, contractual review, retention configuration and audit.

## 5. Required controls before production

- MFA for administrators and privileged users.
- Role-based and project-scoped access.
- Service identities for agents.
- Restricted LiteLLM routes and admin access.
- No arbitrary caller-supplied provider endpoints.
- Isolated execution environments.
- GitHub App with repository-specific least privilege.
- Protected branches and required checks.
- Secrets Manager and KMS.
- WAF, rate limits and network egress controls.
- Audit events for privileged operations.
- Backups and verified restoration.
- Incident and credential-rotation runbooks.
- Prompt-injection and privilege-escalation red-team suite.

## 6. Release blockers

Any unresolved critical/high vulnerability, cross-project access failure, exposed secret, bypassable approval gate, unbounded tool execution or unbounded spend path blocks production release.

## 7. Incident response

For suspected provider credential or gateway compromise:
1. Disable affected route/agent.
2. Revoke and rotate credentials.
3. Preserve audit and system evidence.
4. Inspect outbound requests and repository changes.
5. Re-run integrity and vulnerability checks.
6. Restore from known-good state if necessary.
7. Record incident and corrective actions.
