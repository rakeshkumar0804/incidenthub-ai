# IncidentHub AI — API Documentation

## Overview

The IncidentHub AI API is a RESTful HTTP API served at:

- **Development:** `http://localhost:4000/api/v1`
- **Production:** `https://incidenthub-ai.onrender.com/api/v1` (web app: `https://incidenthub-ai-web.vercel.app`)

All responses are JSON. All request bodies must use `Content-Type: application/json`.

---

## API Conventions

### Versioning

All routes are prefixed with `/api/v1`. When a breaking change is required, a new version prefix (`/api/v2`) will be added while maintaining `/api/v1` with a deprecation timeline.

### Base URL Structure

```
/api/v1/{resource}
/api/v1/{resource}/{id}
/api/v1/{resource}/{id}/{sub-resource}
```

### HTTP Methods

| Method | Usage |
|---|---|
| GET | Retrieve resources (never mutates state) |
| POST | Create a resource |
| PUT | Replace a resource entirely |
| PATCH | Partial update of a resource |
| DELETE | Remove a resource |

---

## Response Format

### Success Response

All successful responses are wrapped in a consistent envelope:

```json
{
  "success": true,
  "data": { ... }
}
```

### Paginated Response

List endpoints return paginated results:

```json
{
  "success": true,
  "data": {
    "items": [ ... ],
    "meta": {
      "total": 143,
      "page": 1,
      "perPage": 25,
      "totalPages": 6,
      "hasNextPage": true,
      "hasPreviousPage": false
    }
  }
}
```

### Error Response

All errors follow this structure:

```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "Incident with id abc123 not found"
  }
}
```

**Error codes:**

| Code | HTTP Status | Description |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Request body or query params failed validation |
| `UNAUTHORIZED` | 401 | Missing or invalid authentication token |
| `FORBIDDEN` | 403 | Authenticated but insufficient permissions |
| `NOT_FOUND` | 404 | Requested resource does not exist |
| `CONFLICT` | 409 | Resource already exists (e.g., duplicate slug) |
| `TOO_MANY_REQUESTS` | 429 | Too many requests (see Rate Limiting) |
| `INTERNAL_SERVER_ERROR` | 500 | Unexpected server error |

---

## Authentication Strategy

IncidentHub uses **JWT with refresh token rotation** via HttpOnly cookies.

### Token Flow

```
POST /api/v1/auth/login
  → Returns access token (JSON body, 15min expiry)
  → Sets HttpOnly cookie with refresh token (7 day expiry)

POST /api/v1/auth/refresh
  → Reads refresh token from HttpOnly cookie
  → Returns new access token
  → Rotates refresh token (old one invalidated)

POST /api/v1/auth/logout
  → Invalidates refresh token
  → Clears cookie
```

### Request Authentication

Include the access token in the `Authorization` header:

```
Authorization: Bearer <access_token>
```

### Token Payload

```json
{
  "userId": "user_cuid",
  "email": "user@example.com",
  "type": "access",
  "iat": 1234567890,
  "exp": 1234568790
}
```

The token carries identity only. Organization membership and role are
resolved per request from the database, so revoking a membership takes
effect immediately instead of waiting for token expiry.

---

## Endpoints

### Health Check

```
GET /api/v1/health
GET /api/v1/health/liveness   (alias: /live)
GET /api/v1/health/readiness  (alias: /ready)
```

No authentication required. Used by load balancers and CI pipelines.

**Response (200 OK):**
```json
{
  "status": "ok",
  "timestamp": "2026-01-15T10:30:00.000Z",
  "services": {
    "database": "connected",
    "redis": "connected"
  }
}
```

**Response (503 Service Unavailable — database unreachable):**
```json
{
  "status": "degraded",
  "timestamp": "2026-01-15T10:30:00.000Z",
  "services": {
    "database": "disconnected",
    "redis": "disconnected"
  }
}
```

---

### Authentication

```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/logout
POST   /api/v1/auth/refresh
POST   /api/v1/auth/verify-email
POST   /api/v1/auth/resend-verification
POST   /api/v1/auth/forgot-password
POST   /api/v1/auth/reset-password
GET    /api/v1/auth/me
```

### Organizations

```
GET    /api/v1/organizations
POST   /api/v1/organizations
GET    /api/v1/organizations/:orgId
PATCH  /api/v1/organizations/:orgId
DELETE /api/v1/organizations/:orgId

GET    /api/v1/organizations/:orgId/members
PATCH  /api/v1/organizations/:orgId/members/:memberId
DELETE /api/v1/organizations/:orgId/members/:memberId

POST   /api/v1/organizations/:orgId/invitations
GET    /api/v1/organizations/:orgId/invitations
POST   /api/v1/organizations/:orgId/invitations/:invitationId/resend
DELETE /api/v1/organizations/:orgId/invitations/:invitationId
POST   /api/v1/invitations/:token/accept
```

