# Initial Implementation Backlog

Priority: P0 = safety/governance/MVP blocker; P1 = MVP feature; P2 = later enhancement.

## P0 — Governance and security
- [ ] Define data classification and retention policy.
- [ ] Define user, service and agent permission matrix.
- [ ] Define tool broker policy and allowlist.
- [ ] Bind approvals to artifact hash, action, target and expiry.
- [ ] Define secret handling and credential rotation.
- [ ] Define prompt-injection and privilege-escalation tests.
- [ ] Define incident response procedure.
- [ ] Review provider terms for each integration.

## P0 — Platform foundation
- [ ] Next.js application.
- [ ] Fastify modular API.
- [ ] PostgreSQL and Prisma migrations.
- [ ] Cognito authentication and MFA.
- [ ] Projects and project membership.
- [ ] Project isolation enforcement.
- [ ] Append-only audit events.
- [ ] S3 artifact storage.

## P1 — Provider integrations
- [ ] Restricted LiteLLM deployment.
- [ ] OpenAI API connector.
- [ ] Anthropic API connector.
- [ ] Gemini API connector.
- [ ] DeepSeek API connector.
- [ ] Model registry and policy filters.
- [ ] Usage/cost recording and reconciliation.
- [ ] Supported Claude Code integration proof.
- [ ] Supported Antigravity CLI/ACP integration proof.
- [ ] Codex integration proof if required.

## P1 — Workflow and verification
- [ ] LangGraph workflow service.
- [ ] SQS dispatch and DLQ.
- [ ] Transactional outbox and idempotency.
- [ ] Task classifier and policy-first routing.
- [ ] Bounded retry, timeout and cancellation.
- [ ] Maker–Checker workflow.
- [ ] Evidence collection and structured reports.
- [ ] Human approval and resume.
- [ ] Arbitration workflow.

## P1 — Development Centre
- [ ] GitHub App and repository allowlist.
- [ ] Branch and PR workflow.
- [ ] Isolated coding runner.
- [ ] Unit and integration test integration.
- [ ] Playwright integration.
- [ ] Semgrep and dependency scanning.
- [ ] Protected branch and CI checks.
- [ ] Separate deployment approval.

## P1 — Operations
- [ ] Cost dashboard and budget enforcement.
- [ ] OpenTelemetry and CloudWatch alerts.
- [ ] Encrypted backup configuration.
- [ ] Restore test.
- [ ] Production deployment runbook.
- [ ] Security and end-to-end acceptance tests.

## P2 — Enhancements
- [ ] Model benchmark dashboard.
- [ ] pgvector if retrieval benchmark justifies it.
- [ ] Additional providers.
- [ ] Advanced analytics.
- [ ] Multi-organisation capability after commercial decision.
- [ ] Customer billing after commercial decision.
