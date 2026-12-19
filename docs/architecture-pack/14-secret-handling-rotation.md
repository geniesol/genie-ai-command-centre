# Secret Handling and Credential Rotation Policy

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** M5 (Secret handling and credential rotation procedure)

This specification defines how provider credentials, subscription accounts, and other secrets are stored, accessed, rotated, and revoked. It must be consistent with `docs/architecture-pack/schema.prisma` (Provider.credentialRef, ServicePrincipal.credentialRef) and `docs/architecture-pack/05-agent-tool-permission-model.md` (secret.read/secret.write restricted to Secret Rotation Service).

## 1. Secret Storage

| Secret Type | Storage Location | Access Method | Access Control |
|---|---|---|---|
| Provider API credentials | AWS Secrets Manager | Secrets Manager API | Service-principal IAM role; rotation-gated |
| Consumer subscription credentials | AWS Secrets Manager | Secrets Manager API | Service-principal IAM role; rotation-gated |
| GitHub App private key | AWS Secrets Manager | Secrets Manager API | Service-principal IAM role; rotation-gated |
| GitHub webhook secret | AWS Secrets Manager | Secrets Manager API | Service-principal IAM role; rotation-gated |
| Database credentials | AWS Secrets Manager / RDS | Secrets Manager API / IAM auth | Service-principal IAM role; rotation-gated |
| Encryption keys | AWS KMS | KMS API | IAM key policy; key-based access |

**Rule:** Secrets are never stored in PostgreSQL, application logs, frontend code, or environment variables committed to git. The database holds only `credentialRef` references to Secrets Manager.

## 2. Secret Access

| Access Pattern | Who | Approval Required | Audit |
|---|---|---|---|
| Read secret value | Secret Rotation Service | Rotation-gated human approval | Every read recorded in ToolInvocation |
| Write secret value | Secret Rotation Service | Rotation-gated human approval | Every write recorded in ToolInvocation |
| Rotate credential | Secret Rotation Service | Human approval per rotation request | Full audit trail |
| Revoke credential | Secret Rotation Service | Human approval | Every revocation recorded |

**Rule:** No human role (including Owner and Administrator) may directly read or write secret values using ordinary application permissions. No general-purpose AI agent may receive direct secret access.

## 3. Secret Rotation Flow

1. **Rotation request created:** A rotation request is created for a target credential reference (Secrets Manager reference only — never the secret value).
2. **Account owner identifies target credential reference:** The system identifies the target credential reference.
3. **Authorised human approves:** An authorised human (Owner/Administrator) approves the exact rotation operation.
4. **Execution broker validates:** The execution broker validates the approval, service principal, target, scope, and expiry.
5. **Secret Rotation Service performs operation:** The Secret Rotation Service performs the rotation through its restricted service identity.
6. **Result validated:** The result is validated; failure is not silently treated as success.
7. **New secret stored:** The new secret is stored in AWS Secrets Manager.
8. **Old credential revoked/retired:** The old credential is revoked or retired according to the approved rotation procedure.
9. **Audit evidence recorded:** Audit evidence is recorded (principalId, operation, target, outcome, evidenceRef).
10. **System confirms completion:** The system confirms completion without exposing the secret value.

**Rule:** Secret values must never appear in logs, AI prompts, tool results, audit payloads, or ordinary application database fields. A rotation failure must not silently leave the system in an apparently successful state.

## 3.1 Rotation Failure Handling

If rotation fails partway:
- The previous credential remains valid.
- The failed rotation is recorded as `FAILED` in the SideEffectLedger with idempotency-key deduplication so retries do not duplicate the operation.
- An alert is generated for the Operations Administrator.

## 3.2 Credential Lifecycle

| Stage | Action | Responsible Party |
|---|---|---|
| Provision | Create secret in Secrets Manager | Secret Rotation Service |
| Access | Read secret value | Secret Rotation Service (rotation-gated) |
| Rotate | Create new version, deactivate old | Secret Rotation Service (rotation-gated) |
| Revoke | Disable/revoke secret | Secret Rotation Service (human-approved) |
| Delete | Delete secret version | Secret Rotation Service (retention-policy-driven) |

## 4. Credential Reference in Database

The database stores only `credentialRef` (Secrets Manager ARN or reference), never the secret value:
- `Provider.credentialRef` — provider API credentials
- `ProviderConnection.webhookSecretRef` — GitHub webhook secret
- `ServicePrincipal.credentialRef` — service identity credentials

## 5. Rotation Schedule

| Credential Type | Rotation Frequency | Trigger |
|---|---|---|
| Provider API keys | Every 90 days or on suspicion of exposure | Scheduled or event-driven |
| Consumer subscription credentials | Every 90 days or on suspicion of exposure | Scheduled or event-driven |
| GitHub App private key | Every 90 days | Scheduled |
| GitHub webhook secret | Every 90 days | Scheduled |
| Database credentials | Every 90 days | Scheduled |
| Encryption keys | Per KMS key policy | Per KMS policy |

## 6. Revocation Process

1. Identify the credential to revoke.
2. Authorised human (Owner/Administrator) approves revocation.
3. Secret Rotation Service disables the secret in Secrets Manager.
4. All service principals using the credential are updated to use the new credential.
5. Audit event is recorded (principalId, operation, target, outcome, evidenceRef).
6. Affected workflows are paused until new credentials are in place.

## 7. Audit Requirements

Every secret access, rotation, revocation, or deletion must be recorded as an `AuditEvent` with:
- `principalId` — the service principal that performed the action
- `principalType` — `SERVICE`
- `eventType` — `secret.read`, `secret.write`, `secret.rotate`, `secret.revoke`, `secret.delete`
- `target` — the credential reference
- `outcome` — success/failure
- `evidenceRef` — reference to audit evidence

## 8. Consistency with Permission Model

- `secret.read` and `secret.write` are critical operations held exclusively by the Secret Rotation Service principal.
- Neither Owner nor Administrator may directly read or write secret values using ordinary application permissions.
- No general-purpose AI agent may receive direct secret access.
- Both the human matrix and agent matrix in `05-agent-tool-permission-model.md` show `secret.read` and `secret.write` as not permitted for all human and agent roles.
