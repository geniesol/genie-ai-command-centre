# Development Roadmap

## Delivery strategy

Target 10–12 weeks for a hardened first production release, subject to scope, integration access and test results. A limited internal MVP may be available earlier, but must not be represented as production-ready before release gates pass.

## Phase 0 — Architecture and requirements (Week 1)
Deliverables: PRD, system architecture, threat model, data classification, logical data model, API contracts, agent/tool permission matrix, architecture decisions and acceptance criteria.  
Gate: independent architecture review and owner approval.

## Phase 1 — Foundation (Weeks 2–3)
Deliverables: Next.js dashboard, Fastify modular API, PostgreSQL/Prisma, Cognito/MFA, project workspaces, RBAC, project isolation, S3 artifacts and append-only audit framework.  
Gate: identity, permissions, isolation and backup tests pass.

## Phase 2 — Provider integrations (Weeks 3–4)
Deliverables: restricted LiteLLM, OpenAI API, Anthropic API, Gemini API, DeepSeek API, model registry, provider health/budget controls and native-client runner proof-of-concept.  
Gate: official auth paths verified, credentials isolated, usage logged and subscription/API accounting separated.

## Phase 3 — Orchestration and routing (Weeks 4–6)
Deliverables: LangGraph service, durable checkpoints, SQS/DLQ, task classifier, approved model routing, fallback rules, benchmark harness, cancellation and retry handling.  
Gate: routing explainable, bounded and recoverable.

## Phase 4 — Verification and approval (Weeks 5–7)
Deliverables: Maker–Checker, evidence collection, structured verdicts, arbitration, human approval, artifact hashing/versioning and approval invalidation.  
Gate: rejection, revision and approval tests pass; no implicit approval.

## Phase 5 — Development Centre (Weeks 6–8)
Deliverables: GitHub App, repository allowlist, branch/PR workflow, isolated coding runner, tests, Playwright, static analysis and CI integration.  
Gate: agents cannot bypass branch protection or access production secrets.

## Phase 6 — Cost, operations and security (Weeks 8–10)
Deliverables: cost dashboard, invoice reconciliation, OpenTelemetry, CloudWatch alerts, prompt-injection tests, dependency/container scanning, backups and incident runbooks.  
Gate: no critical/high security finding; spending and recovery controls verified.

## Phase 7 — Pilot and release (Weeks 10–12)
Pilot: IICRS architecture review, IICRS website audit, isolated code-change task and one Genie Learning task.  
Gate: end-to-end, security, reliability, cost and owner acceptance completed.

## Delivery rules

- Every phase has versioned deliverables and explicit acceptance criteria.
- No phase is complete based on effort or elapsed time alone.
- High-risk deliverables require independent review.
- Implementation status must reflect merged code and test evidence.
