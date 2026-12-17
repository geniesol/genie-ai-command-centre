# Provider Integration Contracts

**Project:** Genie AI Command Centre (GACC)  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** consistency review items M8 (provider integration register), M10 (cost ledger), C2 (native client placement — partially)

## Integration boundary

The control plane never calls provider APIs directly. All provider API traffic routes through a **restricted LiteLLM deployment** (ADR-002). Consumer subscriptions use only officially supported native client interfaces through a controlled native agent runner.

No caller-supplied provider endpoints are permitted. The provider allowlist is administrator-managed.

## Provider integration register

Each provider integration must have a register entry recording every field below. An integration may be enabled only after its register row is populated, verified against official provider documentation, and approved by an administrator.

| Provider | Connection type | Status | Official interface | Auth method | Provider terms checked (date/reviewer) | Supported operations | Usage/quota telemetry | Rate limits | Data eligibility | Revocation process | Documentation URL | Verified? |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| OpenAI | API (via LiteLLM) | UNVERIFIED | Chat Completions / Completions API | API key (Secrets Manager) | Not yet checked | Chat completion, embedding | Token usage via API dashboard | Not yet recorded | To be classified | Rotate API key | https://platform.openai.com/docs | No |
| Anthropic | API (via LiteLLM) | UNVERIFIED | Messages API | API key (Secrets Manager) | Not yet checked | Messages (chat completion) | Token usage via API dashboard | Not yet recorded | To be classified | Rotate API key | https://docs.anthropic.com | No |
| Google Gemini | API (via LiteLLM) | UNVERIFIED | Generative AI API | API key (Secrets Manager) | Not yet checked | GenerateContent / chat | Token usage via Google Cloud | Not yet recorded | To be classified | Rotate API key | https://ai.google.dev/docs | No |
| DeepSeek | API (via LiteLLM) | UNVERIFIED | Chat API | API key (Secrets Manager) | Not yet checked | Chat completion | Not publicly documented | Not yet recorded | To be classified | Rotate API key | https://platform.deepseek.com/docs | No |
| Claude Code (Claude Pro) | Native client | UNVERIFIED | Official Claude Code CLI/sign-in | Native client sign-in | Not yet checked | Coding tasks (local/remote) | Quota via Claude subscription | Not yet recorded | To be classified | Revoke via Anthropic account | https://claude.ai/code | No |
| Antigravity | Native client (CLI/ACP) | UNVERIFIED | Supported Antigravity CLI / ACP | Native client sign-in | Not yet checked | Agent tasks via supported interface | Quota via Antigravity subscription | Not yet recorded | To be classified | Revoke via Google account | Not yet located | No |
| Codex (ChatGPT) | Native client | UNVERIFIED | Supported Codex client sign-in | Native client sign-in | Not yet checked | Coding tasks (eligible subscriptions) | Quota via ChatGPT subscription | Not yet recorded | To be classified | Revoke via OpenAI account | https://platform.openai.com/codex | No |

**Verification rule:** where the official position is unclear or documentation cannot be located, the integration is marked `UNVERIFIED` and kept disabled. No integration is enabled on assumption. Provider terms, product names, authentication methods, supported CLI interfaces, model availability and prices are rechecked against official documentation before implementation and before each production release; the date and reviewer are recorded in the register.

> Note: The Antigravity official documentation URL could not be located at the time of this review; the Antigravity integration remains UNVERIFIED and disabled until the official interface is confirmed.

### Non-negotiable restrictions (enforced)

- Do not scrape browser cookies.
- Do not extract or reuse OAuth/session tokens.
- Do not pool consumer subscription credentials across users.
- Do not convert consumer subscriptions into generic inference APIs.
- Do not use unsupported headless or automated interfaces.
- Use supported native clients only where the provider permits the intended use.
- Use API keys and API billing for supported server-side API integrations.
- Caller-supplied provider endpoints are not permitted.
- Provider data-processing and retention must be reviewed before enabling CONFIDENTIAL or RESTRICTED data.

## LiteLLM adapter contract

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
