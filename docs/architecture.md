# IncidentHub AI — System Architecture

## Overview

IncidentHub AI is an **Engineering Incident Intelligence Platform** built as a multi-tenant SaaS application. It correlates GitHub activity, Sentry errors, and team actions to produce evidence-backed root-cause analysis and AI-generated postmortems.

---

## System Architecture

```
┌───────────────────────────────────────────────────────────────────┐
│  Browser Client (React + TypeScript + Vite)                       │
│  Tailwind CSS · TanStack Query · React Router · Axios             │
│  Socket.io-client                                                 │
└────────────────────────────┬──────────────────────────────────────┘
                             │ REST API (HTTP/HTTPS)
                             │ WebSocket (Socket.io)
┌────────────────────────────▼──────────────────────────────────────┐
│  API Server (Express + TypeScript)                                │
│  Zod validation · Pino logging · Helmet · JWT auth                │
└──────┬──────────────────────┬─────────────────────────────────────┘
       │                      │
┌──────▼──────┐   ┌───────────▼──────────┐   ┌──────────────────────┐
│ PostgreSQL   │   │  Redis               │   │  OpenAI API           │
│ (Prisma ORM) │   │  Cache · locks      │   │  Provider abstraction│
└─────────────┘   └──────────────────────┘   └──────────────────────┘
       │
┌──────▼────────────────────────────────────────────────────────────┐
│  External Integrations                                            │
│  GitHub · Sentry · Slack · Jira (OAuth, tokens, webhooks)         │
└───────────────────────────────────────────────────────────────────┘
```

---

## Repository Structure

```
incidenthub-ai/                  # Monorepo root
├── apps/
│   ├── api/                     # Express + TypeScript backend
│   └── web/                     # React + Vite + TypeScript frontend
├── packages/
│   ├── shared/                  # Shared types and enums
│   └── config/                  # Shared constants
├── prisma/
│   ├── schema.prisma            # Single PostgreSQL schema
│   └── seed.ts                  # Development seed script
├── docs/                        # Architecture documentation
├── .github/workflows/           # CI pipeline
├── docker-compose.yml           # Local infrastructure
└── .env.example                 # Environment variable template
```

The repository uses **npm workspaces** for monorepo management. This provides:
- Shared `node_modules` hoisting (one install for all packages)
- Cross-package dependencies using `*` version references
- Unified scripts runnable from root

---

## Frontend / Backend Separation

### Philosophy

The backend owns all business logic. The frontend is a rendering layer.

**Never implement in the frontend:**
- Authorization checks
- Business rules
- Data validation that matters (validation in React is UX only)
- Sensitive credential handling

**Backend responsibilities:**
- All authorization (RBAC enforced via middleware)
- Data validation (Zod schemas on every API input)
- Business logic (in service layer, not controllers)
- Tenant isolation (every query scoped to organizationId)

### Communication

- REST API at `http://localhost:4000/api/v1` in development
- WebSocket (Socket.io) on the same API server, path `/socket.io`
- Frontend proxies `/api` to the backend in development (configured in `vite.config.ts`)
- In production the web app is served by Vercel
  (`https://incidenthub-ai-web.vercel.app`) and the API by Render
  (`https://incidenthub-ai.onrender.com`)

---

## Multi-Tenancy Architecture

### Tenant Boundary

**Organization** is the primary tenant boundary. Every user belongs to an organization via `OrganizationMember`. Every piece of data (projects, incidents, integrations) belongs to an organization.

### Enforcement Strategy

**`organizationId` is denormalized onto `Incident`** — even though the organizational context is reachable through `Project`. This avoids an extra join on the most frequent query in the system.

Every API route that accesses incident data **must** filter by `organizationId`. Example:

```typescript
// Correct: tenant-isolated query
const incidents = await prisma.incident.findMany({
  where: {
    organizationId: req.orgMember.organizationId, // DB-verified membership
    projectId: req.params.projectId,
  },
});

// WRONG: missing tenant filter
const incidents = await prisma.incident.findMany({
  where: { projectId: req.params.projectId },
});
```

### Middleware Strategy

The authentication middleware:
1. Verifies the JWT access token (identity only: `userId`, `email`, `type`)
2. Loads the user from the database
3. Resolves organization membership from the database for the requested
   organization and attaches `req.orgMember = { organizationId, role }`
4. Route handlers scope queries by that verified `organizationId` — the
   client-supplied organization id is never trusted on its own

The authorization middleware then checks the membership role against the
permission the route requires and returns 403 Forbidden if insufficient.
Because membership is read from the database per request, revoking it
takes effect immediately.

---

## Database Architecture

See [database.md](./database.md) for full entity documentation.

Key decisions:
- **PostgreSQL** — relational data, strong consistency, ACID transactions
- **Prisma ORM** — type-safe queries, migration management
- **CUID identifiers** — URL-safe, collision-resistant, non-sequential (avoids enumeration attacks)
- **`@@map`** — all tables use `snake_case` names in PostgreSQL
- **Soft deletes** — not used; Cascade/SetNull referential actions instead

