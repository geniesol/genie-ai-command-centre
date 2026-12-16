# Operations and Runbook Baseline

## 1. Environments

Development, staging and production must use separate configuration, credentials, databases and deployment permissions.

## 2. Secrets

Use AWS Secrets Manager and KMS. Never commit secrets or log them. Rotate on suspected exposure. Provider keys must be scoped and independently revocable.

## 3. Backups

- Enable encrypted automated RDS backups.
- Define retention by data classification.
- Version critical S3 artifacts.
- Test database and artifact restoration.
- Store recovery runbooks outside the primary environment.

## 4. Monitoring

Monitor API availability/latency, workflow queue depth and age, agent duration/failures, provider errors/rate limits, API spend, approval queue age, security events, database health, S3 failures and SQS DLQ growth.

## 5. Incident response

For suspected credential compromise:
1. Disable affected integration.
2. Revoke and rotate credentials.
3. Preserve audit logs and evidence.
4. Inspect outbound activity and repository changes.
5. Run dependency and integrity checks.
6. Restore known-good state if needed.
7. Document incident and corrective action.

## 6. Change management

Version prompts, policies, model registry and workflows. Require review for production policy changes. Keep rollback paths. Record provider/model changes and rerun relevant benchmarks and regression tests after model or prompt changes.
