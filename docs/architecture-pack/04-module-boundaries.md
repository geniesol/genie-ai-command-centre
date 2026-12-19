# Module Boundaries and Project Folder Structure

**Project:** Genie AI Command Centre (GACC)  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Architecture:** Modular monolith control plane + isolated workers (ADR-001)

## Logical modules

Each module owns a bounded domain, exposes an internal API, and is implemented as a folder under `packages/` or `apps/api/src/modules/`. Modules communicate via the control plane API and the transactional outbox, never by direct database access across module boundaries.

| Module | Responsibility | Depends on |
|---|---|---|
| `auth` | Cognito integration, session, MFA, role/project membership, service identities | — |
| `projects` | Project CRUD, members, repositories, classification, allowlists | auth |
| `tasks` | Task lifecycle, state machine, idempotency, acceptance criteria | auth, projects, cost |
| `workflow` | LangGraph orchestration, checkpoints, pause/resume/cancel | tasks, models, router, tool-broker |
| `models` | Provider/model registry, model metadata, benchmark records | — |
| `router` | Task classification, policy filtering, model selection, routing decision log | models, projects, cost |
| `cost` | Usage ledgers, budget enforcement (CostGuard), estimates, reconciliation | tasks, models, providers |
| `artifacts` | Artifact CRUD, versions, content hashes, S3 signed URLs, ingestion gates | projects, tasks |
| `reviews` | Maker–Checker reviews, findings, verdicts, review versions | tasks, artifacts |
| `evidence` | Deterministic evidence engine, test runs, schema validation | tasks, artifacts |
| `approvals` | Approval records bound to artifact hash/action, expiry, invalidation | tasks, artifacts, reviews |
| `dev-centre` | GitHub App, branch/PR workflow, isolated coding runner | tasks, artifacts, approvals |
| `tool-broker` | Tool allowlist, argument validation, identity/project/risk/approval checks | auth, projects, tasks |
| `audit` | Append-only audit events, audit query | all (via middleware) |
| `notifications` | n8n outbound triggers, in-app/email/webhook dispatch | tasks, approvals |
| `providers` | LiteLLM adapter boundary, provider health, usage recording | models, cost |

## Runtime services

- `apps/web` — Next.js dashboard (presentation only; no provider or cloud secrets)
- `apps/api` — Fastify modular API (auth, authorisation, policy enforcement; mounts all modules)
- `apps/worker` — LangGraph workflow workers (stateful orchestration, bounded permissions)
- `apps/native-runner` — Controlled native agent runner (isolated execution through supported clients)

## Project folder structure

```
genie-ai-command-centre/
├── .github/
│   ├── workflows/              # CI/CD: build, test, lint, security scan, deploy
│   └── CODEOWNERS
├── apps/
│   ├── web/                    # Next.js dashboard
│   │   ├── src/
│   │   │   ├── app/            # App Router routes
│   │   │   ├── components/     # UI components (presentation only)
│   │   │   ├── lib/            # API client, auth helpers, validation
│   │   │   └── styles/
│   │   ├── package.json
│   │   ├── next.config.ts
│   │   └── tsconfig.json
│   ├── api/                    # Fastify control plane
│   │   ├── src/
│   │   │   ├── modules/        # one folder per logical module above
│   │   │   │   ├── auth/
│   │   │   │   ├── projects/
│   │   │   │   ├── tasks/
│   │   │   │   ├── workflow/
│   │   │   │   ├── models/
│   │   │   │   ├── router/
│   │   │   │   ├── cost/
│   │   │   │   ├── artifacts/
│   │   │   │   ├── reviews/
│   │   │   │   ├── evidence/
│   │   │   │   ├── approvals/
│   │   │   │   ├── dev-centre/
│   │   │   │   ├── tool-broker/
│   │   │   │   ├── audit/
│   │   │   │   └── notifications/
│   │   │   ├── plugins/        # auth, audit, correlation-id, error handling
│   │   │   ├── lib/            # prisma client, sqs, s3, secrets
│   │   │   └── index.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── worker/                 # LangGraph workers
│   │   ├── src/
│   │   │   ├── graphs/         # LangGraph workflow definitions
│   │   │   ├── nodes/          # maker, checker, router, evidence, approval nodes
│   │   │   └── index.ts
│   │   └── package.json
│   └── native-runner/          # isolated native agent runner
│       ├── src/
│       │   ├── runners/        # claude-code, antigravity, codex
│       │   └── sandbox/
│       └── package.json
├── packages/
│   ├── db/                     # Prisma schema + migrations
│   │   ├── schema.prisma
│   │   └── migrations/
│   ├── config/                 # shared config (env validation, feature flags)
│   ├── types/                  # shared TypeScript types
│   ├── logger/                 # structured logging (OpenTelemetry)
│   └── eslint-config/
├── openapi/                    # OpenAPI source of truth
│   └── openapi.yaml
├── tests/
│   ├── unit/
│   ├── api-contract/
│   ├── integration/
│   ├── security/               # prompt injection, privilege escalation, cross-project
│   ├── e2e/                    # Playwright browser tests
│   └── fixtures/
├── infra/
│   ├── terraform/              # or aws-cdk: VPC, ECS, RDS, S3, SQS, Cognito, Secrets Manager
│   └── k8s/                    # if used
├── docs/
│   ├── architecture-pack/      # this pack
│   ├── product/, architecture/, data/, ...
│   └── ADRs/
├── .env.example
├── .gitignore
├── docker-compose.yml          # local dev: postgres, localstack (sqs/s3), liteLLM mock
├── package.json                # workspace root
├── pnpm-workspace.yaml         # or npm/yarn workspaces
├── tsconfig.base.json
└── README.md
```

## Module boundary rules

1. **No cross-module database imports.** Module A may not import Module B's Prisma models directly. Communication is via the module's exported service functions or the control-plane API.
2. **Auth module is the gate.** Every module's entrypoint checks the authenticated user's roles and project membership via the auth module.
3. **Audit is cross-cutting.** All modules emit audit events through the shared audit middleware; no module writes audit rows directly outside the audit service.
4. **S3 access is via artifacts module only.** Other modules request signed URLs; no module calls S3 directly.
5. **Worker modules have no HTTP inbound.** Workers consume SQS only; the API enqueues work via the outbox.
6. **No direct production writes by workers.** Workers run with least-privilege IAM task roles; production writes require separate human release approval.

## Shared libraries

- `packages/db` — single Prisma client instance, migration management
- `packages/config` — Zod-validated environment configuration; fails fast on missing required vars
- `packages/logger` — structured JSON logging with correlation ID propagation across API and workers
- `packages/types` — shared TypeScript types (Project, Task, Artifact, Approval, etc.)
