# Decisions Requiring Owner Approval

**Project:** Genie AI Command Centre (GACC)  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Source:** combines blueprint Part M (open decisions) with new decisions surfaced in this review.

These must be explicitly decided by the owner before implementation begins. Default recommendations are marked; they are **not** decisions until the owner confirms.

| # | Decision | Classification | Latest phase | Options / context | Default recommendation | Status |
|---|---|---|---|---|---|---|
| D1 | Final authorised user count | Must be decided before Phase 1 | Phase 1 | Number of initial human users + service agents | One owner + small number of collaborators | Pending |
| D2 | Initial deployment scope | Must be decided before Phase 1 | Phase 1 | Single-user vs small-team | Small team (owner + administrator + PM + developer + reviewer) | Pending |
| D3 | Data classification and handling rules | Must be decided before real data is stored | Phase 1 | Approval of data classification (INTERNAL/CONFIDENTIAL/RESTRICTED) and handling rules before real project data is stored | Classification enum defined; handling rules per `02-schema-design.md` and `06-provider-integration-contracts.md` | Pending |
| D3b | Legally applicable retention periods | Requires external/legal verification | Phase 2 (before production use) | Verification of legally applicable retention periods by classification before production use | INTERNAL 1 yr, CONFIDENTIAL 3 yrs, RESTRICTED 7 yrs (subject to legal review) | Pending |
| D4 | Exact API provider budget | Must be decided before Phase 1 | Phase 1 | Monthly cap per provider/project/task | No permanent default; owner-approved initial limits adjusted from measured usage | Pending |
| D5 | Maximum concurrent agent tasks | Can defer to later phase | Phase 2 | Concurrency limit per project/workflow | 5 per project, 20 system-wide (tune from load tests) | Pending |
| D6 | Native coding client placement | Requires provider verification | Phase 2 | Local workstation vs controlled remote workstation | Claude Code/Codex: user-account-authorised local/remote workstation; Antigravity ACP: controlled remote worker where terms permit | Pending |
| D7 | First pilot GitHub repositories | Can defer to later phase | Phase 2 | Which repositories in pilot | IICRS website repo + one isolated code-change repo | Pending |
| D8 | AWS cost ceiling and availability level | Can defer to later phase | Phase 2 | Monthly spend ceiling, multi-AZ, RPO/RTO | RPO ≤15 min, RTO ≤4 hr; cost ceiling owner-set after Phase 2 measurements | Pending |
| D9 | External collaborator access | Must be decided before Phase 1 | Phase 1 | Whether any external collaborator accesses the system | No external collaborators for initial release (internal only) | Pending |
| D10 | Commercial multi-tenancy | Can defer to later phase | Phase 2 | Whether commercial SaaS is a future objective | No — internal-only initial release; revisit after pilot | Pending |
| D11 | n8n event boundary | Can defer to later phase | Phase 2 | Which events n8n may receive; n8n write privileges | n8n receives only read-only webhook events and outbound notification triggers; no writes to PostgreSQL/S3/approvals/GitHub protected branches | Pending |
| D12 | Native client deployment environments | Requires provider verification | Phase 2 | Which environments support Claude Code, Antigravity, Codex | Per D6 | Pending |
| D13 | LangGraph vs PostgreSQL authority | Must be decided before Phase 1 | Phase 1 | Which store wins on state discrepancy | PostgreSQL `Task.state` is system of record; LangGraph checkpoint is reconcilable cache (proposed ADR-010) | Pending |
| D14 | Budget enforcement point | Must be decided before Phase 1 | Phase 1 | Router preflight vs tool broker per-call vs both | Both: router preflight estimate + tool broker per-call hard stop → BUDGET_BLOCKED (proposed ADR-010) | Pending |
| D15 | Approval expiry handling | Must be decided before Phase 1 | Phase 1 | What happens when approver never acts | Expired approval returns task to REVIEW_PENDING/DECISION_PENDING and invalidates the record (proposed ADR-010) | Pending |
| D16 | Checker model independence | Must be decided before Phase 1 | Phase 1 | Different model vs same model different prompt | Different model alias and/or prompt version than Maker (proposed ADR-010) | Pending |
| D17 | Artifact immutability enforcement | Must be decided before Phase 1 | Phase 1 | S3 versioning + WORM + content hash vs application policy only | S3 versioning + content hash + signed short-expiry URLs (proposed ADR-010) | Pending |
| D18 | Cost ledger model | Must be decided before Phase 1 | Phase 1 | Number and naming of ledgers | Five ledgers per `06-provider-integration-contracts.md` (reconciles concept note §14, provider policy §5, blueprint Part C12) | Pending |

## Decision log template

For each decision, the owner records: decision, rationale, date, approver, and the ADR/document where it is recorded. Decisions D13–D18 are proposed in `docs/architecture/ADR-010.md` and require owner approval before becoming binding.

## Minimum Phase 1 decision set

The owner must explicitly approve the following before Phase 1 implementation begins: **D1, D2, D4, D9, D13, D14, D15, D16, D17, D18**. Decision D3 (data classification and handling rules) must be decided before real data is stored; D3b (legally applicable retention periods) requires external/legal verification before production use. D7 (pilot repositories) and D11 (n8n event boundary) may be deferred to Phase 2 since they are not needed for the Phase 1 foundation scope (identity, projects, tasks, audit).

All owner decisions remain **Pending** until the owner explicitly approves them. A recommended default is not an approved decision.
