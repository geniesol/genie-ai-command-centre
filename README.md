# Genie AI Command Centre

A security-controlled, multi-model AI workspace for project management, model routing, workflow orchestration, independent verification, development execution and cost governance.

**Architecture baseline:** 2.0  
**Status:** Documentation baseline; implementation not yet started.  
**Repository:** `geniesol/genie-ai-command-centre`

## Objectives

- Centralise IICRS, Genie Learning and future project workspaces.
- Connect approved AI providers through a controlled API gateway.
- Preserve consumer subscriptions through supported native clients only.
- Orchestrate multi-agent workflows with durable state.
- Require evidence-based checks and authorised human approval for critical changes.
- Isolate coding agents and untrusted execution.
- Track API usage, fixed subscriptions, infrastructure and actual billing separately.

## Start here

1. [Product requirements](docs/product/PRD.md)
2. [System architecture](docs/architecture/SYSTEM_ARCHITECTURE.md)
3. [Security and threat model](docs/security/THREAT_MODEL.md)
4. [Provider integration policy](docs/integrations/PROVIDER_INTEGRATION.md)
5. [Data model](docs/data/DATA_MODEL.md)
6. [Workflow and approval specification](docs/workflows/APPROVAL_WORKFLOW.md)
7. [Development roadmap](docs/roadmap/ROADMAP.md)
8. [Acceptance and release gates](docs/quality/ACCEPTANCE_CRITERIA.md)

## Initial technology baseline

| Area | Selection |
|---|---|
| Web UI | Next.js + TypeScript |
| Backend | Fastify + TypeScript |
| Architecture | Modular monolith |
| Agent workflows | LangGraph.js |
| API model gateway | LiteLLM (isolated, restricted) |
| Native coding tools | Official supported Claude Code, Antigravity CLI/ACP and Codex interfaces |
| External automation | n8n |
| Database | PostgreSQL + Prisma |
| Durable dispatch | AWS SQS |
| Artifacts | Amazon S3 |
| Identity | Amazon Cognito + MFA |
| Secrets | AWS Secrets Manager + KMS |
| Runtime | AWS ECS Fargate |
| CI/CD | GitHub Actions |
| Observability | OpenTelemetry + CloudWatch |

## Important boundaries

- Subscription entitlements are not general-purpose APIs.
- Never extract browser tokens, cookies or credentials.
- API calls and subscription-client activity must be accounted separately.
- AI approval is not proof of correctness; deterministic evidence is required.
- Agents must not receive unrestricted production access.
- No production change without required CI checks and authorised approval.
- This repository currently contains design documents, not a working application.

## Delivery status

See [ROADMAP.md](docs/roadmap/ROADMAP.md). All implementation status must be updated from actual merged code and test evidence, not estimates.
