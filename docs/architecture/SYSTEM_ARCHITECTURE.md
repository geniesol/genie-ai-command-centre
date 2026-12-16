# System Architecture — Baseline 2.0

## 1. Architecture decision

Use a modular monolith for the control plane, with separately isolated workflow and execution workers. Do not begin with a microservice for every domain.

## 2. Logical planes

- **Control plane:** Next.js UI and Fastify API. Owns identity integration, projects, tasks, permissions, policy enforcement, approvals, audit records and cost controls.
- **Orchestration plane:** LangGraph.js manages AI workflow sequencing, checkpointing, pause/resume and escalation. PostgreSQL remains authoritative for business records and approvals.
- **API model plane:** LiteLLM routes approved API requests to model providers. It is a privileged service and must be isolated, patched, pinned, restricted and monitored.
- **Native agent plane:** A controlled runner invokes official supported clients such as Claude Code, Antigravity CLI/ACP and Codex. It must not extract browser sessions or convert subscription credentials into generic inference APIs.
- **Evidence plane:** Schema validation, tests, static analysis, dependency scanning, browser tests and artifact hashing.
- **Integration plane:** n8n handles external triggers, notifications, schedules and selected SaaS integrations. It is not the system of record or core approval engine.
- **Data plane:** PostgreSQL for records and workflow checkpoints; S3 for artifacts; SQS for durable dispatch; Secrets Manager/KMS for credentials and encryption.

## 3. Service boundaries

- Web UI: presentation only; no provider or cloud secrets.
- Fastify API: authentication, authorisation and policy enforcement.
- Workflow workers: stateful orchestration with bounded permissions.
- LiteLLM: approved API-provider routes only.
- Native agent runner: isolated execution through supported clients.
- Tool broker: validates identity, project scope, tool, arguments, risk and approval.
- Evidence service: records test runs and immutable evidence references.
- Approval service: decision bound to artifact hash and action scope.
- Cost service: records estimates, provider usage and invoice reconciliation.
- Audit service: append-only events for privileged actions.

## 4. Task lifecycle

1. User creates a task with acceptance criteria.
2. API checks membership, classification, policy and budget.
3. Task is persisted with an idempotency key.
4. Transactional outbox dispatches work to SQS after the database commit.
5. LangGraph classifies the task and selects an approved execution path.
6. API tasks use LiteLLM; native coding tasks use the supported agent runner.
7. Maker output is stored as an immutable artifact with a content hash.
8. Independent Checker reviews original requirements and artifact.
9. Evidence engine runs applicable deterministic checks.
10. Disagreement or high-risk findings escalate to arbitration or human review.
11. Approval binds exact artifact hash, action, target and expiry.
12. Approved implementation creates a GitHub pull request.
13. CI checks and protected branch rules enforce release conditions.
14. Deployment requires a separate authorised release action.
15. Usage and cost records are reconciled.

## 5. Subscription/API separation

- API providers are accessed through LiteLLM using provider-issued API credentials.
- Consumer subscriptions are accessed only through officially supported native-client interfaces.
- No cookie, browser-session or OAuth token scraping.
- Do not turn subscription entitlements into generic inference APIs.
- Provider terms and integration support must be rechecked before each adapter release.

## 6. Reliability

- SQS with a dead-letter queue for durable dispatch.
- Idempotency keys for every external side effect.
- Transactional outbox for reliable dispatch.
- Bounded retries with exponential backoff and jitter.
- Circuit breakers and provider concurrency limits.
- Workflow checkpointing, pause, cancellation and recovery.
- Dead-letter replay requires authorised action.
- No automatic approval on provider failure or timeout.

## 7. Deployment topology

Initial target:
- AWS region: Mumbai (ap-south-1), subject to service availability and connectivity validation.
- Public ingress: HTTPS load balancer and WAF.
- Private subnets: ECS services, workers and RDS.
- Cognito for human identity and MFA.
- RDS PostgreSQL for structured state.
- SQS for task dispatch.
- S3 for artifacts and backups.
- Secrets Manager/KMS for credentials and encryption.
- CloudWatch and OpenTelemetry for operations.
- GitHub Actions for CI/CD.

Development, staging and production must have separate configuration, credentials and data stores.

## 8. Scaling policy

Start with one modular API service and a small number of worker services. Scale workers independently based on queue depth, task concurrency and provider limits. Split modules only when measured load, security isolation or release cadence justifies it.

Do not add Redis, BullMQ, ClickHouse or a separate vector database without a documented need and measurable trigger.
