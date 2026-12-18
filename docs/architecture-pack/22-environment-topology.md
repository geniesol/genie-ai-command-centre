# Environment Topology and Deployment Specification

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** M15 (Deployment topology / IaC)

This specification defines the deployment topology and infrastructure as code structure for GACC.

## 1. Environment Separation

Development, staging, and production must use separate:

- Databases (separate RDS instances or logically isolated databases with separate credentials)
- Credentials (separate AWS Secrets Manager secrets, separate KMS keys where practical)
- S3 buckets or prefixes with enforced boundaries
- Provider API keys where practical
- GitHub environments (for protected production deploys)
- Deployment permissions (separate IAM roles / GitHub environment protection rules)
- Logging and retention settings

## 2. Per-Environment Detail

| Component | Development | Staging | Production |
|---|---|---|---|
| AWS Account | dev account | staging account | prod account |
| Region | ap-south-1 (or us-east-1 for dev) | ap-south-1 | ap-south-1 |
| RDS PostgreSQL | dev instance | staging instance | prod instance (multi-AZ) |
| S3 Artifacts | dev bucket | staging bucket | prod bucket (versioning) |
| SQS + DLQ | dev queue | staging queue | prod queue + DLQ |
| Cognito User Pool | dev pool | staging pool | prod pool (MFA enforced) |
| Secrets Manager | dev secrets | staging secrets | prod secrets |
| KMS Key | dev key | staging key | prod key |
| LiteLLM | dev deployment | staging deployment | prod deployment (restricted routes) |
| n8n | dev instance | staging instance | prod instance (boundary per C3) |
| GitHub | dev repo/team | staging repo | prod repo (protected branches) |
| ECS Fargate | dev service | staging service | prod service (private subnets) |
| ALB/WAF | dev | staging | prod (WAF enabled) |
| CloudWatch/OTel | dev | staging | prod |
| Native Clients | local workstation | controlled remote | controlled remote / user workstation |

## 3. Environment Promotion

Code promotes dev → staging → production only via pull request + CI gates.

Environment variables and secrets are never copied between environments; each is provisioned independently in its own account/secrets manager.

## 4. Infrastructure as Code

All environment infrastructure is defined in code (`infra/`) and reviewed via pull request. No manual console changes to staging or production. Drift detection is run as part of CI/CD.

## 5. Infrastructure as Code Structure

```
infra/
├── terraform/
│   ├── providers.tf          # Provider configurations
│   ├── variables.tf          # Variable definitions
│   ├── outputs.tf            # Output definitions
│   ├── vpc.tf                # VPC, subnets, routing
│   ├── ecs.tf                # ECS cluster, services, task definitions
│   ├── rds.tf                # RDS instance, parameter groups
│   ├── s3.tf                 # S3 buckets, policies
│   ├── sqs.tf                # SQS queues, DLQ
│   ├── cognito.tf            # Cognito user pool, client
│   ├── secrets.tf            # Secrets Manager secrets
│   ├── kms.tf                # KMS keys
│   ├── cloudwatch.tf         # CloudWatch alarms, dashboards
│   ├── environments/
│   │   ├── dev.tfvars        # Development variables
│   │   ├── staging.tfvars    # Staging variables
│   │   └── prod.tfvars       # Production variables
│   └── modules/
│       ├── vpc/              # VPC module
│       ├── ecs/              # ECS module
│       ├── rds/              # RDS module
│       ├── s3/               # S3 module
│       ├── sqs/              # SQS module
│       ├── cognito/          # Cognito module
│       └── kms/              # KMS module
├── containers/
│   ├── api.Dockerfile        # API container
│   ├── web.Dockerfile        # Web container
│   └── worker.Dockerfile     # Worker container
└── aws/
    ├── iam.tf                # IAM roles, policies
    └── policies.tf           # IAM policies
```

## 6. Network Topology

