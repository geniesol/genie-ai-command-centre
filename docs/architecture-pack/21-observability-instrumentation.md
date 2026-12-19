# Observability and Monitoring Instrumentation Plan

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** M14 (Observability instrumentation plan)

This specification defines the OpenTelemetry and CloudWatch instrumentation plan for GACC.

## 1. Observability Components

| Component | Purpose | Instrumentation |
|---|---|---|
| Next.js Web UI | Frontend application | OpenTelemetry browser instrumentation |
| Fastify API | Application API | OpenTelemetry Node.js instrumentation |
| LangGraph Workers | Workflow execution | OpenTelemetry Node.js instrumentation |
| LiteLLM | Model gateway | OpenTelemetry instrumentation |
| SQS | Message queue | CloudWatch metrics |
| RDS PostgreSQL | Database | CloudWatch metrics |
| S3 | Artifact storage | CloudWatch metrics |
| Cognito | Identity | CloudWatch metrics |
| Secrets Manager | Secrets | CloudWatch metrics |
| n8n | External integrations | CloudWatch metrics |

## 2. OpenTelemetry Instrumentation

| Component | Instrumentation | Traces | Metrics | Logs |
|---|---|---|---|---|
| Next.js Web UI | Browser instrumentation | Page navigation, user interactions | Page load time, error rate | Structured logs |
| Fastify API | HTTP instrumentation | Request duration, status codes | Request rate, error rate | Structured logs |
| LangGraph Workers | Workflow instrumentation | Workflow duration, step duration | Workflow rate, failure rate | Structured logs |
| LiteLLM | HTTP instrumentation | Provider call duration, token count | Request rate, error rate, token usage | Structured logs |
| SQS | SQS instrumentation | Queue depth, message age | Message rate, DLQ size | Structured logs |
| RDS PostgreSQL | Database instrumentation | Query duration, connection count | Query rate, error rate | Structured logs |
| S3 | S3 instrumentation | Object operation duration | Object operation rate, error rate | Structured logs |

## 3. Trace Context Propagation

| Component | Context Propagation | Correlation ID |
|---|---|---|
| Next.js Web UI | W3C Trace Context | X-Correlation-ID |
| Fastify API | W3C Trace Context | X-Correlation-ID |
| LangGraph Workers | W3C Trace Context | X-Correlation-ID |
| LiteLLM | W3C Trace Context | X-Correlation-ID |
| SQS | SQS message attributes | X-Correlation-ID |
| RDS PostgreSQL | Database comment | X-Correlation-ID |
| S3 | Object metadata | X-Correlation-ID |

**Rule:** All components must propagate the correlation ID across service boundaries.

## 4. Span Names

| Component | Span Name | Attributes |
|---|---|---|
| Next.js Web UI | `GET /projects` | http.method, http.route, http.status_code, project.id |
| Fastify API | `POST /api/v1/tasks` | http.method, http.route, http.status_code, task.id |
| LangGraph Worker | `execute_task` | task.id, agent.id, model.id |
| LiteLLM | `chat_completion` | model.id, provider.id, input_tokens, output_tokens |
| SQS | `send_message` | queue.name, message.id |
| RDS | `query` | db.statement, db.name, db.user |

## 5. Metrics

| Metric | Type | Description | Labels |
|---|---|---|---|
| http.request.duration | Histogram | HTTP request duration | method, route, status_code |
| http.request.total | Counter | HTTP request count | method, route, status_code |
| workflow.run.duration | Histogram | Workflow execution duration | task.id, agent.id |
| workflow.run.total | Counter | Workflow execution count | task.id, agent.id |
| provider.call.duration | Histogram | Provider call duration | provider.id, model.id |
| provider.call.total | Counter | Provider call count | provider.id, model.id |
| provider.token.total | Counter | Provider token count | provider.id, model.id, token.type |
| queue.depth | Gauge | Queue depth | queue.name |
| queue.message.age | Gauge | Message age | queue.name |
| db.query.duration | Histogram | Database query duration | db.name, db.user, db.statement |
| s3.operation.duration | Histogram | S3 object operation duration | bucket.name, object.key |

## 6. Structured Logs

| Field | Description |
|---|---|
| timestamp | Event timestamp |
| level | Log level (INFO, WARN, ERROR) |
| service | Service name |
| trace_id | Trace ID for distributed tracing |
| span_id | Span ID for distributed tracing |
| correlation_id | Correlation ID for request tracing |
| message | Log message |
| attributes | Additional structured attributes |

**Rule:** Secrets are never logged. Sensitive information is redacted.

## 7. Dashboards

| Dashboard | Panels | Audience |
|---|---|---|
| Dashboard Availability | HTTP request rate, error rate, p95 latency | Operations |
| Workflow Performance | Workflow duration, queue depth, worker count | Operations |
| Provider Performance | Provider call duration, error rate, token usage | Operations |
| Cost Monitoring | API cost, task cost, project cost | Finance |
| Security Monitoring | Tool denials, approval denials, security events | Security |

## 8. Alerts

| Alert | Condition | Severity | Notification |
|---|---|---|---|
| High Error Rate | Error rate > 5% for 5 minutes | Critical | PagerDuty |
| High Latency | p95 latency > 2.5s for 5 minutes | Warning | Slack |
| High Queue Depth | Queue depth > 100 for 5 minutes | Warning | Slack |
| High Provider Error Rate | Provider error rate > 10% for 5 minutes | Warning | Slack |
| High Cost | Daily cost > budget threshold | Warning | Email |

## 9. Retention

| Telemetry Type | Retention Period |
|---|---|
| Logs | 30 days |
| Metrics | 90 days |
| Traces | 7 days |
| Dashboards | 90 days |
| Alerts | 90 days |

## 10. Sampling

| Component | Sampling Rate | Reason |
|---|---|---|
| Next.js Web UI | 10% | High volume, low value |
| Fastify API | 100% | Critical path |
| LangGraph Workers | 100% | Critical path |
| LiteLLM | 100% | Critical path |
| SQS | 10% | High volume, low value |
| RDS | 10% | High volume, low value |
| S3 | 10% | High volume, low value |

## 11. Error Classification

| Error Type | Classification | Example |
|---|---|---|
| Client Error | 4xx | Invalid request, missing authentication |
| Server Error | 5xx | Internal server error, dependency failure |
| Timeout | 504 | Gateway timeout, provider timeout |
| Rate Limit | 429 | API rate limit exceeded |

## 12. Cost Attribution

| Metric | Attribution Method |
|---|---|
| API Cost | Allocated to task/project based on token usage |
| Infrastructure Cost | Allocated to project based on resource usage |
| Storage Cost | Allocated to project based on storage usage |
