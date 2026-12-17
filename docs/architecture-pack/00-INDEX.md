# Phase 0 Architecture Pack — Index

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Branch:** `phase-0/architecture-pack`  
**Status:** Draft — pending independent review and owner approval  
**Scope:** Completes the Phase 0 architecture pack deliverables defined in `DEVELOPER_HANDOFF_AND_IMPLEMENTATION_BLUEPRINT.md` (Part J1) and the roadmap gate "independent architecture review and owner approval".

This pack does not implement application code. Per the handoff and ADR-001 through ADR-009, no implementation begins until this pack is independently reviewed and approved by the owner.

## Pack contents

| # | Document | Purpose |
|---|---|---|
| 00 | `00-INDEX.md` | Pack index and review record |
| 01 | `01-consistency-review.md` | Missing specifications, conflicts, ambiguities found across the 15 baseline documents (includes M1–M18 status table) |
| 02 | `02-schema-design.md` | Database entity relationships and physical Prisma schema design (references canonical `schema.prisma`) |
| schema | `schema.prisma` | Canonical, machine-validatable Prisma schema (validated PASS with `prisma validate` 5.22.0) |
| 03 | `03-api-specification.md` | Detailed API contracts (OpenAPI-style) under `/api/v1` |
| 04 | `04-module-boundaries.md` | Module boundaries, project folder structure, runtime layout |
| 05 | `05-agent-tool-permission-model.md` | Agent execution model and tool broker permission model |
| 06 | `06-provider-integration-contracts.md` | Provider adapter contracts and LiteLLM integration boundary |
| 07 | `07-environment-definition.md` | Development, staging and production environment definition |
| 08 | `08-test-strategy.md` | Test strategy and acceptance criteria |
| 09 | `09-owner-decisions.md` | Decisions D1–D18 requiring owner approval before implementation |
| 10 | `10-readiness-report.md` | Phase 0 readiness report and gate status |
| 11 | `11-independent-reviewer-checklist.md` | Independent reviewer checklist (to be completed by a reviewer other than the author) |
| ADR | `docs/architecture/ADR-010.md` | New Architecture Decision Record for proposed changes to baseline |

## Review record

All 15 baseline documents were read before this pack was drafted:

1. `README.md`, `PROJECT_PROPOSAL_AND_CONCEPT_NOTE.md`, `DEVELOPER_HANDOFF_AND_IMPLEMENTATION_BLUEPRINT.md`
2. `docs/product/PRD.md`, `docs/architecture/SYSTEM_ARCHITECTURE.md`, `docs/architecture/DECISIONS.md` (ADR-001 to ADR-009)
3. `docs/diagrams/ARCHITECTURE.mmd`, `docs/data/DATA_MODEL.md`, `docs/integrations/PROVIDER_INTEGRATION.md`
4. `docs/operations/OPERATIONS.md`, `docs/quality/ACCEPTANCE_CRITERIA.md`, `docs/security/THREAT_MODEL.md`
5. `docs/workflows/APPROVAL_WORKFLOW.md`, `docs/roadmap/ROADMAP.md`, `docs/roadmap/BACKLOG.md`

## Source-of-truth hierarchy (from blueprint Part A2)

If documents conflict, apply this order:

1. Explicitly approved Architecture Decision Record (ADR).
2. Approved Product Requirements Document.
3. Approved System Architecture.
4. Approved security and data policies.
5. This implementation blueprint.
6. Roadmap and backlog.
7. Informal conversation or AI-generated suggestions.

Where this pack proposes a change to an accepted ADR, baseline doc or approved requirement, it is recorded explicitly in `01-consistency-review.md` and `docs/architecture/ADR-010.md` as a proposed ADR — never silently.