| Component | Development | Staging | Production |
|---|---|---|---|
| VPC | 10.0.0.0/16 | 10.1.0.0/16 | 10.2.0.0/16 |
| Public Subnets | 10.0.1.0/24 | 10.1.1.0/24 | 10.2.1.0/24 |
| Private Subnets | 10.0.2.0/24 | 10.1.2.0/24 | 10.2.2.0/24 |
| ALB | dev-alb | staging-alb | prod-alb (multi-AZ) |
| WAF | dev-waf | staging-waf | prod-waf |

## 7. Network Egress Controls

| Destination | Development | Staging | Production |
|---|---|---|---|
| Provider APIs | Allowed | Allowed | Allowed (restricted) |
| GitHub | Allowed | Allowed | Allowed |
| S3 | Allowed | Allowed | Allowed |
| Secrets Manager | Allowed | Allowed | Allowed |
| Other | Restricted | Restricted | Restricted |

**Rule:** Production outbound network is restricted to approved destinations only.

## 8. Environment Variables

| Variable | Development | Staging | Production |
|---|---|---|---|
| DATABASE_URL | Dev RDS | Staging RDS | Prod RDS (from Secrets Manager) |
| AWS_REGION | ap-south-1 | ap-south-1 | ap-south-1 |
| S3_ARTIFACTS_BUCKET | dev-bucket | staging-bucket | prod-bucket |
| SQS_TASK_QUEUE_URL | dev-queue | staging-queue | prod-queue |
| SQS_DLQ_URL | dev-dlq | staging-dlq | prod-dlq |
| COGNITO_USER_POOL_ID | dev-pool | staging-pool | prod-pool |
| COGNITO_CLIENT_ID | dev-client | staging-client | prod-client |
| LITELLM_BASE_URL | dev-litellm | staging-litellm | prod-litellm (restricted) |
| SECRETS_MANAGER_SECRET_PREFIX | dev/ | staging/ | prod/ |
| KMS_KEY_ID | dev-key | staging-key | prod-key |
| GITHUB_APP_ID | dev-app-id | staging-app-id | prod-app-id |
| GITHUB_APP_PRIVATE_KEY_REF | dev/private-key | staging/private-key | prod/private-key |
| GITHUB_WEBHOOK_SECRET_REF | dev/webhook-secret | staging/webhook-secret | prod/webhook-secret |
| N8N_WEBHOOK_URL | dev-n8n | staging-n8n | prod-n8n |
| N8N_WEBHOOK_SECRET_REF | dev/webhook-secret | staging/webhook-secret | prod/webhook-secret |
| LOG_LEVEL | debug | info | info |
| OTEL_EXPORTER_OTLP_ENDPOINT | dev-otel | staging-otel | prod-otel |

**Rule:** Secrets never committed to git. Local development uses `.env` (gitignored) populated from the dev AWS account or a local mock.

## 9. Deployment Process

1. Pull request
2. Dependency install from lockfile
3. Static type checks
4. Lint
5. Unit tests
6. Integration tests
7. Build
8. Dependency/container scan
9. Security checks
10. Review
11. Staging deployment
12. Smoke tests
13. Human production approval
14. Production rollout
15. Health checks
16. Rollback if release health fails

## 10. Backup and Recovery

| Component | Backup | Retention | Recovery |
|---|---|---|---|
| RDS PostgreSQL | Automated daily backups | 35 days | Point-in-time recovery |
| S3 Artifacts | Versioning enabled | 365 days | Object restore |
| Secrets Manager | Version history | 30 days | Secret version restore |
| CloudWatch Logs | Retention policy | 30 days | Log search |

**RPO Target:** 15 minutes or better  
**RTO Target:** 4 hours or better

**Note:** RPO and RTO targets are subject to actual AWS configuration and tested recovery performance.

## 11. Monitoring

| Component | Metrics | Alerts |
|---|---|---|
| API | Request rate, error rate, latency | High error rate, high latency |
| Workers | Queue depth, message age, worker count | High queue depth, high message age |
| Providers | Call duration, error rate, token usage | High error rate, high cost |
| Database | Query duration, connection count | High query duration, high connection count |
| S3 | Object operation rate, error rate | High error rate |
