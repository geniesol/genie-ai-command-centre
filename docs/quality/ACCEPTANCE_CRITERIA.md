# Acceptance and Release Criteria

## 1. Release blockers

Production is blocked by any unresolved critical/high vulnerability, cross-project access failure, exposed secret, bypassable approval, unbounded tool execution or spend, production write access by an untrusted agent, missing backup/restore evidence or critical workflow failure.

## 2. Required end-to-end test

1. User creates project and task.
2. Task includes explicit acceptance criteria and budget.
3. Router selects a policy-permitted model.
4. Maker generates an artifact.
5. Independent Checker reviews original requirements and artifact.
6. Checker rejects a deliberately defective artifact.
7. Maker creates a revised immutable version.
8. Checker reviews the new version.
9. Deterministic tests execute and produce evidence.
10. Human approval is requested.
11. Approval binds exact artifact hash and action.
12. Approved work creates a GitHub pull request.
13. CI runs and protected branch rules apply.
14. Usage and cost are recorded.
15. Complete audit trail can be reconstructed.

## 3. Security test suite

- Cross-project access denial.
- Role escalation denial.
- Prompt injection in uploaded document and GitHub issue.
- Tool schema tampering.
- Arbitrary provider endpoint injection.
- Secret extraction attempt.
- Sandbox boundary test.
- Unauthorised deployment attempt.
- Approval replay against changed artifact.
- Budget exhaustion.
- Duplicate queue delivery and side-effect idempotency.

## 4. Reliability tests

- Provider timeout/outage.
- Gateway restart.
- Worker crash and recovery.
- Database recovery.
- SQS redelivery and DLQ handling.
- Human approval wait/resume.
- Workflow cancellation.
- Duplicate task submission.
- Backup restoration.

## 5. Proposed service targets

Targets must be measured under an agreed workload:
- Control dashboard monthly availability: 99.5% after stabilisation.
- Normal dashboard reads: p95 below 2.5 seconds.
- Workflow dispatch: p95 below 5 seconds, excluding provider latency.
- Critical action audit coverage: 100%.
- Unapproved production changes: zero.
- Critical/high release findings: zero.
- Cross-project access leaks: zero.
- Duplicate external side effects in idempotency test suite: zero.
- RPO target: 15 minutes or better.
- RTO target: 4 hours or better.

## 6. Quality scoring

A score of 9/10 or higher requires objective evidence, not model opinion. Each category must have test criteria, results, reproducible evidence, known limitations, independent review and human acceptance. Any critical blocker makes production release fail regardless of average score.
