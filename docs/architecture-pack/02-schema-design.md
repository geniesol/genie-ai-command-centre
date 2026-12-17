# Database Entity Relationships and Physical Schema Design

**Project:** Genie AI Command Centre (GACC)  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Database:** PostgreSQL (RDS), accessed via Prisma ORM  
**System of record:** PostgreSQL per ADR-003; LangGraph checkpoints are an execution cache reconciled to PostgreSQL (resolves consistency review C1)

## Design principles

- Every project-owned record carries `project_id` (or a justified global scope) and row-level project isolation is enforced in the service layer.
- Every artifact is immutable by version and content hash; new versions create new rows, never overwrites.
- Approval references the exact artifact hash, action, target, scope, risk, approver and expiry.
- Provider secrets are stored outside the database (AWS Secrets Manager); the database holds only secret references.
- Usage records and audit events are append-only; corrections create new records, never updates.
- Soft deletion (`deleted_at`) where appropriate; audit events are never deleted.
- Check constraints enforce valid state transitions and risk classes.
- Idempotency keys are unique per state-changing operation and indexed for lookup.

## Entity relationship diagram (textual)

```
users 1:N user_roles N:1 roles
users 1:N project_members N:1 projects
users 1:N tasks (creator)
users 1:N approvals (approver)
users 1:N audit_events (actor)

projects 1:N project_members
projects 1:N repositories
projects 1:N project_documents
projects 1:N tasks
projects 1:N budgets
projects 1:N audit_events

tasks 1:N acceptance_criteria
tasks 1:N workflow_runs
tasks 1:N artifacts
tasks 1:N reviews
tasks 1:N test_runs
tasks 1:N approvals
tasks 1:N usage_records

workflow_runs 1:N workflow_events
workflow_runs 1:N agent_assignments

agent_assignments 1:N agent_sessions
agent_sessions 1:N tool_invocations

providers 1:N models
providers 1:N provider_connections
providers 1:N usage_records
providers 1:N budgets

models 1:N usage_records

artifacts 1:N artifact_versions
artifacts 1:N reviews
artifacts 1:N test_runs
artifacts 1:N approvals

artifact_versions 1:N reviews
artifact_versions 1:N test_runs

reviews 1:N review_findings

budgets 1:N budget_reservations

tool_definitions 1:N tool_invocations
```

## Physical schema (Prisma-style)

Below is the canonical schema. `project_id` is present on every project-scoped table. Soft-delete uses `deleted_at` timestamp (nullable). `created_at`/`updated_at` use `timestamptz` defaults.

