# Amazon Cognito Configuration Specification

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** M13 (Cognito configuration)

This specification defines the Amazon Cognito configuration for GACC's human identity management.

## 1. Cognito User Pool Configuration

| Setting | Value | Notes |
|---|---|---|
| User Pool Name | genie-ai-command-centre-users | Production user pool |
| User Pool ID | Provided by Cognito | Created in AWS |
| App Client ID | Provided by Cognito | Created in App Client settings |
| App Client Secret | Stored in Secrets Manager | Used for server-side auth |
| Region | ap-south-1 | Mumbai region |

## 2. Token Validation Rules

Every request validates the bearer access token against Amazon Cognito:

| Check | Requirement | Source |
|---|---|---|
| Signature | Verify JWT signature using Cognito user pool JWKS endpoint | AWS Docs |
| Issuer (`iss`) | Must equal `https://cognito-idp.{region}.amazonaws.com/{userPoolId}` | AWS Docs |
| Token Use (`token_use`) | Must equal `access` for API authorisation | AWS Docs |
| Client ID (`client_id`) | Must exactly match the configured app client ID | AWS Docs |
| Audience (`aud`) | Required only when resource-server binding is configured | AWS Docs |
| Expiry (`exp`) | Token must not be expired | AWS Docs |
| Subject (`sub`) | Maps to `User.cognitoSub` | Application mapping |
| Clock Tolerance | Allow small skew for `exp`/`iat` validation | AWS Docs |

**Rule:** ID tokens (`token_use = "id"`) are rejected for API calls. Only access tokens are accepted.

**Rule:** `client_id` is required and must exactly match the configured app client ID for every user-pool access token.

**Rule:** `aud` is required **only** when resource-server (custom scope) binding is configured. In the standard non-resource-bound configuration, `aud` may be absent.

## 3. Cognito Authentication Library

**Intended library:** AWS's recommended **`aws-jwt-verify`** for Node.js Cognito JWT validation.

**Rule:** `fastify-jwt` alone is not a Cognito-specific verifier and must not be used as the sole token validator.

The library must verify the JWT signature against the JWKS endpoint and expose the claims (`sub`, `token_use`, `exp`, `client_id`, `scope`) for the checks above.

## 4. Token Revocation and Session Invalidation

**Rule:** A revoked Cognito token **can still pass ordinary offline JWT signature and expiry checks**. Offline validation alone does **not** detect revocation.

The application must maintain an explicit session-revocation strategy:

### 4.1 Session Registry
On successful login, the application records the token's `jti` (individual token identifier) and, where available, `origin_jti` (refresh-token family) in an application-side session store keyed by `sub`, with the token's `exp` as the expiry.

### 4.2 Revocation Events
On sign-out, password change, account suspension, or suspected compromise:
1. The application revokes the session via Cognito's session-revocation operation
2. The application marks the `jti`/`origin_jti` as revoked in the session store

### 4.3 Revocation Check
On every API request, after offline JWT validation passes, the application checks the session store. If the token's `jti` or its refresh-token family `origin_jti` is revoked, the request is rejected with 401.

### 4.4 Cache Invalidation
The session store must invalidate entries no later than the token's `exp`. The maximum acceptable revocation delay is bounded by the cache TTL; configure the TTL so that revocation is enforced within the organisation's required window (recommended ≤ 5 minutes).

### 4.5 Machine-to-Machine Tokens
Service-principal tokens that do not carry the same claims as user access tokens are validated against their own issuer/audience/expiry and matched against a separate service-principal registry. They are not subject to Cognito user-pool revocation but are subject to service-principal status (ACTIVE/REVOKED) in the `ServicePrincipal` table.

**Rule:** No Cognito introspection endpoint is invented or relied upon; revocation is enforced through the application-side session registry combined with Cognito session-revocation operations.

## 5. Required Scopes and Authorisation Claims

The access token's `scope` claim (when scopes are requested) is checked against the scopes required by the route; missing required scope → 403.

Role and project authorisation are then enforced server-side from `UserRole`, `ProjectMember`, and the permission model (`05-agent-tool-permission-model.md`).

**Rule:** Frontend may not decide authorisation by hiding buttons.

## 6. Cognito User Pool Configuration

| Setting | Value | Purpose |
|---|---|---|
| User Pool Name | genie-ai-command-centre-users | Production user pool |
| App Client Name | gacc-web-app | Web application client |
| MFA | Required | MFA for all users |
| Sign-in Method | Email | Email-based sign-in |
| Required Attributes | email | Email required for sign-in |
| Verification | Email | Email verification required |

## 7. Role Mapping

| Cognito Group | GACC Role | Permissions |
|---|---|---|
| owner | Owner | System + own projects |
| administrator | Administrator | System |
| project_manager | Project Manager | Project-scoped |
| developer | Developer | Project-scoped (task-assigned) |
| reviewer | Reviewer | Project-scoped |
| read_only | Read-only user | Project-scoped |

## 8. Test Cases

| Test ID | Test Name | Expected Result |
|---|---|---|
| COG-001 | Valid access token | Token accepted; user authenticated |
| COG-002 | ID token for API | ID token rejected (401) |
| COG-003 | Expired token | Token rejected (401) |
| COG-004 | Revoked token | Token rejected (401) via session registry |
| COG-005 | Wrong client ID | Token rejected (401) |
| COG-006 | Missing scope | Request rejected (403) |
| COG-007 | Valid MFA login | User authenticated with MFA |
| COG-008 | Revoked session | Session revoked; subsequent requests rejected |
