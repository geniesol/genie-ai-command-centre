# Provider and Subscription Integration Policy

## 1. General rule

A consumer AI subscription is not automatically an API entitlement. The Command Centre must maintain separate integration paths and billing records.

## 2. API provider integrations

LiteLLM may route API calls to providers where official API access and provider terms permit the intended use.

Initial providers:
- OpenAI API
- Anthropic API
- Google Gemini API
- DeepSeek API

Each connection requires a provider-issued API credential, approved model allowlist, data-classification eligibility, concurrency limit, timeout/retry policy, spend limit, usage record and provider status monitoring.

## 3. Consumer subscriptions and native clients

### Claude Pro
Use official Claude Code sign-in and supported client functionality. Do not scrape browser sessions or extract credentials. Use Anthropic API for autonomous server-side product features unless Anthropic explicitly supports the proposed subscription integration.

### Google Antigravity
Use the unmodified supported Antigravity CLI/headless or ACP interface as documented by Google. Do not reuse subscription OAuth credentials as a generic inference API or modify the runtime to bypass its intended interface.

### ChatGPT
Use supported Codex client sign-in for eligible subscription capabilities. Ordinary ChatGPT web conversations are not a generic backend API.

## 4. Adapter requirements

Every adapter must document:
- Supported official interface
- Provider terms and version/date checked
- Authentication flow
- Account ownership and user consent
- Supported operations
- Usage/quota telemetry
- Failure behaviour
- Data classification
- Rate limits
- Revocation process
- Tests and known restrictions

## 5. Prohibited patterns

- Cookie or session scraping.
- Extracting OAuth tokens from browser stores.
- Pooling subscription credentials across users without provider authorisation.
- Reselling or redistributing consumer-plan capacity.
- Presenting $0 native-client telemetry as proof of zero cost.
- Calling undocumented endpoints or bypassing provider limits.
- Allowing agents to choose arbitrary provider URLs.

## 6. Cost accounting

Keep separate ledgers:
1. Fixed consumer subscription charges.
2. Native-client quota/usage indicators where available.
3. Metered API provider usage.
4. Actual provider invoices.
5. Estimated task-level allocations.

An unknown amount must be labelled unknown, never zero or actual.

## 7. Revalidation

Provider terms, product names, authentication methods, supported CLI interfaces, model availability and prices change. Recheck official documentation before implementation and before each production release. Record the date and reviewer in the integration register.
