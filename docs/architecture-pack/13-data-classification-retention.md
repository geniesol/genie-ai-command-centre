# Data Classification and Retention Policy

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** M4 (Data classification and retention policy)

This specification defines the data classification model, retention periods by classification, deletion behavior, and data lifecycle rules for GACC. It must be consistent with the `DataClassification` enum in `docs/architecture-pack/schema.prisma` (`INTERNAL`, `CONFIDENTIAL`, `RESTRICTED`).

## 1. Data Classification Levels

| Classification | Description | Examples | Encryption at Rest | Encryption in Transit |
|---|---|---|---|---|
| INTERNAL | General project information not containing sensitive data | Project names, task titles, public documentation | AES-256 | TLS 1.2+ |
| CONFIDENTIAL | Sensitive project data requiring access control | Source code, artifact content, review findings, task descriptions | AES-256 + KMS | TLS 1.2+ |
| RESTRICTED | Highly sensitive data requiring strict access control and audit | Provider credentials, approval records with sensitive content, audit events with PII | AES-256 + KMS + customer-managed keys | TLS 1.2+ + mTLS where applicable |

## 2. Data Ownership

Every project-owned record carries `project_id` and is scoped to that project. Data ownership is established at project creation:
- The project owner is the data controller for project-scoped data.
- Service principals (e.g., Secret Rotation Service) own system-scoped data they create.
- Cross-project data sharing is prohibited by default; explicit project membership is required for access.

## 3. Storage Location

| Data Type | Storage Location | Encryption | Access Control |
|---|---|---|---|
| Project metadata | PostgreSQL (RDS) | AES-256 | Row-level project isolation |
| Task data | PostgreSQL (RDS) | AES-256 | Row-level project isolation |
| Artifact content | Amazon S3 | SSE-KMS | Signed short-expiry URLs, project-level authorisation |
| Audit events | PostgreSQL (RDS), append-only | AES-256 | Read-only for authorised roles; append-only for writers |
| Usage records | PostgreSQL (RDS) | AES-256 | Project-scoped |
| Provider credentials | AWS Secrets Manager | KMS | Service-principal only, rotation-gated |
| System logs | CloudWatch Logs | AES-256 | IAM role-based |

## 4. Retrieval Permissions

| Classification | Who Can Read | How Access Is Granted |
|---|---|---|
| INTERNAL | Project members, Owner, Administrator | Project membership |
| CONFIDENTIAL | Project members with explicit role, Owner, Administrator | Project membership + role-based authorisation |
| RESTRICTED | Explicitly authorised individuals, Secret Rotation Service | Explicit permission grant + audit trail |

## 5. Logging and Redaction

- All access to CONFIDENTIAL and RESTRICTED data is logged with actor identity, target, timestamp, outcome, and correlation ID.
- Secret values are never logged, returned in API responses, or included in audit payloads.
- Retrieved content is treated as untrusted input; it must never modify system policies or tool permissions.

## 6. Retention Periods by Classification

| Classification | Data Type | Retention Period | Deletion Behavior |
|---|---|---|---|
| INTERNAL | Project metadata, task metadata | 1 year | Soft delete; physical deletion after retention |
| INTERNAL | Artifact metadata | 1 year | Soft delete; physical deletion after retention |
| CONFIDENTIAL | Artifact content, review findings, test runs | 3 years | Soft delete; secure deletion after retention |
| CONFIDENTIAL | Usage records, billing records | 3 years | Soft delete; secure deletion after retention |
| RESTRICTED | Audit events | 7 years | Immutable; no deletion without legal hold release |
| RESTRICTED | Approval records | 7 years | Soft delete; secure deletion after retention |
| RESTRICTED | Provider credentials | Rotation cycle + 90 days | Immediate revocation on rotation; secure deletion |

**Retention periods are owner-stated defaults and require external/legal verification (decision D3b) before production use.**

## 6.1 Retention by Data Type

| Data Type | Classification | Retention | Deletion Method |
|---|---|---|---|
| Users | INTERNAL | 1 year after account closure | Soft delete; anonymise PII |
| Projects | INTERNAL | 1 year after archival | Soft delete; cascade delete dependent data |
| Tasks | INTERNAL | 1 year after completion | Soft delete; cascade delete dependent data |
| Artifacts | CONFIDENTIAL | 3 years | Soft delete; secure delete from S3 |
| Reviews | CONFIDENTIAL | 3 years | Soft delete |
| Test Runs | CONFIDENTIAL | 3 years | Soft delete |
| Approvals | RESTRICTED | 7 years | Soft delete; secure deletion |
| Audit Events | RESTRICTED | 7 years | Immutable; no deletion |
| Usage Records | CONFIDENTIAL | 3 years | Soft delete |
| Billing Records | RESTRICTED | 7 years | Soft delete |
| Provider Credentials | RESTRICTED | Rotation cycle + 90 days | Immediate revocation; secure deletion |

## 6.2 Deletion Behavior

- **Soft delete:** Records are marked with `deletedAt` timestamp and excluded from queries. Data remains recoverable during retention period.
- **Hard delete:** Data is permanently removed from database and S3 after retention period expires. Irreversible.
- **Secure deletion:** S3 objects are deleted with versioning; database rows are purged. Applies to CONFIDENTIAL and RESTRICTED data.
- **Legal hold:** Data under legal hold is exempt from deletion until the hold is released.

## 7. Backup Retention

| Data Type | Backup Retention | Backup Frequency |
|---|---|---|
| PostgreSQL (RDS) | 35 days (automated) | Daily automated + PITR |
| S3 artifacts | Versioning enabled; lifecycle rules | Continuous |
| Secrets Manager | Version history | Automatic |

## 8. Legal Hold

- Data under legal hold is exempt from deletion until the hold is released.
- Legal hold is initiated by the Owner or Administrator and recorded in audit log.
- All data classifications are subject to legal hold.

## 9. Data Export

- Project data export is available to project Owner and Administrator.
- Export includes all project-owned data in machine-readable format (JSON).
- Export is logged with actor identity, timestamp, and correlation ID.
- Export is subject to same classification and access controls as source data.

## 10. Consistency Checks

- Classification enum (`INTERNAL`, `CONFIDENTIAL`, `RESTRICTED`) is present in `prisma/schema.prisma` and `03-api-specification.md`.
- Retention periods require owner approval (D3) and external/legal verification (D3b) before production use.
- Retention policy is consistent with S3 lifecycle policies and RDS backup retention.
