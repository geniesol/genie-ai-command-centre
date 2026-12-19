# n8n Integration Contract

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** M18 (n8n integration boundary)

This specification defines the n8n integration boundary for GACC.

## 1. Integration Boundary

| Aspect | Rule |
|---|---|
| n8n Role | External automation for external triggers, notifications, schedules, and selected SaaS integrations |
| n8n Scope | Is NOT the system of record or core approval engine |
| n8n Write Access | n8n may NOT write to PostgreSQL, S3 artifacts, approvals, or GitHub protected branches |
| n8n Read Access | n8n receives only read-only webhook events and outbound notification triggers |

**Rule:** n8n receives only read-only webhook events and outbound notification triggers; it may not write to PostgreSQL, S3 artifacts, approvals, or GitHub protected branches.

## 2. Permitted Event Types

| Event Type | Direction | Source | Target | Description |
|---|---|---|---|---|
| task.created | Outbound | GACC → n8n | Notification | Notify when task created |
| task.completed | Outbound | GACC → n8n | Notification | Notify when task completed |
| task.rejected | Outbound | GACC → n8n | Notification | Notify when task rejected |
| approval.requested | Outbound | GACC → n8n | Notification | Notify when approval requested |
| approval.decided | Outbound | GACC → n8n | Notification | Notify when approval decided |
| artifact.created | Outbound | GACC → n8n | Notification | Notify when artifact created |
| review.completed | Outbound | GACC → n8n | Notification | Notify when review completed |

**Rule:** n8n receives only read-only webhook events. n8n does not send write requests to GACC.

## 3. Webhook Signature Verification

| Requirement | Description |
|---|---|
| HMAC Verification | All webhooks must use HMAC-SHA256 signature verification |
| Timestamp Validation | All webhooks must include timestamp and validate timestamp |
| Event ID Persistence | All webhook events must persist event ID for replay protection |
| Idempotent Processing | All webhook events must be processed idempotently |
| No Direct Privileged Actions | Webhooks must not execute privileged actions directly |
| Dispatch to Authorised Workflow | Webhooks must dispatch to authorised workflow |

## 4. Authentication

| Method | Description |
|---|---|
| HMAC-SHA256 | Webhook signature verification using shared secret |
| Timestamp Validation | Timestamp validation to prevent replay attacks |
| Event ID | Event ID persistence for replay protection |

## 5. Allowed Destinations

| Destination | Purpose | Authentication |
|---|---|---|
| Slack | Notification delivery | Webhook URL + secret |
| Email | Notification delivery | SMTP credentials |
| PagerDuty | Incident notification | Integration key |
| Teams | Notification delivery | Webhook URL |

**Rule:** n8n may only send notifications to approved destinations. No arbitrary destinations allowed.

## 6. Rate Limits

| Operation | Rate Limit | Enforcement |
|---|---|---|
| Webhook Ingestion | 100 requests/minute | Rate limiter |
| Notification Delivery | 1000 messages/minute | Rate limiter |
| API Calls | 100 requests/minute | Rate limiter |

**Rule:** Rate limits enforced at the API gateway level.

## 7. Failure Handling

| Failure Type | Handling |
|---|---|
| Webhook Delivery Failure | Retry with exponential backoff; max 3 retries |
| Notification Delivery Failure | Retry with exponential backoff; max 3 retries |
| API Call Failure | Retry with exponential backoff; max 3 retries |
| Permanent Failure | Move to dead-letter queue; alert administrator |

## 8. Audit Events

| Event | Actor | Target | Correlation ID |
|---|---|---|---|
| `n8n.webhook.received` | n8n | Webhook URL | Correlation ID |
| `n8n.notification.sent` | n8n | Notification destination | Correlation ID |
| `n8n.webhook.failed` | n8n | Webhook URL | Correlation ID |

**Rule:** All n8n events are audited with actor, project, correlation ID.

## 9. Non-Negotiable Restrictions

- n8n receives only read-only webhook events and outbound notification triggers
- n8n may NOT write to PostgreSQL
- n8n may NOT write to S3 artifacts
- n8n may NOT write to approvals
- n8n may NOT write to GitHub protected branches
- Webhook signature verification required
- Timestamp validation required
- Event ID persistence required
- Idempotent processing required
- No direct privileged actions via webhooks
- Dispatch to authorised workflow only