---

## Real-Time Architecture

Socket.io with authenticated WebSocket connections.

```
Client connects → JWT verified in Socket.io handshake middleware
                → Socket joins org room: org:{organizationId}
                → Socket joins incident room on open: incident:{incidentId}

Server emits events to rooms:
  incident:{id} → status_changed, severity_changed, timeline_event, comment_added
  org:{id}      → new_incident, incident_resolved
```

Socket.io is implemented in `apps/api/src/lib/socket.ts`, attached to the
same HTTP server as Express, with JWT verification in the handshake.

---

## Background Jobs Architecture

There is no external job queue. Outbound integration deliveries are rows
in the `IntegrationDelivery` table, processed by an in-process polling
worker (`modules/integrations/delivery/delivery.worker.ts`):

```
Delivery row created (PENDING, or RETRYING with nextRetryAt)
  → Worker polls every 5s (Redis lock coordinates multiple nodes)
  → Row claimed with an atomic database update (strict correctness)
  → Delivery attempted; failures reschedule with backoff
  → Stale deliveries recovered by a 60s sweep
```

Inbound webhooks are verified by signature, stored as `ExternalEvent`
rows for deduplication, and processed synchronously by the provider
service. Redis is used for caching and distributed locks (correlation,
AI investigation, replay and postmortem runs), not as a job broker.

---

## AI Architecture

The AI module is completely isolated from business logic.

```
modules/ai/
├── providers/         # AIProvider interface + OpenAIProvider
├── prompts/           # Prompt builder functions
├── schemas/           # Zod schemas validating AI JSON output
├── fallback.ts        # Deterministic evidence-based fallback engine
├── sanitizer.ts       # Prompt-injection sanitization for evidence text
└── ai.service.ts      # Public interface consumed by other modules
```

### Key principles

1. **Evidence-based only**: AI receives structured evidence from the database. It never has direct database access.
2. **Validated output**: All AI responses are validated against Zod schemas. Unvalidated responses are rejected.
3. **No auto-mutation**: AI investigation results are saved as a draft. No AI response directly modifies incident status, severity, or any other field without explicit user action.
4. **Uncertainty is explicit**: If evidence is insufficient, the AI must return "Insufficient evidence" — not a fabricated hypothesis.
5. **Provider abstraction**: `AIProvider` interface means switching from OpenAI to Anthropic or Gemini requires only adding a new provider class.

---

## Integration Architecture

Each integration is isolated in `modules/integrations/` with a clean boundary:

```
modules/integrations/
├── github/    # App/PAT connect, repo sync, webhook receiver
├── sentry/    # OAuth/token connect, issue rules, webhook receiver
├── slack/     # OAuth connect, incident channels, signed webhooks
├── jira/      # OAuth/token connect, action-item issues, webhooks
└── delivery/  # Outbound delivery rows + polling worker (retries)
```

Each provider owns its routes, controller and service; adding another
provider follows the same pattern without changes to core modules.

---

## Security Principles

1. **No secrets in source code** — All secrets via environment variables
2. **No secrets in frontend** — `VITE_*` env vars only for non-sensitive configuration
3. **Webhook HMAC verification** — Every inbound webhook verified before processing
4. **Integration credentials encrypted** — Stored as AES-256-GCM encrypted blobs, decrypted only in service layer
5. **No stack traces in production** — Error handler strips internals from production responses
6. **CORS configured** — Only `CLIENT_URL` is allowed, no wildcard origins
7. **HttpOnly cookies** — JWT refresh tokens stored in HttpOnly cookies

---

## Development Workflow

```bash
# Start infrastructure (PostgreSQL + Redis)
npm run docker:up

# Install all dependencies
npm install

# Generate Prisma client
npm run db:generate

# Run database migration
npm run db:migrate

# Seed the database (optional, for validation)
npm run db:seed

# Start both apps in dev mode
npm run dev

# Run tests
npm run test

# Typecheck everything
npm run typecheck

# Lint everything
npm run lint
```

---

## Phase Roadmap

| Phase | Description | Status |
|---|---|---|
| 1 | Architecture, DB schema, API foundation | ✅ Complete |
| 2–3 | Authentication (JWT, RBAC, email verification) | ✅ Complete |
| 4 | Organizations, Teams, Projects, RBAC | ✅ Complete |
| 5 | Incident CRUD | ✅ Complete |
| 6 | Real-time collaboration (Socket.io) | ✅ Complete |
| 7 | GitHub integration | ✅ Complete |
| 8 | Sentry integration | ✅ Complete |
| 9 | Correlation engine | ✅ Complete |
| 10 | AI investigation engine | ✅ Complete |
| 11 | AI postmortem generation | ✅ Complete |
| 12 | Full frontend application | ✅ Complete |
| 13 | Dashboard and analytics | ✅ Complete |
| 14 | Polish, testing, documentation | ✅ Complete |
