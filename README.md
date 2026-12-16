# Genie AI Command Centre

A governed, multi-model AI workspace for project management, AI workflows, independent verification, software-development execution and cost control.

- **Architecture baseline:** 2.0
- **Repository status:** Documentation scaffold; implementation not yet started.
- **Repository:** `geniesol/genie-ai-command-centre`

## Global project documents (repository root)

1. [Project Proposal and Concept Note](PROJECT_PROPOSAL_AND_CONCEPT_NOTE.md) — purpose, business case, scope, users, use cases, operating model, costs, risks and success measures.
2. [Developer Handoff and Implementation Blueprint](DEVELOPER_HANDOFF_AND_IMPLEMENTATION_BLUEPRINT.md) — granular component requirements, workflows, interfaces, data model, security, deployment, testing, operations and developer onboarding.

These two root-level documents are the main entry point for a developer joining the project. The detailed architecture and policy documents under `docs/` provide the supporting specifications.

## Start here

1. [Product requirements](docs/product/PRD.md)
2. [System architecture](docs/architecture/SYSTEM_ARCHITECTURE.md)
3. [Architecture decisions](docs/architecture/DECISIONS.md)
4. [Provider integration policy](docs/integrations/PROVIDER_INTEGRATION.md)
5. [Security threat model](docs/security/THREAT_MODEL.md)
6. [Workflow and approval rules](docs/workflows/APPROVAL_WORKFLOW.md)
7. [Logical data model](docs/data/DATA_MODEL.md)
8. [Development roadmap](docs/roadmap/ROADMAP.md)
9. [Initial backlog](docs/roadmap/BACKLOG.md)
10. [Acceptance and release gates](docs/quality/ACCEPTANCE_CRITERIA.md)
11. [Operations baseline](docs/operations/OPERATIONS.md)
12. [Architecture diagram](docs/diagrams/ARCHITECTURE.mmd)

## Baseline technology

| Concern | Selection |
|---|---|
| Web UI | Next.js + TypeScript |
| Backend | Fastify + TypeScript |
| Architecture | Modular monolith control plane |
| AI workflows | LangGraph.js |
| API model gateway | Restricted LiteLLM |
| Native coding tools | Official supported Claude Code, Antigravity CLI/ACP and Codex interfaces |
| External automation | n8n |
| Database | PostgreSQL + Prisma |
| Durable dispatch | AWS SQS + dead-letter queue |
| Artifact storage | Amazon S3 |
| Identity | Amazon Cognito + MFA |
| Secrets/encryption | AWS Secrets Manager + KMS |
| Runtime | AWS ECS Fargate |
| CI/CD | GitHub Actions |
| Observability | OpenTelemetry + CloudWatch |

## Non-negotiable boundaries

- Consumer AI subscriptions are not generic API entitlements.
- Do not extract browser cookies, session tokens or OAuth credentials.
- Use provider APIs for autonomous backend inference unless a supported subscription-client integration explicitly permits the intended use.
- Keep native coding clients separate from the API gateway.
- AI agreement is not proof of correctness; evidence and deterministic tests are required.
- Agents receive least-privilege identities and isolated execution environments.
- No critical production action without explicit approval.
- API usage, fixed subscriptions, estimated costs and actual invoices must be reported separately.

## Repository visibility

The repository was observed as **public** during setup. Set it to **private** before adding confidential architecture, internal project documents, credential references or operational details.

## Delivery status

This is a documentation baseline, not a working application. Implementation status must be updated from merged code and test evidence, not estimates. See the roadmap and acceptance criteria.
