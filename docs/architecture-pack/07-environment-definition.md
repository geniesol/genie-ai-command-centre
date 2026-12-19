# Environment Definition

**Project:** Genie AI Command Centre (GACC)  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** consistency review item M15 (deployment topology / IaC)

## Environment separation (mandatory)

Development, staging and production must use separate:

- Databases (separate RDS instances or logically isolated databases with separate credentials)
- Credentials (separate AWS Secrets Manager secrets, separate KMS keys where practical)
- S3 buckets or prefixes with enforced boundaries
- Provider API keys where practical
- GitHub environments (for protected production deploys)
- Deployment permissions (separate IAM roles / GitHub environment protection rules)
- Logging and retention settings

## Per-environment detail

| Component | Development | Staging | Production |
|---|---|---|---|
| AWS account | dev account | staging account | prod account |
| Region | ap-south-1 (or us-east-1 for dev) | ap-south-1 | ap-south-1 |
| RDS PostgreSQL | dev instance | staging instance | prod instance (multi-AZ) |
| S3 artifacts | dev bucket | staging bucket | prod bucket (versioning) |
| SQS + DLQ | dev queue | staging queue | prod queue + DLQ |
| Cognito user pool | dev pool | staging pool | prod pool (MFA enforced) |
| Secrets Manager | dev secrets | staging secrets | prod secrets |
| KMS key | dev key | staging key | prod key |
| LiteLLM | dev deployment | staging deployment | prod deployment (restricted routes) |
| n8n | dev instance | staging instance | prod instance (boundary per C3) |
| GitHub | dev repo/team | staging repo | prod repo (protected branches) |
| ECS Fargate | dev service | staging service | prod service (private subnets) |
| ALB/WAF | dev | staging | prod (WAF enabled) |
| CloudWatch/OTel | dev | staging | prod |
| Native clients | local workstation | controlled remote | controlled remote / user workstation |

## Environment promotion

Code promotes dev → staging → production only via pull request + CI gates. Environment variables and secrets are never copied between environments; each is provisioned independently in its own account/secrets manager.

## Infrastructure as Code

All environment infrastructure is defined in code (`infra/`) and reviewed via pull request. No manual console changes to staging or production. Drift detection is run as part of CI/CD.

## Environment variables (example, per environment)

Required in every environment:
- `DATABASE_URL` (PostgreSQL connection string, from Secrets Manager)
- `AWS_REGION`, `AWS_ACCOUNT_ID`
- `S3_ARTIFACTS_BUCKET`
- `SQS_TASK_QUEUE_URL`, `SQS_DLQ_URL`
- `COGNITO_USER_POOL_ID`, `COGNITO_CLIENT_ID`, `COGNITO_DOMAIN`
- `LITELLM_BASE_URL`, `LITELLM_ADMIN_KEY`
- `SECRETS_MANAGER_SECRET_PREFIX`
- `KMS_KEY_ID`
- `GITHUB_APP_ID`, `GITHUB_APP_PRIVATE_KEY_REF`, `GITHUB_WEBHOOK_SECRET_REF`
- `N8N_WEBHOOK_URL`, `N8N_WEBHOOK_SECRET_REF`
- `LOG_LEVEL`, `OTEL_EXPORTER_OTLP_ENDPOINT`

Optional per environment:
- `FEATURE_FLAGS` (JSON)
- `BUDGET_DEFAULT_CAP`, `BUDGET_CURRENCY`
- `MAX_WORKFLOW_STEPS`, `MAX_EXECUTION_TIME_SECONDS`

Secrets never committed to git. Local development uses `.env` (gitignored) populated from the dev AWS account or a local mock.
