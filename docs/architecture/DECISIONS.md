# Architecture Decision Records

## ADR-001 — Modular monolith control plane
**Status:** Accepted.  
Use one modular Fastify application with separately isolated workers. Split services only when measured scale, isolation or deployment needs justify it.

## ADR-002 — Separate API gateway from native subscription clients
**Status:** Accepted.  
LiteLLM handles approved provider APIs. Consumer subscriptions are used only through officially supported native client interfaces. A subscription is not a generic API credential.

## ADR-003 — PostgreSQL is the business system of record
**Status:** Accepted.  
Projects, tasks, approvals, audit metadata, budgets and business workflow state live in PostgreSQL. Workflow checkpointing does not replace authoritative approval records.

## ADR-004 — LangGraph for stateful AI orchestration
**Status:** Accepted.  
LangGraph manages agent workflow state and interrupt/resume. The application approval service remains authoritative.

## ADR-005 — n8n for external automation
**Status:** Accepted.  
n8n handles external triggers, integrations and notifications, not core approval state or unrestricted agent execution.

## ADR-006 — SQS for initial durable dispatch
**Status:** Accepted.  
Use AWS SQS and a dead-letter queue. Defer Redis/BullMQ until measured workload demonstrates need.

## ADR-007 — Defer heavy observability/retrieval infrastructure
**Status:** Accepted.  
Start with OpenTelemetry, CloudWatch and PostgreSQL search. Reconsider self-hosted Langfuse or separate vector databases only with measured need.

## ADR-008 — Evidence-based approval
**Status:** Accepted.  
AI review alone cannot prove correctness. Require deterministic evidence and human approval for high-risk operations.

## ADR-009 — Isolated agent execution
**Status:** Accepted.  
No agent runs untrusted code on the production host or receives unrestricted production credentials. Use isolated, disposable execution environments.