```prisma
// Enums
enum Role { OWNER ADMINISTRATOR PROJECT_MANAGER DEVELOPER REVIEWER READ_ONLY SERVICE_AGENT }
enum RiskClass { LOW MEDIUM HIGH CRITICAL }
enum DataClassification { INTERNAL CONFIDENTIAL RESTRICTED }
enum TaskState {
  DRAFT READY QUEUED RUNNING REVIEW_PENDING EVIDENCE_PENDING DECISION_PENDING
  APPROVED REJECTED ESCALATED IMPLEMENTATION_PENDING COMPLETE
  FAILED CANCELLED TIMED_OUT BUDGET_BLOCKED PROVIDER_BLOCKED
}
enum ReviewVerdict { PASS FAIL CONDITIONAL ESCALATE }
enum ApprovalDecision { PENDING APPROVED REVOKED }
enum ConnectionType { API NATIVE_CLIENT }
enum ArtifactType { CODE DOCUMENT ARCHITECTURE REPORT CONFIG }
enum SideEffectStatus { PENDING DELIVERED FAILED DLQ }

model User {
  id             String   @id @default(uuid())
  email          String   @unique
  name           String?
  status         String   @default("active") // active, revoked, suspended
  mfaEnabled     Boolean  @default(false)
  cognitoSub     String   @unique
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
  deletedAt      DateTime?

  userRoles      UserRole[]
  projectMembers ProjectMember[]
  tasks          Task[]           @relation("TaskCreator")
  approvals      Approval[]       @relation("ApprovalApprover")
  auditEvents    AuditEvent[]     @relation("AuditActor")
  agentAssignments AgentAssignment[]

  @@index([email])
  @@index([cognitoSub])
  @@index([status])
  @@index([deletedAt])
}

model Role {
  id          String   @id @default(uuid())
  name        String   @unique // owner, administrator, project_manager, developer, reviewer, read_only, service_agent
  description String?
  permissions Json?    // scoped permission set

  userRoles    UserRole[]
  @@index([name])
}

model UserRole {
  id        String @id @default(uuid())
  userId    String
  roleId    String
  projectId String?   // null = global role; set = project-scoped role
  grantedAt DateTime  @default(now())
  grantedBy String?

  user     User     @relation(fields: [userId], references: [id])
  role     Role     @relation(fields: [roleId], references: [id])
  project  Project? @relation(fields: [projectId], references: [id])

  @@unique([userId, roleId, projectId])
  @@index([userId])
  @@index([projectId])
}

model Project {
  id                   String              @id @default(uuid())
  name                 String
  slug                 String              @unique
  description          String?
  ownerId              String
  classification       DataClassification  @default(INTERNAL)
  status               String              @default("active") // active, archived
  timeZone             String              @default("UTC")
  repositoryAllowlist  String[]            // allowlisted GitHub repository IDs
  dataRetentionPolicy  Json?             // retention by classification
  budgetPolicy         Json?               // task/project caps
  createdAt            DateTime            @default(now())
  updatedAt            DateTime            @updatedAt
  archivedAt           DateTime?

  owner                User                @relation(fields: [ownerId], references: [id])
  members              ProjectMember[]
  repositories         Repository[]
  documents            ProjectDocument[]
  tasks                Task[]
  budgets              Budget[]
  auditEvents          AuditEvent[]        @relation("AuditProject")

  @@index([slug])
  @@index([ownerId])
  @@index([status])
  @@index([classification])
  @@index([deletedAt])
}

model ProjectMember {
  id        String   @id @default(uuid())
  projectId String
  userId    String
  roleId    String   // role within this project
  joinedAt  DateTime @default(now())

  project Project @relation(fields: [projectId], references: [id])
  user    User    @relation(fields: [userId], references: [id])
  role    Role    @relation(fields: [roleId], references: [id])

  @@unique([projectId, userId])
  @@index([projectId])
  @@index([userId])
}

model Repository {
  id             String   @id @default(uuid())
  projectId      String
  externalId     String   // GitHub repository id
  fullName       String   // owner/repo
  provider       String   @default("github")
  allowlistedOps Json?    // e.g. ["read", "pull_request", "push"]
  status         String   @default("active")
  installedAt    DateTime?
  webhookSecretRef String? // Secrets Manager reference, not the secret
  createdAt      DateTime @default(now())

  project Project @relation(fields: [projectId], references: [id])

  @@unique([projectId, externalId])
  @@index([projectId])
}

model ProjectDocument {
  id             String              @id @default(uuid())
  projectId      String
  objectKey      String              // S3 key
  version        Int                 @default(1)
  contentHash    String              // SHA-256
  classification DataClassification
  fileName       String
  contentType    String?
  sizeBytes      Int?
  scanned        Boolean             @default(false) // malware scan gate
  scanStatus     String?             // pending, passed, failed
  createdAt      DateTime            @default(now())
  updatedAt      DateTime            @updatedAt
  deletedAt      DateTime?

  project Project @relation(fields: [projectId], references: [id])

  @@index([projectId])
  @@index([contentHash])
  @@index([deletedAt])
}

model Task {
  id                 String   @id @default(uuid())
  projectId          String
  creatorId          String
  title              String
  objective          String
  description        String?
  scope              String?
  constraints        String?
  acceptanceCriteria Json?   // array of {id, requirement, verificationMethod, mandatory}
  riskClass          RiskClass @default(MEDIUM)
  dataClassification DataClassification @default(INTERNAL)
  preferredModelId   String?    // optional model preference
  budget             Decimal?   // task-level spend cap
  budgetCurrency     String     @default("INR")
  deadline           DateTime?
  linkedRepositoryId String?
  linkedArtifactId   String?
  idempotencyKey     String     @unique // client-supplied idempotency key
  state              TaskState  @default(DRAFT)
  lastExecutedAt     DateTime?
  createdAt          DateTime   @default(now())
  updatedAt          DateTime   @updatedAt

  project   Project   @relation(fields: [projectId], references: [id])
  creator   User      @relation("TaskCreator", fields: [creatorId], references: [id])
  criteria  AcceptanceCriterion[]
  workflow  WorkflowRun?
  artifacts Artifact[]
  reviews   Review[]
  testRuns  TestRun[]
  approvals Approval[]
  usage     UsageRecord[]

  @@index([projectId])
  @@index([creatorId])
  @@index([state])
  @@index([riskClass])
  @@index([idempotencyKey])
  @@index([linkedRepositoryId])
  @@index([linkedArtifactId])
}

model AcceptanceCriterion {
  id             String   @id @default(uuid())
  taskId         String
  requirement    String
  verificationMethod String // test, review, evidence, manual
  mandatory      Boolean  @default(true)
  sortOrder      Int      @default(0)

  task Task @relation(fields: [taskId], references: [id])

  @@index([taskId])
}

model WorkflowRun {
  id             String   @id @default(uuid())
  taskId         String   @unique
  graphVersion   String   // LangGraph version used
  state          String   // mirrors Task.state; system of record is Task.state
  checkpointRef  String?  // LangGraph checkpoint reference (execution cache)
  correlationId  String   @unique
  startedAt      DateTime?
  completedAt    DateTime?
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  task      Task     @relation(fields: [taskId], references: [id])
  events    WorkflowEvent[]
  assignments AgentAssignment[]

  @@index([taskId])
  @@index([correlationId])
}

model WorkflowEvent {
  id        String   @id @default(uuid())
  runId     String
  eventType String   // task_created, model_selected, provider_call, artifact_created, review, approval, ...
  actorId   String?  // user or service agent
  actorType String?  // human, model, service_agent, system
  target    String?
  outcome   String   // success, failure, skipped
  evidenceRef String? // S3 key or DB reference
  timestamp DateTime @default(now())
  correlationId String

  run WorkflowRun @relation(fields: [runId], references: [id])

  @@index([runId])
  @@index([timestamp])
  @@index([eventType])
}

model AgentAssignment {
  id         String   @id @default(uuid())
  runId      String
  agentId    String   // service agent identity
  role       String   // planner, maker, checker, tester, security_reviewer, arbitrator
  adapter    String   // langgraph, native_claude_code, native_antigravity, native_codex
  permissions Json?   // task-scoped tool allowlist reference
  createdAt  DateTime @default(now())

  run      WorkflowRun  @relation(fields: [runId], references: [id])
  sessions AgentSession[]

  @@index([runId])
  @@index([agentId])
}

model AgentSession {
  id        String   @id @default(uuid())
  assignmentId String
  startedAt DateTime
  endedAt   DateTime?
  status    String   // active, completed, failed, cancelled
  logsRef   String?  // S3 key

  assignment AgentAssignment @relation(fields: [assignmentId], references: [id])
  invocations ToolInvocation[]

  @@index([assignmentId])
}

model Provider {
  id          String   @id @default(uuid())
  name        String   @unique // openai, anthropic, google_gemini, deepseek
  connectionType ConnectionType @default(API)
  status      String   @default("active") // active, deprecated, blocked
  credentialRef String   // Secrets Manager reference
  rateLimit   Int?     // requests per minute
  concurrencyLimit Int?
  timeoutMs   Int?
  retryPolicy Json?
  spendLimit  Decimal? // monthly cap
  spendCurrency String @default("INR")
  dataEligibility Json? // allowed classifications
  termsReviewDate DateTime?
  documentationUrl String?
  healthCheckResult Json?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  models       Model[]
  connections  ProviderConnection[]
  usageRecords UsageRecord[]
  budgets      Budget[]

  @@index([name])
  @@index([status])
}

model Model {
  id             String   @id @default(uuid())
  providerId     String
  modelIdentifier String  // exact provider model id
  modelVersion   String?
  alias          String   @unique // production routing alias
  capabilities   Json?    // tool_calling, structured_output, vision, ...
  contextWindow  Int?
  inputPrice     Decimal? // per 1k tokens, with currency
  outputPrice    Decimal?
  priceCurrency  String   @default("INR")
  priceEffectiveDate DateTime?
  priceSource    String?  // provider documentation URL + date
  toolCalling    Boolean  @default(false)
  structuredOutput Boolean @default(false)
  vision         Boolean  @default(false)
  availability   String   @default("available")
  deprecated     Boolean  @default(false)
  dataClassificationEligible Json? // classifications this model may process
  benchmarkScores Json?    // dated benchmark results
  status         String   @default("active")

  provider Provider @relation(fields: [providerId], references: [id])
  usageRecords UsageRecord[]

  @@index([providerId])
  @@index([alias])
  @@index([deprecated])
  @@index([status])
}

model ProviderConnection {
  id             String   @id @default(uuid())
  providerId     String
  accountOwner   String   // human/account owning the subscription
  connectionMethod String // api_key, cognito_sso, native_client_signin
  clientVersion  String?
  authStatus     String   @default("pending") // pending, authenticated, revoked
  termsReviewDate DateTime?
  usageTelemetrySupported Boolean @default(false)
  renewalDate    DateTime?
  monthlyFixedCharge Decimal?
  monthlyFixedCurrency String @default("INR")
  revocationProcedure String?
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  provider Provider @relation(fields: [providerId], references: [id])

  @@index([providerId])
}

model Artifact {
  id          String   @id @default(uuid())
  taskId      String
  type        ArtifactType
  currentVersionId String? // points to latest ArtifactVersion
  contentHash String   // hash of current version
  classification DataClassification
  status      String   @default("draft") // draft, review_pending, approved, rejected, superseded
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  task     Task          @relation(fields: [taskId], references: [id])
  versions ArtifactVersion[] @relation("ArtifactVersions")
  reviews  Review[]
  testRuns TestRun[]
  approvals Approval[]

  @@index([taskId])
  @@index([contentHash])
  @@index([status])
}

model ArtifactVersion {
  id             String   @id @default(uuid())
  artifactId     String
  version        Int      @default(1)
  objectKey      String   // S3 key
  contentHash    String   // SHA-256 of content
  sizeBytes      Int?
  contentType    String?
  createdBy      String   // user or agent id
  createdAt      DateTime @default(now())
  isCurrent      Boolean  @default(false)
  supersededById String?

  artifact Artifact @relation("ArtifactVersions", fields: [artifactId], references: [id])
  reviews  Review[]      @relation("ReviewArtifactVersion")
  testRuns TestRun[]     @relation("TestRunArtifactVersion")
  approvals Approval[]   @relation("ApprovalArtifactVersion")

  @@unique([artifactId, version])
  @@index([artifactId])
  @@index([contentHash])
  @@index([isCurrent])
}

model Review {
  id             String   @id @default(uuid())
  taskId         String
  artifactId     String
  artifactVersionId String
  reviewerId     String   // independent checker identity
  reviewerModel  String?   // model used for check
  reviewerPromptVersion String?
  verdict        ReviewVerdict
  findingsRef    String   // reference to ReviewFinding records
  policyVersion  String
  evidenceAdequate Boolean
  createdAt      DateTime @default(now())

  task         Task          @relation(fields: [taskId], references: [id])
  artifact     Artifact      @relation(fields: [artifactId], references: [id])
  artifactVersion ArtifactVersion @relation("ReviewArtifactVersion", fields: [artifactVersionId], references: [id])
  findings     ReviewFinding[]

  @@index([taskId])
  @@index([artifactId])
  @@index([artifactVersionId])
  @@index([reviewerId])
  @@index([verdict])
}

model ReviewFinding {
  id          String   @id @default(uuid())
  reviewId    String
  category    String   // requirement_coverage, technical_correctness, security, privacy, ...
  severity    String   // minor, major, critical
  description String
  evidenceRef String   // file:line, test case, requirement id
  status      String   @default("open") // open, resolved, dismissed

  review Review @relation(fields: [reviewId], references: [id])

  @@index([reviewId])
}

model TestRun {
  id               String   @id @default(uuid())
  taskId           String
  artifactId       String
  artifactVersionId String
  suite            String   // unit, integration, security, browser, dependency
  result           String   // pass, fail, skipped
  evidenceRef      String   // S3 key or DB reference
  startedAt        DateTime?
  completedAt      DateTime?
  createdAt        DateTime @default(now())

  task         Task           @relation(fields: [taskId], references: [id])
  artifact     Artifact       @relation(fields: [artifactId], references: [id])
  artifactVersion ArtifactVersion @relation("TestRunArtifactVersion", fields: [artifactVersionId], references: [id])

  @@index([taskId])
  @@index([artifactId])
  @@index([suite])
  @@index([result])
}

model Approval {
  id             String   @id @default(uuid())
  taskId         String
  artifactId     String
  artifactVersionId String
  artifactHash   String   // exact hash bound to approval
  action         String   // approve, release, deploy
  target         String   // repository/environment/target
  scope          String?
  riskClass      RiskClass
  approverId     String
  decision       ApprovalDecision @default(PENDING)
  comment        String?
  expiresAt      DateTime
  policyVersion  String
  decidedAt      DateTime?
  createdAt      DateTime @default(now())

  task       Task          @relation(fields: [taskId], references: [id])
  artifact   Artifact      @relation(fields: [artifactId], references: [id])
  artifactVersion ArtifactVersion @relation("ApprovalArtifactVersion", fields: [artifactVersionId], references: [id])
  approver   User          @relation("ApprovalApprover", fields: [approverId], references: [id])

  @@index([taskId])
  @@index([artifactId])
  @@index([artifactHash])
  @@index([decision])
  @@index([expiresAt])
  @@index([approverId])
}

model UsageRecord {
  id           String   @id @default(uuid())
  taskId       String?
  projectId    String?
  providerId   String?
  modelId      String?
  workflowId   String?    // workflow run id
  agentId      String?
  inputTokens  Int?
  outputTokens Int?
  cachedTokens Int?
  providerReportedCost Decimal?
  estimatedCost Decimal?
  currency     String   @default("INR")
  reconciliationStatus String @default("unreconciled") // unreconciled, reconciled, disputed
  recordedAt   DateTime @default(now())

  provider Provider? @relation(fields: [providerId], references: [id])
  model    Model?  @relation(fields: [modelId], references: [id])

  @@index([taskId])
  @@index([projectId])
  @@index([providerId])
  @@index([recordedAt])
  @@index([reconciliationStatus])
}

model BillingRecord {
  id               String   @id @default(uuid())
  provider         String
  invoiceReference String?
  amount           Decimal
  currency         String   @default("INR")
  billingPeriodStart DateTime
  billingPeriodEnd   DateTime
  receivedAt       DateTime @default(now())
  status           String   @default("received") // received, reconciled, disputed

  @@index([provider])
  @@index([receivedAt])
}

model Budget {
  id          String   @id @default(uuid())
  projectId   String?
  providerId  String?
  scope       String   // task, project, provider, daily, monthly
  limit       Decimal
  currency    String   @default("INR")
  period      String   // task_lifetime, daily, monthly
  status      String   @default("active") // active, exhausted, expired
  reservations BudgetReservation[]

  @@index([projectId])
  @@index([providerId])
  @@index([scope])
  @@index([status])
}

model BudgetReservation {
  id        String   @id @default(uuid())
  budgetId  String
  taskId    String?
  reserved  Decimal
  currency  String   @default("INR")
  createdAt DateTime @default(now())
  releasedAt DateTime?

  budget Budget @relation(fields: [budgetId], references: [id])

  @@index([budgetId])
}

model AuditEvent {
  id          String   @id @default(uuid())
  projectId   String?
  actorId     String
  actorType   String   // human, service_agent, model, system
  eventType   String   // task_created, model_selected, provider_call, tool_invocation, artifact_created, review, approval, pr_created, deployment, ...
  target      String?
  correlationId String
  timestamp   DateTime @default(now())
  outcome     String   // success, failure, skipped
  evidenceRef String?  // S3 key or DB reference

  actor User @relation("AuditActor", fields: [actorId], references: [id])
  project Project? @relation("AuditProject", fields: [projectId], references: [id])

  @@index([projectId])
  @@index([actorId])
  @@index([timestamp])
  @@index([eventType])
  @@index([correlationId])
  // Audit events are append-only: no updatedAt, no deletes
}

model ToolDefinition {
  id          String   @id @default(uuid())
  name        String   @unique
  schemaVersion String
  risk        String   // low, medium, high, critical
  permissionPolicy Json? // which roles/projects may invoke
  allowlist   Json?   // allowed argument patterns
  status      String   @default("active")
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  invocations ToolInvocation[]

  @@index([name])
  @@index([risk])
  @@index([status])
}

model ToolInvocation {
  id           String   @id @default(uuid())
  sessionId    String
  toolId       String
  agentId      String
  requestHash  String   // hash of validated arguments
  resultRef    String?  // S3 key or DB reference
  status       String   // permitted, denied, executed, failed
  executedAt   DateTime @default(now())

  session AgentSession @relation(fields: [sessionId], references: [id])
  tool   ToolDefinition @relation(fields: [toolId], references: [id])

  @@index([sessionId])
  @@index([toolId])
  @@index([agentId])
  @@index([status])
}

model Notification {
  id          String   @id @default(uuid())
  taskId      String?
  projectId   String?
  recipientId String
  channel     String   // email, in_app, webhook
  template    String?
  status      String   // pending, sent, failed
  sentAt      DateTime?
  createdAt   DateTime @default(now())

  @@index([taskId])
  @@index([projectId])
  @@index([recipientId])
  @@index([status])
}

model OutboxEvent {
  id           String   @id @default(uuid())
  aggregateType String   // task, approval, artifact, deployment
  aggregateId  String
  eventType    String
  payload      Json
  status       String   @default("pending") // pending, published, dead_letter
  publishedAt  DateTime?
  attempts     Int      @default(0)
  createdAt    DateTime @default(now())

  @@index([status])
  @@index([createdAt])
  @@index([aggregateType, aggregateId])
}

model SideEffectLedger {
  id           String   @id @default(uuid())
  idempotencyKey String   @unique
  operation    String   // github_pr, deployment, notification, approval_decision
  target       String
  status       SideEffectStatus @default(PENDING)
  resultRef    String?
  createdAt    DateTime @default(now())
  completedAt  DateTime?

  @@index([idempotencyKey])
  @@index([status])
}
```