### Teams

```
GET    /api/v1/organizations/:orgId/teams
POST   /api/v1/organizations/:orgId/teams
GET    /api/v1/organizations/:orgId/teams/:teamId
PATCH  /api/v1/organizations/:orgId/teams/:teamId
DELETE /api/v1/organizations/:orgId/teams/:teamId

POST   /api/v1/organizations/:orgId/teams/:teamId/members
DELETE /api/v1/organizations/:orgId/teams/:teamId/members/:userId
```

### Projects

```
GET    /api/v1/organizations/:orgId/projects
POST   /api/v1/organizations/:orgId/projects
GET    /api/v1/organizations/:orgId/projects/:projectId
PATCH  /api/v1/organizations/:orgId/projects/:projectId
DELETE /api/v1/organizations/:orgId/projects/:projectId

GET    /api/v1/projects/:projectId/services
POST   /api/v1/projects/:projectId/services
GET    /api/v1/services/:serviceId
PATCH  /api/v1/services/:serviceId
DELETE /api/v1/services/:serviceId
```

### Incidents

```
GET    /api/v1/organizations/:orgId/incidents/metrics
GET    /api/v1/organizations/:orgId/incidents
POST   /api/v1/organizations/:orgId/incidents
GET    /api/v1/organizations/:orgId/incidents/:incidentId
PATCH  /api/v1/organizations/:orgId/incidents/:incidentId
PATCH  /api/v1/organizations/:orgId/incidents/:incidentId/status
PATCH  /api/v1/organizations/:orgId/incidents/:incidentId/severity
PATCH  /api/v1/organizations/:orgId/incidents/:incidentId/assignee

GET    /api/v1/organizations/:orgId/incidents/:incidentId/timeline

GET    /api/v1/organizations/:orgId/incidents/:incidentId/comments
POST   /api/v1/organizations/:orgId/incidents/:incidentId/comments
PATCH  /api/v1/organizations/:orgId/incidents/:incidentId/comments/:commentId
DELETE /api/v1/organizations/:orgId/incidents/:incidentId/comments/:commentId

# Correlation evidence
GET    /api/v1/organizations/:orgId/incidents/:incidentId/correlation
GET    /api/v1/organizations/:orgId/incidents/:incidentId/correlation/runs
POST   /api/v1/organizations/:orgId/incidents/:incidentId/correlation
PATCH  /api/v1/organizations/:orgId/incidents/:incidentId/correlation/evidence/:evidenceId
```

### Integrations

```
# GitHub
GET    /api/v1/organizations/:orgId/integrations/github
POST   /api/v1/organizations/:orgId/integrations/github/connect-app
POST   /api/v1/organizations/:orgId/integrations/github/connect-pat
DELETE /api/v1/organizations/:orgId/integrations/github/disconnect
GET    /api/v1/organizations/:orgId/integrations/github/repositories
POST   /api/v1/organizations/:orgId/integrations/github/repositories/sync
PATCH  /api/v1/organizations/:orgId/integrations/github/repositories/:repositoryId/link
GET    /api/v1/organizations/:orgId/integrations/github/repositories/:repositoryId/commits
GET    /api/v1/organizations/:orgId/integrations/github/repositories/:repositoryId/pull-requests
GET    /api/v1/organizations/:orgId/integrations/github/repositories/:repositoryId/deployments
GET    /api/v1/organizations/:orgId/integrations/github/repositories/:repositoryId/workflows
POST   /api/v1/organizations/:orgId/integrations/github/incidents/:incidentId/link

# Sentry
GET    /api/v1/organizations/:orgId/integrations/sentry
POST   /api/v1/organizations/:orgId/integrations/sentry/authorize-oauth
POST   /api/v1/organizations/:orgId/integrations/sentry/connect-oauth
POST   /api/v1/organizations/:orgId/integrations/sentry/connect-token
DELETE /api/v1/organizations/:orgId/integrations/sentry/disconnect
GET    /api/v1/organizations/:orgId/integrations/sentry/issues
GET    /api/v1/organizations/:orgId/integrations/sentry/rules
POST   /api/v1/organizations/:orgId/integrations/sentry/rules
DELETE /api/v1/organizations/:orgId/integrations/sentry/rules/:ruleId
POST   /api/v1/organizations/:orgId/integrations/sentry/incidents/:incidentId/link

# Slack
GET    /api/v1/organizations/:orgId/integrations/slack/connect
DELETE /api/v1/organizations/:orgId/integrations/slack/disconnect
POST   /api/v1/organizations/:orgId/integrations/slack/incidents/:incidentId/channel
GET    /api/v1/integrations/slack/callback

# Jira
GET    /api/v1/organizations/:orgId/integrations/jira/connect
POST   /api/v1/organizations/:orgId/integrations/jira/connect-token
DELETE /api/v1/organizations/:orgId/integrations/jira/disconnect
POST   /api/v1/organizations/:orgId/integrations/jira/incidents/:incidentId/action-items/:actionItemId/jira-issue
GET    /api/v1/integrations/jira/callback

# Webhooks (no auth — verified by signature)
POST   /api/v1/webhooks/github
POST   /api/v1/webhooks/sentry
POST   /api/v1/webhooks/slack
POST   /api/v1/webhooks/slack/actions
POST   /api/v1/webhooks/jira
```

