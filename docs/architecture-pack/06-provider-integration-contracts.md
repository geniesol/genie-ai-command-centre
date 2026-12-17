# Provider Integration Contracts

**Project:** Genie AI Command Centre (GACC)  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** consistency review items M8 (provider integration register), M10 (cost ledger), C2 (native client placement — partially)

## Integration boundary

The control plane never calls provider APIs directly. All provider API traffic routes through a **restricted LiteLLM deployment** (ADR-002). Consumer subscriptions use only officially supported native client interfaces through a controlled native agent runner.

No caller-supplied provider endpoints are permitted. The provider allowlist is administrator-managed.

## Provider integration register

Each provider integration must have a register entry recording:

| Field | Description |
|---|---|
| Provider name | openai, anthropic, google_gemini, deepseek |
| Connection type | API (via LiteLLM) or native_client |
| Official interface | documented supported API or CLI/ACP |
| Provider terms checked | date + reviewer (revalidated before each release per PROVIDER_INTEGRATION.md §7) |
| Authentication flow | API key from Secrets Manager / native client sign-in |
| Account ownership | human account owning the subscription |
| Supported operations | chat completion, embedding, etc. |
| Usage/quota telemetry | available? source? |
| Failure behaviour | timeout, retry, circuit breaker |
| Data classification | INTERNAL/CONFIDENTIAL/RESTRICTED eligibility |
| Rate limits | requests/min, tokens/min |
| Revocation process | how credentials are revoked/rotated |
| Tests and known restrictions | adapter contract tests, known limitations |

## LiteLLM adapter contract

Every LiteLLM adapter must:

- Route only to provider models on the approved `Model` registry (alias → exact model identifier + version).
- Reject any model not in the registry (no silent substitution — ADR-002 / C10).
- Enforce per-provider rate limits, concurrency limits, timeouts and retry policy with exponential backoff + jitter.
- Apply circuit breaker after N consecutive failures; transition provider to `blocked` status.
- Record every call in `UsageRecord` (provider, model, input/output/cached tokens, estimated cost, task/project/workflow/agent).
- Enforce preflight cost estimate against task/project/provider budgets before the call (CostGuard).
- Never log or return provider API keys; redact credentials from logs.
- Return structured errors mapped to the API error object (03-api-specification.md).
- Support health checks; record `healthCheckResult` in `Provider`.

## Native client adapter contract (Claude Code, Antigravity ACP, Codex)

Every native client adapter must:

- Use only the provider's officially supported, unmodified interface (CLI/headless/ACP/sign-in).
- Never scrape browser cookies, extract OAuth tokens, or pool subscription credentials.
- Never convert a consumer subscription entitlement into a general inference API.
- Run under a separate task-scoped service identity in an isolated environment.
- Record usage/quota telemetry where the provider exposes it; label unknown amounts as `unknown`, never `0` or `actual` (PROVIDER_INTEGRATION.md §5–6).
- Document authentication flow, account ownership, supported operations, failure behaviour, revocation process.

Native client placement (open decision D12 in `09-owner-decisions.md`): default recommendation is user-account-authorised local/remote workstation for Claude Code and Codex; controlled remote worker for Antigravity ACP where provider terms permit.

## Cost ledger contract

Five ledgers, stored separately, never conflated:

1. **Fixed subscription ledger** — Claude Pro ₹1,999/mo, Antigravity ₹1,999/mo (owner-stated; updated against invoices).
2. **Native-client telemetry ledger** — quota/usage indicators where available; unknown labelled `unknown`.
3. **Metered API usage ledger** — provider-reported input/output tokens and cost per call.
4. **Actual provider invoices** — invoice reference, amount, currency, billing period, reconciliation status.
5. **Task-level allocation ledger** — estimated cost allocated to tasks/projects/workflows.

Rules:
- Estimates are never labelled as actual billing.
- Unknown amounts are labelled `unknown`.
- Reconciliation matches metered usage + invoices to task allocations; discrepancies create reconciliation events.

## Revalidation

Provider terms, product names, authentication methods, supported CLI interfaces, model availability and prices are rechecked against official documentation before implementation and before each production release. The date and reviewer are recorded in the integration register. A provider whose terms change to prohibit the integration path is disabled pending review.