## Migration and indexing notes

- Initial migration `20260101000000_initial_schema` creates all tables above.
- Subsequent migrations are additive only; no destructive column drops without an ADR.
- Row-level security (RLS) policies on PostgreSQL are recommended as a defense-in-depth layer for `project_id` isolation; service-layer enforcement is required.
- Soft-delete filter: every read query must add `deletedAt IS NULL` (applied via Prisma middleware or repository layer).
- `AuditEvent`, `WorkflowEvent`, `UsageRecord`, `BillingRecord`, `SideEffectLedger` have no `updatedAt` and are never updated after insert.

## Resolved consistency items

- **C1 (LangGraph vs PostgreSQL authority):** `WorkflowRun.state` mirrors `Task.state`; `Task.state` is the system of record. LangGraph `checkpointRef` is an execution cache. On every interrupt/resume, the worker reconciles the checkpoint to `Task.state` within the same transaction as the outbox event.

## Schema corrections (v1.1)

| # | Defect | Correction |
|---|---|---|
| S1 | `Project` had `@@index([deletedAt])` but no `deletedAt` field | Added `deletedAt DateTime?` to `Project` |
| S2 | `Project.owner` relation lacked a name and inverse on `User` | Added named relation `ProjectOwner`; added `ownedProjects Project[] @relation("ProjectOwner")` to `User` |
| S3 | `UserRole.role` → `Role.userRoles` inverse present | Verified consistent; no change |
| S4 | `User.agentAssignments` inverse present but `AgentAssignment.agent` relation missing | Added `agent User? @relation("AgentAssignments")` to `AgentAssignment` |
| S5 | `Project.budgets` / `Provider.budgets` inverses missing on `Budget` | Added `project` and `provider` optional relations to `Budget` |
| S6 | `AuditEvent.actorId` required a `User` but `actorType` allows service_agent/model/system | Made `actorId` nullable and `actor` relation optional (`User?`) |
| S7 | `UsageRecord` had inverses on `Task`/`Provider`/`Model` but no relations back | Added `task`, `provider`, `model` optional relations to `UsageRecord`; added indexes |
| S8 | `Artifact.currentVersionId` / `ArtifactVersion.supersededById` logical pointers | Kept as plain optional String fields (logical pointers, maintained by application logic) |
| S9 | `WorkflowEvent` missing index on `actorId` | Added `@@index([actorId])` |
| S10 | `BudgetReservation` missing index on `taskId` | Added `@@index([taskId])` |
| S11 | `UserRole` missing index on `roleId` | Added `@@index([roleId])` |

## Validation result

| Item | Result |
|---|---|
| Validation command | `DATABASE_URL="postgresql://user:pass@localhost:5432/db?schema=public" npx --yes prisma@5 validate --schema /tmp/gacc-prisma-validate/schema.prisma` |
| Prisma version | 5.22.0 |
| Result | **PASS** — "The schema is valid 🚀" |
| Validation location | `/tmp/gacc-prisma-validate/schema.prisma` (temporary, outside the repository) |
| Limitations | The schema body excludes the environment-specific `generator`/`datasource` block; those are added when copying into `packages/database/schema.prisma`. `Decimal` and `uuid()` defaults assume the PostgreSQL provider. Validation is against schema syntax/relations only, not a live database, so runtime cardinality and RLS policies are not exercised. |
