# Workflow and Approval Specification

## 1. Task states

DRAFT -> READY -> QUEUED -> RUNNING -> REVIEW_PENDING -> EVIDENCE_PENDING -> DECISION_PENDING -> APPROVED / REJECTED / ESCALATED -> IMPLEMENTATION_PENDING -> COMPLETE.

Failure, cancellation and timeout states must be explicit. No failure state can transition to APPROVED automatically.

## 2. Risk classes

- LOW: reversible, read-only, low impact.
- MEDIUM: internal modifications with limited blast radius.
- HIGH: code changes, sensitive data or material project decisions.
- CRITICAL: production, security, data loss, credentials, financial or irreversible actions.

## 3. Required review

- LOW: Maker plus schema validation where applicable.
- MEDIUM: independent Checker plus applicable automated tests.
- HIGH: independent Checker, deterministic evidence and human approval.
- CRITICAL: independent review, security/evidence tests, human approval and separately authorised execution.

## 4. Checker independence

- Maker and Checker must be separate execution identities.
- Checker receives original requirements, acceptance criteria and artifact.
- Checker must not use Maker's conclusion as the source of truth.
- Reviewer prompts and model versions are versioned.
- Findings cite evidence.
- A changed artifact requires a new review.

## 5. Verdicts

- PASS: all mandatory criteria met and evidence adequate.
- FAIL: one or more mandatory criteria failed.
- CONDITIONAL: evidence or information is missing.
- ESCALATE: human or specialist decision required.

## 6. Approval binding

An approval record must bind task ID, artifact hash/version, action, target repository/environment, scope, risk, approver identity, timestamp, expiry and policy version.

Any material change invalidates approval.

## 7. Human approval

Human approval is required before accepting high-risk architecture, merging critical changes, changing security policy, accessing restricted data, deleting project data, deploying to production or executing irreversible external actions.

## 8. Retry and idempotency

Every external side effect must have an idempotency key. Approval must not be replayed against a new artifact or action. Worker retries must not duplicate side effects.

## 9. Audit events

Record task creation, model selection, provider call, tool invocation, artifact creation, review, test, approval/rejection, PR creation, merge and deployment events.
