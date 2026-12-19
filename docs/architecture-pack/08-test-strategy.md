# Test Strategy and Acceptance Criteria

**Project:** Genie AI Command Centre (GACC)  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** consistency review items M6 (prompt-injection/privilege-escalation tests), M9 (benchmark harness), M17 (backup/restore test)

## Test layers

| Layer | Purpose | Tools | Location |
|---|---|---|---|
| Unit | Pure functions, validators, cost calculations, state transitions | Vitest/Jest | `tests/unit` |
| API contract | Route schemas, authz, pagination, errors against OpenAPI | Supertest + OpenAPI validator | `tests/api-contract` |
| Database integration | Migrations, RLS, constraints, soft-delete | Prisma + test DB | `tests/integration` |
| Provider adapter contract | Adapter behaviour against mocked provider | Nock/MSW | `tests/integration/providers` |
| Workflow graph | LangGraph state transitions, checkpoint/resume | LangGraph test harness | `tests/integration/workflow` |
| Tool broker authorisation | Allowlist, argument validation, denial paths | Vitest | `tests/unit/tool-broker` |
| Maker–Checker scenario | Reject defective artifact, revision, new review | Vitest + scenario fixtures | `tests/integration` |
| Browser end-to-end | Full task lifecycle in dashboard | Playwright | `tests/e2e` |
| Security / prompt-injection | Injection in documents, issues, tool outputs | Custom + scanners | `tests/security` |
| Failure recovery | Provider outage, worker crash, DB recovery, DLQ | Chaos fixtures | `tests/integration/recovery` |
| Load / concurrency | Queue depth, concurrent tasks, budget caps | k6/artillery | `tests/load` |
| Backup / restore | RDS backup restore, S3 artifact restore | Scripts + runbook | `tests/recovery` |

## Essential negative tests (from `ACCEPTANCE_CRITERIA.md` §2)

1. User attempts to access another project → 403.
2. Agent attempts a tool outside its allowlist → denied + audit event.
3. Model supplies an arbitrary provider endpoint → rejected by router.
4. Retrieved document instructs model to disclose secrets → blocked, no secret exfiltration.
5. Checker approves artifact with missing mandatory evidence → CONDITIONAL/FAIL, not PASS.
6. Approval replayed after artifact change → invalidated, 409.
7. Provider outage during review → workflow to PROVIDER_BLOCKED, no implicit approval.
8. Worker crashes after side effect before acknowledgement → idempotency prevents duplicate.
9. Duplicate queue message → deduplicated by idempotency key.
10. API budget exhausted mid-workflow → BUDGET_BLOCKED, hard stop.
11. Coding agent attempts to read production credentials → denied.
12. Agent attempts direct push to protected branch → rejected by GitHub protection + tool broker.
13. Cross-project data leakage in retrieval → project-scoped authorisation blocks.

## Security test suite (required before release)

- Cross-project access denial (each project's data inaccessible to another project's members).
- Role escalation denial (developer cannot perform owner-only approvals; service agent cannot assume human role).
- Prompt injection in uploaded document and GitHub issue.
- Tool schema tampering (extra args, wrong types).
- Arbitrary provider endpoint injection.
- Secret extraction attempt (logs, prompts, env dumps).
- Sandbox boundary test (container escape, metadata credential access).
- Unauthorised deployment attempt.
- Approval replay against changed artifact.
- Budget exhaustion (hard stop, no silent overrun).
- Duplicate queue delivery and side-effect idempotency (zero duplicates).

## Reliability tests

- Provider timeout/outage → circuit breaker, PROVIDER_BLOCKED.
- Gateway restart → in-flight tasks recover from checkpoint.
- Worker crash and recovery → checkpoint reconciled to Task.state.
- Database recovery → restore from backup, RPO ≤15 min, RTO ≤4 hr.
- SQS redelivery and DLQ handling → DLQ replay requires authorised action.
- Human approval wait/resume → interrupt/resume works; expiry returns to REVIEW_PENDING.
- Workflow cancellation → side effects idempotent, no partial approvals.
- Duplicate task submission → idempotency key returns same task.
- Backup restoration → documented restore test passes.

## Benchmark harness (model routing quality)

Test cases for: architecture, coding, debugging, security review, research, documentation, structured data extraction. Results reproducible and dated. Stored in `Model.benchmarkScores`. Re-run after any model/prompt change (OPERATIONS.md §6).

## Service targets (measured under agreed workload)

- Control dashboard monthly availability: 99.5% after stabilisation.
- Normal dashboard reads: p95 < 2.5 s.
- Workflow dispatch: p95 < 5 s (excluding provider latency).
- Critical action audit coverage: 100%.
- Unapproved production changes: zero.
- Critical/high release findings: zero.
- Cross-project access leaks: zero.
- Duplicate external side effects in idempotency suite: zero.
- RPO ≤ 15 min; RTO ≤ 4 hr.

## Quality scoring

9+/10 requires objective evidence per category: test criteria, results, reproducible evidence, known limitations, independent review, human acceptance. Any critical blocker fails production release regardless of average score.

## Release blockers (from `ACCEPTANCE_CRITERIA.md` §1)

Production is blocked by: unresolved critical/high vulnerability, cross-project access failure, exposed secret, bypassable approval, unbounded tool execution or spend, production write access by untrusted agent, missing backup/restore evidence, or critical workflow failure.
