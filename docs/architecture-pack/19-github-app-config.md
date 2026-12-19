# GitHub App Configuration Specification

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** M12 (GitHub App configuration)

This specification defines the GitHub App configuration for GACC's GitHub Development Centre integration.

## 1. GitHub App Configuration

| Field | Value | Notes |
|---|---|---|
| App Name | Genie AI Command Centre | Registered GitHub App |
| Homepage URL | https://gacc.geniesol.com | Application homepage |
| Webhook URL | https://gacc.geniesol.com/webhooks/github | Webhook endpoint |
| Webhook Secret | Stored in Secrets Manager | Used for signature verification |

## 2. Repository Allowlist

| Repository | Allowlisted Operations |
|---|---|
| geniesol/iicrs-website | read, pull_request |
| geniesol/genie-learning | read, pull_request |
| (Pilot repositories — D7 decision pending) | TBD |

**Rule:** Repository access is explicit. Each repository must be explicitly allowlisted.

## 3. GitHub App Permissions

| Permission | Access Level | Reason |
|---|---|---|
| Contents | Read | Read repository contents |
| Pull requests | Read & Write | Create and update PRs |
| Issues | Read | Read issue content |
| Metadata | Read | Read repository metadata |

**Rule:** No organization-wide access without justification. No direct push to `main`.

## 4. Webhook Configuration

| Webhook Event | Description | Handling |
|---|---|---|
| `push` | Push to repository | Trigger CI checks |
| `pull_request` | Pull request events | Update PR status |
| `pull_request_review` | PR review events | Update approval status |
| `issues` | Issue events | Track issue status |

**Webhook security:**
- Webhook signature verification required
- Timestamp validation enforced
- Event ID persistence for replay protection
- Idempotent processing

## 5. Token Configuration

| Token Type | Storage | Expiry | Rotation |
|---|---|---|---|
| Installation token | Secrets Manager | 1 hour | Rotated per installation |
| Installation access token | Secrets Manager | 1 hour | Rotated per installation |
| User access token | Secrets Manager | As per OAuth flow | Rotated on revocation |

**Rule:** No caller-supplied provider endpoints are permitted. No arbitrary caller-supplied GitHub endpoints.

## 6. Branch Protection Rules

| Repository | Branch | Required Checks | Required Reviews |
|---|---|---|---|
| geniesol/iicrs-website | main | CI tests, security scan | 1 reviewer |
| geniesol/genie-learning | main | CI tests, security scan | 1 reviewer |

**Rule:** No direct push to `main`. No bypass of branch protection.

## 7. GitHub Operations

| Operation | Description | Approval Required | Audit |
|---|---|---|---|
| Create branch | Create feature branch | No | Audit event recorded |
| Create PR | Create pull request | Yes — tied to task approval | Audit event recorded |
| Update PR | Update pull request | Yes — tied to task approval | Audit event recorded |
| Merge PR | Merge pull request | Yes — after CI and review | Audit event recorded |
| Deploy | Deploy to production | Yes — separate release approval | Audit event recorded |

## 8. Audit Events

| Event | Actor | Target | Correlation ID |
|---|---|---|---|
| `github.pr.create` | Release Assistant | PR URL | Correlation ID |
| `github.pr.update` | Release Assistant | PR URL | Correlation ID |
| `github.branch.create` | Release Assistant | Branch name | Correlation ID |
| `deployment.trigger` | Release Assistant | Deployment target | Correlation ID |

**Rule:** Every GitHub operation is audited with actor, project, correlation ID.

## 9. Non-Negotiable Restrictions

- No direct push to `main`
- No bypass of branch protection
- No arbitrary caller-supplied GitHub endpoints
- Webhook signature verification required
- Replay protection enforced
- Event ID persistence enforced