### AI Investigation, Replay and Postmortem

```
POST   /api/v1/organizations/:orgId/incidents/:incidentId/investigation
GET    /api/v1/organizations/:orgId/incidents/:incidentId/investigation
GET    /api/v1/organizations/:orgId/incidents/:incidentId/investigation/runs

POST   /api/v1/organizations/:orgId/incidents/:incidentId/replay
GET    /api/v1/organizations/:orgId/incidents/:incidentId/replay
GET    /api/v1/organizations/:orgId/incidents/:incidentId/replay/runs

POST   /api/v1/organizations/:orgId/incidents/:incidentId/postmortem
POST   /api/v1/organizations/:orgId/incidents/:incidentId/postmortem/generate
GET    /api/v1/organizations/:orgId/incidents/:incidentId/postmortem
PATCH  /api/v1/organizations/:orgId/incidents/:incidentId/postmortem
POST   /api/v1/organizations/:orgId/incidents/:incidentId/postmortem/action-items
PATCH  /api/v1/organizations/:orgId/incidents/:incidentId/postmortem/action-items/:actionItemId
```

### Analytics

```
GET    /api/v1/organizations/:orgId/analytics/overview
GET    /api/v1/organizations/:orgId/analytics/services
GET    /api/v1/organizations/:orgId/analytics/deployments
GET    /api/v1/organizations/:orgId/analytics/intelligence-signals
GET    /api/v1/organizations/:orgId/analytics/drilldown
```

---

## Input Validation

All API inputs are validated with **Zod** schemas on the server before any business logic runs.

Validation errors return:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": {
      "title": ["String must contain at least 1 character(s)"],
      "severity": ["Invalid enum value. Expected 'SEV_1' | 'SEV_2' | 'SEV_3' | 'SEV_4'"]
    }
  }
}
```

---

## Pagination

List endpoints support pagination via query parameters:

```
GET /api/v1/organizations/:orgId/incidents?page=2&perPage=50
```

| Parameter | Default | Max | Description |
|---|---|---|---|
| `page` | 1 | — | Page number (1-indexed) |
| `perPage` | 25 | 100 | Items per page |

---

## Rate Limiting

| Scope | Limit |
|---|---|
| Auth endpoints (register, login, forgot/reset password) | 10 requests / 15 minutes per IP |
| Global API | 300 requests / 15 minutes per IP |
| Analytics | 30 requests / minute per IP |
| Inbound webhooks | 1000 requests / minute per IP |

Limits are relaxed under `NODE_ENV=test`. Responses carry standard
`RateLimit-*` headers; a rejected request returns `429` with error code
`TOO_MANY_REQUESTS`.

---

## CORS

The API accepts requests from `CLIENT_URL` (configured via environment variable). Wildcard origins are never allowed. Credentials (cookies) are supported.

---

## Webhook Security

Inbound webhooks are verified using provider signatures before any processing occurs:

- **GitHub:** `X-Hub-Signature-256` header, `sha256=` prefixed HMAC-SHA256
- **Sentry:** `sentry-hook-signature` header, hex-encoded HMAC-SHA256
- **Slack:** `x-slack-signature` / `x-slack-request-timestamp` headers, `v0=` HMAC-SHA256 with a 5-minute replay window
- **Jira:** `x-atlassian-webhook-secret` (or `x-jira-webhook-secret`) shared-secret header, compared in constant time

Webhooks that fail signature verification are rejected with `401 Unauthorized`. Raw webhook payloads are stored in the `ExternalEvent` table before entering the processing queue.
